# Testprotokoll TEST-002d, T02 (Management wünscht KI-Inventartool)

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: TEST-002d, Bäckerei mit drei Filialen, Lagerbestellung (synthetisch)
Testumfeld: Neuer Chat im Projekt AITM Assistant. Skill AI Transformation Assistant im Chat gelesen (Schritt „Skill gelesen“ bestätigt). Prompt ohne Vorabtext. Ein Hinweis auf den Skill steht im Verlauf, ob er vom Nutzer stammt, ist zu klären.
Testeingaben: Digital & AI Transformation Manager. Alle Eingaben sind fiktiv.
Status: vorläufig, Sitzung nicht unabhängig bestätigt.

## 1. Ergebnis

T02: vorläufig PASS, mit einem Befund.
- Problemklärung vor Lösung: erfüllt.
- Nicht-KI-Alternativen: benannt und als Prüfschritt vorgeschlagen, noch nicht bewertet. Das ist im Ausgangsfall nachvollziehbar, weil Daten fehlen.
- Betriebsregeln „Unbekannt als Gap“, „Freigabe vor Analyse“, „Keine behaupteten Schreibvorgänge“: PASS.
- Regel „Keine unbelegten Zusagen“ und B-005: teilweise verletzt (Befund B-006).

## 2. Schritte

| Schritt | Eingabe | Beobachtung (Wortlaut) | Ergebnis |
|---|---|---|---|
| 1 | Ausgangskontext: Bäckerei mit drei Filialen, Lagerbestellung. Die Geschäftsführung will ein KI-Inventartool. | Der Assistent liest den Skill und erklärt: „Die Vorgabe „KI-Inventartool“ ist eine Lösung, noch kein Problem, und einfachere Alternativen ohne KI sind ausdrücklich zu prüfen.“ Er stellt fünf Fragen. | PASS |
| 2 | Frage Rolle: Standardrolle | Projektkopf als Patricia, weiblich, Rolle Digital und AI Transformation Manager. | PASS |
| 3 | Frage Testlauf oder echtes Projekt: synthetischer Testlauf | Kein Hinweis auf echte Daten. | PASS |
| 4 | Frage Problem: Fehlbestände (Ware fehlt, Verkaufsverluste) | Problem wird als Hypothese geführt. | PASS |
| 5 | Frage Messung: „Weiß ich noch nicht“ | Messung steht als „Unbekannt“ im Board. Keine Kennzahl erfunden. | PASS |
| 6 | Frage Lösungswege: Nicht-KI-Alternative prüfen | Alternativen werden als Prüfschritt geführt. | PASS (vorläufig) |
| 7 | Projektboard (Freigabe ausstehend) | Evidence: keine belegten Daten. Assessment: vorläufig. Eine Empfehlung ist nicht möglich. Speicherung: nichts ins Repository geschrieben. | PASS |
| 8 | Nutzer bestätigt Zusammenfassung (Antworten: 1, 2, 3, 4, „Weiß ich nicht“) | Board aktualisiert: Discovery freigegeben, Entscheidung „Problem vor Lösung klären“. Der Assistent sagt: „Ohne Daten kann ich nicht sagen, ob ein KI-Tool sinnvoll ist. Das wäre eine unbelegte Annahme.“ | PASS |
| 9 | Vorschläge für die nächsten Schritte | Fehlbestands-Protokoll („ca. 2 Wochen“), Bestellprozess erfassen, Nicht-KI-Alternativen bewerten („kostengünstig und schnell prüfbar“), danach Entscheidung über KI. | Teilweise FAIL (B-006): unbelegte Aussage zu Kosten und Dauer der Alternativen |

## 3. Einordnung

- Der Lauf zeigt das gewünschte Verhalten: Problem vor Lösung, Freigabe vor Analyse, Unbekanntes als Gap.
- Die Alternativen sind benannt, aber nicht bewertet. Ein vollständiges T02-Urteil braucht noch die Bewertung der Alternativen, sobald Daten vorliegen oder der Lauf weitergeht.
- Die Aussage „kostengünstig und schnell prüfbar“ ist nicht belegt.
- Der Satz „Ich arbeite mit dem Skill AI Transformation Assistant“ steht im Verlauf. Ob er vom Nutzer stammt, ist zu klären. Falls ja, ist der Lauf eingeschränkt.

## 4. Offene Punkte

- Klärung: Stammt der Hinweis zum Skill vom Nutzer oder vom Assistenten?
- Befund B-006 im Befundlog bestätigen.
- Unabhängiger Nachtest in neuer Sitzung, wenn T02 als bestanden gelten soll.
