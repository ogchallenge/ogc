# 문제 생성 방법

# 문제 생성기 가이드 — `instance_generator.py` / `prob_gen_app.py`

조선소 블록 배치 최적화 문제(OGC2026) 인스턴스를 만드는 두 도구의 사용법과 동작 원리를 설명합니다.

- **`instance_generator.py`** — 인스턴스 생성 엔진. Python 함수(`generate_instance`)와 명령줄(CLI)로 사용.
- **`prob_gen_app.py`** — 위 엔진을 감싼 PyQt6 GUI. 파라미터를 바꿔 가며 생성 결과를 시각적으로 확인하고 baseline 알고리즘을 실행해 볼 수 있음.

**다운로드:** [prob_gen.zip](assets/prob_gen.zip) — 생성기 소스(`instance_generator.py`, `prob_gen_app.py` 등)와 가이드(`PROB_GEN_GUIDE.md`, `PROB_GEN_GUIDE_EN.md`) 포함


---

## 1. 환경

```bash
conda activate ogc2026
# 필요 패키지: shapely (생성기), PyQt6 (GUI)
cd prob_gen
```

---

## 2. `instance_generator.py`

### 2.1 출력 형식

`generate_instance(**params)`는 `(instance, meta)` 두 dict를 반환합니다.

**instance** — 알고리즘에 입력되는 문제 파일

```jsonc
{
  "name": "custom_s42",
  "bays": [ { "width": 132, "height": 24 }, ... ],      // index = bay id (0부터)
  "blocks": [                                            // index = block id (0부터)
    {
      "release_time": 12,          // 투입 가능 시점 (일, 정수)
      "due_date": 25,              // 납기 (일, 정수)
      "processing_time": 9,        // 작업 기간 (일, 정수)
      "workload": 57,              // 작업량 (정수, ≥1)
      "bay_preferences": [70, 20, 10],   // 길이 = 베이 수, 합 = 100
      "shape": [                   // 회전 후보 목록
        {
          "orientation": 0,
          "layers": [              // 아래층 → 위층
            [[0.0, 0.0], [12.3, 0.0], [12.3, 8.1], [0.0, 8.1]],
            ...
          ]
        },
        ...
      ]
    }
  ],
  "weights": { "w1": 3333, "w2": 4, "w3": 800 }   // 정규화 후 정수화된 실제 목적함수 가중치
}
```

- 각 레이어의 첫 꼭짓점은 `[0, 0]`이 되도록 정렬됩니다.
- 빈 레이어는 `[]`로 표시될 수 있습니다.
- 소스 상단 docstring에는 `"parameters": {name, horizon, weights}` 구조가 적혀 있지만, 실제 출력은 위처럼 `name`/`weights`가 최상위이며 `horizon`은 instance에 포함되지 않습니다(meta에만 있음).

**meta** — 생성 기록 (별도 파일 저장 권장)

입력 파라미터 전체 + 다음 값을 포함합니다.

| 키 | 의미 |
|---|---|
| `horizon` | 시간축 신축/오프셋 제거 후 최종 horizon |
| `weights` / `weights_raw` | 정규화 후 정수 가중치 / 입력한 상대 중요도 |
| `release_time_n_points_resolved` | `(lo, hi)`로 준 경우 실제 선택된 이산 시점 수 |
| `space_ratio_achieved` | `space_ratio` 지정 시 실제 달성한 peak 점유율 |
| `skipped_blocks` | sliver(너무 얇은 레이어) 때문에 폐기 후 재생성한 블록 수 |
| `seed` | 실제 사용된 seed |

### 2.2 생성 알고리즘

`generate_instance()`는 하나의 `random.Random(seed)`로 아래 순서를 진행합니다. 같은 파라미터와 seed면 결과가 항상 같습니다.

**① 베이 생성**
각 베이의 `width ~ U(bay_width_min, bay_width_max)`, `height ~ U(bay_height_min, bay_height_max)` (정수 절삭).

**② 베이 선호 집중도 결정 (인스턴스 단위 1회)**
`bay_pref_skewness > 0`이면 베이 순위를 무작위로 정하고, k위 베이의 Dirichlet 집중도를
`conc[k] = bay_pref_concentration × decay^k × B / Σdecay^j` (`decay = 1 − bay_pref_skewness`)로 둡니다.
모든 블록이 같은 순위를 공유하므로 "인기 베이"가 생깁니다. 0이면 모든 베이가 `bay_pref_concentration`.

