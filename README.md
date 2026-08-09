# CHE 456 — Process Dynamics and Control: PSO notebooks (Fall 2026)

Purdue University, Davidson School of Chemical Engineering.
Instructor: Prof. David E. Bernal Neira · TAs: Yirang Park, Anurag Ramesh,
Andres F. Cabeza Pulido, Sergey Gusev.

These are the student notebooks for the **Practice Study Observation (PSO)**
sessions of CHE 456, Fall 2026. Sessions meet in **Forney Hall 1022** —
M 9:30–11:20, M 11:30–1:20, T 11:30–1:20, T 1:30–3:20. PSO is optional and
earns **up to 10% extra credit**: 50% participation/attendance, 50% the weekly
assignment, which is due **Friday 6:00 pm** of the session week on Brightspace.

## How to run the notebooks

Use the **Open in Colab** badge at the top of each notebook — Colab has
everything preinstalled except `control`, which the notebooks install where
needed. To run locally instead:

```
pip install numpy scipy matplotlib control pandas
```

(`pandas` is only needed by the TCLab capstone in PSO 11, which reads the
committed CSV files — no hardware required.)

## How the files are named

```
PSO<N>/PSO<N>_<k>_<Topic>.ipynb      exercise k, worked in session order
PSO<N>/PSO<N>_opt_<Topic>.ipynb      optional — extra practice, never assumed in session
```

| Title reads | Meaning |
|---|---|
| `Exercise k` | core, worked during the session |
| `Individual exercise` | the deliverable you submit for that session's assignment |
| `Optional` | extra practice; not covered in session, not submitted |

## Session schedule

| PSO | Week | Dates (M + T) | Topic |
|-----|------|---------------|-------|
| 1 | 2 | 8/31 + 9/1 | Python setup and essentials |
| 2 | 3–4 | T sections **9/8**, M sections **9/14** | Simulating process models (ODEs) |
| 3 | 5 | 9/21 + 9/22 | Transfer functions in Python |
| 4 | 6 | 9/28 + 9/29 | Linearization and deviation variables |
| 5 | 7 | 10/5 + 10/6 | **Exam 1 review** (no notebook — TA-led) |
| — | 8 | — | Fall break, no PSO |
| 6 | 9 | 10/19 + 10/20 | First/second-order responses and identification |
| 7 | 10 | 10/26 + 10/27 | Zeros, time delays, model reduction |
| 8 | 11 | 11/2 + 11/3 | Bode plots and frequency response |
| 9 | 12 | 11/9 + 11/10 | Closed loop, stability, PID intro |
| 10 | 13 | 11/16 + 11/17 | **Exam 2 review** (no notebook — TA-led) |
| — | 14 | — | Thanksgiving week, no PSO |
| 11 | 15 | 11/30 + 12/1 | Ziegler–Nichols tuning + TCLab capstone |
| 12 | 16 | 12/7 + 12/8 | **Final exam review** (TA-led; optional self-study notebook) |

**PSO 2 is one session delivered in two different weeks, not a two-part
session.** Monday sections cannot meet in week 3 (Labor Day) and Tuesday
sections cannot meet in week 4 (Industrial Roundtable), so T sections take
PSO 2 on 9/8 and M sections take it on 9/14. Both cover the whole notebook;
no student attends twice.

The review sessions (PSO 5, 10, 12) have no notebooks here: the TA works
exam-style problems, and the Friday assignment for those weeks is a
practice-problem set posted on Brightspace.

## Questions and announcements

All official announcements are posted on **Brightspace**. Questions: bring
them to your PSO session or the TAs' office hours, or email — **email subject
lines must start with `CHE456` (no space)**.

## Copyright

© 2026 Prof. David E. Bernal Neira, Purdue University. These materials are
provided for the personal use of CHE 456 students. Please do not redistribute
them or repost them to other websites or repositories.
