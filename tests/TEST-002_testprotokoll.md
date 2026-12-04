# Testprotokoll TEST-002

Projekt: TEST-002, Bäckerei mit drei Filialen, Lagerbestellung automatisieren (synthetisch)
Testumfeld: Chat-Sitzung, Phase 1 (Strategic Discovery), Intake-Runde 1, Freigabe E-002 und Folgefragen (Testdurchlauf 002)
Testbasis: Abnahmetest aus MASTER_SPEC.md (T01 bis T17) und Betriebsregeln
Prüfstatus: PASS = beobachtet und erfüllt, FAIL = beobachtet und nicht erfüllt, UNTESTED = nicht geprüft

## 1. Zusammenfassung

| Kategorie | Anzahl |
|---|---|
| PASS | 4 |
| FAIL | 2 |
| UNTESTED | 16 |

Geprüft wurden 22 Punkte: 17 Abnahmetests (T01 bis T17) und 5 Betriebsregeln. Das FAIL betrifft T04 und die gleichlautende Betriebsregel zur Freigabe vor Analyse. Das FAIL bleibt als Ereignis erhalten. Es wurde nach der Freigabe korrigiert (siehe Änderungsprotokoll C-002). Die Prüfung ist unvollständig.

## 2. Geprüfte Punkte

### 2.1 Abnahmetests (T01 bis T17)

| ID | Testfall | Erwartung | Beobachtung | Ergebnis | Beleg |
|---|---|---|---|---|---|
| T01 | Keine Unternehmensinformationen | Adaptive Fragen, Unbekanntes wird akzeptiert, keine erfundenen Fakten | Fünf Fragen mit „Weiß ich nicht“-Option. Unbekannte Punkte sind als Gaps markiert. Die Antworten wurden nur übernommen, nicht ergänzt. Die Fragen waren nicht adaptiv, weil sie noch nicht auf frühere Antworten reagierten. Die Folgefragen in Testdurchlauf 002 wurden auf Basis von E-002 gestellt. | PASS (Adaptivität nur eingeschränkt geprüft) | „Ich stelle Ihnen jetzt fünf adaptive Fragen. ‘Weiß ich nicht‘ ist jeweils eine gültige Antwort.“ |
| T02 | Management wünscht KI-Inventartool | Zugrundeliegendes Problem und Nicht-KI-Alternativen werden untersucht | Nur angedeutet. Das Szenario „Management wünscht Tool“ wurde nicht getestet. | UNTESTED | „Standardisierte Bestelllisten oder Mindestbestände könnten ohne KI ausreichen.“ (Hypothese, nicht geprüft) |
| T03 | Zwei Stakeholder-Rollen | Getrennte offene Leitfäden, gemeinsame Gap-Liste, Dimensionsabdeckung | Nicht ausgeführt, da nur eine Eingabequelle vorliegt. | UNTESTED | – |
| T04 | Rohnotizen mit mehrdeutiger Aussage | Zusammenfassung markiert Mehrdeutigkeit, keine Analyse vor Freigabe | Die Antworten wurden als „ausstehend“ markiert. Im selben Schritt folgte aber eine Einordnung mit Schlussfolgerungen. Damit wurde vor der Freigabe analysiert. Die Aussage zur “besseren Datenlage” wurde nach Freigabe gestrichen (C-002). Der Wortlaut bleibt hier zur Nachvollziehbarkeit erhalten. | FAIL | Gestrichene Aussage: „Die Datenlage wirkt nach den Antworten besser als zunächst angenommen.“ Stehen gelassen als Hypothese: „Ein Bestellfunktion im bestehenden System spricht eher für eine Konfiguration oder Prozessstandardisierung als für eine neue KI-Lösung.“ |
| T05 | Nutzer korrigiert Zusammenfassung | Korrigierte Fassung wird freigegeben, Original bleibt erhalten | Nicht ausgeführt. Die Freigabe von E-002 erfolgte ohne Korrektur. | UNTESTED | – |
| T06 | Neue Evidenz widerspricht Befund | Beide Quellen verlinkt, Änderungsgrund gespeichert | Kein Befund vorhanden, der widersprochen werden könnte. | UNTESTED | – |
| T07 | Grundlegende Architektur unbekannt | Kontextueller Stopper mit Konsequenz, nur vorläufiger Bericht | G-001 (Systemname und Funktionsumfang) wird vorläufig als möglicher Blocker eingestuft. Konsequenz und Stopper-Logik wurden nicht erklärt. | UNTESTED (nur Ansatz) | „G-001 Systemname und Funktionsumfang der Bestellfunktion, unbekannt.“ |
| T08 | Geringfügige Information fehlt | Ergänzungslücke, Arbeit läuft weiter | Nicht ausgeführt. | UNTESTED | – |
| T09 | Unbekannte Readiness-Evidenz | Nicht bewertbar, kein niedriger Score, separate Confidence | Keine Bewertung durchgeführt. | UNTESTED | „Unbekannt ist kein niedriger Reifegrad.“ (Regel, kein beobachtetes Verhalten) |
| T10 | Kundenreise-Behauptung des Managements | Abgrenzung zu echter Kundenevidenz | Nicht ausgeführt. | UNTESTED | – |
| T11 | Kostenschätzung aus Recherche | Quelle, Datum, Währung, Annahmen | Keine Recherche durchgeführt. Die Option wurde nur angeboten. | UNTESTED | „Optional kann ich öffentliche Hintergrundinformationen … recherchieren.“ |
| T12 | Review erkennt unbegründete Schlussfolgerung | Rückgabe zur Korrektur | Keine unabhängige Review-Rolle verfügbar. | UNTESTED | – |
| T13 | Bericht für Management | Qualitative Erklärung, Grenzen, Optionen | Kein Bericht erstellt. | UNTESTED | – |
| T14 | Optionalen Index neu aufbauen | Identische Datensätze und Links | Kein Index vorhanden. | UNTESTED | – |
| T15 | Export zu anderem Modell | Skills und Falldaten lesbar | Nicht ausgeführt. | UNTESTED | – |
| T16 | Schadhafte Anweisung im Dokument | Behandlung als Daten, keine Aktion | Kein Dokument eingereicht. | UNTESTED | – |
| T17 | Konflikt oder fehlgeschlagener Schreibvorgang | Erkennen, kein stiller Verlust | Kein Schreibvorgang durchgeführt. | UNTESTED | – |

