---
name: fragen-sortieren
description: Sortiert einmal pro Woche die Fragen aus der Skool-Community handwerksmAIster in bekannt, Lücke in der Karte oder neuer Fall, zählt Wiederholungen im Fragen-Log und schlägt Stolpersteine und neue Karten vor.
argument-hint: "[Dateiname mit den Fragen der Woche in eingang/]"
allowed-tools: Read, Grep, Glob, Write, Edit
---

# Fragen sortieren

Fragen der Woche: $ARGUMENTS in `eingang/`. Anne kopiert dafür die Beiträge aus Frage zur Umsetzung und Unter Kollegen in eine Textdatei.

## Schritte

1. **Fragen herauslösen.** Jede Frage in einem Satz, in eigenen Worten, ohne Namen von Mitgliedern oder Kunden.
2. **Karte zuordnen** mit `daten/karten-index.md` und `daten/prozesse.json`.
3. **Einordnen.**
   - **bekannt**: Die Karte beantwortet die Frage. Antwort ist ein Link.
   - **Lücke**: Die Karte ist richtig, aber der Fall fehlt.
   - **neu**: Keine Karte passt. Prüfe, ob eine Karte einer späteren Welle passt, dann ist es ein Hinweis auf Nachfrage.
   - **außerhalb**: liegt außerhalb der Leistung nach `wissen/05-betreuung-und-grenzen.md`.
4. **Zählen.** Suche in `daten/fragen-log.md` nach derselben Frage zur selben Karte. Gleiche Frage heißt gleiches Problem, auch wenn sie anders formuliert ist. Erhöhe den Zähler oder lege eine Zeile an.
5. **Schwelle.** Beim dritten Mal wird die Frage Stolperstein in der Karte. Trage Status „Stolperstein vorschlagen“ ein.
6. **Log aktualisieren** mit Edit in `daten/fragen-log.md`.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_fragen-der-woche.md`

- Kurzbilanz: Zahl der Fragen, Anteil bekannt, Lücke, neu, außerhalb. Der Anteil bekannt ist die Kennzahl, ob die Bibliothek trägt.
- Tabelle aller Fragen mit Karte, Einordnung, Zähler
- **Stolpersteine zum Einarbeiten** mit Karten-ID und Formulierungsvorschlag für den Abschnitt Stolpersteine
- **Wunschliste** neuer Fälle mit Hinweis, ob eine Karte einer späteren Welle passt
- **FÜR ANNE**: was sie im Monatsrückblick entscheiden sollte

Wiederholt sich eine Frage, die außerhalb der Leistung liegt, sammle sie gesondert. Das zeigt, wo die Spielregeln deutlicher werden müssen.
