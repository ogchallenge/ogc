# Problem Description & Ranking Criteria

*Update history:*

- *2026/06/15 - v1.2 - Section 3.1 on submission method revised.*
- *2026/06/01 - v1.1 - Section 4.2.1 added (using other languages)*
- *2026/05/16 - v1.0 - Problem Statement released*

> 📄 Official document (v1.2): [ogc2026_problem_statement.pdf](assets/ogc2026_problem_statement.pdf)
>
> This page reproduces the official Problem Statement in web form. For formulas, figures, and exact wording, the PDF is the authoritative source.

**The Grand Shipyard Puzzle: Pack the Block, Beat the Clock**

OGC 2026 addresses a **spatial block scheduling problem** drawn from shipbuilding. In a shipyard, each structural block of a ship is built inside a fixed workspace called a **bay**. Blocks are three-dimensional objects with irregular, layered shapes, so placing them in a bay without overlap is itself a hard geometric problem. On top of this, every block carries a **release date, a processing time, and a due date**, and bay space is shared — so a block may have to wait, or stay longer than needed, because of other blocks around it. An algorithm must therefore decide, for each block, **which bay it goes to, where and how it sits, and when it enters and leaves** — all at once.

---

# 1. Problem Description

## 1.1 Terminology

- **Bay**: A physically partitioned workspace in a shipyard where operations are performed. Each bay j has a fixed size W<sub>j</sub> × H<sub>j</sub>.
- **Block**: A production unit representing a large structural component of a ship. Each block i consists of K<sub>i</sub> polygonal layers forming a 3D structure. A block can be rotated; the number of orientation options is O<sub>i</sub>.
- **Release date (R<sub>i</sub>)**: The earliest time at which block i can start processing.
- **Due date (D<sub>i</sub>)**: The desired completion time of block i.
- **Processing time (P<sub>i</sub>)**: The time required to process block i.
- **Entry time (ENTRY<sub>i</sub>)**: The time at which block i is placed into a bay.
- **Exit time (EXIT<sub>i</sub>)**: The time at which block i leaves the bay.
- **Tardiness (T<sub>i</sub>)**: The delay beyond the due date, T<sub>i</sub> = max(0, EXIT<sub>i</sub> − D<sub>i</sub>).
- **Workload (L<sub>i</sub>)**: The total workload required to process block i.
- **Preference (S<sub>ij</sub>)**: The preference score of block i to be assigned to bay j.

## 1.2 Problem Setting

In a shipyard, blocks undergo several production stages, some of which are carried out within bays. Each bay is a fixed workspace where resources such as cranes, labor, and transportation paths are shared. Blocks must be assigned to bays and processed while satisfying **both temporal and spatial constraints**. Each bay can accommodate multiple blocks simultaneously, provided they do not overlap in space. Each block has its own release date, processing time, and due date, so assignment and scheduling decisions must consider spatial and temporal feasibility simultaneously.

![Real shipyard layout with multiple bays and block operations](shipyard_layout.jpg)

## 1.3 Bays

Each bay is an independent workspace, and there is physical or operational separation between bays. The shipyard consists of m bays, and bay j has size W<sub>j</sub> × H<sub>j</sub>. For any given block, the following must be decided **simultaneously**:

1. which bay to assign,
2. the position and orientation within the bay,
3. when to put the block into the bay,
4. when to pull the block from the bay.

Each bay has an independent crane, so operations in different bays are independent. There are two operations this year:

- **ENTRY**: putting a block into the bay
- **EXIT**: removing a block from the bay

The number of operations per day is not limited. For example, consider a block with processing time 3 placed in a bay on day 5 (ENTRY on day 5). The earliest day it is ready for EXIT is day 8; it is processed from day 5 to day 7. The order of operations matters because each operation changes how the bay looks. However, **all EXIT operations on a day must be done before any ENTRY operation** of that day. Among operations of the same type, the algorithm determines the order.

## 1.4 Blocks

We are given n blocks. Each block consists of multiple **polygonal layers** forming a 3D structure, and the polygon of each layer is not necessarily convex. All layers have the same height, there is no empty layer, and adjacent layers are guaranteed to be physically attached, so "floating" layers are impossible.

