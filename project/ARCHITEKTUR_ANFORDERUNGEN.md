# Architekturanforderungen

Projektkopf: project/PROJEKTKOPF.md (Rolle: Digital & AI Transformation Manager, Standardrolle ohne Projektbezug)

Status: verbindlich, freigegeben durch den Digital & AI Transformation Manager.

## Anforderungen

**AR-01 Trennung.** Testdaten und Realprojekte liegen in getrennten Repositories oder Ordnern. Testdaten bleiben synthetisch. Ein Realprojekt wird nie im Testbereich abgelegt.

**AR-02 Persistenz.** Projektdaten bleiben über Sitzungen hinweg erhalten. Nichts hängt am Chatverlauf. Schreibvorgänge werden nach dem Schreiben zurückgelesen und bestätigt.

**AR-03 Lokale Ansicht.** Jedes Realprojekt liegt in einem versionierten, Git-basierten Repository, das lokal in Visual Studio Code geöffnet und synchronisiert werden kann. Der Assistent schreibt über die freigegebene Plattform, die Ansicht erfolgt lokal.

**AR-04 Kennzeichnung.** Die KI kennzeichnet Evidenz automatisch: Quelle, Datum, Status (z. B. „unbestätigt“), stabile ID.

**AR-05 Freigabe.** Freigaben erteilt ausschließlich ein Mensch. Die KI bereitet Freigaben vor, setzt aber nie selbst den Status „freigegeben“. Gilt für Evidenz, Analysen und finale Berichte.

**AR-06 Ablage und Datenschutz.** Die zulässige Plattform und der Speicherort werden durch die Datenschutz- bzw. IT-Prüfung festgelegt. Bis dahin werden keine echten Daten verarbeitet oder abgelegt. Dieser Punkt ist offen.

## Offene Punkte

- AR-06: Plattform und Speicherort klären (Datenschutz, IT).
- AR-03: Zu prüfen, welche Plattform für das Realprojekt die Anforderung erfüllt, z. B. Azure DevOps, GitLab oder GitHub, je nach Freigabe.
