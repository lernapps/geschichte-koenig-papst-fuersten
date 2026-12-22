---
name: app-content
description: Use for any content work in this app - researching, writing, extending, correcting or reviewing its competencies, chapters, pages, rounds, questions, exercises, figures, terms or sources. This app's own content decisions; they take precedence over the generic lernapps content skills. Load it before you change any content.
---

# Content guide of this app

Explainer "König, Papst und Fürsten" (strand `geschichte/mittelalter`, languages de and en). Rules of the Geschichte
epic (lernapps/apps#546) apply: Leitfrage and Urteil per chapter, Zeitstrahl at the start of each chapter, sources with
a card, no class level in any text.

## Curriculum

No Lehrplan: the learning map `https://lernapps.net/apps/map/geschichte.json` gives competencies and order (strand
`mittelalter`). No class level appears in titles or texts. Where the issue differs from the map, the map wins.

## Competencies

Chapter `koenig-und-papst`:
- `koenigserhebung` — "Ich kann an einer Königserhebung erklären, wie Rituale und Symbole wie Salbung und Krone die
  Herrschaft eines Königs rechtfertigten." Page `koenigserhebung`.
- `investiturstreit` — "Ich kann erklären, worum Kaiser und Papst im Investiturstreit stritten und warum Heinrich IV.
  nach Canossa ging." Pages `investiturstreit` and `canossa`.

Chapter `fuersten-werden-maechtig`:
- `fuerstenmacht` — "Ich kann erklären, warum im Heiligen Römischen Reich die Fürsten immer mächtiger wurden und die
  Macht des Königs abnahm." Page `fuerstenmacht`.
- `kurfuersten` — "Ich kann erklären, wer die Kurfürsten waren und wie die Goldene Bulle von 1356 die Wahl des Königs
  regelte." Page `kurfuersten`.

Recap pages (`recap`, no exercises): `ueberblick` in each chapter. Chapter 1: `kaiserkroenung-800`,
`heiliges-roemisches-reich`, `glaube-im-mittelalter`. Chapter 2: `lehnswesen` (built in #510, not rebuilt here).

## Content structure

Each chapter starts with the recap page `ueberblick`: Leitfrage (text), Zeitstrahl (`vue-component` G-01), short
repetition. A content page uses the section ids `einstieg`, then topic sections, then `uebung`. Chapter 1's last page
`canossa` and chapter 2's last page `kurfuersten` end with `urteil` (answer to the Leitfrage with reasons) and
`kurfuersten` also with `heute` (Gegenwartsbezug: Föderalismus). Each page has at least four exercises of mixed kinds,
a source has its card (table), a figure per page. Max 350 words of reading text per page.

Chapter 2 asks: "Wie wurden die Fürsten so stark, und warum wählten am Ende nur noch sieben von ihnen den König?"
Leitfrage of the explainer: "Wer bestimmte im Reich: der König, der Papst oder die Fürsten?" Chapter 1 asks: "Wer hatte
in Canossa recht?"

Built pages: `src/koenig-und-papst/` (`ueberblick` recap with G-01, `koenigserhebung`, `investiturstreit`, `canossa`),
`src/fuersten-werden-maechtig/` (`ueberblick` recap, `fuerstenmacht` with G-02, `kurfuersten`). Each content page has a
G-03 Machtdreieck with its own stand: Anfang, Streit um die Bischöfe, Canossa 1077, Fürsten wachsen, nach der Goldenen
Bulle. Data: `src/data/europa-grundkarte.yaml`, `reich-gebiete.yaml` (schematic polygons from lon/lat, x = (lon + 11) * 19.6,
y = (60 - lat) * 29), `reich-orte.yaml`. G-03 verbs beyond the fixed list are given only as `verben` texts in each block
(belehnt, kroent, bannt, will-einsetzen, droht, bittet, begrenzt, bestaetigt). Every table of a source is a Quellenkärtchen.

## Language and order (Nachtrag 6)

Good plain German after Wolf Schneider, English the same: one thought per paragraph, say how statements connect, show
the motives of king, pope, princes and towns. Before every table, map and diagram one sentence says which question it
answers. "Darstellung" only next to a source. Each chapter's last page (`canossa`, `kurfuersten`) ends with an open
task with model answer (situation and motives). `src/app.yaml` and every page have a `scope` in own words; the tutor
judges open answers by it. The app does not shuffle single or multiple choice: put the right option at changing places.
G-03 builds `{von} {verb} {nach}.`, so a verb text must stand directly before its object. G-01 has `texte.ausschnitt`.

## Terminology

"du". Terms: Machtdreieck, Herrschaftszeichen, Reichskleinodien, Investitur, Investiturstreit, Kirchenbann, Landesfürst,
Kurfürst, Goldene Bulle. Each is explained at first use on every page and defined once in the glossary (a definition may
exist only once per app). Dates: "1077", "1356", "um 1220", "11. Jahrhundert". English: plain English; "King of the
Romans" only where needed, otherwise "king". Real people speak only with words from sources, in our own translation,
marked "eigene Übersetzung". Invented figures carry the mark "erfunden".

## Exercise patterns

- Quelle und Kontext: `quote` in `material` plus `single-choice` (what does it say about its time?).
- Zuordnen: `matching` (Herrschaftszeichen – Bedeutung; Recht – Fürst oder König).
- Reihenfolge: `ordering` without any number in the options (events of the Streit, steps of a Königswahl).
- Urteil: `single-choice` (Urteilsart) plus `multiple-choice` (Belege), same question at the start and end.
- Wahrheitsurteil: `true-false` with reason in the feedback.
- Rechnen mit der Regel: `number` (Anzahl Kurfürsten, Mehrheit von sieben).

## Figures

Originals only for historical objects, manuscripts and charters (photos in `src/images/*.jpg`, delivered with `nachweis.yaml` in the epic's `vorgaben` branch under `bilder/`): Reichskrone, Reichskreuz mit Heiliger Lanze, Vita Mathildis miniature, Goldene Bulle, Dictatus papae. Never redraw them. Own SVG only for diagrams, maps and the timeline. Components, display only, copied from
the epic's `vorgaben` branch with origin in the file header: `ZeitstrahlAnzeige` (G-01), `KarteAnzeige` (G-02, Grundkarte
Europa in `src/data/europa-grundkarte.yaml`), `SchaubildAnzeige` (G-03, Machtdreieck). Each has a `nojs` text. Every
image has `alt`, caption, author, licence.

## Components (one line each: name, introduced on, operation, terms, labels)

- G-01 Zeitstrahl: introduced `koenig-und-papst/ueberblick`; display only; terms Zeitstrahl, Epoche, Ausschnitt; labels "Maßstab: Epochen", "Ausschnitt", "Eingetragen:", "Davor schon eingetragen:", epoch names Urgeschichte, Antike, Mittelalter, Neuzeit.
- G-02 Karte: introduced `fuersten-werden-maechtig/fuerstenmacht`; display only, one stage per map (no switcher: it marks all areas as "neu"); terms Karte, Schema, Gebiete; labels "Gebiete:", "Orte:", stage name "um 1100" / "um 1250" / "1356"; show only places the page names.
- G-03 Machtdreieck: introduced `koenig-und-papst/koenigserhebung`; display only; terms Machtdreieck, König, Papst, Fürsten; titles "Machtdreieck: <Stand>", "Die Pfeile als Sätze:"; colours by `art`: herrscher = König, amt = Kirche (also bishops), versammlung = Fürsten (also Kurfürsten); legend words König, Kirche, Fürsten; with a plural box the verb `text` is plural.

## Sources

Read: de.wikipedia.org (Goldene Bulle, Investiturstreit, Reichskleinodien, Dictatus papae, 2026-12-18). Not opened
(HTTP 429): Gang nach Canossa, Wormser Konkordat, Kurfürst: facts from them are marked unchecked or left out.
Primary texts (Brief Gregors VII., Dictatus papae, Goldene Bulle) only as own paraphrase or translation, marked.

## Adding a chapter or round

1. Pick the competency in the map (`lernapps/apps` `map/geschichte.yaml`), never invent one.
2. Add `src/<chapter>/chapter.yaml` and list it in `chapters` of `src/app.yaml`; start with the recap page and Zeitstrahl.
3. Write each page in de, then the English page tree; copy section ids.
4. Add components only by copying G-01..G-04; data into `src/data/`.
5. Add glossary terms once; run `npx vp check --fix`, `npx vp build`, `npx --no -- lernapps check`; commit.

## Rules learned from mistakes

- `ordering`: no digit in any option, not even in brackets; numbers go to feedback and solution.
- Introduce a component with a short scene at its first use only; later pages name just the task. Explain every verb, mark and trap on the page before it is used.
- A glossary term is defined once per app; a `text` with ": " or ", " in a flow map gets double quotes.
- No class level in any text, title, description or README.
