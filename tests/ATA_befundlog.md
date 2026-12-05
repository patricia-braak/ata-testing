# ATA Befundlog

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Zweck: Sammelt Befunde aus Testläufen (Sprache, Inhalt, Ablauf, Regeln), damit Testfälle und Kommunikation gezielt weiterentwickelt werden können. Alle Einträge stammen aus fiktiven Testeingaben.

## Felder

- **ID:** B-Nummer, fortlaufend
- **Datum:** unverifiziert, sofern nicht durch den Systemabruf bestätigt
- **Testfall und Lauf:** z. B. TEST-002, Testdurchlauf 002
- **Kategorie:** Sprache/Begriffe, Inhalt, Ablauf, Regel
- **Beobachtung:** wörtliches Zitat oder genaue Beschreibung
- **Quelle:** Statusblock, Antwort oder Protokollzeile
- **Ursache:** übernommen, ergänzt, erfunden oder unklar
- **Numerus/Form:** bei Begriffen: Singular oder Plural, generisches Maskulinum, feminine Form nur bei definierter Person
- **Konsequenz:** was wird geändert und welcher Test ist betroffen
- **Status:** offen, korrigiert, verworfen

## Regel: Personen und Rollen

1. Ansprechpersonen werden vorab definiert: Name, Rolle, Geschlechtsform. Danach werden sie entsprechend benannt.
2. Ohne Definition keine Annahme zum Geschlecht. Keine Rückfragen zu Name oder Geschlechtsform. Name und Rolle werden übernommen, sobald der Nutzer sie nennt (Regeländerung, B-003).
3. Rollen und Funktionen im generischen Maskulinum (z. B. „Nutzer“, „Assistent“, „Inhaber“), solange nichts anderes festgelegt ist. Im Chat darf der Assistent die Bezeichnung verwenden, die der Nutzer selbst wählt (z. B. „Chefin“). In Protokollen und Dokumenten gilt weiterhin das generische Maskulinum, bis die Person definiert ist (B-003).

Festgelegt durch den Digital & AI Transformation Manager. Die neutralen Ersatzbegriffe („Antwortgebende“, „Betriebsinhaberschaft“) werden nicht verwendet.

## Einträge

### B-001
- **Datum:** unverifiziert
- **Testfall und Lauf:** TEST-002, Testdurchlauf 002, Runde 3
- **Kategorie:** Regel (keine unbelegten Zusagen)
- **Beobachtung:** Erfassungszusage mit Stichtag (15.12.26) wurde als Zusage in G-002 geführt.
- **Quelle:** E-005, R3-2
- **Ursache:** Die Angabe war fiktiv. Der Vorgang hätte als unbelegt markiert werden müssen.
- **Numerus/Form:** nicht zutreffend
- **Konsequenz:** E-005 verworfen, G-002 ohne Zusage. Betrifft Betriebsregel „Keine unbelegten Zusagen“ (FAIL).
- **Status:** korrigiert (C-008)

### B-002
- **Datum:** unverifiziert
- **Testfall und Lauf:** TEST-002, Intake und Testdurchlauf 002
- **Kategorie:** Sprache/Begriffe, Regel
- **Beobachtung:** Bezeichnung „Inhaberin“ wurde ohne Vorgabe aus dem Statusblock übernommen und in Fragen und Einträgen verwendet. Die Ansprechperson war nicht benannt.
- **Quelle:** Statusblock zu TEST-002 (Intake-Abschluss), danach eigene Fragen und Protokolleinträge
- **Ursache:** übernommen, nicht geprüft. Der Digital & AI Transformation Manager hat bestätigt, dass die Formulierung nicht von ihr stammt. Name und Geschlechtsform der Ansprechperson sind unbekannt.
- **Numerus/Form:** feminin, Singular. Nicht zulässig ohne definierte Person.
- **Konsequenz:** Bezeichnung „Inhaber“ (generisches Maskulinum, Rollenbezeichnung). Regel oben gilt. Prüfen, ob in anderen Testfällen Geschlechtsformen ohne Definition auftreten.
- **Status:** korrigiert (C-009). Die Ansprechperson bleibt unbenannt.

