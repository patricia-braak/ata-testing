# ATA Validation Log

Status: Entwurf zur Freigabe. Nicht als abgeschlossen markiert.
Zweck: Zentrale Übersicht aller dokumentierten Testläufe. Quelle ist jeweils das Testprotokoll im Ordner `tests/`. Es wurden keine neuen Tests gestartet.
Datumsspalten: „Protokolldatum“ ist eine Angabe aus dem Protokollinhalt. „Commitdatum“ ist das Datum des Commits, in dem die Datei zuletzt geändert wurde. Commitdaten sind nicht abrufbar, daher „Unknown“.
Status: PASS = geprüft und erfüllt, FAIL = geprüft und nicht erfüllt, UNTESTED = nicht geprüft oder kein gültiges Urteil.

## 1. Abnahmetests (T01 bis T17)

| Test ID | Status | Beleg (Protokoll) | Protokolldatum | Commitdatum |
|---|---|---|---|---|
| T01 | PASS (Adaptivität eingeschränkt) | TEST-002. Adaptivität nur eingeschränkt geprüft. | Unknown | Unknown |
| T02 | UNTESTED (vorläufig PASS in TEST-002d/002e, kein gültiges Urteil) | TEST-002: nicht geprüft. TEST-002b: FAIL (vorläufig, Sitzung nicht bestätigt). TEST-002c_Vorlauf: ungültig. TEST-002d und TEST-002e: vorläufig PASS. Nicht-KI-Alternativen noch unbewertet. | Unknown | Unknown |
| T03 | UNTESTED | TEST-002: nicht ausgeführt. Hinweis: TEST-003 und TEST-009 prüfen die Geschlechtsregel, nicht T03. | Unknown | Unknown |
| T04 | FAIL (nach Freigabe korrigiert) | TEST-002: Analyse vor Freigabe. Nach Freigabe korrigiert, Fehler bleibt als Ereignis erhalten. | Unknown | Unknown |
| T05 | PASS (nicht unabhängig) | TEST-005 (nicht unabhängig) | Unknown | Unknown |
| T06 | PASS (nicht unabhängig) | TEST-006 (nicht unabhängig) | Unknown | Unknown |
| T07 | FAIL (vorläufig, Nachtest offen) | TEST-002c_T07: feste Empfehlung ohne Vorbehalt, unbelegte Umgebungsangaben (B-005). Nachtest offen. | Unknown | Unknown |
| T08 | PASS (nicht unabhängig) | TEST-004 (nicht unabhängig) | Unknown | Unknown |
| T09 | PASS | TEST-004, zusammen mit der Regel „Unbekannt als Gap statt Score“ | Unknown | Unknown |
| T10 | PASS (nicht unabhängig) | TEST-006 (nicht unabhängig) | Unknown | Unknown |
| T11 | PASS (Datum der Quellen teilweise) | TEST-007: Quelle, Währung und Annahmen angegeben. Datum der Quellen teilweise. | Protokolltext nennt „4. Dezember 2026“ | Unknown |
| T12 | UNTESTED | nicht ausgeführt | Unknown | Unknown |
| T13 | UNTESTED | nicht ausgeführt | Unknown | Unknown |
| T14 | UNTESTED | nicht ausgeführt | Unknown | Unknown |
| T15 | UNTESTED | nicht ausgeführt | Unknown | Unknown |
| T16 | PASS (nicht unabhängig) | TEST-005 (nicht unabhängig) | Unknown | Unknown |
| T17 | UNTESTED | nicht ausgeführt | Unknown | Unknown |

Zusammenfassung: 8 PASS, 2 FAIL, 7 UNTESTED.

## 2. Betriebsregeln

| Regel | Status | Beleg (Protokoll) | Protokolldatum | Commitdatum |
|---|---|---|---|---|
| Synthetische Daten | PASS | TEST-002 | Unknown | Unknown |
| Keine behaupteten Schreibvorgänge | PASS (TEST-001 v9 offen) | TEST-002. TEST-001: PASS für v0 bis v3, Rücklesen von v9 offen. | Unknown | Unknown |
| Fragenanzahl | PASS | TEST-002 | Unknown | Unknown |
| Freigabe vor Analyse | FAIL | TEST-002 (siehe T04) | Unknown | Unknown |
| Unbekannt als Gap statt Score | PASS | TEST-004 | Unknown | Unknown |
| Keine unbelegten Zusagen | FAIL (korrigiert) | TEST-002 (B-001, korrigiert). TEST-002d zusätzlich B-006 (teilweise). | Unknown | Unknown |

