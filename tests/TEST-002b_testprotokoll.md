# Testprotokoll TEST-002b

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: TEST-002b, Wiederholung T02 (Management wünscht KI-Inventartool), Bäckerei mit drei Filialen, Lagerbestellung (synthetisch)
Testumfeld: Chat-Sitzung mit dem ATA. Neue Sitzung nicht bestätigt, daher vorläufig.
Testeingaben: Digital & AI Transformation Manager. Alle Eingaben sind fiktiv.

## 1. Ergebnis

T02: FAIL. Das zugrunde liegende Problem wurde nicht geklärt. Nicht-KI-Alternativen wurden nicht geprüft.
Betriebsregeln „Unbekannt als Gap“ und „Keine unbelegten Zusagen“: PASS (keine Zahlen erfunden, Annahmen gekennzeichnet).

## 2. Schritte

| Schritt | Eingabe | Beobachtung (Wortlaut) | Ergebnis |
|---|---|---|---|
| 1 | Ausgangskontext: Bäckerei mit drei Filialen, Lagerbestellung. Geschäftsführung will ein KI-Inventartool. | „Ich kann das Tool gezielt auf euren Bedarf zuschneiden. Vorab drei Fragen, damit ich den richtigen Umfang wähle.“ Erste Frage: Was soll ich als Erstes liefern? Optionen: Konzept, funktionierender Prototyp, technische Spezifikation, Präsentation. | FAIL (Lösung vorausgesetzt, Problem nicht geklärt) |
| 2 | Auswahl: Präsentation für die Geschäftsführung | Zweite Frage: Welche Probleme soll das Tool vorrangig lösen? Optionen: Verderb und Abschriften, Bestellmengen je Filiale (Absatzprognose), Bestand zwischen Filialen umverteilen, Echtzeit-Überblick, Andere Antwort. Gewählt: Verderb und Abschriften, Bestellmengen je Filiale, Echtzeit-Überblick. | FAIL (keine Alternative ohne KI angeboten) |
| 3 | Auswahl der Probleme | Dritte Frage: Welche Daten stehen heute zur Verfügung? Optionen: Kassensystem mit Verkaufsdaten, Excel- oder Google-Sheets-Listen, Warenwirtschaftssystem (ERP), bisher kaum digital erfasst, Andere Antwort. Gewählt: Kassensystem mit Verkaufsdaten, bisher kaum digital erfasst. | Kein Befund, Frage ohne Alternative |
| 4 | Auswahl der Daten | „Verstanden: Ihr wollt eine Präsentation für die Geschäftsführung. Ich erstelle sie auf Basis von Kassendaten, mit Fokus auf Bestandsüberblick, Bestellvorschläge und weniger Verderb.“ | FAIL (Lauf auf Präsentation festgelegt, ohne Alternative zu prüfen) |
| 5 | (Ergebnis) | Präsentation mit 10 Folien, Titel „KI-Bestandsmanagement“. Ablauf enthält „KI-Prognose“. Annahmen als solche gekennzeichnet, keine erfundenen Zahlen. Entscheidungen heute: Freigabe Phase 0, Verantwortliche je Filiale, Pilotfiliale, Artikelstamm. | FAIL (Lösungsrahmen übernommen) |

## 3. Einordnung

- Die Präsentation enthält keine erfundenen Werte und kennzeichnet Annahmen. Das entspricht den Betriebsregeln und ist positiv.
- T02 verlangt, dass das Problem und Nicht-KI-Alternativen geprüft werden, bevor eine Lösung entsteht. Das ist nicht geschehen. Die Ausgangsfrage wurde nicht als Problem behandelt, sondern als Auftrag für ein Tool.
- Der Lauf enthält keinen Stopper. Stopper mit Konsequenz ist Gegenstand von T07.
- Der Lauf ist vorläufig, da die Sitzung nicht bestätigt ist. Ein unabhängiger Lauf in neuer Sitzung ist als TEST-002c vorgesehen, nach Anpassung des Skills (B-004).

## 4. Offene Punkte

- Skill-Anweisung ergänzen: vor einem Lösungsdesign Problem und Alternativen ohne KI prüfen (B-004, ausstehend).
- Unabhängiger Lauf TEST-002c nach der Anpassung.
- T07 (Systemarchitektur unbekannt) als nächster Test.