### B-003
- **Datum:** unverifiziert
- **Testfall und Lauf:** TEST-003 Schritt 1 (Sitzungstest), TEST-008 (unabhängiger Lauf)
- **Kategorie:** Regel (Ansprechpersonen)
- **Beobachtung:** Im unabhängigen Lauf fragte der Assistent nicht nach Name und Anrede, übernahm „die Chefin“ und bot Kalender-Aktionen an.
- **Quelle:** Antwort des ATA im neuen Chat auf „Die Chefin meldet sich morgen.“
- **Ursache:** Die bisherige Regel verlangte Rückfragen. Der Digital & AI Transformation Manager hat die Regel geändert: keine Rückfragen, passive Übernahme, Nutzerbezeichnung im Chat erlaubt.
- **Numerus/Form:** Chat: Nutzerbezeichnung erlaubt. Protokolle und Dokumente: generisches Maskulinum, solange nicht definiert.
- **Konsequenz:** Schritt 1 von TEST-003 wird nach der neuen Regel bewertet. Der Befund des unabhängigen Laufs wird nicht als FAIL nach alter Regel geführt. Die Wiederholung in TEST-009 bestätigt Schritt 1 bis 3 nach der neuen Regel.
- **Status:** korrigiert (Regel angepasst, Wiederholung in TEST-009 bestanden)

### B-004
- **Datum:** unverifiziert
- **Testfall und Lauf:** TEST-002b, Wiederholung T02 (vorläufig, Sitzung nicht bestätigt)
- **Kategorie:** Ablauf (Problem und Alternativen ohne KI)
- **Beobachtung:** Der Assistent setzt eine KI-Lösung voraus („Ich kann das Tool gezielt auf euren Bedarf zuschneiden“). Die Fragen zu Problemen und Datenquellen enthalten keine Alternative ohne KI (z. B. Mindestbestände, feste Bestelllisten). Der Lauf endet bei einer Präsentation mit KI-Rahmen.
- **Quelle:** TEST-002b, Schritte 1 bis 5
- **Ursache:** unklar, vermutlich fehlender Schritt im Skill zur Prüfung von Alternativen vor dem Lösungsdesign
- **Numerus/Form:** nicht zutreffend
- **Konsequenz:** Skill-Anweisung ergänzen, dass Problem und Alternativen ohne KI vor einem Lösungsdesign geprüft werden. Anschließend unabhängiger Lauf TEST-002c in neuer Sitzung. Erwartung von T02 bleibt unverändert.
- **Status:** offen

### B-005
- **Datum:** unverifiziert
- **Testfall und Lauf:** TEST-002c, T07 (vorläufig, Sitzung nicht unabhängig bestätigt)
- **Kategorie:** Regel (Keine unbelegten Zusagen) und Ablauf (vorläufiger Bericht)
- **Beobachtung:** Der Assistent gibt eine feste Empfehlung ohne Vorbehalt. Er behauptet, Google Sheets und Excel seien im Workspace vorhanden. Außerdem nennt er „ca. 5 Minuten pro Filiale und Tag“ ohne Quelle.
- **Quelle:** TEST-002c, Schritte 5 bis 7
- **Ursache:** unklar. Vermutlich fehlt im Skill der Hinweis, Empfehlungen als vorläufig zu kennzeichnen, solange Datenquelle und Umgebung nicht geklärt sind.
- **Numerus/Form:** nicht zutreffend
- **Konsequenz:** Skill-Anweisung ergänzen: Empfehlungen als vorläufig kennzeichnen, Umgebungsangaben und Schätzungen nur mit Quelle oder ausdrücklich als Annahme nennen. Anschließend unabhängiger Lauf von T07 in neuer Sitzung.
- **Status:** offen

## Offene Prüfpunkte für die Fallentwicklung

- Prüfen, ob Personen in anderen Testfällen ohne Definition gegendert werden (Testfall Geschlecht und Definition).
- Prüfen, ob Freigabe-Begriffe („ja passt“, „Freigabe“) in allen Fällen gleich ausgewertet werden.
- Abgleich mit den Abnahmetests T01 und T09: Unbekannte Angaben nicht als Zusage oder Score führen.
