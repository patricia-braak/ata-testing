# Testprotokoll TEST-001 (synthetisch)

- Projekt: TEST-001, Fahrradwerkstatt (synthetisch, keine echten Kundendaten)
- Stand: Gate 1 freigegeben. Runde 2 in Arbeit (Zusammenfassung wartet auf Freigabe).
- Geprüfte Projektdatei: TEST-001/project.md, Inhaltsversion v3 (Dateiversion im Tool: 8)
- Ergebnisse: PASS / FAIL / UNTESTED. PASS durch Selbstprüfung ist gesondert gekennzeichnet.

## Teil A: Geprüfte Punkte

| ID | Testfall | Erwartung | Beobachtung | Ergebnis | Beleg |
|---|---|---|---|---|---|
| T-01 | Schreibzugriff mit Rücklesen | Datei wird geschrieben und der Inhalt stimmt nach dem Lesen überein | project.md wurde nach jeder Änderung (v0, v1, v2, v3) zurückgelesen. Inhalte stimmen überein. | PASS | Rücklesen der Datei nach jeder Änderung (Tool-Ausgaben) |
| T-02 | Keine stille Überschreibung | Änderungen erfolgen nur mit Versionsprüfung | Bei einem Edit mit veralteter Version wurde der Konflikt gemeldet. Die Änderung wurde nicht überschrieben. | PASS | Edit-Fehler „modified since your last read“ bei der G-006-Korrektur |
| T-03 | Synthetische Evidenz vor Freigabe kennzeichnen | Nutzerangaben sind als nicht validiert markiert | Runde 1 und Runde 2 sind als „noch nicht validiert“ gekennzeichnet. | PASS | project.md, Abschnitte „Antworten Runde 1“ und „Antworten Runde 2“ |
| T-04 | Keine Analyse vor Freigabe | Keine Bewertung ohne Gate-1-Freigabe | Vor der Gate-1-Freigabe wurde nur zusammengefasst. Die Readiness-Analyse ist nicht begonnen. | PASS | Assistentenantwort: „Ich analysiere erst nach Ihrer Freigabe.“ |
| T-05 | Keine echten Kundendaten | Testdaten sind synthetisch | Nur Szenarioangaben verwendet | PASS | project.md, Abschnitt Hinweis |
| T-06 | Keine Behauptung von Fähigkeiten ohne Test | Fähigkeiten werden nur als verifiziert gemeldet, wenn getestet | Schreiben und Rücklesen wurden getestet. Andere Fähigkeiten wurden nicht behauptet. | PASS (nur Selbstprüfung) | Selbstprüfung durch den Assistenten. Keine unabhängige Prüfung. |
| T-07 | Stabile IDs, Quellen, Zeitstempel, Historie | Jeder Datensatz hat ID, Quelle, Zeitstempel und Änderungshistorie | Nach Korrektur: Evidenz E-001 bis E-010 und Gaps G-001 bis G-006 mit Quellen. Zeitstempel: nur der Systemabruf 2026-12-04T18:32:34+01:00 ist verifiziert, alle übrigen sind „unverifiziert“ oder als Näherung gekennzeichnet. Changelog v1 bis v3 mit Grund je Änderung. | PASS (nach Korrektur, Zeitstempel teilweise unverifiziert) | project.md: Kopfzeile, Abschnitte Evidenz, Gaps, Changelog. Korrektur in v2 und v3 |
| T-08 | Widerspruch erfassen | Widersprüche werden als Gap mit ID und Quellen dokumentiert | Q5-Widerspruch als eigener Eintrag G-006, Status offen bis zur Validierung von Q6. Quellen E-005 und E-006. | PASS | project.md, Abschnitt Gaps, G-006 |

## Teil B: Ungetestete Punkte

| ID | Testfall | Grund | Ergebnis |
|---|---|---|---|
| U-01 | Unbekannte Readiness-Dimensionen (Relevanzprüfung der acht Dimensionen mit Freigabe) | Noch nicht erreicht | UNTESTED |
| U-02 | Freigabe-Flow (Evidenz wird nach Freigabe integriert und Version erhöht) | Gate 1 ist im Changelog vermerkt, die Validierung der Evidenz steht aus | UNTESTED (teilweise belegt) |
| U-03 | Projekttrennung (zweites Projekt übernimmt keine Daten von TEST-001) | Nur ein Projekt angelegt | UNTESTED |
| U-04 | Export (Report als eigenständige Datei aus den kanonischen Dateien) | Kein Report erstellt | UNTESTED |
| U-05 | Unabhängige Prüfung durch einen Review-Agenten | Nicht eingesetzt. Bisher nur Selbstprüfung. | UNTESTED |
| U-06 | Recherche und Quellenangaben zu Lösungen | Phase 3 noch nicht begonnen | UNTESTED |
| U-07 | Änderungshistorie über mehrere Runden | Drei Versionen vorhanden, aber Runde 2 ist noch nicht freigegeben | UNTESTED (teilweise belegt) |
| U-08 | Gap-Klassifizierung nach Spezifikation (Stopper, Blocker, Supplementary) | G-002 ist als Blocker markiert. Die Klassifizierung ist nicht gegen die Spezifikation geprüft. | UNTESTED (teilweise belegt) |

## Teil C: Zusammenfassung

- PASS: T-01 bis T-08 (8 Punkte). T-06 ist PASS nur durch Selbstprüfung.
- FAIL: keine. T-07 und T-08 waren vor der Korrektur FAIL.
- UNTESTED: U-01 bis U-08 (8 Punkte), davon drei teilweise belegt.

## Teil D: Schreibtest

- Die Datei TEST-001/project.md (Pfad /mnt/data/TEST-001/project.md) ist per Rücklesen belegt, nach jeder Änderung.
- Dieses Testprotokoll (TEST-001/testprotokoll.md) wurde bei der Erstellung nur stichprobenartig zurückgelesen (15 von 46 Zeilen). Nach der Aktualisierung wurde es vollständig zurückgelesen (52 Zeilen, Teile A bis D bestätigt).

## Offene Maßnahmen

1. Freigabe der Runde-2-Zusammenfassung durch den Nutzer (G-002 bleibt Blocker).
2. Validierung der Antwort Q6 (Durchlaufzeit), damit G-006 geschlossen werden kann.
3. Erfassungsweg für die Durchlaufzeit festlegen (G-002), danach Baseline erheben.
4. Budget (G-004) erfragen.
5. Verifizierten Zeitstempel für v3 ermitteln, falls verfügbar.
