# 개발 환경 및 베이스라인 알고리즘

*Update history:*

- *2026/06/12 - v1.3 - Fixed several bugs in baseline_greedy.py*
- *2026/06/03 - v1.2 - check_feasibility() 버그 수정*
- *2026/06/01 - v1.1 - baseline algorithm bug fixed*
- *2026/05/16 - v1.0 - Baseline 알고리즘 및 개발환경 공개*

본 페이지에서는 경연에 참가하기 위해 알고리즘 코드를 작성하는 방법을 예제로 제공되는 baseline 알고리즘을 통해 설명합니다.

## 다운로드

[ogc2026_baseline.zip](baselines/ogc2026_baseline.zip)

압축을 풀면 다음 파일들이 들어 있습니다.

| 경로 | 설명 |
| --- | --- |
| `ogc2026_env.yml` | conda 환경 정의 파일 |
| `baseline/myalgorithm.py` | 제출 진입점. 이 파일에 알고리즘을 작성합니다. |
| `baseline/baseline_greedy.py` | EDD 기반 그리디 baseline 구현 |
| `baseline/utils.py` | 실행 가능성 검사 및 점수 계산 함수. **수정 금지** |
| `alg_tester/` | 알고리즘 테스트 및 해 시각화 도구 |

> 💡 baseline은 버그 수정 등으로 업데이트될 수 있으니 주기적으로 최신 버전을 확인하세요. 제출 전에는 반드시 `utils.py`가 원본과 같은지 확인하세요.

