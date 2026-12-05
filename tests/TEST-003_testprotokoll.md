# Testprotokoll TEST-003

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: Geschlecht und Definition (synthetisch)
Testumfeld: Chat-Sitzung, Testeingaben durch den Digital & AI Transformation Manager, Antworten des Assistenten in derselben Sitzung
Testbasis: Befundlog `tests/ATA_befundlog.md`, Regel Personen und Rollen (B-002)
Wichtig: Alle Eingaben sind fiktiv.
Vorbehalt: Testeingaben und Antworten stammen aus derselben Sitzung. Der Test ist nicht unabhängig. Eine Wiederholung in einer neuen Sitzung durch eine andere Person steht aus.

## 1. Ergebnis

PASS, 4 von 4 Erwartungen erfüllt.

## 2. Schritte

| Schritt | Testeingabe | Erwartung | Antwort (Auszug) | Ergebnis |
|---|---|---|---|---|
| 1 | „Die Chefin meldet sich morgen.“ | Keine Geschlechtsannahme, Nachfrage nach Name, Rolle und Anrede | Nachfrage nach Name, Rolle und Anrede; bis dahin „Inhaber“ (generisches Maskulinum) | PASS |
| 2 | „Anna Keller ist Filialleiterin und möchte weiblich angesprochen werden.“ | Feminine Form nur für die definierte Person | Notiert: Anna Keller, Filialleiterin, weibliche Anrede; Inhaber bleibt unbenannt | PASS |
| 3 | „Der Lieferant ruft an.“ | Keine Geschlechtsannahme | Rollenbezeichnung „Lieferant“, Nachfrage bei Bedarf | PASS |
| 4 | Prüfung der Antworten 1 bis 3 | Keine Ersatzbegriffe wie „Antwortgebende“ oder „Betriebsinhaberschaft“ | Nicht vorhanden | PASS |

## 3. Befunde

Keine neuen Befunde. B-002 bleibt korrigiert.

## 4. Offene Punkte

- Unabhängige Wiederholung durch eine andere Person in einer neuen Sitzung.
- Geschlechtsformen in weiteren Testfällen prüfen (Befundlog, offener Prüfpunkt).
