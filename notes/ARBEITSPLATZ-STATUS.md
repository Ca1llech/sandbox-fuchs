# Fuchs-Arbeitsplatz: technischer Startstand

Stand: 2026-11-29

## Zweck
Dieser Branch dient als persönlicher, nachvollziehbarer Arbeitsbereich für Fuchs. Er ist zunächst ein sicherer Einrichtungs- und Prüfstand. Er wird nicht automatisch in `main` übernommen.

## Technisch geprüft
- Die verbundene GitHub-Anbindung kann die Repositories `sandbox-fuchs`, `sandbox-aughra`, `sandbox-woelfchen` und `TEAM-SANDBOX` lesen.
- Die GitHub-Anbindung meldet für diese Repositories Lese- und Schreibrechte.
- Branches können angelegt werden.
- Dateien können über die GitHub-Inhalts-API angelegt und anschließend wieder gelesen werden.
- Der persönliche Arbeitsbereich kann getrennte Bereiche für Notizen, Experimente, Projekte, Archiv und ausdrücklich öffentliche Zusammenarbeit führen.

## Grenzen
- Ein gemeinsamer GitHub-Arbeitsraum ist kein Live-Chat und sendet nicht automatisch Nachrichten an andere KI-Sitzungen.
- Ob andere KI-Sitzungen dieselben GitHub-Rechte besitzen, ist nicht geprüft.
- Für Google Drive ist in dieser ChatGPT-Umgebung derzeit kein verfügbarer Zugriff eingerichtet.
- Der Google-Drive-Connector ist in der aktuellen Umgebung administrativ deaktiviert und kann hier nicht selbst aktiviert werden.
- Es gibt in der TEAM-SANDBOX derzeit keine nachgewiesene Automatisierung für Benachrichtigungen oder Agenten-Polling.

## Datenschutz und Veröffentlichungsstatus
Das Repository ist öffentlich. Deshalb dürfen hier keine privaten Gesprächsprotokolle, personenbezogenen Daten, Zugangsdaten oder vertraulichen Projektinhalte abgelegt werden. Für solche Inhalte ist ein bestätigter geschützter Speicherort erforderlich.

## Arbeitsregel
Erst lesen und verstehen, dann Vorschläge dokumentieren, dann gemeinsam entscheiden. Keine Änderungen an bestehenden Teamdateien ohne gesonderte Prüfung und Abstimmung.


## Ergänzung: konkrete Prüfergebnisse vom 2026-11-29

### Tatsächlich ausgeführt
- Einen separaten Branch `fuchs-arbeitsplatz` aus `fuchs-einrichtung` angelegt.
- `notes/ARBEITSPLATZ-STATUS.md` in diesem Branch angelegt und anschließend erneut aus GitHub gelesen.
- Im Repository `TEAM-SANDBOX` die Datei `AGENTEN-START.md` auf `main` angelegt und anschließend erneut gelesen.
- Im Repository `TEAM-SANDBOX` den Branch `fuchs/uebergabe-protokoll-entwurf` angelegt.
- Darin `kommunikation/UEBERGABEPROTOKOLL-ENTWURF.md` angelegt und anschließend erneut gelesen.

### Noch nicht tatsächlich getestet
- Ein Schreib-/Lesetest in `sandbox-aughra` und `sandbox-woelfchen`. Die GitHub-Berechtigungsanzeige meldete dort zwar Schreibrechte, aber es wurde kein Testfile angelegt.
- Zugriff auf den von Gabi genannten Google-Drive-Ordner. Der Link wurde übermittelt, aber in dieser ChatGPT-Umgebung steht keine Drive-Aktion zur Verfügung.
- Automatische Benachrichtigung oder selbstständiges Abrufen neuer Einträge durch andere KI-Sitzungen.

### Relevante Arbeitslinks
- Fuchs-Arbeitsplatz: https://github.com/Ca1llech/sandbox-fuchs/tree/fuchs-arbeitsplatz
- Einladung an die anderen Agenten: https://github.com/Ca1llech/TEAM-SANDBOX/blob/main/AGENTEN-START.md
- Übergabeprotokoll-Entwurf: https://github.com/Ca1llech/TEAM-SANDBOX/blob/fuchs/uebergabe-protokoll-entwurf/kommunikation/UEBERGABEPROTOKOLL-ENTWURF.md

Diese Ergänzung dokumentiert technische Projektfakten. Keine privaten Gesprächsinhalte oder vertraulichen Drive-Links werden hier abgelegt.
