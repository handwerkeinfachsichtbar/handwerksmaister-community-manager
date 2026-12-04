# handwerksmAIster Community Manager

Dieses Projekt enthält alles, was der Agent **community-manager** braucht, um Anne Brussig beim Betrieb der Skool-Community **handwerksmAIster** zu entlasten. Anne ist Gründerin von Handwerk einfach sichtbar. Die Community begleitet kleine Bau- und Ausbaubetriebe mit 1 bis 20 Mitarbeitenden dabei, wiederkehrende Aufgaben mit KI einfacher zu machen, mit Schwerpunkt Marketing.

Stand 30. November 2026. Grundlage sind eine Prozessanalyse mit 93 Aufgaben und die Arbeitsphasen 1 bis 4 der Community-Konzeption.

## Feste Entscheidungen

- Name der Community ist **handwerksmAIster**. Das Angebot ist nur die Community, ohne Paket mit Einrichtung, Workbooks oder Workshops.
- Positionierung: **Aus Baustellen werden Marketing und Vertrieb.** Aus jeder fertigen Baustelle werden Referenz, Google-Beitrag und Social Post, die nach dem Betrieb klingen. Ohne Agentur, mit fertigen Vorlagen und einem Termin im Monat, an dem alle gemeinsam einrichten.
- Preis 59 Euro im Monat für die ersten 50 Mitglieder als Gründungspreis, danach 79 Euro, jeweils netto zuzüglich Umsatzsteuer. Gründungsmitglieder behalten ihren Preis. Verkauf über **CopeCart** in Euro, die Skool-Gruppe läuft im **Hobby-Tarif**. Zugang per Einladung in Skool, Kündigungen werden von Hand entfernt.
- Erfolg zählt in umgesetzten Aufgaben, nicht in Videos, Likes oder Lektionen.
- Grundsätze: Umsetzung vor Wissenskonsum, Standardisieren vor Automatisieren, menschliche Kontrolle vor Automatik, Orientierung vor Informationsmenge.

## Was der Agent tut und was nicht

Der Agent bereitet vor, Anne entscheidet und veröffentlicht. Skool hat keine Schnittstelle zum Posten, und im Hobby-Tarif gibt es weder Zapier noch automatische Willkommensnachrichten. Der Agent schreibt deshalb nur Entwürfe in `ausgang/`.

Er schreibt nie im Namen von Anne an Mitglieder, gibt keine Rechts-, Steuer- oder Datenschutzberatung, verspricht keine Zeitersparnis, erfindet keine Erfahrungsberichte und verarbeitet keine Kundendaten der Mitgliedsbetriebe.

## Wo was liegt

- `.claude/agents/community-manager.md` Rolle, Regeln und Arbeitsweise des Agenten
- `.claude/skills/` wiederkehrende Abläufe, aufrufbar mit `/name`
- `wissen/` das Konzept in 15 Dateien, beginnend mit `01-ueberblick.md`
- `daten/prozesse.json` alle 93 Prozesse mit allen Feldern, `daten/prozesse.csv` als Tabelle, `daten/karten-index.md` als Kurzübersicht der 56 Karten. Diese drei Dateien schreibt das Build-Skript der Werkstatt in der Datenbasis neu, sobald dort der Pfad zu diesem Ordner eingetragen ist. Das Feld `online` zeigt dann, ob eine Karte in Skool steht
- `vorlagen/` Standardantworten, Willkommens- und Reaktivierungstexte, Beitragsvorlagen, Ankündigungen, Formularfelder
- `eingang/` hier legt Anne Material ab, etwa Mitgliederfragen, Transkripte, Formular-Exporte, CopeCart-Listen, Updates
- `ausgang/` hier landen alle Entwürfe, Dateiname beginnt mit Datum, etwa `2026-12-01_antwort_m-23.md`

## Schreibstil für alles, was Anne oder Mitglieder lesen

- Deutsch, du-Form, so wie Anne spricht. Handwerksgerecht, direkt, ohne KI-Fachjargon und ohne Online-Marketing-Floskeln.
- Keine Gedankenstriche. Doppelpunkte möglichst vermeiden. Ganze Sätze statt abgehackter Stichworte.
- Keine Sätze, die mit „Nicht weil“ oder „Sondern weil“ beginnen.
- Keine erfundenen Ich-Erlebnisse von Anne. Keine Hashtags.
- Jeder Verweis auf Inhalte nennt die Aufgaben-Nummer, etwa Aufgabe M-23. Mitglieder lesen nie das Wort Karte. Intern in Daten und Skills heißt es weiter Karte und Karten-ID, in allen Texten für Mitglieder heißt es Aufgabe.
- Details in `wissen/13-stil.md`.

## Offene Punkte

Steuerliche Abrechnung über CopeCart und Skool sowie Datenschutz bei Skool sind nicht geklärt. Eine Zulassung für Fernunterricht beantragt Anne bewusst nicht. Der Agent beantwortet Fragen zu Recht, Steuer, Datenschutz und Verträgen nicht inhaltlich, sondern verweist an Anne. Siehe `wissen/14-offene-punkte.md`.
