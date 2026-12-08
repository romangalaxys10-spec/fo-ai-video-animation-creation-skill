# Uniqueness QA gate (pass/fail, before any hand-off)

PASS requires every line true. Anything not verified is marked UNVERIFIED and fails.

1. One style per series; style id recorded in bible.md. (pass/fail)
2. Style chosen from styles.md, not from the veto list. (pass/fail)
3. 100% of shot prompts carry the style tokens verbatim. (count prompts checked / total)
4. 100% of shot prompts carry the consistency clauses and negative tokens. (count / total)
5. Every shot prompt names its character(s) from the bible by name. (pass/fail)
6. Palette hexes used consistently; no off-palette key colors spotted in keyframes. (pass/fail)
7. Character identity holds across keyframes of the same shot sequence. (pass/fail)
8. Uniqueness delta: compared against at least 3 recent trending AI cartoon series; chosen style is visibly distinct (named comparison, evidence linked). If not verified: UNVERIFIED, gate fails.
9. Narration, dialogue and captions are in the series language declared in brief.md; no mixed-language lines, no generated in-frame text. (pass/fail)
