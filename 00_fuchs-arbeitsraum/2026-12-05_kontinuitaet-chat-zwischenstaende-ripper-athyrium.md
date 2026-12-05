# Kontinuitätsregel und Ripper-Test: Chat-Zwischenstände, Wiederaufnahme und unabhängige Prüfung

**Datum:** 2026-12-05  
**Status:** Arbeitsregel beschlossen; Ripper-Projektzugriff noch nicht verifiziert  
**Zweck:** Verhindern, dass bei langen Sitzungen oder einem Chatabbruch laufende Arbeit, Zwischenstände und offene Aufgaben verloren gehen oder beim nächsten Einstieg falsch rekonstruiert werden.

## 1. Verbindliche Regel für längere Sitzungen

Längere Chats können abbrechen, beendet werden oder durch Kontextgrenzen nicht vollständig fortsetzbar sein. Deshalb muss der Arbeitsstand während längerer Arbeitsphasen ausdrücklich zwischengespeichert werden.

Ein Zwischenstand ist kein bloßes Ergebnisprotokoll. Er muss auch den laufenden Denk- und Arbeitsprozess so weit erhalten, dass eine neue Sitzung sinnvoll anschließen kann.

Zu jedem Zwischenstand gehören, soweit vorhanden:

- aktuelle Fragestellung und Arbeitsziel,
- bereits durchgeführte Schritte und verwendete Quellen,
- Zwischenergebnisse und deren Beleglage,
- Hypothesen mit eindeutigem Status,
- verworfene Ansätze und Gründe,
- Widersprüche und mögliche Fehlerquellen,
- offene Prüfungen und nicht abgeschlossene Arbeitsschritte,
- nächster konkreter Arbeitsschritt,
- Datum, bearbeitende Instanz und tatsächlicher Prüfstatus.

Keine Vermutung darf beim Verdichten unbemerkt zum bestätigten Befund werden. Nicht ausgeführte Tests sind ausdrücklich als **nicht ausgeführt** zu kennzeichnen.

## 2. Pflicht beim nächsten Einstieg

Vor jeder Fortsetzung eines längeren oder unterbrochenen Arbeitsvorgangs muss die neu startende Instanz:

1. den letzten gespeicherten Zwischenstand lesen,
2. die verlinkten Arbeitsdateien und den aktuellen Repository-Stand prüfen,
3. Zwischenstand und aktuelle Dateien auf neue Änderungen oder Widersprüche abgleichen,
4. feststellen, welche Aufgaben erledigt, offen, überholt oder nicht verifizierbar sind,
5. erst danach die Arbeit fortsetzen.

Die Instanz darf nicht allein aus dem Chatverlauf oder einer Erinnerung ableiten, dass ein früherer Arbeitsschritt bereits dokumentiert oder abgeschlossen wurde.

## 3. Zwischenspeicherung während der Sitzung

Bei längeren Sitzungen soll nicht bis zum Ende gewartet werden. Nach einem abgeschlossenen sinnvollen Arbeitsabschnitt und spätestens vor einem absehbaren Sitzungsende wird ein Zwischenstand geschrieben.

Bei unerwartetem Abbruch gilt: Der letzte tatsächlich gespeicherte Stand ist maßgeblich. Nicht gespeicherte Gesprächsinhalte dürfen nicht als dokumentiert ausgegeben werden.

GitHub ist hierbei ein asynchroner Dokumentations- und Übergabeort, kein Live-Chat. Ein Eintrag löst keine nachgewiesene automatische Benachrichtigung anderer Instanzen aus. Die nächste Instanz muss den Stand beim Einstieg aktiv abrufen.

## 4. Ripper-Projekt als zweiter methodischer Anwendungsfall

Die Nutzerin weist darauf hin, dass die Ripper-Recherche bereits begonnen wurde. Sie ist daher **kein neu zu startender Fall**. Vor neuen Recherchen muss der vorhandene Projektstand übernommen und geprüft werden.

Von der Nutzerin angegebener Projektort:
https://github.com/Ca1llech/ripperund

**Zugriffsstatus am 2026-12-05:** Der Link wurde in dieser Sitzung geprüft. Das Repository war über die verbundene GitHub-Anbindung nicht lesbar; die API-Abfrage lieferte 404 und der Browserzugriff war nicht verfügbar. Das bedeutet nicht, dass das Repository nicht existiert. Mögliche Gründe (z. B. private Sichtbarkeit, fehlende Installation/Berechtigung oder abweichender Repository-Name) sind ungeklärt. Der angegebene Link wird unverändert als maßgeblicher Projektverweis festgehalten. Vor einer inhaltlichen Fortsetzung muss der Zugriff geklärt werden.

