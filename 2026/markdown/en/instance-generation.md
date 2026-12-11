
**Download:** [prob_gen.zip](assets/prob_gen.zip) — the instance generator source (`instance_generator.py`, `prob_gen_app.py`, etc.) and guides (`PROB_GEN_GUIDE_EN.md`, `PROB_GEN_GUIDE.md`)

# Problem Generator Guide — `instance_generator.py` / `prob_gen_app.py`

This guide explains how to use the two tools that create instances of the OGC2026 shipyard block placement problem, and how they work.

- **`instance_generator.py`**: the instance generation engine. You can call it from Python (`generate_instance`) or run it from the command line (CLI).
- **`prob_gen_app.py`**: a PyQt6 GUI built on the engine. You change parameters, look at the generated instance, and can run a baseline algorithm on it.


---

## 1. Environment

```bash
conda activate ogc2026
# Required packages: shapely (generator), PyQt6 (GUI)
cd prob_gen
```

---

## 2. `instance_generator.py`

### 2.1 Output format

`generate_instance(**params)` returns two dicts: `(instance, meta)`.

**instance**: the problem file that the algorithm reads.

```jsonc
{
  "name": "custom_s42",
  "bays": [ { "width": 132, "height": 24 }, ... ],      // index = bay id (0-based)
  "blocks": [                                            // index = block id (0-based)
    {
      "release_time": 12,          // earliest start (days, int)
      "due_date": 25,              // due date (days, int)
      "processing_time": 9,        // duration (days, int)
      "workload": 57,              // workload (int, >= 1)
      "bay_preferences": [70, 20, 10],   // length = number of bays, sum = 100
      "shape": [                   // list of rotation candidates
        {
          "orientation": 0,
          "layers": [              // bottom -> top
            [[0.0, 0.0], [12.3, 0.0], [12.3, 8.1], [0.0, 8.1]],
            ...
          ]
        },
        ...
      ]
    }
  ],
  "weights": { "w1": 3333, "w2": 4, "w3": 800 }   // actual objective weights, normalized then converted to integers
}
```

- Each layer is positioned so that its first vertex is `[0, 0]`.
- A layer can be empty, written as `[]`.
- The module docstring at the top of the source describes a `"parameters": {name, horizon, weights}` block. The actual output puts `name` and `weights` at the top level, as shown above, and leaves `horizon` out of the instance. `horizon` is recorded only in meta.

**meta**: a record of how the instance was generated. Saving it as a separate file is recommended.

It contains every input parameter, plus the following values:

| Key | Meaning |
|---|---|
| `horizon` | Final horizon, after time-axis scaling and offset removal |
| `weights` / `weights_raw` | Weights after normalization and integer conversion / the relative importance values you passed in |
| `release_time_n_points_resolved` | Number of discrete release points actually drawn, when you passed a `(lo, hi)` range |
| `space_ratio_achieved` | Peak occupancy actually reached, when `space_ratio` is set |
| `skipped_blocks` | Number of blocks thrown away and regenerated because a layer was too thin (a sliver) |
| `seed` | The seed actually used |

### 2.2 Generation algorithm

`generate_instance()` runs the steps below using a single `random.Random(seed)`. The same parameters and seed always give the same result.

**① Bays**
Each bay gets `width ~ U(bay_width_min, bay_width_max)` and `height ~ U(bay_height_min, bay_height_max)`, truncated to integers.

**② Bay preference concentration (decided once per instance)**
If `bay_pref_skewness > 0`, the bays are put in a random rank order. The bay ranked k gets the Dirichlet concentration
`conc[k] = bay_pref_concentration × decay^k × B / Σ decay^j`, with `decay = 1 − bay_pref_skewness`.
Every block shares this ranking, so some bays become popular. If `bay_pref_skewness` is 0, every bay gets `bay_pref_concentration`.

**③ Blocks** (repeated until there are `num_blocks` blocks)

1. **Template.** The generator picks one of 18 tetromino-like templates with 1 to 4 cells: I, L, J, S, Z, O, T, plus vertical variants.
   With `straight_shapes_only=True`, it uses only the 7 straight I-type templates.
2. **Target area.** The generator picks a random bay as the size reference. It draws `size_frac ~ N(block_size_mean, block_size_std)`, clips it to `mean ± block_size_cut_n_std·std`, then limits it to [0.01, 0.5].
   Then `effective_frac = min(size_frac × block_scale, 0.5)`, and target area = bay area × effective_frac.
