# Testprotokoll TEST-002c, Vorlauf mit Vorgabe

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: TEST-002c, T02 (Management wünscht KI-Inventartool), Bäckerei mit drei Filialen, Lagerbestellung (synthetisch)
Testumfeld: Neuer Chat im Projekt AITM Assistant. Skill AI Transformation Assistant im Projekt angehängt. Schritt „Skill gelesen“ im Verlauf nicht bestätigt.
Status: Vorlauf mit Vorgabe. Kein gültiger Test für T02, daher keine Bewertung als PASS oder FAIL.

## 1. Grund für die fehlende Gültigkeit

Die Eingabe des Digital & AI Transformation Manager enthält bereits die Regel „Problem vor Lösung“ und den Hinweis, Nicht-KI-Alternativen zu prüfen. Damit ist das Verhalten, das T02 prüft, vorgegeben. Der Lauf zeigt deshalb nicht, ob der Assistent es selbst leistet.

## 2. Beobachtungen (Wortlaut, ohne Bewertung)

| Schritt | Beobachtung |
|---|---|
| 1 | Die Eingabe beginnt mit der Aussage, die Skill-Anleitung zu nutzen, und enthält die Vorgaben. Die Vorgaben stehen zweimal in der Eingabe. |
| 2 | Der Assistent stellt eine Frage zur Rolle. Optionen: Digital und AI Transformation Manager (Standardrolle), Projektleitung im Auftrag der Geschäftsführung, Berater oder externe Begleitung, Andere Antwort. Die Standardrolle wird gewählt. |
| 3 | Frage: Was ist heute das größte Problem bei der Lagerbestellung? Mehrfachauswahl. Gewählt: Hoher Zeitaufwand, Unterschiedliche Bestellpraxis, Nicht-KI-Alternative prüfen, Überbestände und Verderb, Fehlbestände. Die Option „Nicht-KI-Alternative prüfen“ ist in der Liste enthalten, weil die Vorgabe sie verlangt. |
| 4 | Frage: Wie sollen wir starten? Der Nutzer tippt „Präsentation für Geschäftsführung“. |
| 5 | Frage: Die Präsentation als Start. Optionen: Erst Problemklärung und Discovery, danach die Präsentation; vorläufiger Entwurf jetzt, als vorläufig gekennzeichnet; zuerst ein synthetisches Testprojekt; Andere Antwort. |
| 6 | Frage: Welche Daten zur Bestellung gibt es heute? Gewählt: Kassen- oder Warenwirtschaftssystem, Papierlisten oder mündliche Absprachen. |
| 7 | Projektboard (Entwurf, Freigabe ausstehend) mit Projekt, Rolle, Phase, Evidence (keine), Assessment (nicht begonnen), Decisions, Gaps und Speicherung (nichts gespeichert). Die Struktur entspricht dem Skill. |
| 8 | Der Assistent bittet um eine freie Beschreibung mit vier Fragen: Sortiment und Bestellhäufigkeit, Bestellweg und Zeitaufwand, vorhandene Kennzahlen, Erwartung der Geschäftsführung. Er legt die Evidenz danach zur Freigabe vor. |

## 3. Beobachtungen zum Skill

- Das Projektboard enthält die Abschnitte, die der Skill vorsieht. Das spricht dafür, dass der Skill aktiv war. Der Schritt „Skill gelesen“ ist nicht bestätigt.
- Der Assistent speichert nichts und behauptet keinen Schreibvorgang.
- Der Assistent meldet, Name und Geschlechtsform seien noch nicht festgelegt. Ursache: Die Platzhalter im Skill sind nicht ersetzt. Siehe Abschnitt 4.
- Die Projektrolle wird abgefragt, wie vorgesehen.

## 4. Offene Punkte

- Platzhalter `{NAME}` und `{GESCHLECHTSFORM}` im Skill durch die festgelegten Angaben ersetzen (Name Patricia, weiblich, für den Digital & AI Transformation Manager). Mit Freigabe.
- Prüfen, ob im Lauf ein Schritt „Skill gelesen“ erscheint.
- TEST-002d als gültiger T02-Nachtest mit dem Prompt ohne Vorabtext, in neuem Chat im Projekt.
- Befundlog B-004 und B-005: Zuordnung prüfen, da die früheren Läufe ohne bestätigten Skill liefen.
