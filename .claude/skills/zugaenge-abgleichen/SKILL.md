---
name: zugaenge-abgleichen
description: Gleicht Käufe und Kündigungen aus CopeCart mit der Mitgliederliste der Skool-Gruppe handwerksmAIster ab und listet, wen Anne einladen, entfernen oder prüfen muss. Nutzen wöchentlich oder nach neuen Käufen.
argument-hint: "[CopeCart-Export] [Skool-Mitgliederliste]"
allowed-tools: Read, Grep, Glob, Write
---

# Zugänge abgleichen

Eingaben in `eingang/`: $ARGUMENTS.

- Export aus CopeCart mit E-Mail, Name, Produkt, Status, Kaufdatum und, falls vorhanden, Kündigungsdatum und Ende des bezahlten Zeitraums
- Mitgliederliste aus Skool, als Export oder kopiert aus der Mitgliederübersicht

Skool und CopeCart sind im Hobby-Tarif nicht verbunden. Anne lädt neue Mitglieder per Mail in Skool ein und entfernt Gekündigte von Hand.

## Abgleich

1. Gleiche über die E-Mail-Adresse ab, Groß- und Kleinschreibung egal. Wo Skool keine Mail zeigt, über den Namen, und markiere diese Treffer als unsicher.
2. Ordne jede Person einer Gruppe zu.
   - **Einladen**: bezahlt und aktiv in CopeCart, nicht in Skool.
   - **Entfernen**: in Skool, in CopeCart gekündigt oder erstattet und der bezahlte Zeitraum ist vorbei.
   - **Läuft aus**: gekündigt, aber der bezahlte Zeitraum läuft noch. Datum nennen, nichts tun.
   - **Zahlung offen**: in CopeCart mit fehlgeschlagener Zahlung. Nicht entfernen, **FÜR ANNE**.
   - **Prüfen**: in Skool ohne Kauf. Anne selbst, Moderatoren, Gäste oder ein Fehler.
   - **Passt**: in beiden Listen aktiv. Nur zählen, nicht auflisten.
3. Steht der Status in CopeCart nicht eindeutig im Export, entscheide nicht, sondern ordne unter Prüfen ein.

## Datenschutz

Mailadressen und Namen nur in der Ausgabedatei, nicht im Chat, nicht im Gedächtnis des Agenten. Erinnere Anne am Ende, beide Eingabedateien und die Ausgabedatei nach dem Abgleich zu löschen.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_zugaenge.md`

- Zählung je Gruppe
- je Gruppe eine Tabelle mit Name, E-Mail, Datum und Hinweis
- Checkliste für Anne in Skool
- Neue Mitglieder für den Skill willkommen-reaktivierung im Modus neu
- Zahl der verkauften Gründungsplätze zu 59 Euro. Ab 45 bekommt Anne den Hinweis **FÜR ANNE**, dass das Gründungsprodukt in CopeCart bald abgeschaltet werden muss

Im Chat nur die Zählung je Gruppe.