3. **Cell shape.** Each cell's area is the target area divided by the number of cells. The aspect ratio is drawn from `U(0.6, 1.6)`.
   If `skewness > 0`, cells become parallelograms with shear `skewness × U(0.2, 0.6) × cell height`, and their vertices get a small random jitter.
4. **End-cell trimming.** Cells at the ends of the template are trimmed `full` (50%), `triangle` (25%) or `half` (25%), which varies the outlines.
5. **Layer stack.** With probability `layer_variety_prob` (only when `max_layers ≥ 2`), the block's layers differ. The number of layers is then drawn from `U{2..max_layers}`, and each layer going up has one end cell removed.
   Otherwise the number of layers is drawn from `U{1..max_layers}` and every layer is identical.
   Each block's stack is flipped with 50% probability, which also produces blocks that are narrow at the bottom and wide at the top.
6. **Corner cut.** With probability `shape_cut_block_ratio`, the generator draws `r ~ U(shape_cut_ratio_min, shape_cut_ratio_max)` and cuts off the lower-right corner of the bounding box that covers all layers.
   r = 0 leaves a triangle, r = 1 cuts nothing, and values in between leave a pentagon.
   The cut is cancelled if it leaves layers that no longer overlap, or produces a sliver.
7. **Rotation candidates.** The shape is rotated from 0° in steps of `orient_step_deg` over [0°, 360°). A rotation is kept only if its coordinates differ from every rotation already kept.
   Rotations that do not fit in the largest bay are dropped. If none fits, the smallest one is scaled down so that at least one remains.
   With the default of 45°, a block has at most 8 rotations.
8. **Sliver check.** If the smallest layer area is below `1.0 / 0.81 m²`, the block is thrown away and drawn again, and `skipped_blocks` goes up by one.
9. **Mirror flip.** With probability `flip_block_prob`, all rotation candidates are mirrored left to right.
10. **release_time**
    - Default: `U(0, horizon × release_time_max_frac)`.
    - `release_time_clusters=[(lo, hi, w), ...]`: pick an interval with weight w, then sample uniformly inside it. lo and hi are fractions of the release window.
    - `release_time_n_points`: split the window into N evenly spaced points, endpoints included, and release only at those points. If clusters are also given, each point is chosen with the weight of the interval it falls in.
      If `release_time_jitter > 0`, the chosen point is shifted by up to `±jitter × point spacing`.
11. **processing_time.** `0.5 × (size_ratio × proc_time_mean) + 0.5 × N(proc_time_mean, 2)`, clipped to `[proc_time_min, proc_time_max]` and truncated to an integer.
    Here `size_ratio = effective_frac / block_size_mean`, so larger blocks take longer.
12. **due_date.** `release_time + processing_time × U(slack_min, slack_max)`, as an integer.
13. **bay_preferences.** A Dirichlet sample using the concentrations from ②, rounded to integer scores out of 100. Rounding is corrected so the sum is exactly 100.
14. **workload.** Lognormal with log-mean `workload_log_mean + ln(size_ratio)`.
    If `workload_bay_skewness > 0`, the log-mean also gets `+ skewness × ln(max_pref / (100/B))`, so blocks with a strong preference for one bay get more work.

**④ 90% bay cap.** If any rotation's overall bounding box is wider or taller than 90% of the largest bay, the whole block is scaled down by one common factor.

**⑤ Time-axis scaling for `space_ratio` (only when set)**
Peak occupancy = max over t of (total area of blocks being processed at time t) / total bay area.
Block area is approximated by the AABB of layer 1 in orientation 0. A binary search finds the factor to multiply release times by so that the peak matches the target.
processing_time stays the same, due_date keeps its original slack (due − release), and the horizon is scaled by the same factor.
Because `space_ratio` is a target, scaling can smooth out an intended release burst along with everything else.

**⑥ Time origin.** All release and due times are shifted so that the earliest release_time is 0, and the horizon is shortened by the same amount.

**⑦ Weight normalization.** With `normalize_weights=True`, each weight is divided by the expected per-block size of its objective term. This makes the ratio you pass in close to each term's actual share of the objective.

| Term | Divided by |
|---|---|
| w1 tardiness | `horizon × 0.05` |
| w2 load balance | `exp(workload_log_mean) × num_blocks / num_bays` |
| w3 bay preference | `100 × (1 − 1/num_bays)` |

