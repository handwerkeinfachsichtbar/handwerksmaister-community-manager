# Prozesskarten-Standard

Vorne steht nur, was man zum Loslegen braucht, und das passt auf einen Bildschirm. Höchstens fünf Schritte und drei Prüfpunkte. Alles andere wird aufgeklappt. In Skool ist eine Karte eine Seite im passenden Kurs, Titel beginnt mit Karten-ID und Tätigkeit.

## Aufbau

| Teil | Inhalt | Quelle in prozesse.json |
|---|---|---|
| Kopf | ID, Kartenname, Bereich, Methode, Schwierigkeit, Zielstufe, Priorität | id, kartenname, bereich_fuer_mitglieder, methode_primaer, komplexitaet und einrichtung, zielstufe |
| Das bringt's | Problem und Ergebnis in zwei Sätzen, für wen es passt | ausgangslage, ergebnis, warum_wichtig |
| Lohnt sich nicht, wenn | ein Satz, wann man es lassen soll | neu schreiben |
| Du brauchst | Wissenspaket, Werkzeug, Zugang, Vorlage, Datenschutzklasse | braucht, werkzeuge, datenschutz |
| So geht's | höchstens fünf Schritte, jeder markiert mit KI, Regel oder Mensch | neu schreiben |
| Prüfen und freigeben | höchstens drei Prüfpunkte und wer freigibt | kontrolle_mensch |
| Material | Prompt, Eingabevorlage, Checkliste, Beispiel, Methodenvideo, Tech-Demo | prompts, vorlagen_checklisten, methodenvideo, tech_demos |
| Aufklappen Mehr Details | Auslöser, Eingangsdaten, Aufgaben von KI, Regel und Mensch, Datenschutz | ausloeser, eingangsdaten, datenschutz_hinweis |
| Aufklappen Wirtschaftlichkeit | Einrichtung, Aufwand pro Anwendung, Ersparnis als Schätzung, Wartung, Zusatzkosten | zeit_heute_h_monat, ersparnis_h_monat, einrichtung_1_3, wartung_1_3 |
| Aufklappen Nächste Stufe | was sich ändert, Voraussetzungen, verwandte Karten, Ereigniskette | zielstufe, voraussetzung_fuer, teilprozesse_varianten |
| Aufklappen Stolpersteine | häufige Fragen aus der Community | aus dem Skill fragen-sortieren |
| Fuß | Stand, Werkzeug und Version, nächste Prüfung | Pflege |

Teilprozesse und Varianten stehen als eigener Abschnitt in der Elternkarte, etwa M-25 Bewertungsmonitoring in M-24.

Karten der Datenschutzklasse 3 bekommen zwei Wege, eine Vorlagen-Variante ohne Kundendaten in der KI und eine Variante für den Team-Tarif mit Auftragsverarbeitung.

## Muster M-23 Nach Bewertungen fragen

- Kopf: M-23, für Mitglieder unter Sichtbar werden, Methode Persönlich antworten mit Bausteinen, Zielstufe 4, leicht, Priorität hoch, spart laut Schätzung etwa 1,2 Stunden im Monat
- Das bringt's: Um Bewertungen wird selten gebeten, und wenn, dann nur bei besonders zufriedenen Kunden. Bewertungen sind der stärkste lokale Hebel, eine feste Regel ersetzt das Bauchgefühl.
- Lohnt sich nicht, wenn du kaum Privatkunden hast und fast nur für Generalunternehmer arbeitest.
- Du brauchst Wissenspaket, Bewertungslink aus dem Google-Profil, Kundenliste mit Einwilligung (G-03), Datenschutzklasse 3, also Team-Tarif oder Vorlagen-Variante.
- So geht's
  1. Abnahme oder Schlussrechnung löst die Bitte aus, bei jedem Kunden (Regel)
  2. Einwilligung in der Kundenliste prüfen. Mit Einwilligung per Mail, sonst persönlich mit QR-Karte (Regel)
  3. Claude macht die Vorlage persönlich mit einem Detail aus dem Projekt (KI)
  4. Monteur oder Inhaber schickt oder übergibt die Bitte (Mensch)
  5. Nach einer Woche einmal erinnern, dann nicht mehr (Regel)
- Prüfen und freigeben: Monteur oder Inhaber sendet, keine Auswahl nach Zufriedenheit. Keine Rabatte oder Geschenke für Bewertungen.
- Material: Bewertungsbitte für Mail, WhatsApp und Karte, QR-Karte, Checkliste richtiger Zeitpunkt, Methodenvideo MV5
- Datenschutz: Mailanfrage ohne ausdrückliche Einwilligung ist unzulässige Werbung (BGH VI ZR 225/17). Keine Anreize und kein selektives Anfragen nach den Richtlinien von Google.
- Nächste Stufe 4: Die Bitte wird Teil der Kette Baustelle abgeschlossen und startet mit dem Projektsteckbrief X-04.
