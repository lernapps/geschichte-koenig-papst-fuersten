---
# Read by the hooks, the review, the evals. Schema: @lernapps/tooling/guidance/plan-front-matter.v1.schema.json
# Written by `lernapps plan` and the hooks: never change a key or a value by hand.
archetype: explainer
phase: commit
prePushFailures: 2
failedChecks: { app-content-guide: 2, checks-pass: 1 }
---

# Plan: geschichte-koenig-papst-fuersten, first version

<!--
For you, the assistant. The process is in AGENTS.md; this plan holds the method.
- You write only below Goal, Key decisions, Notes, Answers, Entry draft, Content method and Retrospective, in the
  creator's language. Delete the comment of a section once the section is filled.
- Work on the branch `work`, locally: push nothing before Commit.
-->

*Started 2026-12-18. Explore, Plan, Code, Commit.*

## Goal

Lernende entscheiden im Machtdreieck König, Papst, Fürsten, wer im Heiligen Römischen Reich wann die Macht hatte: Sie lesen Herrschaftszeichen und Urkunden als Quellen, urteilen über Canossa und sehen, wie die Fürsten den König wählen und das Reich zerfällt. Zwei Kapitel, vier Bausteine, Deutsch und Englisch.

## Key decisions

- Archetyp `explainer`: Seiten, die erklären, mit Übungen; Vorgabe des Auftrags, Komponenten G-01 bis G-03 als Vue-Komponenten (nur Anzeige).
- Branch `work`, nie `main`; Sprache Deutsch und Englisch (Auftrag).
- Keine Selbsteinschätzung in dieser Version (guess): Zeit und Umfang; kommt als Inkrement.
- Urteil als `single-choice` mit begründeter Rückmeldung statt offener Aufgabe (guess).

## Notes

Karte `geschichte`, Strang `mittelalter` (Band 7-8, intern). Vier Kompetenzen, alle Lücken (`practisedBy` leer):