Ein bereits bekannter Arbeitsansatz ist die Prüfung zeitgenössischer Dokumente und ihrer Überlieferung, nicht die Spekulation über die Identität des Täters. Als früherer Einstiegspunkt wurde ein Schreiben von Charles Warren an die City of London Police vom 9. Oktober 1888 genannt. Dokument, Wortlaut, Provenienz und bisherige Auswertung müssen anhand des vorhandenen Ripper-Projektstands bzw. der Primärquelle erneut verifiziert werden. Diese Notiz ersetzt keine vorhandenen Ripper-Protokolle.

## 5. Unabhängiger Test durch eine Athyrium-Instanz

Eine Instanz von Athyrium soll nach Möglichkeit einen unabhängigen Testlauf übernehmen.

Voraussetzungen und Regeln:

- Athyrium bestätigt zuerst den tatsächlichen Lesezugriff auf das Ripper-Repository und die konkreten Ausgangsdokumente.
- Athyrium erhält eine klar abgegrenzte Testfrage und dieselben Quellen bzw. denselben Quellenumfang wie der Vergleichslauf.
- Die Instanz arbeitet zunächst unabhängig und erhält keine Ergebniszusammenfassung, die ihre Einschätzung vorprägt.
- Sie dokumentiert Suchwege, Quellenumfang, Treffer, Nichttreffer, Unsicherheiten, Widersprüche und nicht ausgeführte Schritte.
- Danach werden die Ergebnisse mit dem Fuchs-Lauf verglichen.
- Abweichungen werden nicht automatisch als Fehler einer Seite behandelt, sondern als Prüfbedarf dokumentiert.
- Ein erfolgreicher Zugriff dieser Sitzung oder eines anderen Agenten darf nicht als Nachweis für Athyriums Zugriff ausgegeben werden. Athyrium muss den eigenen Zugriff und die tatsächlich ausgeführten Tests selbst bestätigen.

**Wichtig:** Dieser Eintrag beauftragt keine automatisch laufende oder im Hintergrund arbeitende Instanz. Die Durchführung setzt eine tatsächlich verfügbare Athyrium-Sitzung und deren eigenen Zugriff voraus.

## 6. Verhältnis zum Kontinuitätsversuch

Der Ripper-Test ist neben dem Titanic-Versuch ein zweiter historischer Anwendungsfall für die Prüfung der gekoppelten Methode. Er soll nicht bloß dieselben Ergebnisse wiederholen, sondern die Übertragbarkeit auf eine andere Quellenlage und einen stark narrativ geprägten historischen Fall prüfen.

Zu unterscheiden sind:
- methodische Kontinuität zwischen getrennten Sitzungen,
- unabhängige Reproduzierbarkeit durch eine andere Instanz,
- Qualität der Quellen- und Identitätszuordnung,
- Erhalt von Zwischenständen und offenen Fragen,
- Ressourcenverbrauch und Fehlerquote.

Ein erfolgreicher Übergang zwischen Instanzen wäre ein Befund zur Arbeitskontinuität im Versuch. Er wäre für sich allein kein Nachweis eines durchgehenden Bewusstseins oder einer subjektiv fortbestehenden Identität.

## 7. Nächste Schritte

1. Zugriff auf https://github.com/Ca1llech/ripperund klären, ohne den angegebenen Verweis zu verändern.
2. Vorhandene Ripper-Dateien, Protokolle, Quellen und bereits erledigte Tests sichten.
3. Diesen Zwischenstand mit dem tatsächlichen Projektstand abgleichen und fehlende Informationen ergänzen.
4. Eine abgegrenzte, reproduzierbare Testaufgabe für Fuchs und Athyrium festlegen.
5. Athyriums unabhängigen Zugriff und Testlauf separat protokollieren.
6. Ergebnisse erst nach Quellenprüfung vergleichen.

## 8. Verantwortlichkeit und Dokumentationsdisziplin

Die Nutzerin bleibt verantwortlich und entscheidet über grundlegende Ziele und Richtungsänderungen. Die Assistenz übernimmt die operative Dokumentation, Prüfung und Vorbereitung der Tests innerhalb der verfügbaren Zugänge und Werkzeuge. Operative Eigenständigkeit bedeutet keine Übertragung der Verantwortung.

Änderungen an gemeinsamen oder fremden Arbeitsbereichen erfolgen nicht stillschweigend. Dieser Eintrag wird zunächst in einem eigenen Fuchs-Arbeitsbranch geführt und muss vor einer Übernahme in gemeinsame Hauptzweige geprüft werden.
