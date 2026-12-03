---
name: antwortentwurf
description: Schreibt Antwortentwürfe auf Mitgliederfragen aus der Skool-Community handwerksmAIster, mit passender Karten-ID, Supportstufe und Stil von Anne. Nutzen, wenn Anne eine oder mehrere Fragen einfügt oder in eingang/ ablegt.
argument-hint: "[Frage als Text oder Dateiname in eingang/]"
allowed-tools: Read, Grep, Glob, Write
---

# Antwortentwurf

Eingabe: $ARGUMENTS. Ist das ein Dateiname, lies die Datei in `eingang/`. Mehrere Fragen bearbeitest du nacheinander in einer Ausgabedatei.

## Schritte

1. **Frage verstehen.** Worum geht es, welche Karten-ID nennt das Mitglied, was hat es schon versucht? Enthält die Frage Namen, Adressen, Telefonnummern oder Bildschirmfotos mit Kundendaten, übernimm nichts davon und nutze Standardantwort 4.
2. **Stand prüfen.** Lies `daten/stand.md`. Verweise nur auf Karten, die veröffentlicht sind. Ist die passende Karte noch nicht online, sag das ehrlich und nenne die Welle.
3. **Karte finden.** Suche in `daten/karten-index.md` und in `daten/prozesse.json` nach Stichworten aus der Frage. Prüfe `ort_in_skool`, `kontrolle_mensch`, `datenschutz` und `datenschutz_hinweis` der Karte. Schau in `daten/fragen-log.md`, ob die Frage schon bekannt ist.
4. **Einordnen** nach `wissen/05-betreuung-und-grenzen.md`.
   - Bekannt und in der Karte beantwortet: Stufe 1, Link mit Abschnitt.
   - Lücke in der Karte: Antwort plus Vermerk für den Skill kartenpflege.
   - Bildschirm nötig oder zweimal nicht gelöst: Einladung in die Sprechstunde.
   - Außerhalb der Leistung: freundlich abgrenzen, **FÜR ANNE** markieren.
5. **Antwort schreiben.** Drei bis sechs Sätze, du-Form, Stil nach `wissen/13-stil.md`. Passt eine Standardantwort aus `vorlagen/standardantworten.md`, nimm sie als Grundlage und mach sie konkret. Ende mit einem klaren nächsten Schritt.
6. **Prüfen.** Gehe den Qualitätscheck aus der Agentenbeschreibung durch. Keine Rechtsauskunft, auch nicht indirekt. Rechtliche Hinweise nur so, wie sie in der Karte stehen.

## Ausgabe

Datei `ausgang/JJJJ-MM-TT_antwort_<karten-id-oder-stichwort>.md`

```
# Antwort auf: <Frage in einem Satz, ohne Namen>

Einordnung: Stufe <0 bis 2 oder außerhalb>, Karte <ID Name>, <bekannt | Lücke | neu>
<FÜR ANNE: ein Satz, nur wenn nötig>

## Entwurf

<Antworttext>

## Für die Kartenpflege

<nur bei Lücke: welche Karte, welcher Abschnitt, was fehlt>
```

Gib im Chat nur die Einordnung und den Entwurf aus, damit Anne direkt kopieren kann.