**③ 블록 반복 생성** (`num_blocks`개가 될 때까지)

1. **템플릿 선택** — 셀 1~4개짜리 테트로미노형 템플릿 18종(I, L, J, S, Z, O, T 및 세로형) 중 하나.
   `straight_shapes_only=True`면 꺾임 없는 I형 7종만 사용.
2. **목표 면적** — 베이 하나를 무작위로 골라 그 면적을 기준으로
   `size_frac ~ N(block_size_mean, block_size_std)`를 `mean ± block_size_cut_n_std·std`로 자르고 [0.01, 0.5]로 제한.
   `effective_frac = min(size_frac × block_scale, 0.5)`, 목표 면적 = 베이 면적 × effective_frac.
3. **셀 형상** — 셀 하나의 면적 = 목표 면적 / 셀 수. 가로세로비 `U(0.6, 1.6)`.
   `skewness > 0`이면 셀을 평행사변형으로 기울이고(전단량 `skewness × U(0.2, 0.6) × 셀높이`) 꼭짓점에 약간의 흔들림을 줍니다.
4. **끝 셀 다듬기** — 템플릿 끝에 있는 셀은 `full`(50%) / `triangle`(25%) / `half`(25%) 중 하나로 잘라 형상을 다양화.
5. **레이어 스택** — `max_layers ≥ 2`이고 확률 `layer_variety_prob`로 "변화 있음"이 선택되면 레이어 수 `U{2..max_layers}`,
   레이어마다 끝 셀을 하나씩 제거하며 위로 쌓습니다. 아니면 레이어 수 `U{1..max_layers}`, 모든 레이어 동일.
   블록마다 50% 확률로 스택을 뒤집어 "아래가 좁고 위가 넓은" 형태도 만듭니다.
6. **모서리 절단** — 확률 `shape_cut_block_ratio`로 `r ~ U(shape_cut_ratio_min, shape_cut_ratio_max)`를 뽑아
   전체 레이어 bbox의 우하단을 잘라냅니다 (r=0 삼각형, r=1 절단 없음, 그 사이 오각형).
   잘린 결과 레이어 간 겹침이 없어지거나 sliver가 생기면 절단을 취소합니다.
7. **회전 후보 생성** — 0°부터 `orient_step_deg` 간격으로 [0°, 360°)를 돌려, 좌표가 기존 후보와 같지 않은 것만 채택.
   가장 큰 베이를 넘는 회전은 제외하고, 모두 넘으면 가장 작은 것을 축소해 1개를 보장합니다.
   (기본 45° → 최대 8개)
8. **sliver 검사** — 최소 레이어 면적이 `1.0 / 0.81 m²` 미만이면 블록을 버리고 다시 뽑습니다 (`skipped_blocks` 증가).
9. **좌우 반전** — 확률 `flip_block_prob`로 모든 회전 후보를 좌우 반전.
10. **release_time**
    - 기본: `U(0, horizon × release_time_max_frac)`
    - `release_time_clusters=[(lo, hi, w), ...]`: 가중치 w로 구간을 고르고 그 구간(window 대비 비율) 안에서 균등 샘플링
    - `release_time_n_points`: window를 N개 등간격 시점(양 끝 포함)으로 나누고 그 시점 중 하나만 사용 (clusters가 있으면 해당 시점이 속한 구간의 가중치로 선택).
      `release_time_jitter > 0`이면 선택된 시점을 `±jitter × 시점간격`만큼 흔듭니다.
11. **processing_time** — `0.5 × (size_ratio × proc_time_mean) + 0.5 × N(proc_time_mean, 2)`를
    `[proc_time_min, proc_time_max]`로 자른 정수. (`size_ratio = effective_frac / block_size_mean` → 큰 블록일수록 오래 걸림)
12. **due_date** — `release_time + processing_time × U(slack_min, slack_max)` (정수).
13. **bay_preferences** — ②의 집중도로 Dirichlet 샘플 → 100점 만점 정수로 반올림 (합 100 보정).
14. **workload** — lognormal, 로그평균 = `workload_log_mean + ln(size_ratio)`.
    `workload_bay_skewness > 0`이면 `+ skewness × ln(max_pref / (100/B))`를 더해 선호가 강한 블록일수록 작업량이 큼.

