# CHE 456 — Process Dynamics and Control: PSO notebooks (Fall 2026)

Purdue University, Davidson School of Chemical Engineering.
Instructor: Prof. David E. Bernal Neira · TAs: Yirang Park, Anurag Ramesh,
Andres F. Cabeza Pulido, Sergey Gusev.

These are the student notebooks for the **Practice Study Observation (PSO)**
sessions of CHE 456, Fall 2026. Sessions meet in **Forney Hall 1022** —
M 9:30–11:20, M 11:30–1:20, T 11:30–1:20, T 1:30–3:20. PSO is optional and
earns **up to 10% extra credit**: 50% participation/attendance, 50% the weekly
assignment, normally due **Friday 6:00 pm** of the session week on Brightspace.
**Exceptions:** PSO 8 is due **Sunday November 8 at 6:00 pm**; PSO 9 is due
with PSO 10 on **November 20 at 6:00 pm**. All times are Eastern. Brightspace
contains the official submission details.

## How to run the notebooks

Use the **Open in Colab** badge at the top of each notebook — Colab has
everything preinstalled except `control`, which the notebooks install where
needed. To run locally instead:

```
pip install numpy scipy matplotlib control pandas
```

(`pandas` is only needed by the TCLab comparison in PSO 10, which reads the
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
| `Optional` | extra practice; not covered in session, not submitted (exception: PSO 12's `PSO12_opt_CascadeAndSmithPredictor.ipynb` carries an optional replacement exercise described below) |

## Session schedule

| PSO | Week | Dates (M + T) | Topic |
|-----|------|---------------|-------|
| 1 | 2 | 8/31 + 9/1 | Python setup and essentials |
| 2 | 3–4 | T sections **9/8**, M sections **9/14** | Simulating process models (ODEs) |
| 3 | 5 | 9/21 + 9/22 | Transfer functions |
| 4 | 6 | 9/28 + 9/29 | Linearization and deviation variables |
| 5 | 7 | 10/5 + 10/6 | First- and second-order responses |
| — | 8 | — | Fall break, no PSO |
| 6 | 9 | 10/19 + 10/20 | Model identification |
| 7 | 10 | 10/26 + 10/27 | Complex-system dynamics |
| 8 | 11 | 11/2 + 11/3 | Topics 9–10 recap; independent PSO 8 notebooks, due 11/8 |
| 9 | 12 | 11/9 + 11/10 | **Self-directed:** complete PID work after the 11/10–12 lectures; due 11/20 |
| 10 | 13 | 11/16 + 11/17 | PSO 9 questions, then TCLab recorded P/PI/PID comparison; due 11/20 |
| — | 14 | — | Thanksgiving week, no PSO |
| 11 | 15 | 11/30 + 12/1 | Ziegler–Nichols tuning; due 12/4 |
| 12 | 16 | Wed **12/9**, 5:30–8:00 pm (FRNY G140) | **Combined TA final review** (regular M/T PSOs canceled); optional assignment due 12/11 (6:00 pm) |

**PSO 2 is one session delivered in two different weeks, not a two-part
session.** Monday sections cannot meet in week 3 (Labor Day) and Tuesday
sections cannot meet in week 4 (Industrial Roundtable), so T sections take
PSO 2 on 9/8 and M sections take it on 9/14. Both cover the whole notebook;
no student attends twice.

**PSO 8.** The November 2–3 sessions are an instructor-led recap of Topic 9
Part 2 and Topic 10, with a brief review of the Part 1 prerequisites. Complete the three PSO 8 notebooks independently and submit
them with one readable scan of your completed recap notes by November 8 at
6:00 pm. No clean rewrite or separate report is required. The **Individual Exercise**
section in `PSO8_1_SinusoidalResponse.ipynb` (undamped resonance) is the graded component; the other notebook exercises
and notes are checked for completion. The usual participation/assignment credit
split applies. The Bode and sinusoidal practice supports HW5. Its deadline is extended to
**Friday November 6 at 10:00 pm**, because CHE378 has an evening exam
Thursday November 5, 8:00–10:00 pm.

**Conference week — PSO 9.** The instructor and TAs are away at AIChE, so the
November 9–10 sessions have no instructor or TA supervision. The two core
notebooks are released November 9 for access and preview; complete their PID
work after the November 10 and 12 PID lectures. Students may use FRNY 1022 during
their regular slot to work with classmates, without being required to attempt
untaught PID material. Attendance is not taken. Participation credit comes from
submitting the PSO 9 assignment. Files marked `opt` remain optional.

**PSO 10 — November 16–17.** Bring PSO 9 questions for the opening discussion,
then compare recorded TCLab P, PI and PID responses using the supplied CSV data.
Hardware is optional. Both PSO 9 and PSO 10 are due **November 20 at 6:00 pm**.
Their PID practice is relevant to **Exam 2 on November 19**: complete it and bring
questions before the exam even though the deadline is Friday.

Neither session requires completed HW6. Use the independent Exam 2 practice
packet and complete worked solutions scheduled for November 12 to prepare before
the November 17 review and November 19 exam. HW6 may provide extra in-progress
practice; its deadline is November 17 at 10:00 pm and its worked key follows
November 17 after the 10:00 pm cutoff. These homework changes do not move PSO deadlines.

**PSO 11 — November 30–December 1.** Practise Ziegler–Nichols ultimate-cycle and
reaction-curve tuning after the November 19 and 24 lectures. Submit both core
notebooks by **December 4 at 6:00 pm**. Tuning supports HW7 and the cumulative
final; it is outside Exam 2 scope. Brightspace contains the official submission
details. The TCLab comparison is now PSO 10 and tuning is now PSO 11; use the
matching notebook names when submitting.

Exam reviews take place during the regular lectures; the Exam 2 review is
Tuesday November 17, and the final exam review is Thursday December 10. Regular
Monday/Tuesday PSO 12 meetings on December 7–8 are canceled, and the TAs are
holding a combined final review session on **Wednesday December 9, from 5:30 to
8:00 pm in FRNY G140**. Submitting the optional Part 3 Individual Exercise in
`PSO12/PSO12_opt_CascadeAndSmithPredictor.ipynb` by **Friday December 11 at
6:00 pm** replaces your worst PSO assignment score if higher (and never lowers
your PSO score) toward your PSO extra credit (up to 10 course points), with no
attendance bonus for PSO 12.

## Questions and announcements

All official announcements are posted on **Brightspace**. Questions: bring
them to your PSO session or the TAs' office hours, or email — **email subject
lines must start with `CHE456` (no space)**.

## Copyright

© 2026 Prof. David E. Bernal Neira, Purdue University. These materials are
provided for the personal use of CHE 456 students. Please do not redistribute
them or repost them to other websites or repositories.

## Reading model notation

An overbar marks a fixed reference steady state. A prime marks a deviation:
$y'(t)=y(t)-\bar y$. Write derivatives as fractions, such as
$\frac{dy'}{dt}$; a prime is not differentiation. Zero initial deviation requires
starting at the chosen reference. A final deviation $y'(\infty)$ must be added
to $\bar y$ to obtain a physical final value. Each notebook explains whether its
arrays and plots contain physical values or deviations; follow that declaration.