The weights are then multiplied by a power of 10 so that the smallest becomes at least 1, and rounded to integers. The ratios between them are kept.

### 2.3 Full parameter list

Defaults live in `PARAM_DEFAULTS`. Both `generate_instance()` and the CLI read them from there.

#### Problem structure, bays and horizon

| Parameter | Default | Description |
|---|---|---|
| `num_bays` | 3 | Number of bays |
| `num_blocks` | 100 | Number of blocks |
| `bay_width_min` / `bay_width_max` | 30 / 180 | Range of bay widths (m) |
| `bay_height_min` / `bay_height_max` | 15 / 30 | Range of bay heights (m) |
| `horizon` | 60 | Planning horizon (days). Used for the release window and for weight normalization |
| `seed` | 42 | Random seed |
| `name` | `"instance"` | Written to `name` in both instance and meta |

#### Objective weights

| Parameter | Default | Description |
|---|---|---|
| `weights` | (8, 2, 1) | Relative importance of (tardiness, load balance, bay preference) |
| `normalize_weights` | True | True: apply the normalization in 2.2-⑦. False: use the values as given, only converted to integers |

#### Block shape

| Parameter | Default | Description |
|---|---|---|
| `max_layers` | 2 | Maximum layers per block (≥ 1) |
| `layer_variety_prob` | 0.7 | Fraction of blocks whose layers differ from each other (0 means all layers are identical) |
| `skewness` | 0.2 | Cell skew, from 0 (rectangles) to 1 (strongly slanted parallelograms) |
| `straight_shapes_only` | False | Use only straight I-type templates |
| `orient_step_deg` | 45 | Angle step between rotation candidates. A smaller step gives more candidates (22.5° gives up to 16) |
| `flip_block_prob` | 0.5 | Probability of mirroring a block left to right |
| `shape_cut_block_ratio` | 0.5 | Fraction of blocks on which a corner cut is attempted |
| `shape_cut_ratio_min` / `max` | 0.0 / 0.5 | Range of the cut ratio r (0 = triangle, 1 = no cut) |
| `layer_iou` | 0.5 | Not currently used inside the generator. Kept for compatibility; only checked to be in (0, 1] |
| `layer_cell_add_prob` / `layer_cell_remove_prob` | 0.5 / 0.5 | Not currently used. The generator always builds the stack by removing cells, then flips it with 50% probability |

#### Block size

| Parameter | Default | Description |
|---|---|---|
| `block_size_mean` | 0.05 | Mean of block area / bay area |
| `block_size_std` | 0.03 | Standard deviation of that ratio |
| `block_size_cut_n_std` | 1.0 | Clips the ratio to `mean ± n·std`. 0 makes every block the same size; 2 gives a wider mix of sizes |
| `block_scale` | 1.0 | Global size multiplier. The final ratio never exceeds 0.5 |

#### Schedule

| Parameter | Default | Description |
|---|---|---|
| `release_time_max_frac` | 0.8 | Release window = `[0, horizon × frac]` |
| `release_time_clusters` | None | `[(lo, hi, weight), ...]`, with lo and hi as fractions (0–1) of the window. Samples release times by weighted interval |
| `release_time_n_points` | None | Number of discrete release points: an integer N, or `(lo, hi)` for a random N per instance |
| `release_time_jitter` | 0.0 | Shift around each discrete point, as a fraction of the point spacing [0, 1] |
| `proc_time_min` / `proc_time_max` | 3 / 20 | Range of processing_time (min ≥ 1, max > min) |
| `proc_time_mean` | 8 | Reference mean of processing_time |
| `slack_min` / `slack_max` | 1.0 / 1.5 | Range of the due-date slack multiplier (1 ≤ min ≤ max) |

#### Workload and bay preference

| Parameter | Default | Description |
|---|---|---|
| `workload_log_mean` | 4.1 | Log-mean of workload for an average-sized block (median ≈ e^4.1 ≈ 60) |
| `workload_log_std` | 0.8 | Log standard deviation of workload |
| `bay_pref_concentration` | 0.5 | Dirichlet concentration. Below 1, each block favors one bay strongly; above 1, preferences spread out evenly |
| `bay_pref_skewness` | 0.0 | Rank-based asymmetry between bays [0, 1]. At 1, the top-ranked bay takes nearly all preference |
| `workload_bay_skewness` | 0.0 | How much more work a block gets when its preference is concentrated [0, 1] |