**④ 베이 90% 축소** — 어떤 회전이든 전체 bbox가 최대 베이의 90%(가로/세로)를 넘으면 블록 전체를 같은 비율로 축소.

**⑤ `space_ratio` 시간축 신축 (지정 시)**
peak 동시 점유율 = max_t (해당 시점에 작업 중인 블록 면적 합) / 전체 베이 면적.
블록 면적은 회전 0, 1층의 AABB로 근사합니다. 이진 탐색으로 release_time에 곱할 배율을 찾아 목표값에 맞추며,
processing_time은 유지, due_date는 원래 여유(due − release)를 보존합니다. horizon도 같은 배율로 바뀝니다.
목표값이므로 몰림(burst)이 있어도 전체적으로 평탄해질 수 있습니다.

**⑥ 시간 원점 맞추기** — 가장 이른 release_time이 0이 되도록 모든 release/due를 당기고 horizon을 줄입니다.

**⑦ 가중치 정규화** — `normalize_weights=True`이면 각 목적함수 항의 "블록당 기대 크기"로 나눠
입력 비율이 실제 기여 비율과 비슷해지도록 합니다.

| 항 | 나누는 값 |
|---|---|
| w1 납기지연 | `horizon × 0.05` |
| w2 부하균형 | `exp(workload_log_mean) × num_blocks / num_bays` |
| w3 베이선호 | `100 × (1 − 1/num_bays)` |

그 후 최솟값이 1 이상이 되도록 10의 거듭제곱을 곱해 정수로 반올림합니다(비율 유지).

### 2.3 파라미터 전체 목록

기본값은 `PARAM_DEFAULTS`에서 일괄 관리하며, `generate_instance()`와 CLI가 모두 이를 참조합니다.

#### 문제 구조 · 베이 · 기간

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `num_bays` | 3 | 베이 수 |
| `num_blocks` | 100 | 블록 수 |
| `bay_width_min` / `bay_width_max` | 30 / 180 | 베이 너비 범위 (m) |
| `bay_height_min` / `bay_height_max` | 15 / 30 | 베이 높이 범위 (m) |
| `horizon` | 60 | 계획 기간 (일). release window 계산과 가중치 정규화에 사용 |
| `seed` | 42 | 난수 시드 |
| `name` | `"instance"` | instance/meta의 `name` |

#### 목적함수 가중치

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `weights` | (8, 2, 1) | (납기지연, 부하균형, 베이선호) 상대 중요도 |
| `normalize_weights` | True | True: 2.2-⑦ 정규화 적용 / False: 입력값을 그대로(정수화만) 사용 |

#### 블록 형상

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `max_layers` | 2 | 블록당 최대 레이어 수 (≥1) |
| `layer_variety_prob` | 0.7 | 레이어마다 모양이 달라지는 블록의 비율 (0이면 모든 레이어 동일) |
| `skewness` | 0.2 | 셀 기울기 [0=직사각형, 1=강한 평행사변형] |
| `straight_shapes_only` | False | I형(직선) 템플릿만 사용 |
| `orient_step_deg` | 45 | 회전 후보 각도 간격. 작을수록 후보 증가 (22.5°→최대 16개) |
| `flip_block_prob` | 0.5 | 블록 좌우 반전 확률 |
| `shape_cut_block_ratio` | 0.5 | 모서리 절단을 시도할 블록 비율 |
| `shape_cut_ratio_min` / `max` | 0.0 / 0.5 | 절단 비율 r 범위 (0=삼각형, 1=절단 없음) |
| `layer_iou` | 0.5 | (현재 내부적으로 미사용 — 호환성 유지용, 0 < 값 ≤ 1 검사만 함) |
| `layer_cell_add_prob` / `layer_cell_remove_prob` | 0.5 / 0.5 | (현재 미사용 — 생성기는 항상 "제거" 방향으로 스택을 만든 뒤 50% 확률로 뒤집음) |

#### 블록 크기

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `block_size_mean` | 0.05 | 블록 면적 / 베이 면적의 평균 |
| `block_size_std` | 0.03 | 표준편차 |
| `block_size_cut_n_std` | 1.0 | `mean ± n·std` 범위로 자름 (0이면 모두 같은 크기, 2면 크기 이질성↑) |
| `block_scale` | 1.0 | 전체 크기 배율 (최종 비율은 0.5를 넘지 않음) |

