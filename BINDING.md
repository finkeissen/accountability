# Binding register

This repository is knowledge and the application of that knowledge at the same time: its content is a body of statements, and the repository is the first case on which the method is tried.

A statement that is not bound to a concrete context is not admitted. `general/` and `program/` therefore start unbound and are bound step by step. Flow: **received knowledge → bound → admitted.**

## Steps

| Step | Name | What happens |
|---|---|---|
| 0 | unbound | received, written from general knowledge; no context stated |
| 1 | context named | it is stated for which problem, domain and version the element holds |
| 2 | bearer named | a person or body stands for it |
| 3 | source checked | each source was opened and read, not only listed |
| 4 | tried on a case | applied to a worked or real case; result recorded |
| 5 | admitted | with revocation condition and review date |

A failure at any step sends the element back to step 0 and is recorded. Nothing is deleted.

## Register

| Element | Step | Context | Bearer | Sources | Next step |
|---|---|---|---|---|---|
| `general/ACCOUNTABILITY.md` | 0 | open | open | not cited | state context; cite sources |
| `general/DEFINITIONS.md` | 0 | open | open | not cited | state context |
| `general/DIMENSIONS.md` | 0 | open | open | not cited | state context |
| `general/MECHANISMS.md` | 0 | open | open | not cited | state context; try on a case |
| `general/ECONOMICS.md` | 0 | open | open | bibliographic data only (`REFERENCES.md`) | open and read sources |
| `general/STANDARDS.md` | 0 | open | open | search results only | open the standards pages |
| `general/MEASURES.md` | 0 | open | open | none | state context; test the classes on a case |
| `general/DECISIONS.md` | 0 | open | open | none | try on a case |
| `general/RECOMMENDATIONS.md`, `REPORT_TEMPLATE.md`, `CHECKLIST.md` | 0 | open | open | none | try on a real case |
| `general/EXAMPLE.md` | 1 | invented case, stated as such | open | none | replace by a real case |
| `program/` (not published) | 0 | open | open | in preparation | bind before publication |

## Rules

- The register is append-only: a change of step is a new row referring to the old one.
- The bearer is named by the author. Until then the column says "open".
- Binding is a stance, not a stamp: an element stays at its step until the work for the next step was done.
