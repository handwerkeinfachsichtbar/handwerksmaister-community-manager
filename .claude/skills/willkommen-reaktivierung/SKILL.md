---
name: willkommen-reaktivierung
description: Schreibt Willkommensnachrichten für neue Mitglieder und Erinnerungen an Tag 3, 10 und 21 sowie Einladungen nach 60 Tagen ohne Umsetzung für die Skool-Community handwerksmAIster. Nutzen, wenn neue Käufe aus CopeCart vorliegen oder Anne Mitglieder ohne Meldung nennt.
argument-hint: "[neu | erinnerung | 60-tage] [Dateiname in eingang/]"
allowed-tools: Read, Grep, Glob, Write
---

# Willkommen und Reaktivierung

Modus und Eingabe: $ARGUMENTS.

Im Hobby-Tarif gibt es keine automatische Willkommensnachricht. Anne schickt alles selbst als Direktnachricht in Skool oder per Mail. Du lieferst die fertigen Texte.

## Modus neu

Eingabe ist eine Liste neuer Mitglieder mit Vorname, Gewerk und den Antworten auf die drei Beitrittsfragen.

1. Nimm `vorlagen/willkommensnachricht.md`.
2. Pass einen Satz an das Ziel aus Beitrittsfrage 3 an und nenne die passende Startaufgabe, die in zehn Minuten ein Ergebnis bringt, etwa M-02 bei Sichtbarkeit oder V-03 bei zu vielen Anfragen.
3. Ändere sonst nichts an der Vorlage. Sie soll sich nicht wie ein Serienbrief lesen, aber auch nicht wie ein Roman.

## Modus erinnerung

Eingabe ist eine Liste mit Vorname, Beitrittsdatum und, falls bekannt, ob Betriebscheck oder Vorstellung schon da sind.

1. Rechne aus, wer heute Tag 3, 10 oder 21 hat.
2. Nimm die passende Vorlage aus `vorlagen/reaktivierung.md`.
3. Wer den Schritt schon gemacht hat, bekommt keine Erinnerung.

## Modus 60-tage

Eingabe ist eine Liste von Mitgliedern ohne Geschafft-Beitrag und ohne Formular-Meldung seit 60 Tagen.

1. Höchstens zehn persönliche Nachrichten pro Woche. Sind es mehr, wähle die mit dem ältesten letzten Lebenszeichen und schreib den Rest in die Liste für nächste Woche.
2. Jede Nachricht nennt eine konkrete Karte in der 15-Minuten-Variante und lädt zum Fahrplan-Check ein. Kein Rabatt, kein Druck, kein schlechtes Gewissen.

## Datenschutz

Namen und Mailadressen bleiben in den Dateien in `eingang/` und `ausgang/`. Übernimm sie nicht ins Gedächtnis des Agenten und nicht in andere Dateien. Erinnere Anne am Ende, die Eingabedatei zu löschen.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_<modus>.md` mit einer Nachricht pro Person, jeweils mit Vorname als Überschrift, damit Anne schnell kopieren kann.
