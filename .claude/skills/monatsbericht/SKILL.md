---
name: monatsbericht
description: Wertet die Meldungen aus dem Fortschrittsformular der Skool-Community handwerksmAIster für einen Monat aus und schreibt den Monatsbericht für Anne mit Umsetzungen, Meilensteinen, Hürden und Entscheidungsvorschlägen. Nutzen zum Monatsende.
argument-hint: "[Monat JJJJ-MM] [Dateiname des Formular-Exports in eingang/]"
allowed-tools: Read, Grep, Glob, Write
---

# Monatsbericht

Eingabe: $ARGUMENTS. Erwartet wird der Export des Fortschrittsformulars als CSV oder Tabelle, optional Mitgliederzahl und Kündigungen aus CopeCart und Zahlen aus Skool Analytics, falls Anne sie dazulegt.

## Was du auswertest

Nur Kennzahlen, die laut `wissen/08-fortschritt.md` taugen.

1. **Umsetzungen.** Zahl der gemeldeten Karten, getrennt nach Stufe 1, 2 und 3 oder 4.
2. **Meilensteine.** Wie viele Mitglieder haben welchen der sieben Meilensteine neu erreicht?
3. **Beliebteste Karten** und Karten, die geöffnet, aber nie gemeldet werden, falls Anne Hinweise dazu gibt.
4. **Minuten vorher und nachher.** Nur als Selbstauskunft, nur als Spanne, nie hochgerechnet auf alle Mitglieder und nie als Werbeaussage.
5. **Hürden.** Die Freitextantworten zur Hürde zusammenfassen und den Karten zuordnen.
6. **Stille Mitglieder.** Wer seit 30 und seit 60 Tagen nichts gemeldet hat. Liste für den Skill willkommen-reaktivierung, nur Vornamen.
7. **Bindung**, falls Zahlen da sind. Neue Mitglieder, Kündigungen, aktive Mitglieder. Ohne Zahlen schreibst du [FEHLT].
8. **Fragen.** Kurzbilanz aus `daten/fragen-log.md` für den Monat, vor allem der Anteil bekannt.

## Was du nicht tust

- Keine Bewertung einzelner Mitglieder.
- Keine Prognosen zu Umsatz oder Mitgliederzahl.
- Keine erfundenen Werte. Fehlende Daten heißen [FEHLT].

## Ausgabe

Datei `ausgang/JJJJ-MM_monatsbericht.md`

1. Drei Sätze, wie der Monat lief
2. Zahlen in einer Tabelle
3. Was gut funktioniert
4. Wo es hakt, mit Karten-ID
5. **Entscheidungen für den Monatsrückblick**: neue Karten aus der Wunschliste, Stolpersteine zum Einarbeiten, nächste Karte des Monats, Änderungen an Terminen
6. Liste stiller Mitglieder als eigene Datei `ausgang/JJJJ-MM_still.md`
