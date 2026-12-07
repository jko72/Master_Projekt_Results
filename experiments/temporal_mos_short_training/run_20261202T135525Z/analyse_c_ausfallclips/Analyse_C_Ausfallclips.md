# Variante C auf drei Ausfall- und Vergleichsclips

**Der trainierte C-Checkpoint fehlt.** Der reale Pilot von `local-1977974` (Seed 42, 300 Updates) hielt das Modell im Arbeitsspeicher. Am letzten Update berechnete er per `argmax` Punktvorhersagen und speicherte aggregierte Zähler pro Frame. Der Lauf schrieb weder Modellzustand noch Logits oder Punktmasken. Der Prozess ist beendet. Die Suche im Run-Verzeichnis, Workspace und temporären Verzeichnis ergab keinen zugehörigen Export. Die dokumentierten Modell-Hashes betreffen die gemeinsame Initialisierung. Für den trainierten C-Zustand sind damit Pfad und SHA-256 offen. [Pilotimplementierung](../../../../tools/temporal_mos_short_pilot.py#L131) · [Laufprotokoll](../protocol.json) · [Abschlussstatus](../status.json)

Die archivierten TP, FP und FN wurden je Clip neu summiert. Für alle 36 Frames und alle drei Bedingungen stimmen die neu berechnete Punktbasis, die Anzahl gelabelter Moving- und Static-Punkte, die History-Belegung sowie die Überdeckung mit dem Pilot überein. Verwendet wurden SemanticKITTI 08, XYZRI, LMNet 64 × 512, Offset 8, `solve(T_current, T_history)` und direkte Rückprojektion auf gültige gelabelte Punkte. Bei Fremdhistorie wurde der gespeicherte Donor-Frame auf den eigenen Donor-Current bei `donor_frame + 8` ausgerichtet. Die archivierten Punktzähler können erst mit den Originalgewichten per Inferenz unabhängig bestätigt werden. [Frame-Abgleich und Donor-IDs](frame_messungen.csv) · [Archivierte Zähler](../real_pilot.csv)

## Vergleich bei der ursprünglichen Schwelle 0,5

| Clip | Moving-Anteil der Punkte | Echte History, TP / FP / FN | Maskiert, TP / FP / FN | Fremd, TP / FP / FN | Moving-IoU echt / maskiert / fremd |
|---|---:|---:|---:|---:|---:|
| 000212–000223 | 1,49 % | 0 / 168.507 / 21.397 | 7.584 / 392.756 / 13.813 | 1.681 / 228.582 / 19.716 | 0,00 / 1,83 / 0,67 % |
| 002004–002015 | 1,69 % | 0 / 84.106 / 24.606 | 7.085 / 403.190 / 17.521 | 0 / 133.544 / 24.606 | 0,00 / 1,66 / 0,00 % |
| 001637–001648 | 4,53 % | 51.549 / 62.120 / 11.403 | 48.338 / 113.273 / 14.614 | 47.212 / 88.769 / 15.740 | 41,22 / 27,43 / 31,12 % |

In den beiden Ausfällen liegen alle vorhandenen Fehlalarme über 0,5, während alle bewegten Punkte höchstens 0,5 erreichen. Jede niedrigere Schwelle, die überhaupt bewegte Punkte zurückholt, übernimmt deshalb mindestens diese Fehlalarme. Selbst bei vollständigem Recall läge die Precision höchstens bei **11,27 %** bzw. **22,63 %**. Der Moving-Anteil in der Tabelle ist die Referenz für AP. AP, PR-Kurven, Abstände zur Schwelle und gepaarte Score-Differenzen im Objekt und im statischen Ring bleiben ohne Scores offen. [Clip-Metriken und Precision-Grenzen](clip_metriken.csv)

## Räumliche Unterstützung und Wirkung der History

Der Legacy-Encoder führt über vier Poolingstufen auf 4 × 32 Zellen. Dort liegen `delta` und die nativen MOS-Logits, die der räumliche Kopf anschließend bilinear mit `align_corners=False` auf 64 × 512 hochskaliert. Eine Zelle in der folgenden Geometrieauswertung entspricht der 16 × 16-Region des tatsächlichen Max-Poolings der Gültigkeitsmaske. Die Objektfläche besteht aus den LMNet-Gewinnerpixeln der gelabelten Instanz. Der statische Anteil zählt statische Pixel unter den gelabelten Gewinnerpixeln in den berührten Zellen. Der statische Ring umfasst die zwei umliegenden Pixel mit gültigem statischem Label, azimutal umlaufend. Für 24 bewegte Punkte ohne Instanz-ID im zweiten Clip wurden projizierte 8-zusammenhängende Komponenten pro Frame gebildet. [Kopf und Hochskalierung](../../../../tools/temporal_mos_short_core.py#L23) · [Instanzmessungen je Frame](instanz_pro_frame.csv) · [Instanzaggregate](instanz_aggregate.csv)

| Clip, Instanz | Mediane Distanz | Objektpixel / berührte Zellen | Statische Pixel in den Zellen | Echte History am Objektstrahl | Objektzellen mit derselben historischen ID im lokalen Fenster |
|---|---:|---:|---:|---:|---:|
| 000212, ID 7 | 3,51 m | 520 / 8,5 | 69,1 % | 35,1 % | 0,0 % |
| 002004, ID 13 | 3,00 m | 420 / 7,5 | 67,3 % | 75,5 % | 68,8 % |
| 002004, ID 14 | 9,35 m | 79 / 2,5 | 86,0 % | 95,7 % | 100,0 % |
| 001637, ID 11 | 3,44 m | 1.336 / 15 | 48,6 % | 63,5 % | 60,0 % |

Die Tabelle verwendet Frame-Mediane je Instanz. Über die drei Clips hatten **alle 443 berührten Instanz-Frame-Zellen** mindestens einen gültigen Kandidaten aus echter History, unabhängig von seiner Instanz-ID. Nur 117 von 21.397 bzw. 123 von 24.606 bewegten Punkten der Ausfälle projizieren auf ein Pixel mit statischem Gewinner. Die bewegten Regionen bleiben also im Eingangsraster großteils sichtbar. Die Stelle, an der vorhergesagte Schwerpunkte gegenüber der Ground Truth abweichen, erfordert die nativen und hochskalierten Logits. [Frame- und Instanzmessungen](instanz_pro_frame.csv)

- **Ausfall 1, 000212–000223.** ID 7 enthält alle bewegten Punkte. In Frame 000216 liefert die echte History 440 Rohpunkte dieser ID und 230 Gewinnerpixel, aber keine historische Zelle dieser ID im lokalen Fenster der sieben Current-Objektzellen. Allgemein gültige Kandidaten liegen in allen sieben Fenstern. Auf gemeinsam belegten Strahlen beträgt der mediane absolute Tiefenunterschied am Objekt 8,79 m und im statischen Ring 0,22 m. Das stützt die Erklärung einer fehlenden lokalen Objektkorrespondenz bei vorhandenem geometrischem Kontrast. In Frame 000221 erkennt die Maske 2.450 von 2.602 bewegten Punkten, die echte History 0. Im Clip senkt echte History die FP gegenüber Maskierung netto um 224.249 und verdrängt sämtliche 7.584 mit Maske erkannten bewegten Punkte aus der positiven Klasse. Wie weit deren Scores unter 0,5 liegen, bleibt offen. [Frame 000216](clip_000212_eingabegeometrie.png)
- **Ausfall 2, 002004–002015.** In Frame 002005 trifft das lokale Fenster von ID 13 an **8/8** Objektzellen auf dieselbe historische ID. Trotzdem bleiben alle 1.462 bewegten Punkte dieser Instanz unerkannt. Sie hat 361 Gewinnerpixel, und 79,3 % der gelabelten Pixel in ihren Zellen sind statisch. ID 14 bleibt ebenfalls unerkannt. Im Clip hat diese kleinere Instanz im Median 95,7 % History-Belegung auf ihren Strahlen und 100 % lokale Unterstützung durch dieselbe ID. Fehlende lokale Objektkorrespondenz erklärt daher diesen zweiten Ausfall nicht generell. Die stärkere Mischung mit Hintergrund ist mit einem räumlichen Trennproblem vereinbar. In Frame 002013 erzielt Maskierung 2.115 von 2.400 TP, echte und fremde History jeweils 0. Über den Clip sinken die FP mit echter History gegenüber Maskierung netto um 319.084. [Frame 002005](clip_002004_eingabegeometrie.png)
- **Vergleichsclip, 001637–001648.** Das große Auto ID 11 liefert 60.898 von 62.952 bewegten Punkten. Aus den Frame-Zählern stammen mindestens **49.495 der 51.549 TP** von diesem Auto, also mindestens 96,0 %. Es belegt im Median knapp dreimal so viele Gewinnerpixel wie die größeren Instanzen der Ausfälle und hat weniger statischen Hintergrund in seinen Zellen. Die kleinen IDs 25 und 26 belegen im Median nur zwei bzw. eine Zelle. Ihr individueller Recall bleibt offen. Echte History erhöht den Clip-Recall von 76,79 % auf 81,89 % und senkt die FP netto um 51.153. In Frame 001640 gibt es zugleich **343 TP weniger** und 10.272 FP weniger als mit Maske. Auch im erfolgreichen Clip kann echte History somit an einzelnen Frames bewegte Punkte aus der positiven Klasse verdrängen. [Frame 001640](clip_001637_eingabegeometrie.png)

## Reproduktion

Vier Quelldateien stimmen mit den archivierten SHA-256 überein. Basiscommit `fd2e1121c6e37a10be5664a5ecc0377627e8f3d6`. SHA-256 der archivierten `real_pilot.csv` `bb373064cc43334d8e61431ffb81ce97c6a161451eb632ded1b9bc8356037548`. Die Abbildungen wählen pro Clip den Frame mit der kleinsten Abweichung vom Median der Moving-Punktzahl, bei Gleichstand die kleinere Frame-ID. Sie zeigen Current, Ground-Truth-Konturen und Eingabegeometrie auf identischen Skalen. Die räumliche Lage hoher Fehlalarme lässt sich aus den archivierten Zählern nicht rekonstruieren. [Quellen und Frameauswahl](quellen.json)

```sh
run=experiments/temporal_mos_short_training/run_20261202T135525Z
python tools/analyze_c_failure_geometry.py --run "$run" \
  --dataset-root data/datasets/SemanticKitti \
  --output "$run/analyse_c_ausfallclips_repro"
```

## Ein nächster Test

**Gepaarter Logit-Trace vor und nach der Hochskalierung auf genau denselben 36 Frames, sobald die Originalgewichte vorliegen.** Erneut die archivierten Punktzähler bei 0,5 bestätigen und an denselben Objekt-, Ring- und Hintergrundpunkten verfolgen, wo die korrekte History den Moving-Logit relativ zu Maske und Donor verschiebt. Der Test trennt ein früh falsch platziertes Signal im nativen 4 × 32-Kopf von einer erst bei Hochskalierung, Punktzuordnung oder Schwelle sichtbar werdenden Abweichung.
