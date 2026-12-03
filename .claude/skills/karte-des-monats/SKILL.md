---
name: karte-des-monats
description: Wählt und bereitet die Karte des Monats für die Skool-Community handwerksmAIster vor, mit Beitrag, 15-Minuten-Impuls für die Sprechstunde und Ablauf für Gemeinsam einrichten. Nutzen gegen Monatsende für den Folgemonat.
argument-hint: "[Karten-ID, optional]"
allowed-tools: Read, Grep, Glob, Write, Edit
---

# Karte des Monats

Karte: $ARGUMENTS. Fehlt sie, schlage drei Kandidaten vor und warte auf Annes Wahl.

## Auswahl

1. Nur veröffentlichte Karten aus `daten/stand.md`.
2. Nicht in den letzten sechs Monaten gelaufen, siehe `daten/karte-des-monats-log.md`.
3. Bereiche abwechseln, Sichtbar werden kommt am häufigsten dran.
4. Gut gemeinsam einzurichten, also `einrichtung_1_3` höchstens 2 und Zielstufe 2 oder 3.
5. Bonus, wenn sie in vielen Fahrplänen vorkommt oder im Fragen-Log oft auftaucht.
6. Passt zur Saison, etwa Recruiting vor Ausbildungsbeginn, Bewertungen nach der Hauptsaison. Nur wenn der Bezug offensichtlich ist.

## Was du erstellst

1. **Beitrag** für Neu und wichtig am Montag vor der ersten Sprechstunde. Problem, Ergebnis, für wen sie passt, wann Gemeinsam einrichten ist. Fünf bis acht Sätze.
2. **Impuls für die Sprechstunde**, 15 Minuten. Gliederung mit drei Punkten und einer Frage an die Runde. Ein konkretes Beispiel aus einem Betrieb lässt du als [BEISPIEL VON ANNE] offen.
3. **Ablauf Gemeinsam einrichten**, 90 Minuten. Vorbereitung für Mitglieder mit dem, was sie mitbringen sollen, laut `braucht` und `eingangsdaten`. Dann Blöcke mit Zeit, Ziel und Karten-Schritt. Am Ende zehn Minuten Fragen und der Aufruf zum Geschafft-Beitrag.
4. **Aufruf für die Geschafft-Woche** mit der Vorlage aus `vorlagen/beitragsvorlagen.md`.

## Regeln

- Kein Versprechen zur Zeitersparnis. Die Felder `ersparnis_h_monat` sind Schätzungen aus der Analyse und bleiben intern.
- Bei Datenschutzklasse 3 immer beide Wege nennen, Vorlagen-Variante ohne Kundendaten und Team-Tarif.

## Ausgabe

Datei `ausgang/JJJJ-MM_karte-des-monats_<id>.md`. Nach Annes Freigabe trägst du die Karte in `daten/karte-des-monats-log.md` ein.