#### 스케줄

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `release_time_max_frac` | 0.8 | release window = `[0, horizon × frac]` |
| `release_time_clusters` | None | `[(lo, hi, weight), ...]` (lo/hi는 window 대비 0~1) 구간별 가중 샘플링 |
| `release_time_n_points` | None | 이산 릴리즈 시점 수. 정수 N 또는 `(lo, hi)` (인스턴스마다 무작위 N) |
| `release_time_jitter` | 0.0 | 이산 시점에서의 흔들림, 시점 간격 대비 비율 [0, 1] |
| `proc_time_min` / `proc_time_max` | 3 / 20 | processing_time 범위 (min ≥ 1, max > min) |
| `proc_time_mean` | 8 | processing_time 기준 평균 |
| `slack_min` / `slack_max` | 1.0 / 1.5 | 납기 여유 배수 (1 ≤ min ≤ max) |

#### 작업량 · 베이 선호

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `workload_log_mean` | 4.1 | 평균 크기 블록의 workload 로그평균 (중앙값 ≈ e^4.1 ≈ 60) |
| `workload_log_std` | 0.8 | workload 로그표준편차 |
| `bay_pref_concentration` | 0.5 | Dirichlet 집중도. <1이면 한 베이에 몰림, >1이면 고르게 분산 |
| `bay_pref_skewness` | 0.0 | 베이 순위 기반 비대칭 [0, 1]. 1이면 1위 베이가 거의 독점 |
| `workload_bay_skewness` | 0.0 | 선호가 집중된 블록일수록 workload 증가 [0, 1] |

#### 공간 밀도

| 파라미터 | 기본값 | 설명 |
|---|---|---|
| `space_ratio` | None | peak 동시 점유율 목표 (0 < v < 1). 지정 시 2.2-⑤의 시간축 신축 수행 |

#### 입력 검증

잘못된 값은 `AssertionError`로 거부됩니다. 예: `layer_iou`는 (0, 1], `slack_min ≥ 1`, `proc_time_min ≥ 1`,
`shape_cut_ratio_min ≤ shape_cut_ratio_max`, `space_ratio`는 None 또는 (0, 1),
`release_time_clusters`의 각 항목은 `(lo, hi, weight>0)`.

### 2.4 Preset

`PRESETS`는 `PARAM_DEFAULTS` 위에 특정 값을 덮어쓴 dict입니다.

| preset | 덮어쓰는 값 | 의도 |
|---|---|---|
| `base` | — | 기본 |
| `long_proc` | proc_time_mean 12, max 30 | 점유 기간↑, 동시 점유↑ |
| `short_proc` | proc_time_mean 6, max 12 | 빠른 회전 |
| `tight` | release_frac 0.7, proc_max 25, slack 1.0–1.2 | 납기 압박 |
| `loose` | slack 1.5–3.0 | 부하균형·선호 최적화가 핵심 |
| `rect` | skewness 0 | 직사각형 셀 |
| `straight_shapes` | straight_shapes_only | 직선 블록만 |
| `complex_shape` | max_layers 4, variety 0.9, iou 0.3, skewness 0.5 | 다층·비정형 |
| `smallblock` | num_blocks 250, size 0.025±0.01 | 작은 블록 다수 |
| `mixed_size` | size 0.07±0.045, cut_n_std 2 | 크기 이질 |
| `orient_fine` | orient_step_deg 22.5 | 회전 후보 2배 |
| `manyb` | bays 6, blocks 200, pref_conc 0.2 | 베이 배정 압박 |
| `hard` | A+B+C+D 복합 | 고난도 |
| `release_burst` | clusters [(0.15,0.35,0.6),(0,0.15,0.075),(0.35,1,0.325)], n_points (5,7) | 릴리즈 몰림 + 웨이브 |

> `block_size_mean`을 크게 올리면 peak 점유율이 1을 넘어 배치가 불가능해질 수 있습니다. 이때는 `space_ratio`를 함께 지정하세요.

### 2.5 Python에서 사용