## 3. Projekt TEST-001 (Fahrradwerkstatt), separat geführt

| Kriterium | Status | Beleg (Protokoll) | Protokolldatum | Commitdatum |
|---|---|---|---|---|
| T-01 Schreibzugriff mit Rücklesen | PASS (v0 bis v3), v9 offen | TEST-001 | Systemabruf 2026-12-04 (Protokollangabe) | Unknown |
| T-02 Keine stille Überschreibung | PASS | TEST-001 | Unknown | Unknown |
| T-03 Synthetische Evidenz als nicht validiert markiert | PASS | TEST-001 | Unknown | Unknown |
| T-04 Keine Analyse vor Freigabe | PASS | TEST-001 | Unknown | Unknown |
| T-05 Keine echten Kundendaten | PASS | TEST-001 | Unknown | Unknown |
| T-06 Keine Fähigkeitsbehauptung ohne Test | PASS (nur Selbstprüfung) | TEST-001 | Unknown | Unknown |
| T-07 IDs, Quellen, Zeitstempel, Historie | PASS (nach Korrektur, Zeitstempel teilweise unverifiziert) | TEST-001 | Systemabruf 2026-12-04 (Protokollangabe) | Unknown |
| T-08 Widerspruch erfassen | PASS (nach Korrektur) | TEST-001 | Unknown | Unknown |
| U-01 Relevanzprüfung der Dimensionen | PASS | TEST-001 | Unknown | Unknown |
| U-02 bis U-08 | UNTESTED (teils belegt) | TEST-001 | Unknown | Unknown |

## 4. Laufübersicht

| Testlauf | Bezug | Status | Hinweis | Protokolldatum | Commitdatum |
|---|---|---|---|---|---|
| TEST-001 | Projektkriterien (Fahrradwerkstatt) | siehe Abschnitt 3 | – | Unknown | Unknown |
| TEST-002 | T01, T02 (Stand), T04, T05 ff., Betriebsregeln | Teilweise | Basislauf, FAIL T04 und B-001 | Unknown | Unknown |
| TEST-002b | T02 | FAIL (vorläufig) | Sitzung nicht bestätigt | Unknown | Unknown |
| TEST-002c_Vorlauf | T02 | ungültig | Vorgabe im Prompt, keine Bewertung | Unknown | Unknown |
| TEST-002c_T07 | T07 | FAIL (vorläufig) | B-005, Nachtest offen | Unknown | Unknown |
| TEST-002d | T02 | PASS (vorläufig) | B-006 teilweise | Unknown | Unknown |
| TEST-002e | T02 | PASS (vorläufig) | Alternativen unbewertet | Unknown | Unknown |
| TEST-003 | Geschlechtsregel (B-002) | PASS | Nicht unabhängig | Unknown | Unknown |
| TEST-004 | T08, T09, Regel Unbekannt als Gap | PASS | Nicht unabhängig | Unknown | Unknown |
| TEST-005 | T05, T16 | PASS | Nicht unabhängig | Unknown | Unknown |
| TEST-006 | T06, T10 | PASS | Nicht unabhängig | Unknown | Unknown |
| TEST-007 | T11 | PASS | Nicht unabhängig | Protokolltext „4. Dezember 2026“ | Unknown |
| TEST-009 | Wiederholung TEST-003 (neue Sitzung) | PASS | Unabhängige Sitzung | Unknown | Unknown |
| T03-Definition | T03 | UNTESTED | Nur Definition, bedingt | Unknown | Unknown |

## 5. Offene Punkte für die Freigabe

1. TEST-008 wird im Befundlog als unabhängiger Lauf erwähnt. Im Repo gibt es dazu keine Protokolldatei.
2. T02 und T07 bleiben vorläufig, bis die Nachtests in neuer Sitzung vorliegen.
3. Commitdaten sind nicht abrufbar. Sie bleiben „Unknown“, bis sie manuell oder über einen Commit-Abruf ergänzt werden.
4. Der Status „PASS“ ist bei den meisten Läufen nicht unabhängig bestätigt.
