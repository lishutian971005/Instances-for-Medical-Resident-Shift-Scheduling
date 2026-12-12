# Instances for Medical Resident Shift Scheduling

This repository contains the test instances used in the computational study of

> S. Li and K. S. Shehadeh. *Medical Resident Shift Scheduling with Integrated Backup Coverage under
> Demand and Absenteeism Uncertainty*. Working paper, 2026.

Section, table, and constraint numbers below refer to this paper. The notation follows Table 1 of the paper.

## Contents

| Path | Content |
|---|---|
| `base/<Inst>.json` | Base data of instance `<Inst>`: calendar, ACGME parameters, residents, and shifts (Section 5.1, Table 2) |
| `scenarios/<Inst>/<Inst>_phi<φ>_rep<k>.json` | Replication `k` of the scenario sample: $N=100$ scenarios of resident absences and surging demand for daily absenteeism rate $\phi$ (in %) |

There are five base instances. `Inst1` is based on the collaborating residency program and `Inst2` on
Smalley and Keskinocak (2016). The suffix is the number of residents $|R|$.

| Instance | $\lvert R\rvert$ | $\lvert D\rvert$ | Shifts | $\sum R^{\text{p,min}}_{d,t,s}$ | $\sum R^{\text{p,max}}_{d,t,s}$ |
|---|---:|---:|---:|---:|---:|
| `Inst1-30`, `Inst1-60`, `Inst1-90` | 30, 60, 90 | 33 | 231 | 286 | 517 |
| `Inst2-60`, `Inst2-80` | 60, 80 | 31 | 279 | 558 | 558 |

For each instance family, the shifts and staffing requirements do not depend on $|R|$. For each instance and
$\phi\in\{5\%,10\%,15\%,20\%\}$, `scenarios/` contains five independent replications. The paper uses them as follows.

| Scenario files | Used in |
|---|---|
| $\phi\le 15\%$, replications 1–5 (75 instances) | Table 3 (Section 5.2), Table D1 |
| `Inst1-30`, `Inst1-60`, $\phi\le 15\%$, replication 1 | Table D2 |
| $\phi=20\%$, replication 1 | Table C1 |
| `Inst1-30`, `Inst1-60`, `Inst2-60`, $\phi=20\%$, replications 1–3 | Table D3 |

The files with $\phi=20\%$ and replications 4–5 are not used in the paper.

## Base data (`base/<Inst>.json`)

Times are in hours from 0:00 on day 1; for example, `start = 19`, `end = 31` is a shift from 7 PM on day 1
to 7 AM on day 2. Days are numbered $1,\dots,|D|$.

| Field | Notation | Description |
|---|---|---|
| `num_days`, `num_weeks` | $\lvert D\rvert$, $\lvert W\rvert$ | Numbers of days and weeks |
| `weeks` | $D_w$ | Days of calendar week $w$ (Monday–Sunday). The first week of `Inst1` and the last week of `Inst2` are partial weeks |
| `parameters.L_rot` | $L^{r}$ | Daily rotation hours, including educational periods (same for all residents) |
| `parameters.H_wk` | $H^{\text{wkwork}}$ | Maximum work hours per week, averaged over four weeks |
| `parameters.D_wkrest` | $D^{\text{wkrest}}$ | Minimum rest days per week, averaged over four weeks |
| `parameters.H_house` | $H^{\text{house}}$ | Maximum number of in-house calls per week |
| `parameters.H_consecu` | $H^{\text{consecu}}$ | Maximum consecutive work hours |
| `parameters.H_rest` | $H^{\text{rest}}$ | Minimum rest time between call shifts |
| `parameters.H_crest` | $H^{\text{crest}}$ | Minimum rest time after a 24-hour in-house call |
| `parameters.D_work` | $D^{\text{work}}$ | Maximum consecutive working days |

Each element of `residents` describes one resident $r\in R$:

| Field | Notation | Description |
|---|---|---|
| `id` | $r$ | Resident identifier (class and index, e.g., `PGY4-1`) |
| `cls` | $e$ | Resident class ($r\in R_e$) |
| `call_types` | $T_r$ | Call types for which the resident is eligible |
| `available_days` | $D^{\text{avail}}_{r,t}$ | Days on which the resident is available for calls of each type $t\in T_r$ ($D^{\text{avail}}_{r,t}=\emptyset$ for $t\notin T_r$) |
| `rotation_days` | $o_{r,d}$ | Days with $o_{r,d}=1$ (rotation duty); $o_{r,d}=0$ on the other days |
| `min_shifts`, `max_shifts` | $H^{\min}_{r,t}$, $H^{\max}_{r,t}$ | Minimum and maximum numbers of shifts of type $t\in T_r$; `null` means no upper limit |

Each element of `shifts` describes one shift $(d,t,s)$:

| Field | Notation | Description |
|---|---|---|
| `id` | | Shift identifier $1,\dots,\lvert S\rvert$, used in the scenario files |
| `day`, `call_type`, `index` | $d$, $t$, $s$ | Day, call type (as in Table 2), and shift index within $S_{d,t}$ |
| `start`, `end` | $\text{Start}_{d,t,s}$, $\text{End}_{d,t,s}$ | Start and end times; $L_{d,t,s}$ = `end` − `start` |
| `in_house` | $t\in T^{\text{house}}$ | In-house call |
| `Rp_min`, `Rp_max` | $R^{\text{p,min}}_{d,t,s}$, $R^{\text{p,max}}_{d,t,s}$ | Minimum and maximum numbers of primary residents |
| `Rb_min`, `Rb_max` | $R^{\text{b,min}}_{d,t,s}$, $R^{\text{b,max}}_{d,t,s}$ | Minimum and maximum numbers of backup residents; `null` means no upper bound (the experiments impose only $R^{\text{b,min}}_{d,t,s}$) |
| `cost` | $c_{e,t}$ | Assignment cost for each eligible class $e$: 0 for preferred classes and 100 for the other eligible classes |

The sets of night, overnight, overlapping, and rest-conflicting shifts and the sequences $S^{\text{consecu}}$ and
$S^{\text{house}}$ follow from the start and end times as defined in Section 3.1. A shift is a night shift if it starts at or after
5 PM and an overnight shift if it ends after 24:00 of its day.

## Scenario data (`scenarios/<Inst>/<Inst>_phi<φ>_rep<k>.json`)

| Field | Description |
|---|---|
| `instance`, `absenteeism_rate`, `replication`, `num_scenarios` | Base instance, $\phi$, replication index $k$, and $N=100$ |
| `absences` | For each scenario $n$ (`"1"`, …, `"100"`), a map from resident `id` to the days on which the resident is absent, i.e., $\alpha^n_{r,d}=0$. For all other residents and days, $\alpha^n_{r,d}=1$ |
| `surging_demand` | For each scenario $n$, the list of $\zeta^n_{d,t,s}$; entry $i$ (counting from 1) corresponds to the shift with `id` $i$ |

The scenarios are independent. The show-up indicators $\alpha^n_{r,d}$ are independent Bernoulli random variables
with success probability $1-\phi$, and the surging demands $\zeta^n_{d,t,s}$ are independent and uniformly
distributed on $\{1,\dots,8\}$. The realized staffing requirement of shift $(d,t,s)$ in scenario $n$ is
$R^{\text{p,min}}_{d,t,s}+\zeta^n_{d,t,s}$.

## Reference

Smalley, H. K., & Keskinocak, P. (2016). Automated medical resident rotation and shift scheduling to ensure quality
resident education and patient care. *Health Care Management Science*, 19, 66–88.