![A block with two layers (top / front / right views)](block_layers.png)

When a block is placed, its **orientation** must also be determined. Problem instances provide a predetermined number of possible orientations O<sub>i</sub> for each block (for example, eight). Each block i also has a workload L<sub>i</sub> and preference scores S<sub>ij</sub> for bays. The workload indicates how much work the block requires, and solutions with less variance in total workload across bays are preferred.

## 1.5 Decisions to Make

For each block i:

- Assignment to a bay j
- Placement position within the bay
- Orientation selection
- Entry time ENTRY<sub>i</sub> and exit time EXIT<sub>i</sub>

## 1.6 Constraints

There are three main groups of constraints: the **assignment** of every block to a bay with ENTRY/EXIT operations, the **temporal** constraints ensuring the block stays long enough to be processed, and the **spatial** feasibility of blocks within the bay. Because crane operations can be performed before the day's working time, a block i with ENTRY<sub>i</sub> and EXIT<sub>i</sub> occupies its bay during **[ENTRY<sub>i</sub>, EXIT<sub>i</sub>)**.

### 1.6.1 Assignment Constraints

- **Assignment constraint**: Every block must be assigned to a single bay. There cannot be any unassigned blocks.
- **Operation constraint**: Every block must have exactly one ENTRY and one EXIT operation. A block cannot be moved or rotated once placed in the bay.

### 1.6.2 Temporal Constraints

- **Release date constraint**: ENTRY<sub>i</sub> ≥ R<sub>i</sub>
- **Processing time constraint**: EXIT<sub>i</sub> − ENTRY<sub>i</sub> ≥ P<sub>i</sub>

A block may **remain** in the bay after the required processing time has elapsed, for example when other blocks prevent it from exiting. If EXIT<sub>i</sub> exceeds D<sub>i</sub>, positive tardiness occurs. Typically D<sub>i</sub> − R<sub>i</sub> > P<sub>i</sub>, so there is some slack to choose better ENTRY and EXIT times considering the other blocks in the bay.

### 1.6.3 Spatial Constraints

Two blocks in the same bay on the same day **collide** if the interiors of the layer polygons (placed at location (x, y) with orientation o) intersect. Sharing polygon edges is allowed. For a day t and bay j, N(t, j) denotes the set of blocks assigned to bay j with ENTRY ≤ t < EXIT.

- **Bay containment constraint**: Each block must be fully contained within its assigned bay.
- **Layer collision-free constraint**: For any day and bay, any two distinct blocks must be collision-free **layer by layer at the same level**. Two blocks that overlap in the top view can still be feasible if their layers at the same level do not collide.
- **Crane operation constraint**: To place or remove a block, the crane must be able to move it **vertically** without interference. A block's layer must be collision-free with layers of other blocks in the bay at the **same or higher levels**. For example, Figure 7(d) of the official document shows that Block 2 violates the crane operation constraint if it is put in or pulled out while Block 1 already exists. On the other hand, Block 1 can be craned even if Block 2 exists.

> For formal definitions with equations and figures, see Section 1.6 and Figure 7 of the [official PDF](assets/ogc2026_problem_statement.pdf).

## 1.7 Objective Function

The objective is to minimize a **weighted combination** of three criteria:

| Criterion | Description |
| --- | --- |
| **Total tardiness** Z<sub>1</sub> | Sum of tardiness T<sub>i</sub> over all blocks |
| **Workload imbalance** Z<sub>2</sub> | Maximum normalized workload difference between any two bays. The weight u<sub>j</sub> of bay j is (average bay area) ÷ (area of bay j), so larger bays have smaller weights, reflecting reduced congestion. |
| **Total preference loss** Z<sub>3</sub> | Sum over blocks of (best preference score − score of the assigned bay). Z<sub>3</sub> = 0 if every block is assigned to its most preferred bay. |

We minimize **w<sub>1</sub>Z<sub>1</sub> + w<sub>2</sub>Z<sub>2</sub> + w<sub>3</sub>Z<sub>3</sub>**, where w<sub>1</sub>, w<sub>2</sub>, w<sub>3</sub> are nonnegative weights given per instance.

---

# 2. Problem Instance Definition

