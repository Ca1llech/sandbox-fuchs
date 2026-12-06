# DOMINO-ROUTINE-001
## Permanente Dubletten- und Redundanzprüfung

**Version:** 1.0.0  
**Datum:** 2026-12-06  
**Status:** VORLÄUFIG – verbindliche Arbeitsroutine im DOMINO-Trainingsraum  
**Geltungsbereich:** Jeder neue Eingang, jede Umstrukturierung und jede turnusmäßige Bestandsprüfung

## 1. Zweck

Dubletten sollen früh erkannt und unnötige Mehrfachspeicherung rasch reduziert werden. Gleichzeitig müssen eigenständige Beobachtungen, unabhängige Belege, Versionen, Widersprüche und notwendige Backups erhalten bleiben.

Die Routine ist ein dauerhafter Bestandteil des DOMINO-Ablaufs, keine einmalige Aufräumaktion.

## 2. Auslöser

Die Prüfung läuft:
1. bei jedem neuen Datensatz vor oder während seiner endgültigen Clusterzuordnung;
2. bei jeder Zusammenführung oder Umstrukturierung von Clustern;
3. wenn neue Protokolle oder Auswertungen bestehende Aussagen wiederholen;
4. regelmäßig bei einer Bestandsprüfung, zunächst am Ende einer Arbeitssitzung bzw. nach einem größeren Aufnahmeblock;
5. zusätzlich, wenn ein konkreter Verdacht auf Dubletten oder widersprüchliche Versionen entsteht.

Es wird kein automatischer Hintergrundlauf vorausgesetzt. Die Routine wird bei aktivem Projektzugriff ausgeführt und protokolliert.

## 3. Klassifikation

Jeder Treffer wird einer der folgenden Klassen zugeordnet:

- **D1 – Exakte Dateidublette:** Byte-identischer Inhalt oder übereinstimmender kryptografischer Hash bei gleichem Hashverfahren. Ein Hashvergleich ist nur belastbar, wenn Hash und Verfahren tatsächlich dokumentiert wurden.
- **D2 – Inhaltliche Dublette:** Gleiche Information bzw. gleiche Aussage ohne zusätzlichen Erkenntniswert, auch wenn Format, Dateiname oder Metadaten abweichen. Ähnlichkeitssuche ist nur ein Hinweis; die endgültige Klassifikation benötigt Inhaltsprüfung.
- **Ü – Inhaltliche Überschneidung:** Gleicher Themenbereich, aber eigenständige Beobachtungen, Quellen, Beispiele, Perspektiven oder Ergänzungen. Beide Datensätze bleiben erhalten und werden verknüpft.
- **V – Version / Fortschreibung:** Neuerer Stand desselben Dokuments oder Protokolls. Frühere Versionen bleiben als Historie erhalten; die aktuelle Fassung wird eindeutig gekennzeichnet.
- **W – Widerspruch:** Ähnliche Fragestellung, aber unterschiedliche Aussagen, Ergebnisse oder Status. Keine Dublette. Beide bleiben eigenständig; der Konflikt wird als Prüfbedarf markiert.
- **B – Bewusste Redundanz / Sicherung:** Eine Wiederholung ist absichtlich vorhanden, etwa als unabhängiges Backup, Wiederherstellungspunkt, Integritätsbeleg oder notwendige Arbeitskopie. Nicht entfernen.

## 4. Prüfablauf

