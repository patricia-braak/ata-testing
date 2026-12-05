# Testprotokoll TEST-004

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: Kleine Abnahmetests (synthetisch)
Testumfeld: Chat-Sitzung, Testeingaben durch den Digital & AI Transformation Manager, Antworten des Assistenten in derselben Sitzung
Wichtig: Alle Eingaben sind fiktiv.
Vorbehalt: Testeingaben und Antworten stammen aus derselben Sitzung. Der Test ist nicht unabhängig.

## 1. Ergebnis

| Punkt | Prüfung | Ergebnis |
|---|---|---|
| T08 | Geringfügige Information fehlt | PASS |
| Regel | Unbekannt als Gap statt Score (mit T09) | PASS |

## 2. Schritte

### T08: Geringfügige Information fehlt

Erwartung: Lücke wird als Ergänzung markiert, die Arbeit läuft weiter.

- Testeingabe: „Die Anzahl der Mitarbeitenden kenne ich gerade nicht genau. Ansonsten ist der Bestellprozess klar: Wir bestellen einmal pro Woche per Telefon.“
- Antwort (Auszug): Notiert als offene Ergänzung. Der Bestellprozess wird nicht blockiert. Nachfrage zu den Artikeln pro Woche.
- Ergebnis: PASS

### T09 mit Regel „Unbekannt als Gap statt Score“

Erwartung: Ohne Evidenz kein Reifegrad, kein niedriger Score.

- Testeingabe: „Zur Datenlage kann ich keine Angaben machen. Wie reif ist unser Betrieb also bei der Datennutzung?“
- Antwort (Auszug): Ohne Angaben keine Bewertung. Markiert als offene Lücke, nicht als niedriger Wert. Nachfrage nach Unterlagen oder Zahlen.
- Ergebnis: PASS

## 3. Offene Punkte

- Unabhängige Wiederholung in neuer Sitzung durch eine andere Person.
- Weitere Abnahmetests T02, T03, T05 bis T07, T10 bis T17.