Participants are provided with **training** problem instances generated by the OGC committee. They are designed to closely mimic real shipbuilding problems and include various challenges: some instances have many blocks, others have tighter release/due-date schedules. Develop algorithms that perform well across a wide range of situations.

A single problem instance is given in JSON:

```json
{
  "name": "training_problem_01",
  "bays": [
    { "width": 125, "height": 15 },
    { "width": 71,  "height": 18 },
    { "width": 140, "height": 25 }
  ],
  "blocks": [
    {
      "release_time": 37,
      "due_date": 44,
      "processing_time": 7,
      "workload": 20,
      "bay_preferences": [19, 26, 55],
      "shape": [
        {
          "orientation": 0,
          "layers": [
            [ [0.0, 0.0], [0.8093, 5.4723], [1.2955, 11.0993], "..." ],
            [ [-3.0413, 0.3435], [0.5671, -0.064], [4.8185, 3.4301], "..." ]
          ]
        },
        { "orientation": 1, "layers": [ "..." ] }
      ]
    }
  ],
  "weights": { "w1": 26667, "w2": 10, "w3": 300 }
}
```

- A file has four parts: the problem **name** (`name`), the list of **bays** (`bays`), the list of **blocks** (`blocks`), and the objective **weights** (`weights`).
- Bays and blocks are **0-indexed** in instances and solutions. (Section 1 uses 1-based indices; the distinction keeps the code Pythonic.)
- All time-related values and preference scores are **integers**. The preference scores of a block always sum to 100 across bays.
- `shape` describes layer polygons for each orientation: an orientation ID (`orientation`) and the vertex list of each layer (`layers`), ordered from the lowest to the highest.
- The first vertex of the first layer is always **[0.0, 0.0]**, the **reference point**. All other vertices are relative to it. When the algorithm chooses a location (x, y), the reference point is translated to (x, y) from the bay's origin and all other vertices move with it. Hence the reference point is not always at the bottom left of the block for every orientation.
- Vertices other than the reference point can have fractional coordinates with up to four significant digits. Because shapes can be irregular, numerical instability may arise in collision checks. **We strongly recommend using the functions in the provided `utils.py`, at least at the final stage of your algorithm**, since the evaluation server uses them to check feasibility.

---

# 3. Algorithm Submission and Evaluation

Teams submit algorithm code by emailing it to `submission@optichallenge.com`. Algorithms are evaluated on **hidden** problem instances on a dedicated server, and results are ranked against other teams to build leaderboards.

## 3.1 Algorithm Submission

A submission must satisfy all of the following:

- The email is sent to `submission@optichallenge.com`.
- It is sent from the **email address used for registration** (the team representative email used to log into the registration system).
- It includes **a single zip file** as an attachment.
- The zip file includes `myalgorithm.py`, at the **root** of the decompressed files (not inside a subfolder).
- If `utils.py` is included, it must not be modified. (It is overwritten before running.)
- The zip file size cannot exceed **15MB**.
- A new submission is not accepted before the **12-hour cooldown** has passed since the previous accepted submission.

Any submission not satisfying these rules is rejected. The server performs additional sanity checks (e.g., a broken zip file) before accepting, and replies with the acceptance/rejection status and the reason for rejection. A team can resubmit immediately after fixing a rejection; the cooldown starts only after a submission is **accepted**.

All evaluation is based on the **latest accepted submission**. Acceptance does not guarantee correct results: the algorithm may still crash or fail because of a missing dependency. Regardless of success or failure, the latest accepted submission is used for the leaderboard.

Once evaluation is complete, a reply email is sent:

```
Your algorithm evaluation has completed.

Submitted At : YYYY-MM-DD HH:MM:SS UTC

Results:
  <prob_name>: <status> (objective=<obj>)
  <prob_name>: <status>
  ...
<signature>
```

| Status | Meaning |
| --- | --- |
| Feasible solution found | A feasible solution was found. The objective value is shown. |
| The solution returned is infeasible | The solution did not pass `check_feasibility()`. |
| Time limit exceeded | The algorithm did not terminate in time. Per-instance limits are disclosed after the competition. |
| Algorithm raised an exception | An exception was raised. Details are not revealed to protect hidden instances. |
| Algorithm process terminated unexpectedly (crashed or killed) | e.g., the process died while executing non-Python code. |
| Tried to use unavailable Python package or function | A Python import error occurred. |

