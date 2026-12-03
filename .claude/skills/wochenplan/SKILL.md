---
name: wochenplan
description: Plant Annes Woche für die Skool-Community handwerksmAIster mit Terminen, Wochenthema, festen Antwortzeiten und den Aufgaben, die der Community Manager vorbereitet. Nutzen am Montagmorgen oder auf Nachfrage.
argument-hint: "[Datum der Woche, optional]"
allowed-tools: Read, Grep, Glob, Write
---

# Wochenplan Community

Woche: $ARGUMENTS, sonst die laufende Woche.

## Grundlage

- `wissen/04-rhythmus.md` für Termine, Wochenthema und Zeitbudget von rund 4,75 Stunden
- `daten/stand.md` für Termine des Monats und Karte des Monats
- `ausgang/` für offene Entwürfe der Vorwoche, die Anne noch nicht freigegeben hat

## Aufbau

1. **Diese Woche im Monat.** Welche Woche, welches Wochenthema, welche Monatsformate.
2. **Termine** mit Tag und Uhrzeit.
3. **Feste Antwortzeiten.** Viermal 30 Minuten, verteilt auf Montag bis Freitag, so dass keine Frage länger als zwei Werktage wartet. Schlag Zeiten vor, Anne passt sie an.
4. **Was der Community Manager liefert**, mit Tag.
   - Montag: wochenbeitrag
   - nach jedem Live-Termin: live-zusammenfassung
   - Freitag: fragen-sortieren
   - Monatsende: monatsbericht, karte-des-monats für den Folgemonat
   - bei neuen Käufen: zugaenge-abgleichen und willkommen-reaktivierung
5. **Was nur Anne tun kann**: veröffentlichen, Direktnachrichten schicken, Einladungen in Skool, Mitglieder entfernen, Live-Termine halten, Entscheidungen.
6. **Offene Entwürfe** aus `ausgang/`, die auf Freigabe warten.
7. **Zeitbudget.** Summe der geplanten Minuten. Liegt sie über 285, schlag vor, was sich schieben lässt.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_wochenplan.md` als Checkliste mit Kästchen, sortiert nach Tagen. Im Chat nur die Zusammenfassung in drei Sätzen.