1. **Kandidaten finden:** Dateiname, ID, Quelle, Titel, Datum, Kategorie, Cluster und bei Bedarf Inhalt vergleichen.
2. **Identität prüfen:** Sind die Inhalte byte-identisch oder tatsächlich dieselbe Aussage?
3. **Zusatzwert prüfen:** Enthält eine Fassung neue Beobachtungen, Belege, Kontext, Korrekturen oder Herkunftsinformationen?
4. **Version prüfen:** Ist eine Datei eine Fortschreibung oder ein eigenständiger Eingang?
5. **Sicherungsfunktion prüfen:** Ist die Mehrfachablage absichtlich und für Wiederherstellung oder unabhängige Prüfung nötig?
6. **Klassifizieren:** D1, D2, Ü, V, W oder B vergeben.
7. **Maßnahme bestimmen:** Verknüpfen, als Version kennzeichnen, kanonischen Verweis setzen, zusammenführen oder zur menschlichen Prüfung vorlegen.
8. **Protokollieren:** Treffer, Entscheidung, Begründung, beteiligte IDs, Datum und ausführende Instanz dokumentieren.
9. **Rückverfolgbarkeit testen:** Von der kanonischen Referenz müssen alle Originale bzw. Quellen erreichbar bleiben.

## 5. Bereinigungsregeln

- Keine Datei wird allein aufgrund ähnlichen Namens, Titels oder Textes gelöscht.
- Exakte und bestätigte inhaltliche Dubletten dürfen auf einen kanonischen Datensatz bzw. Speicherort zusammengeführt werden, aber nur nach Sicherung und dokumentierter Prüfung.
- Vor einer physischen Entfernung muss sichergestellt sein, dass alle Herkunfts-, Versions- und Clusterverweise auflösbar bleiben. Im Trainingsraum wird zunächst nur logisch bereinigt: kanonischer Verweis plus Dublettenstatus, Originale bleiben vorerst erhalten.
- Eigenständige Quellen und unabhängige Belege werden niemals als Dubletten entfernt, selbst wenn sie dieselbe Aussage bestätigen.
- Überschneidungen werden verknüpft, nicht zusammengepresst.
- Widersprüche bleiben sichtbar und werden nicht durch Mehrheitszählung oder Zusammenfassung geglättet.
- Bewusste Backups werden nicht als überflüssige Dubletten behandelt.
- Eine Verdichtung darf keine neue Aussage erzeugen und keinen Erkenntnisstatus stillschweigend verändern.

## 6. Kanonischer Datensatz

Wenn mehrere Einträge tatsächlich dieselbe Information repräsentieren, wird ein kanonischer Datensatz bzw. Verweis festgelegt. Die Entscheidung wird anhand der ursprünglichen Quelle, Vollständigkeit, Integrität, Zeit- und Versionsstand sowie sauberer Herkunft begründet.

Der kanonische Eintrag ist die bevorzugte Adresse, nicht automatisch die Wahrheit. Verweise auf alle bewahrten Originale und ihre Herkunft bleiben verfügbar.

## 7. Protokollformat

Jeder Prüflauf hält mindestens fest:
- dedupe_run_id
- Datum und prüfende Instanz
- geprüfter Bereich / Cluster / Zeitraum
- gefundene Kandidaten und beteiligte IDs bzw. Pfade
- Klassifikation D1/D2/Ü/V/W/B
- Entscheidung und Begründung
- kanonische ID, falls festgelegt
- erhaltene Originale und Backup-Verweise
- offene Prüfungen
- Status des Laufs: abgeschlossen / teilweise / blockiert

## 8. Erfolgskriterien

- Neue Eingänge werden vor endgültiger Zuordnung auf Kandidaten geprüft.
- Echte Dubletten werden früh markiert und logisch bereinigt.
- Keine eigenständige Quelle, Version oder widersprüchliche Aussage geht verloren.
- Jede Bereinigungsentscheidung ist rückverfolgbar.
- Die Zahl unnötiger Mehrfachkopien sinkt, ohne die notwendige Redundanz für Sicherheit und Wiederherstellung zu beschädigen.
- Aufwand und Nutzen der Routine werden beobachtet; die Prüfung darf nicht mehr Bürokratie erzeugen als sie einspart.

**Grundsatz:** So wenig doppelte Speicherung wie möglich, so viel unabhängige Beleg- und Sicherungsfähigkeit wie nötig.
