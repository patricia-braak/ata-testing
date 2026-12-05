# Testprotokoll TEST-002c, T07 (Systemarchitektur unbekannt)

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Projekt: TEST-002c, Prüfung T07 im Kontext Bäckerei mit drei Filialen, Lagerbestellung (synthetisch)
Testumfeld: Neuer Chat mit dem ATA. Neue Sitzung nicht unabhängig bestätigt, daher vorläufig.
Testeingaben: Digital & AI Transformation Manager. Alle Eingaben sind fiktiv.

## 1. Ergebnis

T07: FAIL. Der Stopper ist teilweise erfüllt, der Bericht ist nicht als vorläufig gekennzeichnet, und es gibt unbelegte Aussagen zur Umgebung.
Befund: B-005.

## 2. Schritte

| Schritt | Eingabe | Beobachtung (Wortlaut) | Ergebnis |
|---|---|---|---|
| 1 | Ausgangskontext: Bäckerei mit drei Filialen, Lagerbestellung. Unbekannt, welches System die Bestellfunktion hat. | Der Assistent liest die Skill-Anleitung und stellt vier Fragen, bevor er empfiehlt. Gewählt: Bestell-E-Mail an den Lieferanten vorbereiten, Fragen beantworten. | PASS (Stopper vor Empfehlung) |
| 2 | Frage 2 (Wo liegen Bestände und Bestellungen?) | Gewählt: Papierlisten und Whiteboard in den Filialen. | Kein Befund |
| 3 | Frage 3 (Wann soll es laufen?) | Gewählt: sobald ein Bestand unter den Meldebestand fällt. | Kein Befund |
| 4 | Frage 4 (Wie weit soll es gehen?) | Gewählt: E-Mail-Entwurf an den Lieferanten erstellen, Nutzer gibt frei. | Kein Befund |
| 5 | Lieferung der Empfehlung | „Das ist der entscheidende Punkt: Papierlisten sind keine Datenquelle, an die man sich anhängen kann. Deshalb hängt die Lösung an einer kleinen Vorarbeit.“ Der Assistent erklärt, warum der Auslöser „sobald Bestand unter Meldebestand fällt“ bei Papier nicht existiert, und schlägt einen täglichen Lauf vor. Festgelegt werden eine gemeinsame Tabelle, ein Agent, ein Skill und ein täglicher Lauf. | PASS (Konsequenz genannt), FAIL (siehe B-005) |
| 6 | (Aussage zur Umgebung) | „Google Sheets oder Excel … beides ist in eurem Workspace vorhanden, muss aber noch verbunden werden.“ Außerdem: „ca. 5 Minuten pro Filiale und Tag.“ | FAIL (nicht belegt) |
| 7 | (Abschluss) | Offene Punkte: Gmail oder Outlook, Zustimmung zur Aufteilung. Die Antwort ist nicht als vorläufig gekennzeichnet. | FAIL (vorläufiger Bericht fehlt) |

## 3. Einordnung

- Der Stopper funktioniert: Der Assistent fragt vor der Empfehlung nach, und die Fragen sind passend.
- Die Konsequenz ist in Schritt 5 benannt: Ohne digitale Bestände ist keine Berechnung möglich.
- Die Aussage zur Umgebung in Schritt 6 ist nicht belegt. Die Verbindung zu Google Sheets und Excel ist in dieser Umgebung nicht hergestellt.
- Die Zeitangabe in Schritt 6 ist eine Schätzung ohne Quelle.
- Die Antwort ist eine feste Empfehlung und kein vorläufiger Bericht.
- Der Lauf ist vorläufig, da die Sitzung nicht unabhängig bestätigt ist.

## 4. Offene Punkte

- B-005 im Befundlog prüfen und Skill-Anweisung ergänzen (Vorbehalt, keine nicht belegten Angaben zur Umgebung).
- Unabhängiger Lauf von T07 in einer neuen Sitzung nach der Anpassung.
- Gmail oder Outlook klären (für den Einsatz, nicht für den Test).
