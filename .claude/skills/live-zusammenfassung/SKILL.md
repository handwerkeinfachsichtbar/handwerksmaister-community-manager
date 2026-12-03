---
name: live-zusammenfassung
description: Macht aus dem Transkript eines Live-Termins der Skool-Community handwerksmAIster eine Zusammenfassung mit Zeitmarken und Kartenverweisen für die Kategorie Live und Aufzeichnungen. Nutzen nach Sprechstunde, Gemeinsam einrichten oder Fahrplan-Check.
argument-hint: "[Dateiname des Transkripts in eingang/]"
allowed-tools: Read, Grep, Glob, Write
---

# Live-Zusammenfassung

Transkript: $ARGUMENTS in `eingang/`.

## Schritte

1. **Art des Termins** erkennen: Sprechstunde mit Wochenthema, Gemeinsam einrichten oder Fahrplan-Check.
2. **Themen sammeln.** Jede Frage und jede Antwort, die im Termin besprochen wurde. Ordne sie Karten-IDs zu, mit `daten/karten-index.md`.
3. **Zeitmarken.** Nur übernehmen, wenn das Transkript Zeitangaben enthält. Sonst [ZEITMARKE] als Platzhalter, nie schätzen.
4. **Datenschutz.** Keine Namen von Kunden, keine Adressen. Namen von Mitgliedern nur, wenn Anne das ausdrücklich will, sonst „ein Malerbetrieb aus Niedersachsen“ oder ähnlich, und nur, wenn das Gewerk im Transkript genannt wurde.
5. **Für die Pflege.** Fragen, die eine Karte nicht beantwortet, landen als Liste unten. Sie gehen in den Skill fragen-sortieren.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_live_<art>.md`

```
# <Art> vom <Datum>: <Thema>

## Beitrag für Live und Aufzeichnungen

<zwei Sätze, worum es ging>

Drei Dinge zum Mitnehmen
1. ...
2. ...
3. ...

Zeitmarken
- <mm:ss> <Thema> (<Karten-ID>)

Aufzeichnung: [LINK]

## Seite für Kurs 07, Ordner Aufzeichnungen

<gleiche Zeitmarken, dazu ein Satz je Abschnitt>

## Für die Kartenpflege

| Frage | Karte | Lücke |
```

Bei Gemeinsam einrichten zusätzlich ein Abschnitt **Schnittvorschlag Umsetzungsvideo** mit den Zeitmarken, an denen die Einrichtung Schritt für Schritt zu sehen ist.
