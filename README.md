# The Hebrew Lens

An interactive study app that explains two books in plain language:

1. **Lost in Translation**: 15 Hebrew words (Shalom, Nahash, Qorban, Dam, Brit, Ezer, Kadosh, Shachah, Sane, Naqam, Shevet, Ge-Hinnom, Yir'ah, Emunah, Aphar).
2. **The Gospel Before Christianity**: atonement, sacrifice, salvation, judgment and redemption read through Jewish eyes, in six parts.
3. **Hebrew & Greek Word Studies**: 35 topics (blessing and curse, forgiveness, punishment, flesh, justification, sanctification, kingdom,
   reconciliation, confession, prayer, gospel, preaching, teaching, witness/apostle, equip/edify, aim/sin, tongues, heart/mind,
   thought/imagination, soul/spirit, life, will, abide, wait/hope, prophets/prophecy, condemnation/guilt/chastisement,
   sacrifice/offering, word, scripture/voice, fullness, love, glory, grace/mercy, truth). Each has a table of the Hebrew, Greek
   and Aramaic words with their deep meaning, what English translations miss, and the culture behind them; a "how translators
   handled it" table of key verses; and the Jewish setting.

Every topic has a plain-English explanation, an animated "skeleton" of the argument, flowcharts and other diagrams,
key passages, take-aways, reflection questions and a quiz. There are also flashcards, a big-picture map, a glossary,
search, read-aloud, progress tracking and seven colour schemes with light/dark mode.
4. **The World Behind the Bible**: 44 visual topics (including the Day of Atonement and the high priest's garments, the Jubilee and the gospel, tithing and prosperity, preaching and teaching practice, life customs from birth to death, Jewish weddings, parables, the feasts and Jesus, messianic prophecy, the Shema, Jewish prayers, communion as a Jewish meal, everyday practices, the festival year timeline, the Sabbath, purity and food laws, dress, gestures and hospitality, the farming year, blessings and vows, symbols of Jewish life, death, burial and mourning, birth and naming customs, bar mitzvah and coming of age, Jewish education, and parenting) on the background to the Gospels, the land, history between the
   Testaments, Rome, Jewish groups, the Temple, the feasts, the Herods, daily life, midrash and midrashic stories, with an
   interactive map, a feast wheel, family tree, social pyramid, story cards and comparison tables.
5. **From Original to Translation**: why the Bible leaves out its culture, how translations change meaning, the Septuagint
   and the history of Bible versions (down to the Tamil Bible), and close-ups of 2 Timothy 3:16 and Isaiah 53:10 with
   interlinear views.
6. **Hidden in the Hebrew**: 23 topics decoding Hebrew roots, wordplays, names, lost biblical places and ancient text
7. **East and West**: 9 topics on how the faith was reshaped on its journey west: Hebrew vs Greek ways of thinking, Greek philosophy and the early church, Rome and Latin, the Reformation and Enlightenment, the making of modern evangelicalism (its strengths and blind spots), ten key shifts, reading with Eastern eyes (including Indian and Tamil customs and the Church of the East), recovering the Hebraic lens wisely, and a fact-check of the case for universal reconciliation.
   analysis (Eden, Adam, the serpent, God's first question, Cain and Abel, Babel and Bethel, Jonah, lost geography, scribal
   tools, the Bible's bookends, word threads, names, types, numbers and gematria, hidden-code claims tested, I AM at the burning bush, Peniel, the face of God), with
   interlinear views and a Near East map.

The whole app is available in **English and Tamil (தமிழ்)**. Switch with the EN | தமிழ் control in the top-right corner;
the choice and your reading progress are remembered.

## Use it

- **Download:** [`index.html`](index.html) is the whole app in one file. Download it and open it in any browser,
  on a phone, tablet or computer. It works offline.
- **Install as an app:** enable GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). Then open
  `https://<user>.github.io/<repo>/` and use "Add to Home Screen" (iPhone/iPad) or "Install app" (Android, Chrome, Edge).

## Edit

Content lives in `content/*.json` (English) and `content/ta/*.json` (Tamil, same structure); the app shell and
interface text for both languages are in `src/app.html`. Check a Tamil file with
`python3 tools/check_ta.py content/<file>.json content/ta/<file>.json`. Rebuild with:

```sh
python3 build.py
```