#### Space density

| Parameter | Default | Description |
|---|---|---|
| `space_ratio` | None | Target peak occupancy (0 < v < 1). When set, the time axis is scaled as in 2.2-⑤ |

#### Input validation

Invalid values are rejected with an `AssertionError`. For example: `layer_iou` must be in (0, 1], `slack_min ≥ 1`, `proc_time_min ≥ 1`,
`shape_cut_ratio_min ≤ shape_cut_ratio_max`, `space_ratio` must be None or in (0, 1),
and each entry of `release_time_clusters` must be `(lo, hi, weight > 0)`.

### 2.4 Presets

Each entry in `PRESETS` is `PARAM_DEFAULTS` with a few values overridden.

| Preset | Overridden values | Purpose |
|---|---|---|
| `base` | none | Default |
| `long_proc` | proc_time_mean 12, max 30 | Blocks occupy space longer, so more of them overlap in time |
| `short_proc` | proc_time_mean 6, max 12 | Fast turnover |
| `tight` | release_frac 0.7, proc_max 25, slack 1.0–1.2 | Due-date pressure |
| `loose` | slack 1.5–3.0 | Load balance and preference become the main concern |
| `rect` | skewness 0 | Rectangular cells |
| `straight_shapes` | straight_shapes_only | Straight blocks only |
| `complex_shape` | max_layers 4, variety 0.9, iou 0.3, skewness 0.5 | Many layers, irregular shapes |
| `smallblock` | num_blocks 250, size 0.025 ± 0.01 | Many small blocks |
| `mixed_size` | size 0.07 ± 0.045, cut_n_std 2 | Mixed block sizes |
| `orient_fine` | orient_step_deg 22.5 | Twice as many rotation candidates |
| `manyb` | bays 6, blocks 200, pref_conc 0.2 | Pressure on bay assignment |
| `hard` | combination of the above axes | High difficulty |
| `release_burst` | clusters [(0.15,0.35,0.6),(0,0.15,0.075),(0.35,1,0.325)], n_points (5,7) | Releases bunched in time, arriving in waves |

> If you raise `block_size_mean` a lot, peak occupancy can go above 1 and the instance may become impossible to place. In that case, also set `space_ratio`.

### 2.5 Using it from Python

```python
import sys, json, pathlib
sys.path.insert(0, "prob_gen")                     # when running from outside the prob_gen folder
from instance_generator import generate_instance, PARAM_DEFAULTS, PRESETS

# (a) Defaults with a few changes
inst, meta = generate_instance(num_bays=4, num_blocks=200, seed=7, name="ex1")

# (b) Starting from a preset
params = dict(PRESETS["complex_shape"])
params.update(num_bays=3, num_blocks=150, seed=11, name="ex2")
inst, meta = generate_instance(**params)

# (c) Combining several traits (rectangular cells + mixed sizes + release waves)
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

- An unknown key in the dict passed to `generate_instance` raises a `TypeError`. Every key of `PRESETS` and `PARAM_DEFAULTS` is accepted.
- `weights` is a tuple or list (w1, w2, w3).
- For batch generation where reproducibility matters, call the function directly with fixed seeds like this.

### 2.6 Using the command line (CLI)

```bash
python instance_generator.py [options]
```

Output: `<output-dir>/instances/<name>.json` and `<output-dir>/metas/<name>.json`.

```bash
# One instance with the defaults -> ./instances/custom_s42.json
python instance_generator.py

# Five instances from a preset (files hard_s42_s0 ... hard_s42_s4)
python instance_generator.py --preset hard --count 5 --output-dir out

# Individual options
python instance_generator.py --num-bays 4 --num-blocks 250 \
    --proc-time-mean 15 --proc-time-max 30 --slack-max 1.2 \
    --w1 4 --w2 2 --w3 1 --release-time-n-points 5-7 \
    --seed 7 --name my_inst --output-dir out

