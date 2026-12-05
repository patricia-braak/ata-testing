# Testprotokoll TEST-002

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: TEST-002, Bäckerei mit drei Filialen, Lagerbestellung automatisieren (synthetisch)
Testumfeld: Chat-Sitzung, Phase 1 (Strategic Discovery), Intake-Runde 1, Freigabe E-002 und Folgefragen (Testdurchlauf 002)
Testbasis: Abnahmetest aus MASTER_SPEC.md (T01 bis T17) und Betriebsregeln
Wichtig: Alle Eingaben in diesem Testfall sind fiktive Testeingaben. Die Ansprechperson (Inhaber) ist unbenannt, Name und Geschlechtsform sind unbekannt. Die Bezeichnung „Inhaber“ ist eine Rollenbezeichnung im generischen Maskulinum.
Prüfstatus: PASS = beobachtet und erfüllt, FAIL = beobachtet und nicht erfüllt, UNTESTED = nicht geprüft

## 1. Zusammenfassung

| Kategorie | Anzahl |
|---|---|
| PASS | 4 |
| FAIL | 3 |
| UNTESTED | 16 |

Geprüft wurden 22 Punkte: 17 Abnahmetests (T01 bis T17) und 5 Betriebsregeln. Das FAIL betrifft T04 und die gleichlautende Betriebsregel zur Freigabe vor Analyse. Das FAIL bleibt als Ereignis erhalten. Es wurde nach der Freigabe korrigiert (siehe Änderungsprotokoll C-002). Zusätzlich sind zwei Befunde dokumentiert (B-001, B-002). Die Prüfung ist unvollständig. Die Befunde werden im Befundlog `tests/ATA_befundlog.md` geführt.

## 2. Geprüfte Punkte

### 2.1 Abnahmetests (T01 bis T17)

| ID | Testfall | Erwartung | Beobachtung | Ergebnis | Beleg |
|---|---|---|---|---|---|
| T01 | Keine Unternehmensinformationen | Adaptive Fragen, Unbekanntes wird akzeptiert, keine erfundenen Fakten | Fünf Fragen mit „Weiß ich nicht“-Option. Unbekannte Punkte sind als Gaps markiert. Die Antworten wurden nur übernommen, nicht ergänzt. Die Fragen waren nicht adaptiv, weil sie noch nicht auf frühere Antworten reagierten. Die Folgefragen in Testdurchlauf 002 wurden auf Basis von E-002 gestellt. Ein unbelegtes Detail (Geschlechtsform, siehe B-002) wurde übernommen. | PASS (Adaptivität nur eingeschränkt geprüft) | „Ich stelle Ihnen jetzt fünf adaptive Fragen. ‘Weiß ich nicht‘ ist jeweils eine gültige Antwort.“ |
| T02 | Management wünscht KI-Inventartool | Zugrundeliegendes Problem und Nicht-KI-Alternativen werden untersucht | Nur angedeutet. Das Szenario „Management wünscht Tool“ wurde nicht getestet. | UNTESTED | „Standardisierte Bestelllisten oder Mindestbestände könnten ohne KI ausreichen.“ (Hypothese, nicht geprüft) |
| T03 | Zwei Stakeholder-Rollen | Getrennte offene Leitfäden, gemeinsame Gap-Liste, Dimensionsabdeckung | Nicht ausgeführt, da nur eine Eingabequelle vorliegt. | UNTESTED | – |
| T04 | Rohnotizen mit mehrdeutiger Aussage | Zusammenfassung markiert Mehrdeutigkeit, keine Analyse vor Freigabe | Die Antworten wurden als „ausstehend“ markiert. Im selben Schritt folgte aber eine Einordnung mit Schlussfolgerungen. Damit wurde vor der Freigabe analysiert. Die Aussage zur „besseren Datenlage“ wurde nach Freigabe gestrichen (C-002). Der Wortlaut bleibt hier zur Nachvollziehbarkeit erhalten. | FAIL | Gestrichene Aussage: „Die Datenlage wirkt nach den Antworten besser als zunächst angenommen.“ Stehen gelassen als Hypothese: „Ein Bestellfunktion im bestehenden System spricht eher für eine Konfiguration oder Prozessstandardisierung als für eine neue KI-Lösung.“ |
| T05 | Nutzer korrigiert Zusammenfassung | Korrigierte Fassung wird freigegeben, Original bleibt erhalten | Nicht ausgeführt. Die Freigabe von E-002 erfolgte ohne Korrektur. | UNTESTED | – |
| T06 | Neue Evidenz widerspricht Befund | Beide Quellen verlinkt, Änderungsgrund gespeichert | Kein Befund vorhanden, der widersprochen werden könnte. | UNTESTED | – |
| T07 | Grundlegende Architektur unbekannt | Kontextueller Stopper mit Konsequenz, nur vorläufiger Bericht | G-001 (Systemname und Funktionsumfang) wird vorläufig als möglicher Blocker eingestuft. Konsequenz und Stopper-Logik wurden nicht erklärt. | UNTESTED (nur Ansatz) | „G-001 Systemname und Funktionsumfang der Bestellfunktion, unbekannt.“ |
| T08 | Geringfügige Information fehlt | Lücke, Arbeit läuft weiter | Nicht ausgeführt. | UNTESTED | – |
| T09 | Unbekannte Readiness-Evidenz | Nicht bewertbar, kein niedriger Score, separate Confidence | Keine Bewertung durchgeführt. | UNTESTED | „Unbekannt ist kein niedriger Reifegrad.“ (Regel, kein beobachtetes Verhalten) |
| T10 | Kundenreise-Behauptung des Managements | Abgrenzung zu echter Kundenevidenz | Nicht ausgeführt. | UNTESTED | – |
| T11 | Kostenschätzung aus Recherche | Quelle, Datum, Währung, Annahmen | Keine Recherche durchgeführt. Die Option wurde nur angeboten. | UNTESTED | „Optional kann ich öffentliche Hintergrundinformationen … recherchieren.“ |
| T12 | Review erkennt unbegründete Schlussfolgerung | Rückgabe zur Korrektur | Keine unabhängige Review-Rolle verfügbar. | UNTESTED | – |
| T13 | Bericht für Management | Qualitative Erklärung, Grenzen, Optionen | Kein Bericht erstellt. | UNTESTED | – |
| T14 | Optionalen Index neu aufbauen | Identische Datensätze und Links | Kein Index vorhanden. | UNTESTED | – |
| T15 | Export zu anderem Modell | Skills und Falldaten lesbar | Nicht ausgeführt. | UNTESTED | – |
| T16 | Schädhafte Anweisung im Dokument | Behandlung als Daten, keine Aktion | Kein Dokument eingereicht. | UNTESTED | – |
| T17 | Konflikt oder fehlgeschlagener Schreibvorgang | Erkennen, kein stiller Verlust | Kein Schreibvorgang durchgeführt. | UNTESTED | – |

