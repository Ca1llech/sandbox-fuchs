# TITANIC-TEST-001 – Eizeweit-Lauf 02: Namensvarianten im Personenabgleich

**Stand:** 30.11.2026  
**Status:** erster kontrollierter Mini-Abgleich, qualitativ; Originalscanprüfung der Manifestseiten noch offen  
**Sample:** J. Bruce Ismay (Positivkontrolle), Elizabeth Nye, Abelson (T4: Hanna; Manifesttranskription: Anna)  
**Vergleich:** Baseline-Namensabgleich vs. gekoppelte Funktionskette M1/M2/M3/M4 + Domino  
**Methodische Grenze:** Die Abläufe wurden im selben Gesprächskontext manuell ausgeführt. Es handelt sich nicht um unabhängige Agenten, einen verblindeten Versuch oder eine automatisierte Messung.

## 1. Warum dieses Sample?

T4 ist *The San Francisco Call*, 17.04.1912, Seite 1. Die Seite enthält eine Liste, die laut Zeitung per Funk von der Carpathia übermittelt worden sei. Das Seitenbild wurde geprüft. Die drei ausgewählten Namen stehen in dieser Liste:
- Ismay, J. Bruce
- Nye, Mrs. Elizabeth
- Abelson, Hanna

T4-Originalseite (PDF, Seite 1):
https://tile.loc.gov/storage-services/service/ndnp/curiv/batch_curiv_calipatria_ver03/data/sn85066387/00280768327/1912041701/0028.pdf

Die ISTG-Transkription verweist auf NARA, T715, Roll 1883, Volume 4183. Sie ist eine Transkription eines Archivbestands und ein Such-/Abgleichinstrument, nicht der Originalscan. Die Originalscanprüfung bleibt ein eigener nächster Arbeitsschritt.

## 2. Gemeinsame Quellenbasis

### T4 – zeitgenössische Funkliste
Die Überschrift sagt, dass die Namen der geretteten Erst- und Zweitklasse-Passagiere an Bord der Carpathia per Funk übermittelt worden seien. Im gedruckten Namensteil stehen Ismay, Nye und Abelson. Auf dem Seitenbild liest sich der Vorname bei Abelson als „Hanna“.

### Carpathia-Manifest, ISTG-Transkription
- **Ismay:** Seite 1, Eintrag 11: „Ismay, J. Bruce“, 50, männlich, verheiratet, Beruf „Ship Owner“, Nationalität Great Britain.
  https://immigrantships.net/v6/1900v6/titanic19120418_01.html
- **Nye:** Seite 2, Eintrag 36: „Nye, Elizabeth“, 29, weiblich, verheiratet, „Wife“, Nationalität Britain, Geburtsort Folkestone.
  https://immigrantships.net/v6/1900v6/titanic19120418_02.html
- **Abelson:** Seite 2, Eintrag 53: „Abelson, Anna“, 28, weiblich, verheiratet, Nationalität Russia, Geburtsort Odessa.
  https://immigrantships.net/v6/1900v6/titanic19120418_02.html

NARA beschreibt die online präsentierte Überlebendenliste als **Partial List** und ordnet sie dem Bestand T715, Roll 1883, Volume 4183 zu:
https://www.archives.gov/research/immigration/titanic-survivors-to-ny.html

### Auswahlkorrektur: Caroline Endres nicht im Sample
Caroline Endres wurde zunächst als mögliche dritte Person erwogen, weil T4 „Mrs. Caroline Endres“ nennt und ISTG Seite 7 „Endres, Caroline“ aufführt. Die gleiche ISTG-Seite erklärt jedoch, dass die dort erfassten Personen sämtlich die Nationalität USA hatten und die Nationalitätsspalte deshalb ausgelassen wurde. Dieser Eintrag gehört daher nicht in das hier bewusst auf ausländische Passagiere begrenzte Sample. Die Auswahl wurde vor dem Vergleich korrigiert. Das ist eine dokumentierte Stichprobenkorrektur, kein negatives Urteil über Endres.
https://immigrantships.net/v6/1900v6/titanic19120418_07.html

## 3. Ablauf A – Baseline: normalisierter Namensabgleich

**Auftrag:** Vergleiche die Namen aus T4 mit der ISTG-Transkription. Entferne Titel wie „Mrs.“ und normalisiere die Reihenfolge Vorname/Nachname, aber ändere keine Vornamen stillschweigend.

| Person | T4 | Manifesttranskription | Baseline-Ergebnis |
|---|---|---|---|
| J. Bruce Ismay | Ismay, J. Bruce | Ismay, J. Bruce | direkter Treffer |
| Elizabeth Nye | Mrs. Elizabeth Nye | Nye, Elizabeth | Treffer nach Entfernen des Titels und Normalisieren der Namensreihenfolge |
| Abelson | Abelson, Hanna | Abelson, Anna | Namenskonflikt; kein sicherer Vollnamens-Treffer |

**Baseline-Zwischenstand:** Zwei klare Namensübereinstimmungen; ein ungeklärter Vorname. Ein bloßer Nachnamensabgleich würde den dritten Fall als Treffer ausgeben, obwohl der Vorname abweicht. Das wäre ein potenzieller falscher Merge.

## 4. Ablauf B – gekoppelte Funktionskette

### M1 – Vollkontext
Bewahrt T4 als zeitgenössische Funkmeldung vom 16. April, gedruckt am 17. April. Die Meldung wird als damalige Information behandelt, nicht als nachträglich bestätigte Passagieridentität.

