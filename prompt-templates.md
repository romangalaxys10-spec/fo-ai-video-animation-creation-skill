# Prompt templates

## Character sheet prompt
"Character sheet for [NAME], series style [STYLE_ID from styles.md], consistent design: [BODY/COSTUME/PROPS]. Neutral poses front/side/three-quarter, expression row (neutral, joy, fear, anger), fixed palette [HEX LIST]. Flat reference sheet, no scene background."

## Keyframe prompt (per shot)
"[STYLE_ID tokens], shot [N]: [WHAT HAPPENS in one sentence]. Camera: [SHOT TYPE + MOVE]. Light: [SOURCE + MOOD]. Character [NAME] drawn per bible sheet, palette locked [HEX LIST]. Reference image attached as style anchor."

## Consistency clauses (append to every shot prompt)
- "same character design as reference sheet, do not redesign"
- "palette locked to [HEX LIST]"
- "style tokens: [STYLE_ID tokens] verbatim"

## Negative tokens (every prompt)
"generic 3D render, pastel gradient glow, stock illustration, sameface characters, inconsistent linework, text artifacts, watermark"

## Narration / dialogue block (per episode, language from brief.md)
"[LANGUAGE, EN or RU]. Narrator or character [NAME]: [LINE]. Tone per bible sound identity. One language per line, never mixed; keep each line short enough for TTS pacing."
