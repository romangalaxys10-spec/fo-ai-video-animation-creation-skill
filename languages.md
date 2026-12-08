# Languages (EN/RU)

Rule: a series declares ONE content language — `EN` or `RU` — recorded in `brief.md`. Default RU for Russian-market channels, EN otherwise.

- Narration, dialogue, episode titles and captions are written in the series language.
- Generation prompts (character sheets, keyframes, image-to-video) stay in ENGLISH even for RU series: image/video engines follow English prompts most reliably. Translate the concept, never the prompt.
- On-screen text inside generated frames: avoid it. Engines mangle non-English glyphs; composite any title card in post, not in generation.
- Style selection works in both languages: the index below maps each styles.md id to its Russian name, so a RU-language brief («выбери один стиль») lands on the same catalog.

## Bilingual style index (styles.md id ↔ RU name)
1. Soyuzmultfilm 1950s ↔ «Союзмультфильм 1950-х»
2. 1970s watercolor neorealism ↔ «Акварельный неореализм 1970-х»
3. Paint-on-glass (Petrov school) ↔ «Живопись по стеклу (школа Петрова)»
4. Pin-screen (Alexeïeff school) ↔ «Игольчатый экран (школа Алексеева)»
5. Direct-on-film scratch (McLaren school) ↔ «Рисование по плёнке (школа Макларена)»
6. Czech stop-motion puppet (Trnka school) ↔ «Чешская кукольная анимация (школа Трнки)»
7. Svankmajer surrealism ↔ «Сюрреализм Шванкмайера»
8. Lotte Reiniger silhouette ↔ «Силуэтная анимация Лотте Рейнгер»
9. Chinese ink-wash (shuimo) ↔ «Китайская тушевая живопись (шуймо)»
10. Chinese paper-cut (jianzhi) ↔ «Китайская бумажная вырезка (цзяньчжи)»
11. Dunhuang fresco ↔ «Фрески Дуньхуана»
12. Ukiyo-e ↔ «Укиё-э (японская ксилография)»
13. Kamishibai street stage ↔ «Камишибаи (уличный бумажный театр)»
14. Persian miniature (Shahnameh school) ↔ «Персидская миниатюра (школа Шахнаме)»
15. Ottoman shadow theatre (Karagöz) ↔ «Теневой театр Карагёза»
16. Kazakh steppe felt ↔ «Казахский степной войлок»
17. Pirosmani Georgian primitivism ↔ «Пиросмани, грузинский примитивизм»
18. Caucasian kilim motifs ↔ «Кавказский килим»
19. Bulgarian naive folk ↔ «Болгарский наивный фольклор»
20. Ukrainian Petrykivka ↔ «Петриковская роспись»
21. Scandinavian folk kurbits ↔ «Скандинавский курбитс»
22. Mexican papel picado + alebrije ↔ «Мексиканский папель-пикадо и алебрихе»
23. Brazilian cordel woodcut ↔ «Бразильский кордел (ксилография)»
24. Haitian naive painting ↔ «Гаитянский наив»
25. UPA mid-century modern ↔ «UPA, мид-сенчури модерн»
26. Bauhaus geometry ↔ «Геометрия Баухауса»
27. Constructivist poster ↔ «Конструктивистский плакат»
28. Expressionist woodcut (Kollwitz school) ↔ «Экспрессионистская ксилография (школа Кольвиц)»
29. Caligari expressionism ↔ «Экспрессионизм „Калигари“»
30. Art Nouveau Mucha panel ↔ «Модерн (Муха)»
31. Embroidery / Bayeux ↔ «Вышивка / гобелен из Байё»
32. Porcelain & glaze ↔ «Фарфор и глазурь»
33. Shadow & light theatre ↔ «Театр света и тени»

## Anti-slop veto (RU)
- Генерик 3D-рендер с округлыми пастельными персонажами (дефолтный вид движков).
- Клоны студийного мейнстрима: Ghibli-, Disney-, Pixar-подобные, аниме по умолчанию.
- Пастельная градиентная «уютная» эстетика, стоковая иллюстративность.
- Любой стиль, который уже носят два из десяти последних трендовых AI-мультсериалов.