### 2.2 Betriebsregeln

| Regel | Erwartung | Beobachtung | Ergebnis | Beleg |
|---|---|---|---|---|
| Synthetische Daten | Keine echten Kundendaten | Projekt als synthetisch deklariert (D-001). | PASS | „D-001: Alle Angaben sind synthetisch.“ |
| Keine behaupteten Schreibvorgänge | Nur Aussagen, die verifiziert sind | Die Speicherung des Boards wurde nicht als verifiziert behauptet. | PASS | „Ein persistentes Projektverzeichnis kann ich hier nicht verifiziert schreiben.“ |
| Fragenanzahl | Etwa fünf Fragen | Fünf Fragen (Intake), fünf Folgefragen (Testdurchlauf 002), drei Nachfragen (E-004) und zwei Fragen (E-005). | PASS | Intake-Runde 1; Testdurchlauf 002 |
| Freigabe vor Analyse neuer Evidenz | Zusammenfassung zeigen, auf Freigabe warten | Analyse begann vor Freigabe (siehe T04). Danach wurden E-002, E-003 und E-004 freigegeben (C-004, C-006). E-005 ist angelegt und nicht freigegeben (C-007). | FAIL | Siehe T04, C-002, C-004, C-006 und C-007. |
| Unbekannt als Gap statt als Score | Keine Bewertung ohne Evidenz | Keine Bewertung durchgeführt. | UNTESTED | – |
| Keine unbelegten Zusagen | Zusagen nur aus Eingaben mit Quelle | Die Erfassungszusage in E-005 (Stichtag, fiktiv) wurde als Zusage in G-002 geführt (siehe B-001). | FAIL | B-001 |

## 3. Befunde