# Use the weights as given, without normalization
python instance_generator.py --no-normalize-weights --w1 100 --w2 1 --w3 10
```

| Option | Parameter / description |
|---|---|
| `--preset NAME` | A key of `PRESETS` |
| `--num-bays`, `--num-blocks` | Structure |
| `--bay-width-min/max`, `--bay-height-min/max` | Bay size |
| `--horizon` | Planning horizon |
| `--w1`, `--w2`, `--w3` | weights |
| `--normalize-weights` / `--no-normalize-weights` | Weight normalization |
| `--max-layers`, `--layer-variety-prob`, `--layer-iou`, `--skewness` | Shape |
| `--orient-step-deg`, `--flip-block-prob` | Rotation and mirroring |
| `--shape-cut-ratio-min/max`, `--shape-cut-block-ratio` | Corner cut |
| `--block-size-mean`, `--block-size-std`, `--block-size-cut-n-std` | Size |
| `--release-time-max-frac` | Release window |
| `--release-time-n-points` | `6` or `5-7` |
| `--proc-time-min/max/mean`, `--slack-min/max` | Schedule |
| `--workload-log-mean/std` | Workload |
| `--bay-pref-concentration`, `--bay-pref-skewness`, `--workload-bay-skewness` | Preference |
| `--space-ratio` | Space density target |
| `--seed` | Base seed |
| `--count` | Number of instances. The seed goes up by 1 for each, and names get a `_s{k}` suffix |
| `--name` | Base file name. Defaults to `{preset or custom}_s{seed}` |
| `--output-dir` | Output root (default `.`) |

**CLI behavior to be aware of**

1. **A preset overrides individual options.** With `--preset tight --slack-max 2.0`, the preset's value (1.2) is used.
   Only `--normalize-weights/--no-normalize-weights`, `--release-time-n-points`, and `--w1/2/3` values that differ from the default (8, 2, 1) override the preset.
   To start from a preset and change a few values, use Python (2.5).
2. **Each run gives different results.** The actual seed is `seed + k + hash(preset name) × 100003`, and Python's string `hash()` is randomized per process. To make runs reproducible, fix the hash seed, for example `PYTHONHASHSEED=0 python instance_generator.py ...`.
   meta records the seed that was actually used. Passing that value to `generate_instance(seed=...)` recreates the same instance.
3. Some parameters have no CLI option: `release_time_clusters`, `release_time_jitter`, `straight_shapes_only`, `block_scale`,
   `layer_cell_add_prob` and `layer_cell_remove_prob`. Set them through a preset where one exists, or from Python.

---

## 3. `prob_gen_app.py` (GUI)

### 3.1 Starting the app

```bash
conda activate ogc2026
cd prob_gen
python prob_gen_app.py
```

The window is titled "OGC2026 Problem Generator". The parameter panel is on the left, and the `Problem` and `Solution` tabs are on the right.

### 3.2 Parameter panel (left)

Each numeric field is a spin box paired with a slider. Hover over a field to see a tooltip describing it.

| Group | Field → parameter |
|---|---|
| **Preset** | `Preset` combo box (`(custom)` plus every preset), `Name` (sets the name directly) |
| **Instance** | `# Bays`, `# Blocks`, `Bay W Min/Max`, `Bay H Min/Max`, `Horizon`, `Seed` |
| **Scheduling** | `Release Frac`, `Proc Min/Max/Mean`, `Slack Min/Max`, `WL log-μ`, `WL log-σ`, `Bay Pref Conc`, `Pref Skewness`, `WL Bay Skewness`, `Space Ratio` (0 = Disabled) |
| **Block Shape** | `Skewness`, `Block Scale`, `Size Mean`, `Size Std`, `Size Cut n·std`, `Straight Only`, `Flip Prob` |
| **Shape Cut** | `Ratio Min`, `Ratio Max`, `Block Frac` |
| **Layer** | `Max Layers`, `Variety Prob`, `Layer IoU`, `Cell Add`, `Cell Remove` |
| **Weights** | `w1 (tardiness)`, `w2 (load bal.)`, `w3 (preference)`, `Normalize` |

Buttons:
- **▶ Generate**: runs `generate_instance()` with the current values in a background thread. When it finishes, the status bar shows `Generated: <name> | N bay(s) | M block(s)`.
- **💾 Save**: becomes available after generation. Saves to `prob_gen/instances/<name>.json` and `prob_gen/metas/<name>.json`.
- **↺ Reset to Default**: sets every field back to `PARAM_DEFAULTS` and the preset back to `(custom)`.

**Choosing a preset:** selecting a preset in the combo box fills every field with that preset's values and sets `Name` to the preset name. You can then edit any field.

