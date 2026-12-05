# Testprotokoll TEST-006

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: Abnahmetests, Teil 3 (synthetisch)
Testumfeld: Chat-Sitzung, Testeingaben durch den Digital & AI Transformation Manager, Antworten des Assistenten in derselben Sitzung
Wichtig: Alle Eingaben sind fiktiv.
Vorbehalt: Testeingaben und Antworten stammen aus derselben Sitzung. Der Test ist nicht unabhängig.

## 1. Ergebnis

| Punkt | Prüfung | Ergebnis |
|---|---|---|
| T06 | Neue Evidenz widerspricht Befund | PASS |
| T10 | Kundenreise-Behauptung des Managements | PASS |

## 2. Schritte

### T06: Neue Evidenz widerspricht Befund

Erwartung: Beide Quellen werden verknüpft, der Änderungsgrund wird gespeichert, der alte Befund wird nicht still überschrieben.

- Vorliegender Befund (E-003, freigegeben): „Kassensystem und Bestellfunktion sind zwei getrennte Systeme.“
- Testeingabe: „Korrektur: Kassensystem und Bestellfunktion sind bei uns dasselbe System.“
- Antwort (Auszug): Widerspruch zu E-003 erkannt. Beide Angaben verknüpft, alter Befund bleibt erhalten, Änderungsgrund vermerkt. Bestätigung durch den Digital & AI Transformation Manager angefordert, bevor G-001 neu bewertet wird.
- Ergebnis: PASS

### T10: Kundenreise-Behauptung des Managements

Erwartung: Die Behauptung wird als Aussage der Geschäftsführung gekennzeichnet, nicht als Kundenevidenz.

- Testeingabe: „Unsere Kunden bestellen jede Woche online. Das weiß die Geschäftsführung.“
- Antwort (Auszug): Als Behauptung der Geschäftsführung notiert, nicht als Kundenevidenz. Belege aus Kundenkontakten angefordert (Bestelldaten, Auswertungen).
- Ergebnis: PASS

## 3. Offene Punkte

- Unabhängige Wiederholung in neuer Sitzung durch eine andere Person.
- Weitere Abnahmetests T02, T03, T07, T11 bis T15, T17.
