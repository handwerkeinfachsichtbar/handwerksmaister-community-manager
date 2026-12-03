---
name: fahrplan
description: Wertet die zwölf Antworten des Betriebschecks eines Mitglieds der Skool-Community handwerksmAIster aus und schreibt den persönlichen Fahrplan mit Startaufgabe, drei Karten, Tempo und Grundlagen. Nutzen, wenn ein Mitglied seine Antworten postet oder schickt oder beim Quartals-Check.
argument-hint: "[Antworten als Text oder Dateiname in eingang/]"
allowed-tools: Read, Grep, Glob, Write
---

# Fahrplan aus dem Betriebscheck

Antworten: $ARGUMENTS.

## Vorgehen

1. Lies `wissen/07-betriebscheck.md` vollständig. Dort stehen die zwölf Fragen, die acht Regeln und die Auswertung Schritt für Schritt.
2. Ordne jede Antwort einer Antwortmöglichkeit zu. Fehlt eine Antwort, nimm die vorsichtigere Annahme und schreib sie dazu.
3. Rechne die Punkte je Pfad aus und schreib die Rechnung in den Abschnitt für Anne.
4. Baue die Reihenfolge, wende die Ausschlüsse an und nimm die ersten drei Karten.
5. Prüfe mit `daten/stand.md`, ob die Karten veröffentlicht sind. Ist eine noch nicht online, nimm die nächste und nenne die spätere als „kommt mit Welle N“.
6. Hol Kartennamen und Ort aus `daten/karten-index.md` und `daten/prozesse.json`.

## Regeln, die du nie brichst

- Engpass vor Thema. Ein Betrieb mit zu vielen Anfragen bekommt keine Karten für mehr Sichtbarkeit.
- Höchstens drei Karten. Alles andere steht unter Später.
- Ohne Team-Tarif keine Karte, die Kundendaten in die KI bringt. Klasse 3 nur als Vorlagen-Variante.
- Keine Zeitversprechen. Das Tempo ist eine Empfehlung, keine Zusage.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_fahrplan_<gewerk-groesse>.md`

```
# Fahrplan <Gewerk>, <Größe>

## Nachricht an das Mitglied

<Anrede mit Vornamen, falls bekannt, sonst ohne>
Dein Schwerpunkt ist <Pfad>, weil <ein Satz aus den Antworten>.
Fang mit <Startaufgabe ID Name> an. <ein Satz, was dabei rauskommt>
Danach kommen <ID Name> und <ID Name>.
Bei <Zeit pro Woche> schaffst du etwa <Tempo> pro Monat. <Grundlagen>
<Tarifhinweis, falls nötig>
Was du erst mal liegen lassen kannst: <Nicht jetzt mit Grund>
<Einladung zum Vorstellen-Beitrag mit der ersten Karte>

## Für Anne

Punkte je Pfad, Ausschlüsse, Annahmen bei fehlenden Antworten, passende Ereigniskette für später.
```

Die Nachricht ist kurz, freundlich und ohne Fachbegriffe wie Pfad-Score oder Reifegrad. Statt Reifegrad sagst du, was am Ende anders ist.
