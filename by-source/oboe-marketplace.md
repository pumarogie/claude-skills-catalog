# oboe-marketplace (13 skills)

| name | description |
|---|---|
| `adversarial-verification` | The verifier's refutation method for oboe — how to attack a candidate edge case until it survives or dies. Loaded by the |
| `category-hunting` | How a hunter proposes edge-case candidates for ONE assigned category, using four input-generation methods (boundary-valu |
| `edge-pipeline` | The master method for oboe's edge-case discovery pipeline — the phase model (P0–P6), the gates, mode logic (issue vs cod |
| `edge-report` | The oboe output skill — defines the exact findings.json fixer-contract schema, the priority score and its weight tables, |
| `edge-taxonomy` | The generative edge-case catalog (C1–C18) — for each category, the read/grep signatures, the BVA value set, the equivale |
| `fix-loop` | The repair half of oboe — teaches a hunter dispatched with Role:fix how to safely fix ONE proven finding from findings.j |
| `issue-triage` | Issue-mode entry method for oboe. Loaded by the hunter in the `triage` role when the target is a bug report (issue text, |
| `language-profiles` | Per-language test execution profiles for the oboe edge-case finder — the language-specific edge-case traps, the EXACT si |
| `metamorphic-differential` | Catalog of metamorphic relations and differential-testing strategies for oboe edge-case hunters and verifiers. Loaded wh |
| `oboe-gates` | Shared, bash-enforceable gate criteria for the oboe pipeline (Gates 0.5/1/2/3) plus the degradation ladder. Loaded by th |
| `oracle-inference` | oboe's false-positive firewall — the cross-cutting discipline for deciding WHERE the "expected" behavior of a finding co |
| `recon-surface` | How to build the surface map for a target function, file, or diff before hunting edge cases — enumerating every paramete |
| `test-synthesis` | The test-execution heart of oboe. Defines the config.json TEST CONTRACT written in P0 and shared by hunter+verifier, the |
