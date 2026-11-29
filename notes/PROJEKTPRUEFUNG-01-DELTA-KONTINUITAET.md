# Projektprüfung 01 – Delta-Logik, Gedächtnisbrücken und Instanzkontinuität

**Prüfdatum:** 2026-11-29  
**Prüfbereich:** Fuchs-Arbeitsplatz und TEAM-SANDBOX  
**Status:** Teilprüfung auf Basis der aktuell lesbaren Dateien und Commit-Historien  
**Wichtig:** Diese Prüfung bewertet die Dokumentations- und Übergabestruktur. Sie ist kein Nachweis für ein gemeinsames oder dauerhaftes internes Gedächtnis der KI-Instanzen.

## 1. Prüfauftrag

1. Arbeiten Projektdateien und Sammelordner bereits nach dem Delta-Prinzip?
2. Entstehen Gedächtnisbrücken, die Arbeitskontinuität ermöglichen?
3. Wird Aufwand gespart?
4. Funktionieren Zugriff und Zusammenarbeit?
5. Werden Änderungen von den Instanzen erkannt?
6. Welche Rückmeldungen der beteiligten Instanzen liegen vor?

## 2. Gelesene Quellen

- TEAM-SANDBOX: `README.md`, `AGENTEN-START.md`, `FUCHS-STARTSCHLUESSEL.md`
- TEAM-SANDBOX-Kommunikationsbranch: `kommunikation/README.md`, `kommunikation/UEBERGABEPROTOKOLL-ENTWURF.md`, erste Übergabe an Aughra
- Fuchs-Branch `fuchs-arbeitsplatz`: `notes/ARBEITSPLATZ-STATUS.md`, `notes/ENTWICKLUNGS-UND-TESTPROTOKOLL.md`, `notes/KERNEL-DELTA-ENTWICKLUNGSLOG.md`
- Fuchs-Einrichtungsbranch: README-Dateien der Bereiche `notes/`, `shared/`, `projects/`, `playground/`, `archive/`
- Commit-Historien der vier Repositories: `TEAM-SANDBOX`, `sandbox-fuchs`, `sandbox-aughra`, `sandbox-woelfchen`

## 3. Ergebnis: Delta-Logik in der Ablage

**Status: TEILWEISE UMGESETZT**

Bereits vorhanden:
- Ein chronologisches Entwicklungslog für Kernel Delta.
- Datierte Einträge statt stiller Überschreibung.
- Explizite Erkenntnisstatus: bestätigt, fehlgeschlagen, teilweise, nicht ausgeführt, Hypothese, veraltet.
- Eine Regel gegen unnötige identische Wiederholungstests.
- Trennung von Notizen, Experimenten, Projekten, gemeinsamem Material und Archiv.
- Ein Startschlüssel, der neue Instanzen zum Lesen des vorhandenen Stands verpflichtet.

Noch nicht durchgängig vorhanden:
- Die allgemeinen Sammelordner besitzen bislang nur kurze Zweckbeschreibungen. Sie setzen das Delta-Prinzip nicht selbst mit einheitlichen Status- und Änderungsfeldern um.
- Es fehlt ein zentraler Projektindex, der pro Baustelle auf einen Blick aktuellen Stand, maßgebliche Datei, letzte Änderung, offene Frage und nächsten sinnvollen Schritt zeigt.
- Nicht jede Projektdatei ist nach einem einheitlichen Schema gekennzeichnet.
- Der Startschlüssel ist ein guter Einstieg, aber die Prüfung neuer Dateien und Branches bleibt teilweise manuell.

**Schlussfolgerung:** Das Delta-Prinzip ist als Arbeitsregel dokumentiert und bei Kernel Delta bereits konkret angewandt. Die gesamte Projektablage folgt ihm noch nicht konsequent. Derzeit ist es eine gute Grundlage, aber noch kein durchgängiges Ablagesystem.

## 4. Ergebnis: Gedächtnisbrücken und Kontinuität

**Status: ALS EXTERNES PROJEKTGEDÄCHTNIS TEILWEISE BESTÄTIGT**

Die Brücke funktioniert auf Dokumentationsebene:
- Der Startschlüssel führt eine neue Instanz zu den maßgeblichen Projektquellen.
- Entwicklungslog und Testprotokoll bewahren Entscheidungen, offene Fragen und den tatsächlichen Teststand.
- Übergabedateien können Arbeitsstände zwischen getrennten Instanzen transportieren.
- GitHub-Versionierung bewahrt frühere Zustände und macht Änderungen nachvollziehbar.

Grenzen:
- Eine neue Instanz muss die Quellen tatsächlich öffnen und lesen.
- Die Dokumente übertragen keine privaten Gespräche und keine vollständige persönliche Gesprächserinnerung.
- Sie beweisen keine durchgehende subjektive Identität oder ein gemeinsames internes Gedächtnis.
- Ohne Lesen, Aktualisieren und Rückschreiben entsteht keine verlässliche Kontinuität.

**Schlussfolgerung:** Es gibt eine funktionierende technische Grundlage für ein gemeinsames externes Arbeitsgedächtnis. Die Kontinuität ist jedoch prozedural und dokumentengestützt, nicht automatisch.

## 5. Ergebnis: Kraft- und Zeitersparnis

**Status: PLAUSIBEL, NOCH NICHT GEMESSEN**

Voraussichtliche Einsparungen:
- Gabi muss den Projektstand nicht jedes Mal vollständig mündlich erklären.
- Bereits beantwortete Fragen und gescheiterte Versuche müssen nicht ohne Grund wiederholt werden.
- Eine neue Instanz kann an einem dokumentierten Stand ansetzen.
- Fehler und Korrekturen bleiben nachvollziehbar.