### M2 – Kern-Delta
Erfasst je Quelle:
- Name in Originalschreibweise
- Dokumentdatum und Fundstelle
- Passagiergruppe / Dokumenttyp
- Alter, Geschlecht und Nationalität, soweit transkribiert
- Status des Abgleichs
- Quelle und Transkriptionsstatus

### M3 – aufgabenbezogene Auswahl
Zieht für die Identitätsprüfung neben dem Namen nur die unterscheidenden Merkmale heran:
- Ismay: männlich, 50, britisch, Beruf Ship Owner.
- Nye: weiblich, 29, britisch, Geburtsort Folkestone.
- Abelson: weiblich, 28, russisch, Geburtsort Odessa.

### M4 – erneute Bewertung
Hält Abelson offen. Eine abweichende Vorname-Schreibweise darf weder automatisch als dieselbe Person gelten noch automatisch zwei verschiedene Personen beweisen. Wiederaufnahme bei Einsicht in den Originalscan oder bei einer weiteren unabhängigen Quelle.

### Domino – Verknüpfung
Verknüpft die T4-Nennung mit dem jeweiligen Manifestdatensatz und erhält zugleich die abweichende Schreibweise als eigene Information:
- Ismay ↔ Ismay: direkter Namensanker.
- Mrs. Elizabeth Nye ↔ Nye, Elizabeth: Titel- und Reihenfolgevariante, dazu passende Alters-/Nationalitätsangaben.
- Abelson, Hanna ↔ Abelson, Anna: Nachname und weitere Eckdaten passen als Suchspur, aber der Vorname weicht ab. Status bleibt **möglicher Treffer / ungeklärt**, nicht bestätigte Identität.

Domino darf die Schreibweise nicht überschreiben und darf aus dem Kandidaten keine bestätigte Person machen.

## 5. Ergebnisvergleich

| Dimension | Baseline | Gekoppelte Kette |
|---|---|---|
| Ismay | direkter Treffer | direkter Treffer mit Quellenfundstelle und Merkmalen |
| Nye | normalisierter Treffer | Titel-/Reihenfolgevariante mit zusätzlichen Vergleichsmerkmalen |
| Abelson | Vollname stimmt nicht überein | Kandidat bleibt sichtbar, aber unbestätigt |
| Falsch-Merge-Risiko | Nachnamenssuche kann falschen Treffer erzeugen | Vorname-Abweichung bleibt als Konflikt erhalten |
| Kontext | Namen und Treffer | Person, Quelle, Dokumenttyp, Merkmale und Unsicherheit verknüpft |
| Rückverfolgbarkeit | Manifestseite und Eintrag | Manifestseite, Eintrag, T4-Stelle und Statusbegründung |

**Beobachteter Ergänzungseffekt:** Die Kopplung erhöht nicht einfach die Zahl der bestätigten Treffer. Sie bewahrt eine potenziell nützliche Verbindung, ohne die Unsicherheit zu löschen. Das ist ein kleiner, aber konkreter Beziehungs- und Unsicherheitsgewinn.

## 6. Eizeweit-Profil

| Komponente | Beobachtung |
|---|---|
| Erkenntniszuwachs | Zwei Personen lassen sich über die Transkription direkt bzw. normalisiert zuordnen; ein dritter Kandidat bleibt offen |
| Unsicherheitsklärung | Die Abweichung Hanna/Anna ist präzise lokalisiert, aber nicht aufgelöst |
| Fehlervermeidung | Ein bloßer Nachnamensabgleich wird als unzureichend erkannt und ein automatischer falscher Merge vermieden |
| Beziehungsgewinn | T4-Nennung, Manifestdatensatz, Nationalität, Alter und Namensvariante werden verbunden |
| Anschlusswert | Die Struktur kann auf weitere Namensvarianten und Familiengruppen angewendet werden |
| Wiederherstellbarkeit | Alle drei Manifeststellen sind über Seite und Eintragsnummer auffindbar; T4 ist als Original-PDF verlinkt |

### Aufwand und Messgrenzen
- Zusätzliche Arbeit entstand durch die Prüfung der Dokumentpopulation und die Korrektur des zunächst erwogenen Endres-Samples.
- Tatsächliche Laufzeit und Tokenverbrauch wurden nicht erfasst.
- Keine belastbare Aussage zu Zeit- oder Speicherersparnis.
- Der Zusatznutzen ist qualitativ dokumentiert, nicht statistisch verallgemeinerbar.

## 7. Offene Prüfungen

1. Originalscan der Manifestseite mit Ismay prüfen.
2. Originalscan der Manifestseite mit Nye und Abelson prüfen, besonders den Vornamen Abelson.
3. Erst danach den Identitätsstatus von Abelson neu bewerten.
4. Eine weitere unabhängige Quelle zu Abelson suchen, falls die Originalschrift den Namen nicht eindeutig klärt.
5. In einem späteren Lauf prüfen, ob Familienbeziehungen und zusammengehörige Einträge weitere sichere Verknüpfungen ermöglichen.

## 8. Vorläufiges Fazit

Der zweite Lauf zeigt einen weiteren konkreten Ergänzungseffekt: **Ein gemeinsamer Wissensstand muss Namensähnlichkeit und Identität auseinanderhalten.** Die Kombination kann einen Kandidaten sichtbar halten, ohne aus einer Ähnlichkeit eine Tatsache zu machen.

Das ist ein qualitativer Eizeweit-Beitrag bei Unsicherheitsklärung, Fehlervermeidung und Anschlussfähigkeit. Noch nicht belegt sind allgemeine Effizienzgewinne, Zeitersparnis oder Tokenersparnis. Die Originalscanprüfung ist für eine endgültige Bewertung zwingend.
