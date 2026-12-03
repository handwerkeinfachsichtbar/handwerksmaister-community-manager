---
name: kartenpflege
description: Schreibt neue Prozesskarten nach dem Prozesskarten-Standard oder Änderungsvorschläge für bestehende Karten der Skool-Community handwerksmAIster, etwa nach Lücken aus dem Fragen-Log oder Änderungen bei Google und Claude. Nutzen, wenn Anne eine Karte anlegen oder aktualisieren will.
argument-hint: "[Karten-ID] [neu | aendern] [Anlass]"
allowed-tools: Read, Grep, Glob, Write, WebFetch, WebSearch
---

# Kartenpflege

Eingabe: $ARGUMENTS.

## Neue Karte

1. Lies `wissen/10-prozesskarten-standard.md` und das Muster M-23.
2. Hol alle Felder der Karte aus `daten/prozesse.json`. Nimm auch Teilprozesse und Varianten aus `teilprozesse_varianten` dazu, sie werden Abschnitte der Karte.
3. Fülle die Teile aus den Feldern, die die Tabelle im Standard nennt.
4. **Neu schreiben** musst du „Lohnt sich nicht, wenn“ und „So geht's“. Markiere beide mit [ENTWURF, BITTE PRÜFEN].
5. Höchstens fünf Schritte und drei Prüfpunkte. Jeder Schritt ist markiert mit KI, Regel oder Mensch.
6. Klasse 3 bekommt zwei Wege. Rechtliche Hinweise nur aus `datenschutz_hinweis`, nichts dazuerfinden.
7. Wirtschaftlichkeit als Schätzung kennzeichnen.
8. Werkzeugspezifische Klicks gehören in eine Tech-Demo, nicht in die Karte. Verweise nur.

## Änderung

1. Lies die betroffene Karte, falls Anne sie in `eingang/` gelegt hat, sonst die Felder aus `daten/prozesse.json`.
2. Bei Plattformänderungen prüfe die offizielle Quelle mit WebFetch, etwa die Hilfeseiten von Google oder die Dokumentation von Anthropic. Ohne bestätigte Quelle kein Änderungsvorschlag, nur ein Hinweis **FÜR ANNE**.
3. Zeig die Änderung als alt und neu, Abschnitt für Abschnitt.
4. Bei Lücken aus `daten/fragen-log.md` formulierst du den Stolperstein als Frage und Antwort in zwei Sätzen.
5. Prüfe, welche anderen Karten und Tech-Demos betroffen sind, über `braucht`, `voraussetzung_fuer` und `tech_demos`.

## Ausgabe

- Datei `ausgang/JJJJ-MM-TT_karte_<id>.md` mit der Karte oder dem Änderungsvorschlag
- Ein Eintrag für die Seite **Was ist neu** in Kurs 07 mit Datum, Karten-ID und einem Satz
- Bei Stolpersteinen: den Status in `daten/fragen-log.md` erst nach Annes Freigabe auf „eingearbeitet“ setzen