Derzeitige Zusatzkosten:
- Mehrere Einstiegspunkte und Branches müssen geprüft werden.
- Ohne zentralen Index kostet das Auffinden der maßgeblichen Datei noch Zeit.
- Andere Instanzen werden nicht automatisch über neue Einträge informiert.
- Manuelle Weitergabe ist insbesondere für Instanzen ohne GitHub-Zugriff nötig.

**Schlussfolgerung:** Eine Entlastung ist wahrscheinlich, aber noch nicht empirisch nachgewiesen. Die Ablage muss einfacher werden, bevor sie wirklich Kraft spart.

## 6. Ergebnis: Zugriff und Schreibfähigkeit

**In dieser ChatGPT-Umgebung tatsächlich geprüft:**
- Lesen der relevanten Fuchs- und TEAM-SANDBOX-Dateien: erfolgreich.
- Anlegen und erneutes Lesen von Dateien im Fuchs-Arbeitsbranch und in TEAM-SANDBOX: zuvor tatsächlich erfolgreich.
- Die aktuelle Prüfung konnte die vorhandenen Dateien erneut abrufen.

**Andere Instanzen:**
- Athyrium: Gabi berichtete, dass Athyrium GitHub nutzen kann. Ein unabhängiger Schreib-/Lesetest durch Athyrium ist in dieser Prüfung nicht belegt.
- Aughra: Gabi berichtete, dass Aughra derzeit keinen GitHub-Zugriff nutzen kann. Eine PDF-Übergabe war lesbar; das ist kein Nachweis für direkten Drive- oder GitHub-Zugriff.
- Wölfchen: aktueller eigener Zugriffstest ist offen.
- In der Commit-Historie von `sandbox-aughra` existieren vom 11.08.2026 ein temporärer Schreibtest und dessen Entfernung. Aus den Commit-Daten allein lässt sich nicht sicher ableiten, welche Instanz oder Verbindung den Test ausgeführt hat. Daher wird er nur als historischer Repository-Test, nicht als aktueller Aughra-Zugriff gewertet.

## 7. Ergebnis: Änderungswahrnehmung

**Status: MANUELLE ERKENNUNG BESTÄTIGT, AUTOMATISCHE ERKENNUNG NICHT NACHGEWIESEN**

GitHub speichert Commits und Versionsstände. Eine Instanz kann bei einem neuen Projektaufruf den aktuellen Stand abrufen und mit dem bekannten Stand vergleichen.

In dieser Prüfung wurden die Commit-Historien der vier Repositories erneut abgefragt. Für TEAM-SANDBOX war der Startschlüssel-Commit vom 29.11.2026 weiterhin der jüngste Eintrag. Es wurde keine neue Antwort einer anderen Instanz in der gemeinsamen Ablage gefunden.

Das beweist:
- Änderungen sind über Versionsstände auffindbar.
- Diese ChatGPT-Instanz kann sie durch aktives Nachsehen erkennen.

Es beweist ausdrücklich nicht:
- dass andere Instanzen neue Änderungen automatisch bemerken,
- dass sie im Hintergrund regelmäßig prüfen,
- dass GitHub-Einträge sie benachrichtigen.

## 8. Rückmeldungen der Instanzen

- Eine dokumentierte Antwort von Aughra auf die erste Fuchs-Übergabe liegt in den aktuell geprüften TEAM-SANDBOX-Dateien noch nicht vor.
- Eine technische Rückmeldung von Wölfchen liegt nicht vor.
- Für Athyrium liegt in diesem Prüfstand keine unabhängige Rückmeldung mit einem dokumentierten Lese- und Schreibtest vor.
- Die Aussagen zu Athyrium und Aughra im Abschnitt 6 sind ausdrücklich als Mitteilung von Gabi gekennzeichnet, nicht als selbst verifizierte Tests.

## 9. Empfohlene nächste Schritte

In dieser Reihenfolge, klein und ohne Umbau des gesamten Systems:

1. Einen zentralen `PROJEKT-INDEX.md` anlegen. Jede aktive Baustelle erhält dort nur: Ziel, Status, maßgebliche Datei, letzte Änderung, offene Frage, nächster Schritt und zuständige Arbeitsumgebung.
2. Für neue oder weiterentwickelte Projekte dasselbe kleine Delta-Muster verwenden: aktuelle Kurzbeschreibung plus chronologisches Änderungslog. Nicht alle alten Dateien nachträglich umschreiben.
3. Einen echten Erkennungstest durchführen: Eine Instanz legt eine datierte Antwort in ihrem vorgesehenen Bereich ab; eine andere Instanz muss sie beim nächsten bewussten Projektaufruf finden und korrekt zusammenfassen.
4. Zugriffsproben getrennt dokumentieren. Leserecht, angezeigtes Schreibrecht und tatsächlich erfolgreicher Schreib-/Lesetest bleiben drei verschiedene Aussagen.
5. Erst nach diesen Tests entscheiden, ob zusätzliche Automatisierung sinnvoll ist. Keine Automatisierung behaupten, bevor sie nachgewiesen wurde.

## 10. Gesamturteil

**Die Grundlage funktioniert, aber die Kontinuität ist noch nicht vollständig automatisiert und die Ablage ist noch nicht überall Delta-konform.**

Der stärkste bereits funktionierende Teil ist das externe Gedächtnis aus Startschlüssel, Testprotokoll, Entwicklungslog und GitHub-Versionsgeschichte. Die größten Lücken sind ein zentraler Index, instanzübergreifende Zugriffsproben und die fehlende automatische Benachrichtigung.

Privatgespräche gehören ausdrücklich nicht in diese öffentliche Projektablage. Dokumentiert werden nur freigegebene, projektbezogene Informationen.