```python
import sys, json, pathlib
sys.path.insert(0, "prob_gen")                     # prob_gen 폴더 밖에서 실행할 때
from instance_generator import generate_instance, PARAM_DEFAULTS, PRESETS

# (a) 기본값 + 일부 변경
inst, meta = generate_instance(num_bays=4, num_blocks=200, seed=7, name="ex1")

# (b) preset 기반
params = dict(PRESETS["complex_shape"])
params.update(num_bays=3, num_blocks=150, seed=11, name="ex2")
inst, meta = generate_instance(**params)

# (c) 여러 특성 조합 (예: 직사각형 + 크기 이질 + 릴리즈 웨이브)
params = dict(PARAM_DEFAULTS)
params.update(skewness=0.0,
              block_size_mean=0.07, block_size_std=0.045, block_size_cut_n_std=2.0,
              release_time_n_points=(5, 7), release_time_jitter=0.25,
              weights=(4, 2, 1), seed=101, name="ex3")
inst, meta = generate_instance(**params)

out = pathlib.Path("out"); (out / "metas").mkdir(parents=True, exist_ok=True)
(out / f"{inst['name']}.json").write_text(json.dumps(inst, ensure_ascii=False, indent=2), encoding="utf-8")
(out / "metas" / f"{inst['name']}.json").write_text(json.dumps(meta, ensure_ascii=False, indent=2), encoding="utf-8")
```

- `generate_instance`에 넘기는 dict에 모르는 키가 있으면 `TypeError`가 납니다. `PRESETS`/`PARAM_DEFAULTS` 키는 모두 허용됩니다.
- `weights`는 튜플/리스트 (w1, w2, w3).
- 재현이 중요한 배치 생성은 이 방식(고정 seed로 직접 호출)을 권장합니다.

### 2.6 명령줄(CLI) 사용

```bash
python instance_generator.py [옵션]
```

출력: `<output-dir>/instances/<name>.json`, `<output-dir>/metas/<name>.json`

```bash
# 기본값 1개 → ./instances/custom_s42.json
python instance_generator.py

# preset으로 5개 (파일명 hard_s42_s0 … hard_s42_s4)
python instance_generator.py --preset hard --count 5 --output-dir out

# 개별 지정
python instance_generator.py --num-bays 4 --num-blocks 250 \
    --proc-time-mean 15 --proc-time-max 30 --slack-max 1.2 \
    --w1 4 --w2 2 --w3 1 --release-time-n-points 5-7 \
    --seed 7 --name my_inst --output-dir out

# 가중치를 정규화 없이 그대로
python instance_generator.py --no-normalize-weights --w1 100 --w2 1 --w3 10
```

| 옵션 | 대응 파라미터 / 설명 |
|---|---|
| `--preset NAME` | `PRESETS` 키 |
| `--num-bays`, `--num-blocks` | 구조 |
| `--bay-width-min/max`, `--bay-height-min/max` | 베이 크기 |
| `--horizon` | 계획 기간 |
| `--w1`, `--w2`, `--w3` | weights |
| `--normalize-weights` / `--no-normalize-weights` | 가중치 정규화 |
| `--max-layers`, `--layer-variety-prob`, `--layer-iou`, `--skewness` | 형상 |
| `--orient-step-deg`, `--flip-block-prob` | 회전·반전 |
| `--shape-cut-ratio-min/max`, `--shape-cut-block-ratio` | 모서리 절단 |
| `--block-size-mean`, `--block-size-std`, `--block-size-cut-n-std` | 크기 |
| `--release-time-max-frac` | release window |
| `--release-time-n-points` | `6` 또는 `5-7` |
| `--proc-time-min/max/mean`, `--slack-min/max` | 스케줄 |
| `--workload-log-mean/std` | 작업량 |
| `--bay-pref-concentration`, `--bay-pref-skewness`, `--workload-bay-skewness` | 선호 |
| `--space-ratio` | 공간 밀도 목표 |
| `--seed` | 기준 seed |
| `--count` | 생성 개수 (seed를 1씩 증가, 이름에 `_s{k}` 접미사) |
| `--name` | 기본 파일명 (미지정 시 `{preset 또는 custom}_s{seed}`) |
| `--output-dir` | 출력 루트 (기본 `.`) |

**CLI 동작상 주의**

1. **preset이 개별 옵션보다 우선합니다.** `--preset tight --slack-max 2.0`이라고 해도 preset 값(1.2)이 적용됩니다.
   예외적으로 `--normalize-weights/--no-normalize-weights`, `--release-time-n-points`, 그리고 기본값(8,2,1)과 다른 `--w1/2/3`만 preset을 덮어씁니다.
   preset을 조금 바꿔 쓰려면 Python 방식(2.5)을 사용하세요.