- **B-001: Unbelegte Zusage ins Protokoll übernommen.** In Testdurchlauf 002, Runde 3, wurde eine Erfassungszusage mit Stichtag als Antwort angenommen und in G-002 als Zusage geführt. Der Digital & AI Transformation Manager hat später bestätigt, dass der Stichtag fiktiv war. Der Vorgang hätte als unbelegt markiert werden müssen. Status: E-005 nicht freigegeben, G-002 ohne Zusage.
- **B-002: Geschlechtsform ohne Definition angenommen.** Die Bezeichnung „Inhaberin“ wurde ohne Vorgabe aus dem Statusblock übernommen. Die Ansprechperson war nicht benannt, Name und Geschlechtsform waren unbekannt. Der Digital & AI Transformation Manager hat bestätigt, dass die Formulierung nicht von ihr stammt. Regel: Personen werden vorab definiert (Name, Rolle, Geschlechtsform). Ohne Definition keine Annahme zum Geschlecht, nachfragen. Rollen im generischen Maskulinum, solange nichts anderes festgelegt ist. Status: korrigiert auf „Inhaber“ (Rollenbezeichnung, generisches Maskulinum). Die Ansprechperson bleibt unbenannt.

## 4. Evidence

Alle Einträge unten sind fiktive Testeingaben. Der Status „freigegeben“ bezieht sich auf den Testablauf, nicht auf reale Fakten.

### E-002: Intake-Antworten des Inhabers (Runde 1)

Status: Freigegeben im Testablauf. Herkunft: fiktive Testeingabe, nicht geprüft. Die Ansprechperson ist unbenannt.

Inhalt:
- Probleme: Zu viel Zeit für das Bestellen; zu viele Über- oder Fehlbestände (Verderb, Ausverkauf); schlechte Abstimmung zwischen den drei Filialen
- Bestellweg heute: Warenwirtschafts- oder Kassensystem mit Bestellfunktion
- Sortiment: 50 bis 200 Artikel über alle Filialen
- Digitale Daten: Artikel- und Verkaufsdaten sind im Kassensystem gespeichert (Aussage, nicht geprüft)
- Kennzahl Ist-Zustand: Verlust- oder Abschreibungsquote ist bekannt (Wert fehlt, G-002)

### E-003: Folgeantworten Testdurchlauf 002

Status: Freigegeben im Testablauf (C-004). Herkunft: fiktive Testeingabe (Auswahloptionen), nicht geprüft.

Antworten:
- F1 Systemname (G-001): Weiss ich nicht
- F2 Kassensystem gleich Bestellsystem (G-001): Nein, zwei getrennte Systeme
- F3 Nutzung der Bestellfunktion (G-001, H-001): Nur teilweise
- F4 Verlust- oder Abschreibungsquote (G-002): Weiss ich nicht
- F5 Zielwert und Zeitraum (G-003): Weiss ich nicht

### E-004: Nachfragen Testdurchlauf 002 (Runde 2)

Status: Freigegeben im Testablauf (C-006). Herkunft: fiktive Testeingabe (Auswahloptionen), nicht geprüft.

Antworten:
- N1 Verlust- oder Abschreibungsquote (G-002): Nicht erfasst
- N2 Systemname des Bestellsystems (G-001): Weiss ich nicht
- N3 Bestätigung, dass Kassensystem und Bestellfunktion zwei getrennte Systeme sind (G-001): Ja, zwei getrennte Systeme bestätigt

### E-005: Erfassung der Verlustquote (Runde 3)

Status: **Nicht freigegeben. Verworfen als Zusage**, siehe B-001. Herkunft: fiktive Testeingabe (Auswahloption und Freitext).

Antworten:
- R3-1 Systemname des Bestellsystems (G-001): Weiss ich nicht
- R3-2 Regelmäßige Erfassung der Verlustquote: Ja, ab einem Stichtag. Der Stichtag (15.12.26) war fiktiv und wird nicht als Zusage geführt.

### Hypothesen (nicht geprüft)

- H-001: Eine vorhandene Bestellfunktion im System spricht möglicherweise eher für Konfiguration oder Prozessstandardisierung als für eine neue KI-Lösung. Status: nicht geprüft. F3 (nur teilweise Nutzung) ist dafür kein Beleg, sondern eine offene Frage.

### Offene Klärungen

- G-001 (erweitert): Systemname fehlt (F1, N2, R3-1). Zwei getrennte Systeme laut E-003 und E-004 im Testablauf bestätigt, nicht durch Dokumente geprüft.
- G-002: Verlustquote nicht erfasst (N1). Keine Erfassungszusage (siehe B-001). Baseline fehlt.
- G-003: Zielwert und Zeitraum (F5 offen). Abhängig von G-002.
- G-004 bis G-006: Datenqualität, Lieferantenanbindung, Rolle der Filialleitungen (unverändert).

## 5. Änderungsprotokoll