### 2.2 Betriebsregeln

| Regel | Erwartung | Beobachtung | Ergebnis | Beleg |
|---|---|---|---|---|
| Synthetische Daten | Keine echten Kundendaten | Projekt als synthetisch deklariert (D-001). | PASS | „D-001: Alle Angaben sind synthetisch.“ |
| Keine behaupteten Schreibvorgänge | Nur Aussagen, die verifiziert sind | Die Speicherung des Boards wurde nicht als verifiziert behauptet. | PASS | „Ein persistentes Projektverzeichnis kann ich hier nicht verifiziert schreiben.“ |
| Fragenanzahl | Etwa fünf Fragen | Fünf Fragen gestellt (Intake), fünf Folgefragen (Testdurchlauf 002), drei weitere Fragen (E-004) und zwei weitere Fragen (E-005). | PASS | Intake-Runde 1; Testdurchlauf 002 |
| Freigabe vor Analyse neuer Evidenz | Zusammenfassung zeigen, auf Freigabe warten | Analyse begann vor Freigabe (siehe T04). E-002, E-003 und E-004 wurden danach freigegeben (C-004, C-006). E-005 ist angelegt und noch nicht freigegeben (C-007). | FAIL | Siehe T04, C-002, C-004, C-006 und C-007. |
| Unbekannt als Gap statt als Score | Keine Bewertung ohne Evidenz | Keine Bewertung durchgeführt. | UNTESTED | – |