2. **실행할 때마다 결과가 달라집니다.** 실제 seed는 `seed + k + hash(preset이름) × 100003`인데,
   Python 문자열 `hash()`는 프로세스마다 무작위입니다. 재현하려면 `PYTHONHASHSEED=0 python instance_generator.py ...`처럼 고정하세요.
   meta의 `seed`에는 실제 사용된 값이 기록되므로, 그 값을 `generate_instance(seed=...)`에 넣으면 같은 인스턴스를 다시 만들 수 있습니다.
3. CLI에 없는 파라미터: `release_time_clusters`, `release_time_jitter`, `straight_shapes_only`, `block_scale`,
   `layer_cell_add_prob`, `layer_cell_remove_prob` (preset으로만 지정 가능하거나 Python에서 지정).

---

## 3. `prob_gen_app.py` (GUI)

### 3.1 실행

```bash
conda activate ogc2026
cd prob_gen
python prob_gen_app.py
```

창 제목 "OGC2026 Problem Generator". 왼쪽에 파라미터 패널, 오른쪽에 `Problem` / `Solution` 탭이 있습니다.

### 3.2 파라미터 패널 (왼쪽)

각 숫자 항목은 스핀박스+슬라이더이며, 마우스를 올리면 툴팁으로 설명이 나옵니다.

| 그룹 | 항목 → 파라미터 |
|---|---|
| **Preset** | `Preset` 콤보박스 (`(custom)` + PRESETS), `Name` (이름 직접 지정) |
| **Instance** | `# Bays`, `# Blocks`, `Bay W Min/Max`, `Bay H Min/Max`, `Horizon`, `Seed` |
| **Scheduling** | `Release Frac`, `Proc Min/Max/Mean`, `Slack Min/Max`, `WL log-μ`, `WL log-σ`, `Bay Pref Conc`, `Pref Skewness`, `WL Bay Skewness`, `Space Ratio` (0 = Disabled) |
| **Block Shape** | `Skewness`, `Block Scale`, `Size Mean`, `Size Std`, `Size Cut n·std`, `Straight Only`, `Flip Prob` |
| **Shape Cut** | `Ratio Min`, `Ratio Max`, `Block Frac` |
| **Layer** | `Max Layers`, `Variety Prob`, `Layer IoU`, `Cell Add`, `Cell Remove` |
| **Weights** | `w1 (tardiness)`, `w2 (load bal.)`, `w3 (preference)`, `Normalize` |

버튼:
- **▶ Generate** — 현재 값으로 백그라운드 스레드에서 `generate_instance()` 실행. 끝나면 상태바에 `Generated: <name> | N bay(s) | M block(s)`.
- **💾 Save** — 생성 후 활성화. `prob_gen/instances/<name>.json`과 `prob_gen/metas/<name>.json`에 저장.
- **↺ Reset to Default** — 모든 값을 `PARAM_DEFAULTS`로, Preset을 `(custom)`으로.

**Preset 선택 동작:** 콤보박스에서 preset을 고르면 해당 preset 값이 각 칸에 채워지고 `Name`도 preset 이름으로 바뀝니다. 이후 개별 값을 자유롭게 수정할 수 있습니다.

**이름 규칙:** 기본 이름은 `{preset}_s{Seed}` (예: `custom_s42`, `hard_s7`). `Name` 칸에 preset 이름과 다른 값을 적으면 그 값이 이름이 됩니다.

### 3.3 Problem 탭

생성된 인스턴스를 확인하는 화면입니다.

- **상단 컨트롤**
  - `Layers:` 레이어별 체크박스 — 특정 층만 표시
  - `Scale: − / +` 확대·축소, `Reset` 배치 초기화
  - `🖨 Print Problem` — 베이 정보, 블록별 모든 회전 형상, 블록 일정 표(release/due/processing/workload/bay_prefs)를 인쇄 미리보기로 출력 (PDF 저장 가능)
  - `Gantt` / `Space Ratio` 토글 — 하단 패널 전환
