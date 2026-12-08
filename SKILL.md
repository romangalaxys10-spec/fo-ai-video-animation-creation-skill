# ai-cartoon-series

Purpose: produce AI-animated cartoon series and shorts that stand out from the mass of same-styled neural-network cartoons.

Source: idea studied from @viktoririi reel DgVGzxssWiV (Instagram, 2026-11-29, 3.8K likes): the AI-cartoon niche is promising but oversaturated with single-style output; a skill that carries a style catalog keeps a series unique. Her actual skill files are behind her paid club; this is our own implementation of the public idea (caption + the "99 стилей на выбор" frame), adapted to Fo's lanes.

Trigger: any ask to plan, script, design or produce an AI cartoon, animated series, neural-network shorts ("мультики в нейросетях"), or to differentiate an AI video channel's look.

Pipeline (one style per series; each step ends in its check gate; a failed gate stops the pipeline):
1. Brief — subject, audience, platform, episode length, language. Written into `brief.md` next to the episode plan.
2. Style selection — read styles.md. Run the anti-slop veto first; then pick ONE style for the whole series and record it with a fallback. Never mix styles inside one series.
3. Series bible — characters (name sheet each), world rules, palette hexes, camera grammar, sound identity. One file, `bible.md`.
4. Episode plan — beat sheet, then shot list; every shot gets a generation prompt built from prompt-templates.md.
5. Generation loop — reference-first: character sheets -> keyframes -> image-to-video. Fixed seeds and reference images; the agent composes prompts, the video engines render (Gemini lane via Hermes, Pally as second seat).
6. Uniqueness QA — run check.md. PASS is required before hand-off.
7. Hand-off — publishing is a separate gated lane: nothing goes live or to a client without Rom's OK (standing rule "send nothing, buy nothing without approval").

Languages: the brief declares ONE content language, EN or RU (default RU for Russian-market channels). Narration, dialogue, titles and captions go in that language; generation prompts stay in English because engines follow English most reliably. Style names are selectable in both languages via the bilingual index in languages.md.

Files:
- SKILL.md — this file
- languages.md — EN/RU content-language rules + bilingual style index
- styles.md — seed style catalog (33 styles, grows toward 99)
- prompt-templates.md — character-sheet and shot prompt templates
- check.md — uniqueness QA gate, pass/fail

Conventions: structure follows /workspace/workflow/icm-architect (description-as-trigger, one word per concept, per-step check gates, walk test before first real run).