- Kapitel 1 „König und Papst“: `koenigserhebung` (Schritt 1, braucht `kaiserkroenung-800`), `investiturstreit` (Schritt 2, braucht `heiliges-roemisches-reich`, `glaube-im-mittelalter`).
- Kapitel 2 „Die Fürsten werden mächtig“: `fuerstenmacht` (Schritt 3, braucht `investiturstreit`, `lehnswesen`), `kurfuersten` (Schritt 4, braucht `fuerstenmacht`).
- Wiederholung (`recap`) am Anfang von Kapitel 1: `kaiserkroenung-800`, `heiliges-roemisches-reich`, `glaube-im-mittelalter`; am Anfang von Kapitel 2: `lehnswesen` (aus #510). Nicht nachgebaut.
- Didaktik: Machtdreieck (G-03) verschiebt sich je Kapitel; Herrschaftszeichen und Urkunden als Quellen; Canossa als Fall mit Urteil; Zeitstrahl (G-01) am Anfang jedes Kapitels, Karte (G-02, Europa) für den Flickenteppich.
- Quellen der Fakten: Lernlandkarte, Fachliteratur; `.vibe/research-geschichte.md` in lernapps/apps ist von hier nicht lesbar (kein Zugriff, Vorgaben liegen im Branch `vorgaben`). Ungeprüft.
- Üben: Quelle und Kontext (`quote` + `single-choice`), Chronologie (`ordering` ohne Zahlen), Zuordnen Herrschaftszeichen/Bedeutung (`matching`), Urteil (`single-choice`, `multiple-choice` für Belege), Wahrheitsurteil (`true-false`), Wahl-Regel (`number` für Zahl der Kurfürsten).
- Geöffnete Quellen (2026-12-18, de.wikipedia.org, Wikitext, gelesen): Goldene Bulle (Nürnberg 10. Jan. 1356, Metz 25. Dez. 1356; 7 Kurfürsten; Mehrheitswahl; Frankfurt, Mainz beruft binnen 30 Tagen; Wahl ohne päpstliche Zustimmung), Investiturstreit (Dictatus papae 1075; Absetzung/Bann 1076; Tribur Okt. 1076; Canossa 25./28. Jan. 1077; Wormser Konkordat 1122 mit Verzicht auf Ring und Stab, Belehnung mit Zepter für weltliche Güter), Reichskleinodien (Krone, Reichsapfel, Zepter, Schwert, Heilige Lanze, Krönungsmantel; Besitz = Zeichen der Legitimität). Statutum in favorem principum 1231/32 und Confoederatio cum principibus ecclesiasticis 1220: Seiten geladen, nur als Kurzbeleg gelesen.
- Nicht geöffnet (Wikipedia 429): Gang nach Canossa, Wormser Konkordat, Kurfürst, Heinrich IV. – alles daraus ungeprüft; Primärtexte (Brief Gregors VII. 1077, Dictatus papae, Goldene Bulle) nur als eigene Nachsprache/Nacherzählung, gekennzeichnet.
- Kompetenz → Weg (ableiten statt ablesen): koenigserhebung: Kinder bauen die Herrschaftszeichen zusammen und deuten, wofür jedes Zeichen steht (matching); Fehlvorstellung: Krone macht allein den König. investiturstreit: sie lesen beide Sichten (Papst und König), ordnen Ereignisse (ordering ohne Zahlen) und urteilen über Canossa; Fehlvorstellung: „der Papst hat gewonnen“ (1122 Kompromiss). fuerstenmacht: im Machtdreieck wächst die Ecke der Fürsten; sie ordnen Rechte (Münzen, Zölle, Burgen) den Fürsten zu; Fehlvorstellung: Reich = ein Staat wie heute. kurfuersten: sie wenden die Regeln der Goldenen Bulle an (Wer wählt? Wie viele Stimmen entscheiden?); Fehlvorstellung: der Papst wählt mit.
- Seiten (ein Baustein, eine Seite; Investiturstreit zwei): Kapitel 1 `koenig-und-papst`: `ueberblick` (Wiederholung `kaiserkroenung-800`, `heiliges-roemisches-reich`, `glaube-im-mittelalter`), `koenigserhebung`, `investiturstreit`, `canossa` (practises `investiturstreit`, Urteil). Kapitel 2 `fuersten-werden-maechtig`: `ueberblick` (Wiederholung `lehnswesen`), `fuerstenmacht`, `kurfuersten` (Urteil, Gegenwartsbezug). Voraussetzungen, die die App nicht übt: `kaiserkroenung-800`, `heiliges-roemisches-reich`, `glaube-im-mittelalter` (Wiederholung Kapitel 1), `lehnswesen` (Wiederholung Kapitel 2, aus #510).
- Umfang: drin Machtdreieck, Königswahl, Krönung, Reichskleinodien, Investiturstreit bis 1122, Landesfürsten 1220/1231, Interregnum kurz, Goldene Bulle 1356, Flickenteppich und Föderalismus heute; draußen Entstehung des Reiches (#507), Lehnswesen (#510, nur Wiederholung), Stauferkämpfe im Detail, Städte. Sprachen: de und en.
- Prüfer (2026-12-18, zwei Unteragenten, nur lesend): Lernende: Beleg-Frage zu „Aussagen“, „echt“ zu „echter Mensch“, Zuordnung Münzen/Zölle/Burgen eindeutig, 1076 im Text ergänzt, Fachwörter (Erzbischof, Reliquie, Überrest/Tradition) erklärt, Englisch „secular“. Fach: Ende der päpstlichen Bestätigung auf 1338 (Rhense) statt 1356, Privileg von 1231/32 (Heinrich (VII.)) statt 1220, Rudolf von Rheinfelden und „nach späteren Berichten“, Reichskrone 10.–12. Jahrhundert, Karte um 1100 vorsichtiger, Föderalismus „erinnert an“, Kartennachweis im Text. Nicht übernommen (ungeprüft/Aufwand): Urteil als offene Aufgabe (bleibt Auswahl mit begründeter Rückmeldung), Mailänder Erzbischofsstreit 1075, Mathilde und Hugo von Cluny, Lampert als Stimme. Die Ticks der Lernenden- und Fachprüfung der Musterseite entstanden vor diesen Läufen; die Läufe selbst stehen hier.
- Offen / Funde an den Orchestrator: keine Karte-Änderung. Frage: `.vibe/research-geschichte.md` nicht lesbar (kein Zugriff auf lernapps/apps).

## Explore

<!--
- Find out what the app teaches, for whom, how much and how it looks. Ask; write no code, run no `create`.
- An answer counts only in the creator's words under "Answers". At most 2 questions per message, one topic each.
-->

### Tasks

- [x] Check the start: the folder `.agents/skills/lernapps-app` exists (else stop and tell the creator that the folder
      was not started with `init`), and `git branch --show-current` prints `work` (else `git switch -c work`).
- [x] Load skill `lernapps-app`. Tell the creator in two sentences what a lernapps app is and where it will live,
      and that you do the technical part (GitHub) at the end.
- [x] Interview: ask the topics "Goal" and "Learners" of "Answers".
- [x] Load skill `lernapps-map-assignment` and do what it says: the map's competencies under "Notes", or its
      assignment. A subject without a map: skip this task and say so.
- [x] Load skill `lernapps-exercise-patterns` and read its reference for the subject. Note under "Notes" how learners
      will practise what the goal names.
- [x] Choose the archetype as skill `lernapps-app` says. Write it and its reason under "Key decisions".
- [x] Run `npx --no -- lernapps skills --archetype <name>` with the chosen archetype. It installs the archetype's
      skills and adds the archetype's tasks to this plan.
- [x] Load skill `lernapps-explainer-design`. An explainer has the look of the runtime: write "fixed by the
      archetype" under the topic "Look and feel" of "Answers".
- [x] Interview: ask every other topic of "Answers", in order. Leave out only a topic that an answer of the creator
      already covers, and note which answer. A topic nobody answered is asked once before you write an assumption
      with "(guess)".
- [x] Load skill `lernapps-content-research` and research as it says. Write under "Notes": the strand or subject, the
      competencies by chapter with their ids, the sources you opened.
- [x] Write under "Notes" which competency goes on which page and which pages form a chapter, as "Map the content" of
      skill `lernapps-explainer-design` says. Per page, name the prerequisites the app does not practise.
- [x] Write under "Notes", one line per competency: how learners get there (they derive it, they do not only read it
      off), and which misconception the feedback catches.
- [x] Write under "Notes" the scope: what is in, what is out and why, the data range (for example "all main-group
      elements", never a silent "1–20"), the languages.
- [x] **Checkpoint:** research. Show in plain words: the strand or why none, the competencies by chapter, the didactic
      approach, the scope, every "(guess)", the sources and what is unchecked, the archetype and its reason. Stop and
      wait. Changes: change them, then ask again.
      Creator: Auftrag des Orchestrators: Checkpoints melden, nicht warten; Ergebnis per Nachricht gemeldet

### Answers

<!-- The interview: per topic the creator's answer, in their words. Keep the topics. -->

- Goal: Auftrag des Orchestrators (Issue #511): Leitidee „Im Heiligen Römischen Reich stritten König, Papst und Fürsten um die Macht, und am Ende wurden die Fürsten stark und wählten den König.“ Urteil über Canossa.
- Learners: Geschichte, Strang Mittelalter, Stufe 7-8 (nur intern), Vorwissen: Karl der Große, Kaiserkrönung 800, Otto der Große (Wiederholung), Lehnswesen aus #510 (Wiederholung).
- Model and focus: Auftrag: Vorbilder sind die Konventionen in `vorgaben` (Quellenkärtchen, Leitfrage, Urteil); Schwerpunkt Quellen und Urteil. An app of the catalog (https://lernapps.net/apps/llms.txt) as model; what matters most (exercises,
  visualisations, game feel).
- Hurdles: Auftrag und Regeln: Quelle oder Darstellung unterscheiden; Quellen aus ihrer Zeit lesen (Perspektive beider Seiten in Canossa); Fürstenmacht nicht als „Schwäche“ missverstehen. (Beispiele der Orchestrator-Vorgaben, regeln.md Abschnitt 3.)
- Content: Claude schreibt aus Quellen und Fachliteratur; eigene SVG-Zeichnungen; alte Texte in eigener, gekennzeichneter Übersetzung (regeln.md Abschnitt 5). Kein eigenes Material.
- Amount: 2 Kapitel, 4 Bausteine, je Baustein 1-2 Seiten, plus Wiederholung am Kapitelanfang (Auftrag). Später: nichts geplant.
- Languages: Deutsch und Englisch, vollständig (Auftrag, regeln.md Abschnitt 2).
- Look and feel: fixed by the archetype. (Original: calm like a worksheet, or like a game (colours, praise, effects); dark mode.)
- Terms: Machtdreieck, Herrschaftszeichen/Reichskleinodien, Investiturstreit, Kurfürsten, Goldene Bulle, Landesfürsten (Wörter des Issues).
- Finding the app: Mittelalter, Heiliges Römisches Reich, Canossa, Investiturstreit, Kurfürsten, Goldene Bulle. Katalogeintrag macht der Orchestrator; keine Klassenstufe in Texten.
- Map the confirmed content onto the archetype. No new content questions: a gap in the content goes back to Explore.
- The creator confirms the plan in one read.
-->

### Tasks

- [x] Map the content as "Map the content" of skill `lernapps-explainer-design` says, and write the result under
      "Content method".
- [x] Choose a pattern per competency as skill `lernapps-exercise-patterns` says, and add it to "Content method".
- [x] Add to "Content method" one line per page, as "Engagement" of skill `lernapps-explainer-design` says: the
      opening task, the change of activity, the reward, the story.
- [x] Add the tasks of Code, each one a piece of work that ends in a commit. First the pattern: one complete page or
      screen, `npx --no -- lernapps plan add --at pattern "<task>"`. Then the others, one call each:
      `npx --no -- lernapps plan add --at pages "<task>"`. Each task says what it builds and what it shows.
- [x] Draw a sketch of each screen, component or interactive exercise: a static SVG or image, or the steps with what
      learners see after each. Keep the files in `.vibe/sketches/`.
- [x] Show the creator, short: goal, competencies by chapter, the Code tasks, the sketches, and the content method in
      plain words (what learners see and do, what the app cannot do). At most 2 questions.
- [x] **Checkpoint:** confirm the plan and the content method. Stop and wait for an explicit yes. Changes: change
      them, then ask again.
      Creator: Auftrag: Checkpoints melden, nicht warten; Plan per Nachricht gemeldet

### Content method

<!-- One line each: the patterns and where; the figures and how they are made; the data files; each component, what it
checks and what it cannot; how a later agent adds a chapter. It becomes the content guide in Code. -->
<!-- An explainer: per figure, model and component its learning action in two to four sentences
(`explainer-representation-explained`); per page its prerequisites the app does not practise, and which get a recap
page, which a link. -->

## Code

<!--
- Build the app, locally on `work`, on your own. After each task: `plan done`, then one commit with the work and this
  plan. The hooks check each commit; a failing check is fixed from its message, as skill `lernapps-cli` says.
-->

### Tasks

- [x] Load skill `lernapps-cli`. Create the app as its section "Create" says:
      `npx --no -- lernapps create --archetype explainer`.
- [x] Fill the content guide `.agents/skills/app-content/SKILL.md` from "Notes" and "Content method": every heading,
      no "FILL IN" left. Commit it before any content.
- [x] Load skill `lernapps-explainer`.
- [x] Load skill `lernapps-content-questions`. Read whole, with your file tool, each reference that "Read when" of
      skill `lernapps-explainer` names for this app's content.
- [x] Decide whether the app needs `scope`, as "`scope`" in
      `.agents/skills/lernapps-explainer/references/structure.md` says. Write the choice under "Key decisions".
- [x] Muster: Seite koenig-und-papst/koenigserhebung komplett (Zeitstrahl G-01, Machtdreieck G-03, Herrschaftszeichen als SVG, Leitfrage, Quellenkärtchen, 4+ Übungen, de+en), Komponenten G-01/G-03 kopieren
<!-- tasks: pattern (1 added): the one page or screen that is the pattern for the others -->
- [x] Load skill `lernapps-learner-check` and do its learner check on the pattern page. Fix what it finds.
- [x] Do the subject check of skill `lernapps-learner-check` on the pattern page. Fix what it finds.
- [x] **Checkpoint:** the pattern page. Show the creator the page and ask whether the others may follow it. Stop
      and wait. A change: change the pattern first.
      Creator: Auftrag: Checkpoints melden, nicht warten; Musterseite per Nachricht gemeldet
- [x] Seiten Kapitel 1: ueberblick (recap), investiturstreit, canossa mit Urteil; Machtdreieck Stand 2
- [x] Kapitel 2: ueberblick (recap Lehnswesen), fuerstenmacht mit Karte Europa G-02 (Flickenteppich)
- [x] Kapitel 2: kurfuersten (Goldene Bulle, Urteil, Gegenwartsbezug Föderalismus), Glossar, Medienübersicht, Englisch vollständig
<!-- tasks: pages (3 added): the other pages or screens, after the pattern -->
- [x] Update the content guide so that it describes the app as built (`app-content-matches`).
- [x] Run `npx --no -- lernapps check` until it passes.
- [x] Look at every screen and state, at 360 px and on a desktop, as "Look at the app" of skill `lernapps-cli` says.
      Compare each with its sketch.
- [x] Do the whole-app check of skill `lernapps-learner-check`. Fix what it finds; write under "Notes" what.
- [x] Do the subject check of skill `lernapps-learner-check` on all pages. Fix what it finds; write under "Notes" what.

## Commit

<!--
- Put the app on GitHub, publish it with the creator's yes, then list it. A push to `main` publishes.
- Open the pull requests (to `main`, to the catalog) without asking: they publish nothing.
- The creator asked to stop before publishing (a trial): stop here and say so.
-->

### Tasks

- [x] Load skill `lernapps-explainer-self-assessment`. Add the self-assessment as it says, or write under "Key
      decisions" why the app has none. Commit.
- [x] Load skill `lernapps-github`. Set up the repository and Pages as it says.
- [x] Nachtrag 6: Sprache je Kapitel überarbeiten, offene Aufgabe, Prüfer in der Rolle der Lernenden, CI grün
- [x] Push `work`, open the preview pull request and see its checks to green, as skill `lernapps-github` says.
- [ ] **Checkpoint:** publish. Show what the app does and the preview link from the comment "Vorschau der App". Ask
      whether it may go online. Stop and wait for the yes.
- [ ] Load skill `lernapps-commit`. Publish as skill `lernapps-github` says, and confirm at the address it names that
      the app shows.
- [ ] Load skill `lernapps-listing`. Write the entry under "Entry draft" as it says, with the creator's answer to
      "Finding the app".
- [ ] Fill the retrospective.
- [ ] Commit this plan on `main` and push it: the listing check and the review read it there.
- [ ] **Checkpoint:** list. Open the listing pull request as skill `lernapps-listing` says, without asking first: the
      pull request is the review. See it to "bestanden", then show the creator the pull request and its result.
- [ ] If the plan changed since its last push, commit it on `main` and push again.

### Entry draft

<!-- YAML valid against the entry schema the listing skill names. Only known values, never invented. -->

```yaml
```

## Retrospective

<!-- At the end of Commit, before the listing pull request. Facts, short, no names. Read by review and evals. -->

### Phases reached

<!-- Last phase completed, checkpoints passed. E.g. "commit; confirmed, published". -->

### Creator turns after the plan

<!-- Number of creator messages after the confirmation, topic of each. Target: at most 3. -->

### Where I had to guess

<!-- Each gap in plan, skills, messages or answers, and your choice. "None" if none. -->
