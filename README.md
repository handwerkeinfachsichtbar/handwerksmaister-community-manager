# handwerksmAIster Community Manager für Claude Code

Dieser Ordner ist ein fertiges Claude-Code-Projekt. Er enthält den Agenten **community-manager**, elf Skills für die wiederkehrenden Aufgaben in der Community und das gesamte Konzept aus den Arbeitsphasen 1 bis 4 als Wissen und Daten.

Der Agent schreibt nur Entwürfe. Veröffentlichen, Nachrichten schicken, Mitglieder einladen und entfernen machst du selbst in Skool.

## Einrichten

1. Claude Code installieren, nach der offiziellen Anleitung auf code.claude.com.
2. Den Ordner `handwerksmaister-community-manager` an einen festen Platz legen, etwa in deine Dokumente.
3. Im Terminal in den Ordner wechseln und `claude` starten. Oder den Ordner in der Claude-Desktop-App als Projekt für Claude Code öffnen.
4. Mit `/agents` prüfen, ob **community-manager** in der Liste steht.
5. `daten/stand.md` ausfüllen, also Preis, Termine und welche Welle veröffentlicht ist. Solange dort keine Welle steht, behandelt der Agent alle Karten als noch nicht online.

## So arbeitest du damit

Du kannst den Agenten direkt ansprechen oder einen Skill mit Schrägstrich aufrufen.

| Aufgabe | So rufst du es auf |
|---|---|
| Antwort auf eine Mitgliederfrage | `/antwortentwurf` und die Frage einfügen, oder Datei in `eingang/` nennen |
| Montagsbeitrag Neu und wichtig und Diese Woche | `/wochenbeitrag` |
| Zusammenfassung nach einem Live-Termin | Transkript in `eingang/` legen, dann `/live-zusammenfassung dateiname` |
| Fragen der Woche sortieren | Fragen in eine Datei kopieren, dann `/fragen-sortieren dateiname` |
| Karte des Monats vorbereiten | `/karte-des-monats` oder `/karte-des-monats M-23` |
| Fahrplan aus dem Betriebscheck | `/fahrplan` und die Antworten einfügen |
| Willkommen, Erinnerungen, Reaktivierung | `/willkommen-reaktivierung neu dateiname` |
| Zugänge CopeCart und Skool abgleichen | beide Listen in `eingang/`, dann `/zugaenge-abgleichen` |
| Monatsbericht | Formular-Export in `eingang/`, dann `/monatsbericht 2026-12 dateiname` |
| Deine Community-Woche planen | `/wochenplan` |
| Karte schreiben oder ändern | `/kartenpflege M-24 aendern Google hat die Antwortfunktion geändert` |

Für alles andere sprich den Agenten an, etwa so: „Nutze den community-manager und schreib mir einen Beitrag für Unter Kollegen, in dem ich frage, welche Karte sich die Mitglieder als Nächstes wünschen.“

Alle Ergebnisse liegen danach in `ausgang/`.

## Was wo liegt

- `CLAUDE.md` Projektregeln, liest Claude Code bei jedem Start
- `.claude/agents/community-manager.md` der Agent
- `.claude/skills/` die elf Skills
- `wissen/` das Konzept in 15 Dateien
- `daten/prozesse.json` und `daten/prozesse.csv` alle 93 Prozesse mit Karten-ID, Kartenname, Ort in Skool, Material und Bewertung
- `daten/karten-index.md` die 56 Karten nach Kurs und Ordner
- `daten/stand.md` pflegst du, damit der Agent weiß, was gerade online ist
- `daten/fragen-log.md` und `daten/karte-des-monats-log.md` pflegt der Agent
- `vorlagen/` Standardantworten, Willkommen, Reaktivierung, Beiträge, Formular
- `eingang/` und `ausgang/` für deine Arbeit mit dem Agenten

## Wenn sich etwas ändert

- Neue Termine, neuer Preis, neue Welle online: `daten/stand.md` ändern.
- Neue Regel oder neue Grenze: in die passende Datei in `wissen/` schreiben. Der Agent liest beim nächsten Mal die neue Fassung.
- Neue Karte: mit `/kartenpflege` schreiben lassen und nach deiner Freigabe in `daten/karten-index.md` ergänzen.
- Skool, Google oder Claude ändern Funktionen: `/kartenpflege` mit Anlass aufrufen. Der Agent prüft die offizielle Quelle, bevor er etwas vorschlägt.

## Datenschutz

Für den Zugangsabgleich und die Willkommensnachrichten verarbeitet Claude Namen und Mailadressen deiner Mitglieder. Kläre mit deiner Datenschutzberatung, ob das mit deinem Claude-Tarif in Ordnung ist, und prüf in deinen Claude-Einstellungen, ob deine Daten zum Training verwendet werden dürfen. Lösch Dateien mit Mitgliederdaten aus `eingang/` und `ausgang/`, sobald du sie nicht mehr brauchst. Die Datei `.gitignore` sorgt dafür, dass beide Ordner nicht in einem Git-Verlauf landen.

## Quellen zu Claude Code

- Subagents: https://code.claude.com/docs/en/sub-agents
- Skills: https://code.claude.com/docs/en/skills