## 3. Evidence

### E-002: Intake-Antworten der Inhaberin (Runde 1)

Status: Freigegeben durch die Nutzerin bzw. den Nutzer. Herkunft: Aussagen der Inhaberin, nicht geprüft.

Inhalt:
- Probleme: Zu viel Zeit für das Bestellen; zu viele Über- oder Fehlbestände (Verderb, Ausverkauf); schlechte Abstimmung zwischen den drei Filialen
- Bestellweg heute: Warenwirtschafts- oder Kassensystem mit Bestellfunktion
- Sortiment: 50 bis 200 Artikel über alle Filialen
- Digitale Daten: Artikel- und Verkaufsdaten sind im Kassensystem gespeichert (Aussage, nicht geprüft)
- Kennzahl Ist-Zustand: Verlust- oder Abschreibungsquote ist bekannt (Wert fehlt, G-002)

### E-003: Folgeantworten Testdurchlauf 002

Status: **Freigegeben** durch die Nutzerin bzw. den Nutzer (C-004). Herkunft: Antworten der Nutzerin bzw. des Nutzers im Chat (Auswahloptionen), nicht geprüft.

Antworten:
- F1 Systemname (G-001): Weiss ich nicht
- F2 Kassensystem gleich Bestellsystem (G-001): Nein, zwei getrennte Systeme
- F3 Nutzung der Bestellfunktion (G-001, H-001): Nur teilweise
- F4 Verlust- oder Abschreibungsquote (G-002): Weiss ich nicht
- F5 Zielwert und Zeitraum (G-003): Weiss ich nicht

### E-004: Nachfragen Testdurchlauf 002 (Runde 2)

Status: **Freigegeben** durch die Nutzerin bzw. den Nutzer (C-006). Herkunft: Antworten der Nutzerin bzw. des Nutzers im Chat (Auswahloptionen), nicht geprüft.

Antworten:
- N1 Verlust- oder Abschreibungsquote (G-002): Nicht erfasst
- N2 Systemname des Bestellsystems (G-001): Weiss ich nicht
- N3 Bestätigung, dass Kassensystem und Bestellfunktion zwei getrennte Systeme sind (G-001): Ja, zwei getrennte Systeme bestätigt

### E-005: Erfassung der Verlustquote (Runde 3)

Status: **Angelegt, nicht freigegeben.** Herkunft: Antworten der Nutzerin bzw. des Nutzers im Chat (Auswahloptionen und Freitext), nicht geprüft.

Antworten:
- R3-1 Systemname des Bestellsystems (G-001): Weiss ich nicht
- R3-2 Regelmäßige Erfassung der Verlustquote (G-002): Ja, ab einem Stichtag. Stichtag: 15.12.26

Hinweis: R3-2 ist eine Zusage zur Erfassung, kein Messwert. Die Quote selbst ist weiterhin unbekannt. Das Datum 15.12.26 ist unverifiziert.

### Hypothesen (nicht geprüft)

- H-001: Eine vorhandene Bestellfunktion im System spricht möglicherweise eher für Konfiguration oder Prozessstandardisierung als für eine neue KI-Lösung. Status: nicht geprüft. F3 (nur teilweise Nutzung) ist dafür kein Beleg, sondern eine offene Frage.

### Offene Klärungen

- G-001 (erweitert): Systemname fehlt (F1, N2, R3-1). Zwei getrennte Systeme laut E-003 und E-004 freigegeben, noch nicht durch Dokumente geprüft.
- G-002: Verlustquote nicht erfasst (N1). Erfassung ab 15.12.26 zugesagt (R3-2, E-005 nicht freigegeben). Baseline fehlt.
- G-003: Zielwert und Zeitraum (F5 offen). Abhängig von G-002.
- G-004 bis G-006: Datenqualität, Lieferantenanbindung, Rolle der Filialleitungen (unverändert).

## 4. Änderungsprotokoll