연습용 문제 파일은 [문제 다운로드 모음](#instance-download) 페이지에서 받을 수 있습니다.

---

## 1. 환경 설정

알고리즘을 제출하기 전에 참가팀은 개인 PC에서 알고리즘을 구현하고 동작을 확인해야 합니다. 제출된 알고리즘은 **miniforge로 만든 conda 환경**에서 실행되며, 환경 정의 파일(`ogc2026_env.yml`)이 baseline zip에 들어 있습니다. 평가 서버와 같은 환경을 만들려면 [Miniforge](https://github.com/conda-forge/miniforge)를 설치한 뒤 다음을 실행하세요.

```bash
conda env create -f ogc2026_env.yml
conda activate ogc2026
```

환경에서 사용할 수 있는 주요 파이썬 패키지는 다음과 같습니다.

```
- python 3.12
- jupyterlab 4.4.1
- notebook 7.4.1
- ipympl 0.9.7
- pandas 2.2.3
- networkx 3.4.2
- scipy 1.15.2
- scikit-learn 1.6.1
- numba 0.61.0
- cython 3.0.10
- openjdk 17
- dotnet-runtime 8
- pyqt6 6.11.0
- ortools 9.15.6755
- gurobipy 13.0.2
- xpress 9.8.1
- gymnasium 1.2.3
- torch 2.11.0
- torchvision 0.26.0
- tensorflow 2.21.0
- keras 3.14.0
- shapely 2.1.2
```

- 위 목록에 없는 파이썬 패키지나 라이브러리는 **필요한 파일을 모두 제출 zip에 포함**하면 사용할 수 있습니다.
- 하드웨어/OS에 따라 환경 생성이 실패할 수 있습니다(특히 pytorch, tensorflow 등). 이 패키지를 쓰지 않는다면 yml 파일에서 해당 줄을 지우고 다시 시도하세요.
- 이 conda 환경은 평가 서버와의 호환성을 높이기 위한 것이며 **필수는 아닙니다.** OS에 따라 동작이 다를 수 있고, 일반적인 conda/파이썬 문제는 팀이 직접 해결해야 합니다.
- 알고리즘에 필요한 추가 패키지는 설치를 요청할 수 있으며, 설치 여부는 운영위원회가 결정합니다. 질문과 요청은 운영위원회에 알려 주세요.
- 평가 서버에는 **GPU가 없습니다.** 기계학습 기반 알고리즘도 CPU에서 실행되는 한 허용됩니다.

### 상용 MIP 솔버

Gurobi와 FICO의 후원으로 다음 상용 솔버를 제출 알고리즘에서 사용할 수 있습니다.

- Gurobi 13.0.2
- Xpress 9.8.1

라이선스는 직접 발급받아야 합니다. Gurobi는 [Academic License](https://www.gurobi.com/academia/academic-program-and-licenses/) 절차를 이용하고, Xpress(FICO) 참가자 라이선스는 `support@optimasolution.co.kr`로 OGC 2026 참가자임을 밝혀 요청해 주세요.

---

## 2. Baseline 알고리즘

평가 서버는 제출 zip에서 `myalgorithm.py` 파일과 그 안의 함수 `algorithm(prob_info, timelimit=60)`을 찾아 실행합니다. **함수 이름과 시그니처는 바꿀 수 없습니다.**

```python
def algorithm(prob_info, timelimit=60):
    """
    This is a template for the custom algorithm.
    The function signature must not be changed or removed, but you can define
    extra functions or modules that are used in this function.
    The `prob_info` is a dictionary containing the problem information, and
    `timelimit` is the time limit for the algorithm in seconds.
    The function should return a solution in the format specified in the
    problem statement.
    """

    # You can import other modules or define extra functions here.
    import baseline_greedy

    return baseline_greedy.greedyalgorithm(prob_info, timelimit)
```

`algorithm()` 함수는 주어진 문제 `prob_info`에 대한 해를 담은 **파이썬 딕셔너리**를 반환해야 합니다.

### 2.1 해(solution)의 형식

```json
{
  "operations": {
    "0": [
      { "type": "ENTRY", "block_id": 48, "bay_id": 1, "x": 0, "y": 0, "orient_idx": 0 },
      { "type": "ENTRY", "block_id": 53, "bay_id": 0, "x": 0, "y": 0, "orient_idx": 0 }
    ],
    "1": [
      { "type": "ENTRY", "block_id": 19, "bay_id": 2, "x": 37, "y": 0, "orient_idx": 2 },
      { "type": "ENTRY", "block_id": 66, "bay_id": 2, "x": 22, "y": 0, "orient_idx": 0 }
    ],
    "28": [
      { "type": "EXIT",  "block_id": 25, "bay_id": 2 },
      { "type": "EXIT",  "block_id": 31, "bay_id": 1 },
      { "type": "ENTRY", "block_id": 15, "bay_id": 0, "x": 106, "y": 0, "orient_idx": 0 },
      { "type": "ENTRY", "block_id": 35, "bay_id": 2, "x": 13,  "y": 0, "orient_idx": 0 },
      { "type": "ENTRY", "block_id": 44, "bay_id": 0, "x": 19,  "y": 0, "orient_idx": 0 }
    ]
  }
}
```

- 해는 `"operations"`라는 **하나의 키**를 가지며, 그 값은 날짜별 작업을 담은 딕셔너리입니다.
- 키는 날짜 인덱스(`"0"`, `"1"`, `"28"` 등)이고, **작업이 있는 날짜만** 적으면 됩니다.
- 각 날짜에는 작업의 리스트가 들어가며, 작업은 `"ENTRY"`와 `"EXIT"` 두 종류입니다. 하루에 수행할 수 있는 작업 수에는 제한이 없습니다.
- 같은 날에는 **모든 `EXIT` 작업이 `ENTRY` 작업보다 먼저** 와야 합니다. (예: `"28"`)
- `ENTRY`에는 `block_id`, `bay_id`, `x`, `y`, `orient_idx`가, `EXIT`에는 `block_id`, `bay_id`가 필요합니다.
- 모든 숫자는 **정수**여야 합니다. 특히 블록 위치 `x`, `y`는 소수가 될 수 없으며, 평가 시스템은 실행 가능성 검사 전에 항상 위치 값을 반올림합니다. 검사는 다음처럼 직접 호출해 볼 수 있습니다.

```python
from utils import check_feasibility

result = check_feasibility(prob_info, solution)
print(result)   # 성공 시 {"stage": "PASS", "objective": <값>}
```

### 2.2 Baseline의 동작

Baseline은 **EDD(Earliest Due Date) 규칙의 그리디 알고리즘**입니다. 납기일이 가장 이른 블록부터 순서대로, AABB(축에 평행한 경계 상자)의 오른쪽 아래 꼭짓점인 **후보 지점(candidate point)** 중 하나에 배치합니다. 첫 단계에서는 크레인 제약을 무시하므로 결과가 실행 불가능할 수 있는데, baseline은 그런 블록을 베이가 비워지는 **더 늦은 날짜로 옮기는** 방식으로 단순하게 해결합니다. 코드를 읽고 출발점으로 삼아 보세요.

### 2.3 다른 프로그래밍 언어 사용

파이썬이 아닌 언어와 라이브러리도 사용할 수 있습니다. 필요한 **바이너리와 라이브러리를 모두 zip에 포함**하고 `myalgorithm.py`에서 호출해야 합니다. 다른 팀과 평가 환경에 영향을 주지 않도록, 비파이썬 구현은 팀이 직접 모든 것을 제출물 안에 포함하고 [문제 설명](#problem-description) 3.2절의 서버 환경과 호환되는지 확인해야 합니다.

- **C/C++**: Linux/Ubuntu 24.04에서 먼저 컴파일한 뒤 생성된 `.so` 또는 실행 파일을 zip에 넣어 제출하세요. 서버에서는 컴파일하지 않습니다.
- **Java**: 평가 서버에 다음 런타임이 있습니다.

  ```
  openjdk 17.0.18-internal 2026-01-20
  OpenJDK Runtime Environment (build 17.0.18-internal+0-adhoc.conda.src)
  OpenJDK 64-Bit Server VM (build 17.0.18-internal+0-adhoc.conda.src, mixed mode, sharing)
  ```

- **.NET**: 평가 서버에 다음 런타임이 있습니다.

  ```
  Host:
    Version:      8.0.15
    Architecture: x64
    Commit:       50c4cb9fc3
    RID:          linux-x64
  ```

---

## 3. 알고리즘 테스터와 해 시각화

알고리즘을 테스트하고 해를 시각화하는 간단한 도구입니다. baseline zip의 `alg_tester/` 폴더에 들어 있습니다.

```bash
conda activate ogc2026
cd alg_tester
python alg_tester_app.py
```

![Algorithm Tester](alg_tester.png)

1. **Instance** 옆의 `...`를 눌러 문제 JSON 파일을 선택합니다.
2. **Algorithm** 옆의 `...`를 눌러 `myalgorithm.py`가 들어 있는 폴더를 선택합니다.
3. 제한 시간을 정하고 **Run**을 누릅니다.

**Problem** 탭에서는 문제·베이·블록의 상세 정보를, **Solution** 탭에서는 선택한 알고리즘의 해와 실행 가능성 검사 결과, 목적 함수 값을 볼 수 있으며, 베이 안의 블록 배치가 단면도로 시각화됩니다. 알고리즘은 하위 프로세스로 실행되므로 코드가 출력하는 stdout/stderr도 앱의 로그 패널에 표시됩니다. 이 도구에 쓰이는 `utils.py`는 공식 채점과 같은 검사기이므로, 여기서 `PASS`가 나오면 해가 유효한 것입니다.

> 도구나 baseline에서 버그를 발견하면 운영위원회에 알려주세요.