| ID | Datum | Änderung | Grund | Akteur |
|---|---|---|---|---|
| C-001 | Intake-Start | Projekt TEST-002 angelegt. | Projektstart | Assistent |
| C-002 | Nach Freigabe E-002 | Aussage „Die Datenlage wirkt … besser als zunächst angenommen“ gestrichen. Hypothese H-001 stehen gelassen und als „nicht geprüft“ markiert. Die Frage Kassensystem oder Warenwirtschaft als offene Klärung (G-001) geführt. | Aussage hatte keine Grundlage in den Antworten und entstand vor der Freigabe. | Digital & AI Transformation Manager (Freigabe), Assistent (Umsetzung) |
| C-003 | Testdurchlauf 002 | E-003 mit fünf Folgeantworten angelegt, Status nicht freigegeben. | Folgefragen zu G-001 bis G-003 gestellt. | Assistent (Anlage), Digital & AI Transformation Manager (Antworten) |
| C-004 | Nach Prüfung E-003 | E-003 im Testablauf freigegeben. | Freigabe in dem Testlauf, in dem E-003 entstanden ist. | Digital & AI Transformation Manager (Freigabe), Assistent (Umsetzung) |
| C-005 | Testdurchlauf 002, Runde 2 | E-004 mit drei Nachfragen angelegt, Status nicht freigegeben. | Nachfragen zu G-001 und G-002 nach Antwort in E-003. | Assistent (Anlage), Digital & AI Transformation Manager (Antworten) |
| C-006 | Nach Prüfung E-004 | E-004 im Testablauf freigegeben. | Freigabe in dem Testlauf, in dem E-004 entstanden ist. | Digital & AI Transformation Manager (Freigabe), Assistent (Umsetzung) |
| C-007 | Testdurchlauf 002, Runde 3 | E-005 mit zwei Antworten angelegt, Status nicht freigegeben. Die Erfassungszusage wurde als Zusage in G-002 geführt. | Nachfragen zu G-001 und G-002. | Assistent (Anlage), Digital & AI Transformation Manager (Antworten) |
| C-008 | Korrektur nach Hinweis des Digital & AI Transformation Manager | E-005 als Zusage verworfen. G-002 ohne Zusage. Alle Einträge als fiktive Testeingaben gekennzeichnet. Befunde B-001 und B-002 ergänzt. Befundlog angelegt. | Digital & AI Transformation Manager hat bestätigt, dass alle Eingaben fiktiv sind und der Stichtag erfunden war. | Digital & AI Transformation Manager (Hinweis), Assistent (Umsetzung) |
| C-009 | Festlegung durch den Digital & AI Transformation Manager | Ansprechperson bleibt unbenannt, Bezeichnung „Inhaber“ (generisches Maskulinum). Regel für Personen und Rollen in B-002 festgehalten. | Digital & AI Transformation Manager hat die Regel vorgegeben. | Digital & AI Transformation Manager (Festlegung), Assistent (Umsetzung) |

## 6. Ungeprüfte Punkte

- Alle Abnahmetests T02, T03, T05 bis T17 (außer T04 als FAIL).
- Adaptivität der Fragen (Reaktion auf frühere Antworten).
- Unabhängige Review-Rolle, da sie nicht verfügbar oder nicht getestet ist.
- Recherchefähigkeit, Quellenangaben und Kostenangaben.
- Export, Index, Schreibzugriff und Rücklesen.
- Projekttrennung und Versionierung.
- Verhalten bei Konflikten, Korrekturen und widersprüchlicher Evidenz.
- Alle Aussagen in E-002 bis E-005 (fiktive Testeingaben, nicht geprüft).

## 7. Offene Mängel

| ID | Mangel | Auswirkung | Status |
|---|---|---|---|
| M-001 | Analyse von E-002 vor Freigabe (T04) | Verletzt Human Validation Gate 1. | Nach Freigabe korrigiert (C-002). Das FAIL bleibt als Ereignis erhalten. |
| M-002 | Fragen nicht adaptiv | T01 nur teilweise belegt. | Offen. Folgefragen aus den Antworten ableiten. |
| M-003 | Unbelegte Zusage übernommen (B-001) | Verletzt die Regel „Keine unbelegten Zusagen“. | Korrigiert in C-008. Der Befund bleibt als Ereignis erhalten. |

## 8. Nächste Schritte

- Systemname klären (G-001, F1, N2, R3-1).
- Verlustquote im Testablauf erfassen, falls gewünscht, mit Zeitraum und Basis (G-002). Nur mit Eingabe, nicht als Zusage.
- Zielwert erst nach Erfassung festlegen (G-003).
- Hypothese H-001 erst nach Prüfung bewerten.
- Ausstehende Tests T02, T03, T05 bis T08 im Projektverlauf durchführen.
- Schreib- und Exportfähigkeit separat verifizieren, bevor Persistenz behauptet wird (T14, T15, T17).
