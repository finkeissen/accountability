# Quality dimensions

| Dimension | Meaning | Stage-level check | Cross-stage check |
|---|---|---|---|
| Fidelity | Output matches the source | quote vs. source | sample from source to final output |
| Provenance | Each statement has origin, licence, date | origin field present | trace output to source across all hand-overs |
| Uniqueness | No duplicates | exact-duplicate rate | duplicates introduced at merges |
| Minimality | One statement per unit | collective-unit detection | effect downstream |
| Linkage | Links between items survive operations | link preservation | links survive hand-over |
| Coverage | Domain content present | gold set per domain | gap atlas across domains |
| Currency | Standards and sources not outdated | review date per standard | which outputs rely on outdated standards |
| Consistency | No contradictions | logic checks inside a stage | schema and version match between stages |
| Fitness | Usable by the next stage and the consumer | — | end-to-end cases, outcome measures |
| Reproducibility | Same input, same output | manifest hash | rerun of a published state |
| Calibration | Stated confidence matches the hit rate | — | hit rate of stated projections |
| Legality / Privacy | Licences, personal data, security | licence field, secret scan | publication gate |
| Answerability | Recommendations get an answer | — | share answered, time to answer |

Logic suffices for consistency inside one stage. Fitness across stages is **empirical**: it needs real cases, outcome measures and human judgement with protocol.
