# Mechanisms: how a whole system is kept under management

The guarantee is structural, not a promise.

1. **Stage register.** Every stage declares owner, inputs, outputs, own controls and version. A stage not in the register is outside management, and that is a finding.
2. **Coverage matrix** (stage × dimension). Every cell holds a check with an evidence source, or a declared gap. An empty cell is itself a finding.
3. **Hand-over register.** For each hand-over: what is delivered, what the next stage expects, how fit is tested, last result.
4. **Standard register.** One register for all stages with version, status, validity, review date and interval. Overdue review shows as outdated.
5. **Independent test-case set.** Cases no stage produced, run end to end, compared with known targets; reported per domain with n and uncertainty. Outcomes are measured from outside.
6. **Version anchor.** Every report names the exact version of everything it examined. No number without a version stamp.

The checker also examines **itself**: own gap register, findings about wrong findings, public correction instead of deletion.

## Internal

| Line | Who | What | Product |
|---|---|---|---|
| 1 | Each stage | Stage control, own checks | stage report |
| 2 | Quality management | Verifies that line 1 runs and is correct; checks standards, hand-overs, end-to-end cases; assesses; recommends | findings, quality marks, recommendations, periodic report |
| — | Decider | Human judgement with a second reviewer where possible; decisions | signed record |

The second line has no access to the stages and works only on what they publish. Recommendation goes out, response comes back; no compulsion. Every report states its reviewer (`internal` / `external`).

## External

| Means | Purpose |
|---|---|
| Public record of method, rules, reports (incl. bad numbers), findings, recommendation/response register, gap register | Anyone can read what was checked and found |
| Hash anchors, append-only history, timestamps | Nothing can be changed or back-dated |
| Reproduction kit | A third party can rerun a published check |
| Open channel for findings | External findings enter the same register and get a response |
| Third-party review slot | Share of reports with a third-party reviewer is shown |

External credibility depends on the **selection rule**: what is published is chosen by kind of content, never by outcome.

## Components

| Component | Question |
|---|---|
| Checks and audit | Does it adhere to its rules? |
| Assessment | How good, how sure? Quality marks per domain |
| Recommendations and responses | What follows from a finding? |
| Standards and versions | Against what, still current? |
| Steering | Roles, risks, stop criteria, reports, registers |
| Predictions | Did it come true? Calibration of stated confidence |

## On GitHub

Only states are recorded, so only what has a stable value is kept as a record.

| State | Record on GitHub |
|---|---|
| Version of the audited object | release tag and commit hash named in the report (version anchor) |
| Plan | file in the repository, committed before the run |
| Result of a run | report file, committed after the run, never overwritten |
| Finding, recommendation, response | register entry (append-only file); an issue may serve as the open channel, but the state is recorded in the register |
| "Open since" | register entry with date |
| Run that stopped | report with run state "run and stopped" |

Discussions, pull requests and automated runs are processes. They can be used, but only the states they leave count as records.
