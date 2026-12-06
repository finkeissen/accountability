# Publication — what is published, what is blocked

Status: draft · Decision on every entry: author.

## Principle

- Three folders: `general/` (general knowledge, public by default). `programme/` and `results/` are public **unless** an entry is on the block list. Blocking needs a reason.
- **A block is declared, not silent.** A blocked element appears here with its reason class. The content stays out, the gap stays visible.
- Each block has a review date or a release condition.
- Nothing about the technical implementation of the pipeline is published here (kept outside this repo).

## Reason classes

| Class | Reason | Typical content |
|---|---|---|
| R | Rights | Texts and quotes from books, third-party material with publisher or licence limits |
| P | Personal data | Material about identifiable persons; mail content |
| A | Pending papers | Content of papers before submission or acceptance |
| U | Unsubstantiated | Claims with open evidence; working notes that are not statements |
| L | Legal or liability risk | Statements about third parties; items awaiting legal review; health claims |
| V | Commercial | Internal pricing, throughput assumptions, business plans |
| S | Security | Credentials, configuration, unfixed weaknesses (delayed with deadline) |

## Block list

| Element | Class | Reason in one line | Release condition / review date | Decided by | Date |
|---|---|---|---|---|---|
| `programme/` (all content except README) | U, A, R | Derived from unpublished book drafts and working notes; not general knowledge; kept out of this repository | Author decides per file; publish only with confidence marks and without book quotes | open | — |
| `results/` | — | Empty; nothing to publish | Content to be clarified | — | — |

## Rules

- Append-only: a change is a new row referring to the old one.
- Every number carries n, uncertainty and "threshold non-binding".
- Selection by kind of content, never by outcome: bad numbers are published like good ones.