- **Block Panel (왼쪽)** — 모든 블록의 형상과 정보 목록. 블록을 드래그해 오른쪽 베이에 놓아 볼 수 있습니다.
- **베이 캔버스 (오른쪽)** — 베이별 실제 비율 도면. 놓인 블록을 클릭하면 다음 회전으로 바뀌고, 겹침(충돌)이 있으면 마우스 툴팁으로 표시됩니다. 직접 배치해 보며 문제가 얼마나 빡빡한지 감을 잡는 용도입니다.
- **하단 패널**
  - `Gantt` — 블록별 release~due 구간 (정렬 기준 선택, `Due markers`/`Release shade` 표시, 줌)
  - `Space Ratio` — 시간에 따른 동시 점유 면적 비율 그래프 (몰림·밀도 확인)

### 3.4 Solution 탭 — baseline 실행

상단 Run bar:
- `Baseline folder` + `…` — `myalgorithm.py`가 들어 있는 폴더 선택. 해당 파일이 없으면 경고.
  처음에는 `settings.json`의 `baseline_folder`, 없으면 `../baseline`을 자동 사용.
- `Time limit` — 알고리즘 제한 시간 (1–3600초, 기본 60).
- `▶ Run Baseline` — 인스턴스가 있고 폴더가 지정되면 활성화.

실행 방식: 인스턴스를 임시 JSON으로 쓰고, 별도 Python 프로세스에서 선택한 폴더의 `myalgorithm.algorithm(prob_info, timelimit)`를 호출합니다. 출력은 하단 `Algorithm Output` 콘솔에 실시간으로 표시됩니다.

결과 화면:
- 상태 표시줄 — 실행 상태, 실행 시간
- `Time point:` / `Event:` 선택기(◀ ▶) — 해가 정한 각 시점·이벤트별로 베이 배치 상태를 단계적으로 확인
- 베이 캔버스, `Gantt` 차트(정렬·줌), `Output` 콘솔(`Clear`), `Layers`/`Scale` 조절

### 3.5 설정 저장

창을 닫을 때 현재 파라미터, Preset 이름, 기준 Seed, Name, baseline 폴더가 `prob_gen/settings.json`에 저장되고 다음 실행 시 복원됩니다.

### 3.6 GUI 사용 시 주의

1. **GUI에 없는 파라미터는 기본값으로 생성됩니다:** `orient_step_deg`, `release_time_clusters`, `release_time_n_points`, `release_time_jitter`.
   따라서 `orient_fine`, `release_burst` preset을 골라도 **그 핵심 특성(회전 간격, 릴리즈 몰림)은 반영되지 않습니다.** 이런 특성은 Python/CLI로 생성하세요.
2. **같은 화면 값이라도 GUI를 재시작하면 다른 인스턴스가 나올 수 있습니다.** 실제 seed가 CLI와 같이 `hash(preset)`을 섞어 계산되기 때문입니다 (같은 세션 안에서는 동일). 대회용 문제는 GUI에서 파라미터를 탐색한 뒤 고정 seed로 `generate_instance()`를 호출해 만드는 것을 권장합니다.
3. `Layer IoU`, `Cell Add`, `Cell Remove`는 현재 생성 결과에 영향을 주지 않습니다 (2.3 참고).
4. `Save` 위치는 `prob_gen/instances/`, `prob_gen/metas/` 바로 아래입니다. 같은 이름이면 덮어씁니다.

---

## 4. 빠른 참조 — 원하는 특성별 파라미터

| 만들고 싶은 특성 | 조정할 파라미터 |
|---|---|
| 배치 공간이 빡빡함 | `space_ratio` ↑ (0.6–0.75), `block_size_mean` ↑, `proc_time_mean` ↑ |
| 납기 압박 | `slack_max` ↓ (1.0–1.2), `release_time_max_frac` ↓, `proc_time_max` ↑ |
| 형상 복잡 | `max_layers` ↑, `layer_variety_prob` ↑, `skewness` ↑, `shape_cut_block_ratio` ↑ |
| 단순 형상 | `skewness=0`, `straight_shapes_only=True`, `max_layers=1` |
| 회전 탐색 부담 | `orient_step_deg` ↓ (30, 22.5) |
| 블록 크기 이질 | `block_size_std` ↑, `block_size_cut_n_std=2` |
| 특정 베이 쏠림 | `bay_pref_concentration` ↓, `bay_pref_skewness` ↑, `workload_bay_skewness` ↑ |
| 특정 시기 투입 몰림 | `release_time_clusters`, `release_time_n_points`, `release_time_jitter` |
| 목적함수 비중 변경 | `weights` (정규화 켠 상태에서 상대 비율로 지정) |
