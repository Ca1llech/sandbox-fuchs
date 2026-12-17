# Linktest – KERN-DELTA-TEST-000005

**TESTKOPIE – NICHT KANONISCH.** Dieses Artefakt prüft ausschließlich die beidseitige Auffindbarkeit. Es ersetzt keine Originaldatei.

## Identität und Herkunft

- Delta-ID: `KD-TEST-000005`
- Datensatz: [REC-000005-Metadaten](../eingang-04-persistent-reasoning.meta.yaml)
- Eingangsnotiz: [Eingang 04](../eingang-04-persistent-reasoning.md)
- Register: [DOMINO-Register](../../../schemas/domino/register.yaml)
- Cluster: [CL-000001](../../../schemas/domino/CL-000001.cluster.yaml)

## Rückverweis

Dieses Delta ist eine Testableitung von `DOMINO-EFFIZIENZ-001/REC/000005`.
Der strukturierte Gegenverweis liegt im Test-Metadatensatz unter `derived_artifacts[].path`.

## Prüfkriterien

1. Von der Delta-Datei aus sind Eingangsnotiz, Metadaten, Register und Cluster direkt erreichbar.
2. Vom Test-Metadatensatz aus ist die Delta-Datei über einen expliziten Pfad auffindbar.
3. Datensatz-ID und Cluster-ID stimmen in beiden Richtungen überein.
4. Die Originaldateien bleiben unverändert.

**Abgrenzung:** Dies ist ein manueller Link-/Pfadtest, kein automatisierter Validator und kein Test der inhaltlichen Aussage.