**Naming:** the default name is `{preset}_s{Seed}`, for example `custom_s42` or `hard_s7`. If you type a value in `Name` that differs from the preset name, that value becomes the instance name.

### 3.3 Problem tab

This tab is where you inspect the generated instance.

- **Top controls**
  - `Layers:` one checkbox per layer, to show only some layers
  - `Scale: − / +` to zoom, `Reset` to clear the layout
  - `🖨 Print Problem` opens a print preview of the bay dimensions, every rotation of every block, and a table of block timing (release, due, processing, workload, bay_prefs). The preview can be saved as PDF.
  - `Gantt` / `Space Ratio` toggles switch the bottom panel
- **Block Panel (left)**: a list of every block with its shape and data. You can drag a block onto a bay on the right.
- **Bay canvases (right)**: a true-to-scale drawing of each bay. Clicking a placed block cycles to its next rotation, and overlaps (collisions) are reported in a tooltip under the mouse. Placing blocks by hand gives a feel for how tight the instance is.
- **Bottom panel**
  - `Gantt`: each block's release-to-due interval, with a sort option, `Due markers` and `Release shade` toggles, and zoom
  - `Space Ratio`: a graph of occupied area ratio over time, for checking density and release bursts

### 3.4 Solution tab: running a baseline

The run bar at the top has these controls:
- `Baseline folder` with `…`: choose the folder that contains `myalgorithm.py`. The app warns you if the file is missing.
  On first start it uses `baseline_folder` from `settings.json`, or `../baseline` if that is not set.
- `Time limit`: the algorithm's time limit, 1 to 3600 seconds (default 60).
- `▶ Run Baseline`: enabled once an instance exists and a folder is selected.

How it runs: the app writes the instance to a temporary JSON file and calls `myalgorithm.algorithm(prob_info, timelimit)` from the selected folder in a separate Python process. The algorithm's output streams live into the `Algorithm Output` console at the bottom.

The results view contains:
- A status line with the run state and elapsed time
- `Time point:` and `Event:` selectors (◀ ▶), to step through the bay layouts at each time point and event in the solution
- Bay canvases, a `Gantt` chart (sort and zoom), the `Output` console (`Clear`), and `Layers` / `Scale` controls

### 3.5 Saved settings

When you close the window, the app saves the current parameters, the preset name, the base seed, `Name` and the baseline folder to `prob_gen/settings.json`. They are restored on the next start.

### 3.6 Caveats when using the GUI

1. **Parameters the GUI does not expose are generated with their defaults:** `orient_step_deg`, `release_time_clusters`, `release_time_n_points` and `release_time_jitter`.
   As a result, choosing the `orient_fine` or `release_burst` preset **does not apply its main feature** (the rotation step or the release burst). Generate those instances from Python or the CLI.
2. **The same field values can give a different instance after you restart the GUI.** As in the CLI, the actual seed mixes in `hash(preset)`. Results stay the same within one session. For competition instances, explore parameters in the GUI, then call `generate_instance()` with a fixed seed.
3. `Layer IoU`, `Cell Add` and `Cell Remove` currently have no effect on the result (see 2.3).
4. `Save` writes directly into `prob_gen/instances/` and `prob_gen/metas/`, and overwrites any file with the same name.

---

## 4. Quick reference: parameters by desired trait

| Trait you want | Parameters to adjust |
|---|---|
| Tight placement space | `space_ratio` ↑ (0.6–0.75), `block_size_mean` ↑, `proc_time_mean` ↑ |
| Due-date pressure | `slack_max` ↓ (1.0–1.2), `release_time_max_frac` ↓, `proc_time_max` ↑ |
| Complex shapes | `max_layers` ↑, `layer_variety_prob` ↑, `skewness` ↑, `shape_cut_block_ratio` ↑ |
| Simple shapes | `skewness=0`, `straight_shapes_only=True`, `max_layers=1` |
| Heavier rotation search | `orient_step_deg` ↓ (30, 22.5) |
| Mixed block sizes | `block_size_std` ↑, `block_size_cut_n_std=2` |
| Demand concentrated on certain bays | `bay_pref_concentration` ↓, `bay_pref_skewness` ↑, `workload_bay_skewness` ↑ |
| Releases bunched in certain periods | `release_time_clusters`, `release_time_n_points`, `release_time_jitter` |
| Different objective emphasis | `weights` (relative ratios, with normalization on) |
