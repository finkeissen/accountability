# Report template

A report is tied to one version. No number without a version, a sample size and an uncertainty.

```
Report: <object>, version <v>, date <date>
Reviewer: <name>, kind: internal | external
Scope: what was examined, by which procedure, at which version
Not examined: what was left out, and why

1. Findings          (see RECOMMENDATIONS.md)
2. Quality marks     value, measure, sample (n), date, uncertainty, per domain
3. Gaps              cells without a check, requirements without a standard
4. Recommendations   with addressee and expected effect
5. Responses         to earlier recommendations: adopted, declined, deferred, open since
6. Limits            where the method fails, what could not be checked
7. Corrections       entries that correct earlier reports (new line, reference)
```

## Null report

```
Examined: <what>
Procedure: <how>
Version: <which>
Run state: not run | run and stopped (where, why) | run, nothing found
Not examined: <what was not covered>
```

"Nothing to see" can mean three different states. The run state tells them apart: **not run**, **run and stopped**, **run, nothing found**. Without it, an empty result cannot be told from an unchecked or an aborted object, and the process stays invisible.

## Rules

- Bad numbers are published like good ones.
- Thresholds are hypotheses and are marked "non-binding".
- Self-acceptance is never presented as third-party review.
