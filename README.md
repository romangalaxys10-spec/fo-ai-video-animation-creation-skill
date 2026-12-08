# Fo AI Video Animation Creation Skill

An agent skill for producing AI-animated cartoon series and shorts that stand out from the mass of same-styled neural-network output. One distinct art style per series, chosen from a curated catalog of animation traditions instead of the trend feed.

## What is inside
- `SKILL.md` — entry point: trigger, pipeline (brief → style selection → series bible → episode plan → generation loop → uniqueness QA → gated hand-off)
- `styles.md` — seed style catalog (33 styles, grows toward 99): look, palette, motion, prompt tokens per style, plus an anti-slop veto list
- `languages.md` — EN/RU content-language rules and a bilingual style-name index
- `prompt-templates.md` — character-sheet, keyframe and narration prompt templates with consistency clauses and negative tokens
- `check.md` — uniqueness QA gate, pass/fail, 9 checks

## Languages
Content language is declared per series: English or Russian. Narration and captions follow the series language; generation prompts stay in English for engine reliability. Russian-language briefs map onto the same catalog through the bilingual style index.

## Usage
Point an agent at `SKILL.md` as the skill entry. Each pipeline step ends in a check gate; a failed gate stops the pipeline.

---

# Fo AI Video Animation Creation Skill (RU)

Скилл для агентов: производство AI-мультсериалов и коротких анимаций, которые выделяются на фоне массового однотипного нейросетевого контента. Один художественный стиль на весь сериал, выбранный из каталога анимационных традиций, а не из ленты трендов.

- `SKILL.md` — входная точка: триггер и конвейер (бриф → выбор стиля → библия сериала → план эпизода → цикл генерации → QA уникальности → выдача)
- `styles.md` — каталог из 33 стилей (растёт до 99): внешний вид, палитра, движение, промпт-токены + список антислопа
- `languages.md` — правила контентного языка EN/RU и двуязычный указатель стилей
- `prompt-templates.md` — шаблоны промптов: character-лист, кейфрейм, закадровый текст
- `check.md` — QA-гейт уникальности, pass/fail, 9 проверок

Язык контента объявляется на сериал: английский или русский. Закадровый текст и титры идут на языке сериала; промпты генерации остаются на английском. Русскоязычный бриф ложится на тот же каталог через двуязычный указатель.
