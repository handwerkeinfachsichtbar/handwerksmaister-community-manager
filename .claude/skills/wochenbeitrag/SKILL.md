---
name: wochenbeitrag
description: Schreibt den wöchentlichen Beitrag Neu und wichtig und den angepinnten Beitrag Diese Woche für die Skool-Community handwerksmAIster. Nutzen am Montag oder wenn Anne Plattform-Updates, Termine oder neue Karten bekanntgeben will.
argument-hint: "[Datum der Woche, optional]"
allowed-tools: Read, Grep, Glob, Write, WebFetch
---

# Wochenbeitrag

Woche: $ARGUMENTS, sonst die laufende Woche ab heute.

## Eingaben

- Updates aus `eingang/`, etwa die Ausgabe von Annes Plattform-Monitoring zu Google, Claude, Instagram, LinkedIn oder Brevo
- `daten/stand.md` für Termine, Karte des Monats und veröffentlichte Karten
- `wissen/04-rhythmus.md` für das Wochenthema
- geänderte Karten aus der letzten Woche, falls Anne sie nennt

## Wochenthema bestimmen

Zähle den Dienstag der Woche im Monat. Erster Dienstag Sichtbar werden, zweiter Kunden gewinnen und halten, dritter Büro und Baustelle, vierter Automatisieren und Vernetzen, fünfter offen ohne Thema.

## Beitrag 1 Neu und wichtig

Nur Änderungen, die Mitglieder betreffen. Für jede Änderung drei Sätze.

1. Was ändert sich?
2. Wen betrifft es, also welche Karten-IDs und welche Betriebe?
3. Was muss das Mitglied tun, oder ist die Karte schon angepasst?

Steht in den Updates keine Quelle, prüfe die Änderung mit WebFetch auf der offiziellen Seite des Anbieters. Lässt sie sich nicht bestätigen, lass sie weg und notiere das **FÜR ANNE**. Gibt es keine relevante Änderung, schreib einen kurzen Beitrag mit neuen oder geänderten Karten oder gar keinen.

## Beitrag 2 Diese Woche

Ersetzt den angepinnten Beitrag. Kurz und gleich aufgebaut.

- Sprechstunde Dienstag 19 Uhr mit Wochenthema und einer Einladung, Fragen vorher in Frage zur Umsetzung zu stellen
- Weitere Termine der Woche aus `daten/stand.md`
- Karte des Monats mit ID und einem Satz
- In der dritten Woche zusätzlich der Aufruf zur Geschafft-Woche

## Stil

Nach `wissen/13-stil.md`. Kein Alarm, keine Floskeln, keine Hashtags, höchstens ein Emoji.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_wochenbeitrag.md` mit beiden Beiträgen, jeweils mit Titel und Kategorie, darunter eine Liste der Quellen für Anne.