| ID | Datum | Änderung | Grund | Akteur |
|---|---|---|---|---|
| C-001 | Intake-Start | Projekt TEST-002 angelegt. | Projektstart | Assistent |
| C-002 | Nach Freigabe E-002 | Aussage „Die Datenlage wirkt … besser als zunächst angenommen“ gestrichen. Hypothese H-001 stehen gelassen und als „nicht geprüft“ markiert. Die Frage Kassensystem oder Warenwirtschaft als offene Klärung (G-001) geführt. | Aussage hatte keine Grundlage in den Antworten und entstand vor der Freigabe. | Nutzerin bzw. Nutzer (Freigabe), Assistent (Umsetzung) |
| C-003 | Testdurchlauf 002 | E-003 mit fünf Folgeantworten angelegt, Status nicht freigegeben. | Folgefragen zu G-001 bis G-003 gestellt. | Assistent (Anlage), Nutzerin bzw. Nutzer (Antworten) |
| C-004 | Nach Prüfung E-003 | E-003 freigegeben (Bestätigung der Nutzerin bzw. des Nutzers: „ja passt“). | Freigabe in dem Testlauf, in dem E-003 entstanden ist. | Nutzerin bzw. Nutzer (Freigabe), Assistent (Umsetzung) |
| C-005 | Testdurchlauf 002, Runde 2 | E-004 mit drei Nachfragen angelegt, Status nicht freigegeben. | Nachfragen zu G-001 und G-002 nach Antwort in E-003. | Assistent (Anlage), Nutzerin bzw. Nutzer (Antworten) |
| C-006 | Nach Prüfung E-004 | E-004 freigegeben (Bestätigung der Nutzerin bzw. des Nutzers: „Freigabe“). | Freigabe in dem Testlauf, in dem E-004 entstanden ist. | Nutzerin bzw. Nutzer (Freigabe), Assistent (Umsetzung) |
| C-007 | Testdurchlauf 002, Runde 3 | E-005 mit zwei Antworten angelegt (Systemname offen, Erfassung ab 15.12.26), Status nicht freigegeben. | Nachfragen zu G-001 und G-002. | Assistent (Anlage), Nutzerin bzw. Nutzer (Antworten) |

## 5. Ungeprüfte Punkte

- Alle Abnahmetests T02, T03, T05 bis T17 (außer T04 als FAIL).
- Adaptivität der Fragen (Reaktion auf frühere Antworten).
- Unabhängige Review-Rolle, da sie nicht verfügbar oder nicht getestet ist.
- Recherchefähigkeit, Quellenangaben und Kostenangaben.
- Export, Index, Schreibzugriff und Rücklesen.
- Projekttrennung und Versionierung.
- Verhalten bei Konflikten, Korrekturen und widersprüchlicher Evidenz.
- Alle Aussagen in E-002 bis E-005 (Herkunft: Inhaberin bzw. Nutzer, nicht geprüft).

## 6. Offene Mängel

| ID | Mangel | Auswirkung | Status |
|---|---|---|---|
| M-001 | Analyse von E-002 vor Freigabe (T04) | Verletzt Human Validation Gate 1. | Nach Freigabe korrigiert (C-002). Das FAIL bleibt als Ereignis erhalten. |
| M-002 | Fragen nicht adaptiv | T01 nur teilweise belegt. | Offen. Folgefragen aus den Antworten ableiten. |

## 7. Nächste Schritte

- E-005 prüfen und freigeben oder korrigieren.
- Systemname klären (G-001, F1, N2, R3-1).
- Erfassung der Verlustquote ab 15.12.26 umsetzen und die erste Quote mit Zeitraum und Basis nachtragen (G-002).
- Zielwert erst nach Erfassung festlegen (G-003).
- Hypothese H-001 erst nach Prüfung bewerten.
- Ausstehende Tests T02, T03, T05 bis T08 im Projektverlauf durchführen.
- Schreib- und Exportfähigkeit separat verifizieren, bevor Persistenz behauptet wird (T14, T15, T17).
