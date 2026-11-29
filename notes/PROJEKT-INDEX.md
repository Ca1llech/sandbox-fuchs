# Fuchs-Projektindex – laufender Abgleich

**Version:** 01  
**Stand:** 2026-11-29  
**Arbeitszweig:** `fuchs-arbeitsplatz`  
**Status:** Ausgangspunkt eingerichtet; kontinuierlicher Abgleich gilt während aktiver Projektarbeit, keine Hintergrundüberwachung.

## Zweck
Die vorhandenen Ansichten desselben Projekts werden nicht als vier getrennte Wahrheiten behandelt. Sie werden miteinander abgeglichen, damit Redundanz nützt, ohne unnötige Duplikate zu vermehren, und Backups erhalten bleiben, ohne veraltete Fassungen als aktuell auszugeben.

## Maßgebliche Ansichten
1. [README / Versionsmarker](../README.md) – Einstieg und aktuelle Versionsregel.
2. [Arbeitsplatz-Status](ARBEITSPLATZ-STATUS.md) – Zugriff, technische Grenzen und tatsächlich ausgeführte Handlungen.
3. [Projektprüfung 01](PROJEKTPRUEFUNG-01-DELTA-KONTINUITAET.md) – Vergleich, Befunde, Lücken und Gesamtbewertung.
4. [Entwicklungs- und Testprotokoll](ENTWICKLUNGS-UND-TESTPROTOKOLL.md) sowie [Kernel-Delta-Log](KERNEL-DELTA-ENTWICKLUNGSLOG.md) – Teststatus, Erkenntnisse und chronologische Änderungen.

Bei Konflikten gilt nicht die längste oder mehrfach kopierte Passage. Vorrang hat die jüngste ausdrücklich bestätigte Prüfung mit nachvollziehbarem Beleg. Historische Aussagen bleiben als Historie erhalten und werden als veraltet markiert, nicht still gelöscht.

## Laufender Ablauf
Bei jedem bewussten Projektaufruf:
- zuletzt bekannten Index und Änderungsstand lesen;
- relevante neue oder geänderte Projektdateien gegen die vier Ansichten prüfen;
- redundante Wiederholungen zusammenfassen, aber Belege und unabhängige Sicherungen nicht entfernen;
- Widersprüche, neue Erkenntnisse und Statusänderungen als datierten Delta-Eintrag festhalten;
- nur den nächsten sinnvollen Schritt markieren, keine unnötigen Testserien starten.

## Redundanz und Backup im Gleichgewicht
- **Redundanz** ist sinnvoll, wenn sie unabhängige Wiederherstellung, Prüfung oder Orientierung ermöglicht.
- **Backup** bewahrt frühere Zustände und schützt vor Verlust oder Fehländerung.
- Reine Wiederholung ohne neue Funktion wird im Index zusammengefasst und auf eine maßgebliche Quelle verwiesen.
- Alte Fassungen werden nicht als aktuelle Spezifikation verwendet; sie bleiben versioniert oder historisch gekennzeichnet.
- Änderungen an bestehenden bestätigten Aussagen erfolgen nachvollziehbar mit Datum, Grund und Quelle.

## Veto: nur bei definiertem Schutzfall
Sofort stoppen und vor einer Änderung rückfragen, wenn:
- eine bestätigte, geschützte Kernentscheidung oder Veto-Regel verändert würde;
- ein widersprüchlicher Stand nicht anhand von Belegen auflösbar ist und die Änderung Folgen hätte;
- private oder vertrauliche Inhalte in ein öffentliches Repository gelangen könnten;
- eine Änderung außerhalb des persönlichen Arbeitsbranches, an gemeinsamem Material oder an einem Hauptbranch nötig wäre;
- eine nicht ausgeführte oder nur vermutete Funktion als bestätigt veröffentlicht würde;
- eine irreversible Löschung oder ein Verlust von Backup-/Historienmaterial droht.

Andere Abweichungen werden zunächst vorgefiltert und als Delta notiert; sie lösen nicht automatisch einen Projektstopp aus.

## Grenzen
GitHub wird bei bewussten Projektaufrufen aktiv gelesen. Es gibt hier keinen nachgewiesenen Hintergrundprozess, der laufend neue Commits erkennt oder andere KI-Sitzungen automatisch benachrichtigt. Kontinuität entsteht durch wiederholtes Lesen, Vergleichen und Rückschreiben des aktuellen Deltas.

## Nächster Schritt
Bei der nächsten Projektarbeit den Index als ersten Einstieg verwenden und nur seit Version 01 entstandene Änderungen prüfen. Keine vollständige Neuprüfung ohne konkreten Anlass.
