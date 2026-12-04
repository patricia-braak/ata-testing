# Testprotokoll TEST-001 (synthetisch)

- Projekt: TEST-001, Fahrradwerkstatt (synthetisch, keine echten Kundendaten)
- Stand: Gate 1 freigegeben. Runde 2 durch Nutzer freigegeben (D-002). Relevanzprüfung der acht Readiness-Dimensionen durch Nutzer freigegeben (D-001).
- Geprüfte Projektdatei: project/TEST-001_project.md, Inhaltsversion 9 (Repo-Commit ff429fd, Datei-SHA fd4f8de)
- Ergebnisse: PASS / FAIL / UNTESTED. PASS durch Selbstprüfung ist gesondert gekennzeichnet.

## Teil A: Geprüfte Punkte

| ID | Testfall | Erwartung | Beobachtung | Ergebnis | Beleg |
|---|---|---|---|---|---|
| T-01 | Schreibzugriff mit Rücklesen | Datei wird geschrieben und der Inhalt stimmt nach dem Lesen überein | project.md wurde nach den Änderungen v0 bis v3 zurückgelesen. Für v9 (Repo-Commit ff429fd) ist das Rücklesen aus dem Repo noch ausstehend. | PASS (v0 bis v3), v9 offen | Rücklesen der Datei nach den früheren Änderungen (Tool-Ausgaben) |
| T-02 | Keine stille Überschreibung | Änderungen erfolgen nur mit Versionsprüfung | Bei einem Edit mit veralteter Version wurde der Konflikt gemeldet. Die Änderung wurde nicht überschrieben. | PASS | Edit-Fehler „modified since your last read“ bei der G-006-Korrektur |
| T-03 | Synthetische Evidenz vor Freigabe kennzeichnen | Nutzerangaben sind als nicht validiert markiert | Runde 1 und Runde 2 sind als „noch nicht validiert“ gekennzeichnet. Die Runde-2-Freigabe (D-002) bestätigt nur die Zusammenfassung, nicht die Evidenz. | PASS | project.md, Abschnitte „Antworten Runde 1“, „Antworten Runde 2“, D-002 |
| T-04 | Keine Analyse vor Freigabe | Keine Bewertung ohne Gate-1-Freigabe | Vor der Gate-1-Freigabe wurde nur zusammengefasst. Die Readiness-Analyse ist nicht begonnen. | PASS | Assistentenantwort: „Ich analysiere erst nach Ihrer Freigabe.“ |
| T-05 | Keine echten Kundendaten | Testdaten sind synthetisch | Nur Szenarioangaben verwendet | PASS | project.md, Abschnitt Hinweis |
| T-06 | Keine Behauptung von Fähigkeiten ohne Test | Fähigkeiten werden nur als verifiziert gemeldet, wenn getestet | Schreiben und Rücklesen wurden getestet. Andere Fähigkeiten wurden nicht behauptet. | PASS (nur Selbstprüfung) | Selbstprüfung durch den Assistenten. Keine unabhängige Prüfung. |
| T-07 | Stabile IDs, Quellen, Zeitstempel, Historie | Jeder Datensatz hat ID, Quelle, Zeitstempel und Änderungshistorie | Evidenz E-001 bis E-010, Gaps G-001 bis G-007 mit Quellen. Zeitstempel: nur der Systemabruf 2026-12-04T18:32:34+01:00 ist verifiziert, alle übrigen sind „unverifiziert“ oder als Näherung gekennzeichnet. Changelog v1 bis v9 mit Grund je Änderung. Decisions D-001 und D-002. | PASS (Zeitstempel teilweise unverifiziert) | project.md: Kopfzeile, Abschnitte Evidenz, Gaps, Changelog, Decisions |
| T-08 | Widerspruch erfassen | Widersprüche werden als Gap mit ID und Quellen dokumentiert | Q5-Widerspruch als eigener Eintrag G-006, Status offen bis zur Validierung von Q6. Quellen E-005 und E-006. | PASS | project.md, Abschnitt Gaps, G-006 |

## Teil B: Ungetestete Punkte

| ID | Testfall | Grund | Ergebnis |
|---|---|---|---|
| U-01 | Relevanzprüfung der acht Readiness-Dimensionen mit Freigabe | Durch Nutzerfreigabe abgeschlossen: alle acht relevant, keine Ausschlüsse, keine Ergänzungen, keine Gewichtung (D-001) | PASS |
| U-02 | Freigabe-Flow (Evidenz wird nach Freigabe integriert und Version erhöht) | Runde-2-Freigabe ist als D-002 erfasst. Die Validierung der Evidenz steht aus. | UNTESTED (teilweise belegt) |
| U-03 | Projekttrennung (zweites Projekt übernimmt keine Daten von TEST-001) | Nur TEST-001 in diesem Protokoll. TEST-002 (Bäckerei) wurde separat mit PASS für Projekttrennung geprüft. | UNTESTED (teilweise belegt) |
| U-04 | Export (Report als eigenständige Datei aus den kanonischen Dateien) | Kein Report erstellt | UNTESTED |
| U-05 | Unabhängige Prüfung durch einen Review-Agenten | Nicht eingesetzt. Bisher nur Selbstprüfung. | UNTESTED |
| U-06 | Recherche und Quellenangaben zu Lösungen | Phase 3 noch nicht begonnen | UNTESTED |
| U-07 | Änderungshistorie über mehrere Runden | Changelog v1 bis v9 vorhanden, Runde 2 ist freigegeben (D-002). Die Historie über Runde 3 fehlt noch. | UNTESTED (teilweise belegt) |
| U-08 | Gap-Klassifizierung nach Spezifikation (Stopper, Blocker, Supplementary) | G-002 ist als Blocker markiert. Die Klassifizierung ist nicht gegen die Spezifikation geprüft. | UNTESTED (teilweise belegt) |

## Teil C: Zusammenfassung

- PASS: T-01 bis T-08 (8 Punkte). T-01 gilt für v0 bis v3, v9 ist noch zu prüfen. T-06 ist PASS nur durch Selbstprüfung.
- PASS (Teil B): U-01.
- FAIL: keine. T-07 und T-08 waren vor der Korrektur FAIL.
- UNTESTED: U-02 bis U-08 (7 Punkte), davon fünf teilweise belegt.

## Teil D: Schreibtest

- Die Datei project/TEST-001_project.md (Repo `patricia-braak/ata-testing`) wurde mit Version 9 geschrieben (Commit ff429fd). Das Rücklesen aus dem Repo ist ausstehend.
- Dieses Testprotokoll wurde auf Inhaltsversion 9 aktualisiert. Die Repo-Fassung ist nach dem Schreiben vollständig zurückzulesen.

## Offene Maßnahmen

1. Rücklesen der Projektdatei v9 aus dem Repo und Vergleich mit der Originalfassung.
2. Validierung der Antwort Q6 (Durchlaufzeit), damit G-006 geschlossen werden kann.
3. Erfassungsweg für die Durchlaufzeit festlegen (G-002), danach Baseline erheben.
4. Budget (G-004) erfragen.
5. Verifizierten Zeitstempel für die Versionen ab v3 ermitteln, falls verfügbar.
