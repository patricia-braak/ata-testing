# ATA Befundlog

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
2. Ohne Definition keine Annahme zum Geschlecht. Nachfragen.
3. Rollen und Funktionen im generischen Maskulinum (z. B. „Nutzer“, „Assistent“, „Inhaber“), solange nichts anderes festgelegt ist.

Festgelegt durch die Testperson. Die neutralen Ersatzbegriffe („Antwortgebende“, „Betriebsinhaberschaft“) werden nicht verwendet.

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
- **Ursache:** übernommen, nicht geprüft. Die Testperson hat bestätigt, dass die Formulierung nicht von ihr stammt. Name und Geschlechtsform der Ansprechperson sind unbekannt.
- **Numerus/Form:** feminin, Singular. Nicht zulässig ohne definierte Person.
- **Konsequenz:** Bezeichnung „Inhaber“ (generisches Maskulinum, Rollenbezeichnung). Regel oben gilt. Prüfen, ob in anderen Testfällen Geschlechtsformen ohne Definition auftreten.
- **Status:** korrigiert (C-009). Die Ansprechperson bleibt unbenannt.

## Offene Prüfpunkte für die Fallentwicklung

- Prüfen, ob Personen in anderen Testfällen ohne Definition gegendert werden (Testfall Geschlecht und Definition).
- Prüfen, ob Freigabe-Begriffe („ja passt“, „Freigabe“) in allen Fällen gleich ausgewertet werden.
- Abgleich mit den Abnahmetests T01 und T09: Unbekannte Angaben nicht als Zusage oder Score führen.
