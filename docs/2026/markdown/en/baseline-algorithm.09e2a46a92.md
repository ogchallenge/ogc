# Development Environment & Baseline Algorithm

*Update history:*

- *2026/06/12 - v1.3 - Fixed several bugs in baseline_greedy.py*
- *2026/06/03 - v1.2 - Fixed a bug in check_feasibility()*
- *2026/06/01 - v1.1 - baseline algorithm bug fixed*
- *2026/05/16 - v1.0 - Baseline package released*

This page explains how to write algorithm code for the competition, using the provided baseline algorithm as an example.

## Download

[ogc2026_baseline.zip](baselines/ogc2026_baseline.zip)

The archive contains:

| Path | Description |
| --- | --- |
| `ogc2026_env.yml` | Conda environment definition |
| `baseline/myalgorithm.py` | Submission entry point. Write your algorithm here. |
| `baseline/baseline_greedy.py` | EDD-based greedy baseline implementation |
| `baseline/utils.py` | Feasibility checker and scoring utilities. **Do not modify.** |
| `alg_tester/` | Algorithm testing and solution visualization tool |

> 💡 The baseline may be updated to fix bugs, so check for the latest version regularly. Before submitting, make sure `utils.py` is identical to the original.

Practice problem files are available on the [Instance Download](#instance-download) page.

---

## 1. Development Environment

Before submission, each team should implement and test the algorithm on their own machine. Submitted algorithms are run in a **conda environment created with Miniforge**, and the environment file (`ogc2026_env.yml`) is included in the baseline zip. To build an environment like the evaluation server's, install [Miniforge](https://github.com/conda-forge/miniforge) and run:

```bash
conda env create -f ogc2026_env.yml
conda activate ogc2026
```

Notable Python packages in the environment:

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

- Other Python packages or libraries can be used by **zipping all required files** into your submission archive.
- Depending on hardware/OS, environment creation may fail (especially with pytorch, tensorflow, etc.). If you do not use those packages, remove them from the yml file and retry.
- This conda environment is provided to improve compatibility with the evaluation server. It is **not mandatory**, behavior may differ by OS, and general conda/Python issues are the team's responsibility.
- You can request installation of additional packages; the organizing committee decides whether to install them. Please let the organizing committee know of any questions and requests.
- There is **no dedicated GPU** on the evaluation server. ML-based algorithms are permitted as long as they run on a CPU.

### Commercial MIP Solvers

With generous support from Gurobi and FICO, submissions can use:

- Gurobi 13.0.2
- Xpress 9.8.1

Licenses must be obtained by participants. For Gurobi, use the [Academic License](https://www.gurobi.com/academia/academic-program-and-licenses/) procedure; for Xpress (FICO), request a participant license from `support@optimasolution.co.kr` and state that you are an OGC 2026 participant.

---

## 2. Baseline Algorithm

The evaluation server looks for `myalgorithm.py` in your zip and runs the function `algorithm(prob_info, timelimit=60)`. **The function name and signature must not be changed.**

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

`algorithm()` should return a **Python dictionary** containing the solution for the given problem `prob_info`.

### 2.1 Solution Format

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

- The solution has a **single key** `"operations"`, whose value is a dictionary of daily operations.
- Its keys are date indices (`"0"`, `"1"`, `"28"`, ...). It is not necessary to include all dates — **only dates with operations**.
- Each date has a list of operations of two types: `"ENTRY"` and `"EXIT"`. There is no limit on daily operations.
- On any day, **all `EXIT` operations must come before the `ENTRY` operations** (see `"28"`).
- `ENTRY` needs `block_id`, `bay_id`, `x`, `y`, `orient_idx`; `EXIT` needs `block_id` and `bay_id`.
- All numbers must be **integers**. In particular, block locations `x` and `y` cannot be fractional; the evaluation system always rounds location values before the feasibility check. You can run the check yourself:

```python
from utils import check_feasibility

result = check_feasibility(prob_info, solution)
print(result)   # {"stage": "PASS", "objective": <value>} on success
```

### 2.2 What the Baseline Does

The baseline is a **greedy algorithm based on the EDD (earliest due date) rule**. The block with the earliest due date is placed at one of the **candidate points**, which are the bottom-right vertices of the AABB (axis-aligned bounding box). The crane constraint is ignored in the first phase, so the resulting solution may be infeasible; the baseline simply moves infeasible blocks to a **later date** when the bays are cleared. Read the code and use it as a starting point.

### 2.3 Using Other Programming Languages

Non-Python languages and libraries are allowed. You must **include all required binaries and libraries in the zip** and call them from `myalgorithm.py`. To avoid affecting other teams or the global environment, teams are responsible for localizing everything in their submission and for ensuring compatibility with the server environment described in Section 3.2 of the [Problem Description](#problem-description).

- **C/C++**: Compile on Linux/Ubuntu 24.04 first, then submit the generated `.so` or executable in the zip. Server-side compilation is not performed.
- **Java**: The following runtime is available on the evaluation server:

  ```
  openjdk 17.0.18-internal 2026-01-20
  OpenJDK Runtime Environment (build 17.0.18-internal+0-adhoc.conda.src)
  OpenJDK 64-Bit Server VM (build 17.0.18-internal+0-adhoc.conda.src, mixed mode, sharing)
  ```

- **.NET**: The following runtime is available on the evaluation server:

  ```
  Host:
    Version:      8.0.15
    Architecture: x64
    Commit:       50c4cb9fc3
    RID:          linux-x64
  ```

---

## 3. Algorithm Tester and Solution Visualization

A simple tool to test your algorithm and visualize solutions, included in the `alg_tester/` folder of the baseline zip.

```bash
conda activate ogc2026
cd alg_tester
python alg_tester_app.py
```

![Algorithm Tester](alg_tester.png)

1. Click `...` next to **Instance** and select a problem JSON file.
2. Click `...` next to **Algorithm** and select the folder that contains `myalgorithm.py`.
3. Set the time limit and click **Run**.

The **Problem** tab shows problem, bay, and block details. The **Solution** tab shows the solution, the feasibility check result, and the objective value; the arrangement of blocks in the bays is visualized with cross-sectional views. Your algorithm runs as a subprocess, so its stdout/stderr output appears in the app's log panel. The `utils.py` used here is the same checker used for official scoring, so a `PASS` result means the solution is valid.

> Please report any bugs found in the tool or the baseline to the organizing committee.