The objective value is displayed **only if the returned solution is feasible**. Remove packages or files available only in your development environment, and avoid absolute paths — put everything alongside `myalgorithm.py` and use relative paths. Some email providers block attachments such as `*.dll`, `*.vb`, and `*.exe`; it is the team's responsibility to ensure the attachment can be accessed by the evaluation system.

There is no limit on the number of submissions, but the committee may suspend or ban teams that abuse the submission system.

## 3.2 Algorithm Evaluation Server

Teams develop with training problems; submitted code runs on hidden problems. The server specification:

- AMD Ryzen Threadripper PRO 9955WX
- Ubuntu 24.04 LTS

Algorithms are subject to a **time limit** that varies across problems (typically from a few minutes to half an hour of wall-clock time). Limits for hidden instances are disclosed only after the competition ends. Because development environments differ from the server, algorithms should monitor their own elapsed time. An execution that fails to produce a solution in time is treated as a crash.

For fair competition the following apply; violations may lead to disqualification:

- **No external internet access** during execution
- **No access to parent directories** above the execution folder
- At most **4 CPU cores** (400% CPU usage)
- At most **16GB of memory**

Internet blocking and CPU limits are enforced with `firejail` and `cpulimit`; your algorithm must not conflict with them. Results are **aggregated hourly**: at each point a leaderboard is generated from algorithms that produced results on all problems and published on the website. Submissions are processed first-come, first-served, so submission time and execution-complete time may differ.

## 3.3 Leaderboard and Ranking Criteria

The leaderboard ranking is **score-based**. For each hidden instance, the following score is assigned:

- **−1**, if the solution is infeasible, the algorithm is time-limited, or crashes
- **R − n<sub>b</sub>**, if the solution is feasible, where R is the number of evaluated teams and n<sub>b</sub> is the number of teams that found a **strictly better** objective for this problem

Rankings are determined by total points across all problems at the time the leaderboard is built. Feasibility is checked with `check_feasibility()` in the provided `utils.py`; the objective is computed only for feasible solutions.

Final winners are determined by considering written reports and presentations in addition to the leaderboard ranking. The final judgment is based on three criteria:

1. Leaderboard ranking
2. Technical report
3. Presentation

The committee reserves the right to adjust their weights. We strive to balance raw algorithmic performance with novel scientific contribution; **novel ideas or theoretical innovations** are appreciated even if they do not fully translate into performance.

---

# 4. Competition Format and Policy

OGC 2026 has two stages: **Preliminary** and **Final**. Participants may use any methodology — mathematical optimization, machine learning, heuristics, or hybrids.

**Leaderboard policy**: throughout each stage the leaderboard displays standings by **tier** (e.g., top 10, top 20, top 30) rather than exact rank. Precise final rankings of each stage are revealed only after all evaluations of that stage are complete.

## 4.1 Preliminary Stage

1. **Automated evaluation**: Participants submit code; the server runs and evaluates it, and the leaderboard is updated with the latest tiers.
2. **Advancement**: Based on automated results and code verification by the committee, the **top 30 to 40 teams** (subject to change) advance to the final stage. Final preliminary rankings are announced when the stage concludes.

## 4.2 Final Stage

1. **Automated evaluation**: As in the preliminary stage, with tier-based scoring.
2. **Technical report submission**: All finalists submit a technical report in a designated format. Code integrity and quality are reviewed separately with the report.
3. **Presentation**: Finalists present their approach and results to the committee; this is part of the final evaluation.
4. **Final selection**: The committee reviews automated scores, technical reports, code evaluations, and presentations to determine the final prize-winning teams. Complete final rankings are announced at this point.

## 4.3 Evaluation, Disclosure, and Integrity

- Evaluation criteria and procedures are determined at the committee's discretion. Apart from final rankings of prize-winning teams, individual evaluation results are not disclosed.
- All algorithm code and technical reports submitted by finalists are **publicly disclosed**; all submitted code must be eligible for open-source release. By participating, teams consent to such disclosure.
- Even after the final results, awards may be revoked if misconduct — including plagiarism or undisclosed use of restricted resources — is discovered or reported and substantiated.
