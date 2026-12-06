# Findings, recommendations and responses

A checker does not decide. It reports what it found and proposes; the checked party answers.

## Chain

**Finding** → **Recommendation** → **Response** → **Effect check**

## Finding

| Field | Content |
|---|---|
| Object | what was examined |
| Version | exact state examined (version, date, hash or release) |
| Requirement | the checkable statement against which it was examined |
| Result | violates / meets / cannot be decided |
| Evidence | how a third party can see the same |
| Reviewer | name and kind: `internal` or `external` |
| Date | |
| Confidence | marker for how sure the finding is |

A finding describes a state, not a person.

## Recommendation

| Field | Content |
|---|---|
| Addressee | who may respond |
| Finding | reference |
| Proposal | what to do, one action |
| Expected effect | what would change; used to rank (not a promise) |
| Not binding | stated in every recommendation |

## Response

One of four, always with date:

| Response | Meaning |
|---|---|
| **Adopted** | with reference to the change |
| **Declined** | with reason; a decline is information, not an error |
| **Deferred** | with the condition or date for a new look |
| **Open since** | no answer yet; shown with the date, never hidden |

## Effect check

After a response was adopted: did the finding disappear in the next version? Result goes into the register as a new line.

## Rules

- Append-only: a correction is a new entry referring to the old one.
- No deadline is imposed; the age of an open recommendation is shown.
- Recommendations are ranked by expected effect so that the backlog stays manageable.
- A finding that proves wrong is corrected publicly, not deleted.
