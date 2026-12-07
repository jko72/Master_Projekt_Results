# Vergleich Delta-Decoder und Skips

## Alt aus Epoche 57 und A aus Epoche 50

Der abgeschlossene Job `local-2286744` vergleicht beide Modelle auf denselben 4.063 auswertbaren Frames der Sequenz 08. Mit korrekter History erreicht Alt **55,11 % punktweise Moving-IoU**, A **45,18 %**. Alt liegt damit **9,93 Prozentpunkte** vorn und erkennt **137.348** zusätzliche bewegte Punkte bei **165.757** weniger Fehlalarmen. Auf denselben Punkten liegen Precision, Recall und AP von Alt um 9,32, 8,31 und 7,47 Prozentpunkte höher.

| Arm | Archivierter Modellname | Epoche | Checkpoint | SHA-256 |
|---|---|---:|---|---|
| Alt | `salsanext_temporal_e2e` | 57 | `best_moving_iou.pt` aus Job 5779 | `0641c3790222e5d0f7150245a37df8ccf5c5d51be957f00a6c53fac92bb78fed` |
| A | `salsanext_temporal_delta` | 50 | `epoch_050.pt` mit 476.250 Updates | `f274e3dbefdc8cbea59bd57769eedff72751cfeedf009b4b1a1715468fab3810` |

Beide Checkpoints wurden mit ihrer archivierten Originalkonfiguration strikt geladen. Alt ist aus Epoche 57 und 100 verfügbar. Seine Raster-IoU beträgt im Log 53,82 % in Epoche 50 und 61,36 % in der ausgewerteten Epoche 57. Bei A beträgt sie 49,19 % in Epoche 50. Alt verwendete 19.130 Trainingsbeispiele und 1.196 Updates je Epoche, A 19.050 und 9.525. Beide Modelle verwenden LMNet-XYZRI, 64×2048, Papiernormalisierung und ego-kompensierte History mit Offset 8. Alt vergleicht auf 4×128 mit Radius 1 und übergibt das mit `gamma` modulierte Vergleichsmerkmal zusammen mit Current-Skips an seinen Decoder. A vergleicht auf 8×256 mit Radius 2 und leitet das unskalierte Delta direkt an den MOS-Kopf. Der Vergleich misst den Unterschied zwischen den verfügbaren Checkpoints. Der isolierte Beitrag der Architektur bleibt offen. [Checkpointinventar und Konfigurationspfade](../decoder_comparison_Alt57_A50_20261207T093651Z/inventar.json) · [Joblog](../decoder_comparison_Alt57_A50_20261207T093651Z/run.log)

Die Auswertung nutzt die eingefrorenen Frame- und Donor-IDs, dieselben 485.238.686 gültigen Originalpunkte je Modell und Bedingung, direkte LMNet-Rückprojektion ohne KNN und argmax. Mehrere Originalpunkte im selben Pixel teilen ein Logitpaar. AP wird aus der kontinuierlichen Logitdifferenz über die gültigen Punkte gepoolt. Die Paar- und Gesamtzähler wurden gegen die Einzelzeilen geprüft. Auf den 123 Monitorframes reproduziert A exakt TP und FN des Ankers. FP liegt bei 20.115 statt 20.113. [Frame-/Donor-Manifest](../decoder_comparison_Alt57_A50_20261207T093651Z/frame_donor_manifest.json)

| Arm | History | Frames | Moving-IoU | Precision | Recall | AP | TP | FP | FN |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Alt | Korrekt | 4.063 | 55,11235 % | 70,868 % | 71,255 % | 67,603 % | 1.177.833 | 484.176 | 475.140 |
| Alt | Fremd | 4.063 | 55,11218 % | 70,868 % | 71,255 % | 67,603 % | 1.177.831 | 484.179 | 475.142 |
| Alt | Maskiert | 4.063 | 55,11210 % | 70,868 % | 71,255 % | 67,603 % | 1.177.831 | 484.182 | 475.142 |
| A | Korrekt | 4.063 | 45,18139 % | 61,552 % | 62,946 % | 60,129 % | 1.040.485 | 649.933 | 612.488 |
| A | Fremd | 4.063 | 1,77138 % | 1,803 % | 50,523 % | 2,530 % | 835.127 | 45.492.686 | 817.846 |
| A | Maskiert | 4.063 | 16,31581 % | 23,692 % | 34,385 % | 26,075 % | 568.371 | 1.830.586 | 1.084.602 |

| Arm | Korrekt minus | IoU in pp | ΔTP | ΔFP |
|---|---|---:|---:|---:|
| Alt | Fremd | +0,00017 | +2 | −3 |
| Alt | Maskiert | +0,00025 | +2 | −6 |
| A | Fremd | +43,41002 | +205.358 | −44.842.753 |
| A | Maskiert | +28,86558 | +472.114 | −1.180.653 |

Alt zeigt unter beiden History-Interventionen praktisch dieselbe Punktleistung. Hooks am regulären Forward bestätigen für vier feste Frames veränderte History-Features, null belegte Attention-Zellen bei Maskierung und bitgleiche Current-Features. Trotz der veränderten History beträgt die größte beobachtete Logitdifferenz bei Alt nur 0,00256. Der mittlere Absolutwert von `gamma` im Checkpoint beträgt 0,00214. A reagiert stark auf beide Eingriffe. Der große Einbruch mit fremder History geht überwiegend auf zusätzliche Fehlalarme zurück. [Technische Interventionsprüfung](../decoder_comparison_Alt57_A50_20261207T093651Z/Alt57_Interventionspruefung.json) · [Gesamtmetriken](../decoder_comparison_Alt57_A50_20261207T093651Z/gesamtmetriken.csv) · [History-Differenzen](../decoder_comparison_Alt57_A50_20261207T093651Z/history_vergleiche.csv)

## Fehlalarme bei korrekter History

Der Ring umfasst die äußeren zwei Pixel in Chebyshev-Distanz um sichtbare bewegte Pixel. Azimut ist zirkulär, die Vertikale endet am Rasterrand. Die sichtbare Ground Truth verwendet den LMNet-Pixelgewinner mit der kleinsten Range. Gültige statische Kollisionspunkte hinter einem bewegten Pixel werden separat gezählt. Hintergrund und Ring gehören zu Frames mit bewegter Ground Truth. Die FP-Raten teilen durch die Zahl gültiger statischer Originalpunkte im jeweiligen Bereich.

| Bereich | Gültige statische Punkte | FP A | FP-Rate A | FP Alt | FP-Rate Alt | ΔFP A − Alt |
|---|---:|---:|---:|---:|---:|---:|
| Zwei-Pixel-Ring | 1.025.669 | 267.915 | 26,1210 % | 52.106 | 5,0802 % | +215.809 |
| Übriger Hintergrund derselben Frames | 340.168.176 | 210.246 | 0,0618 % | 225.477 | 0,0663 % | −15.231 |
| Frames ohne bewegte Ground Truth | 142.171.140 | 28.796 | 0,0203 % | 38.599 | 0,0271 % | −9.803 |
| Statische Kollisionen in bewegten Pixeln | 220.728 | 142.976 | 64,7747 % | 167.994 | 76,1091 % | −25.018 |

Der **Nettoüberschuss von A entsteht am Objektrand**. Die Ring-FP-Rate ist etwa 5,14-fach so hoch wie bei Alt. Die 215.809 zusätzlichen Ring-FP werden durch 50.052 weniger FP in den übrigen Bereichen teilweise ausgeglichen. In 31 von 37 Blöcken mit Ringpunkten hat A mehr Ring-FP, in fünf gleich viele und in einem weniger. Die Zeitblöcke folgen den eingefrorenen 100er-Intervallen. Dieser Befund stützt die Hypothese räumlich gröberer Konturen. Welcher Anteil beim Hochskalieren entsteht, lässt sich mit den unterschiedlich trainierten Checkpoints allein nicht bestimmen.

| Gepaarte Punkte bei korrekter History | Nur A | Nur Alt | Beide |
|---|---:|---:|---:|
| Statische Punkte als bewegt vorhergesagt | 448.381 | 282.624 | 201.552 |
| Bewegte Punkte richtig erkannt | 171.184 | 308.532 | 869.301 |

Für die Visualisierung wurde unter den Frames mit niedrigerer IoU für A der größte FP-Überschuss gewählt. In 08/001963 hat A 2.255 FP und 27,85 % IoU, Alt 59 FP und 44,22 % IoU. Der zweite Frame maximiert die nur von A erkannten bewegten Punkte. In 08/001644 erreicht A 6.657 TP und 75,14 % IoU, Alt 172 TP und 2,57 % IoU. [A mit mehr Fehlalarmen](../decoder_comparison_Alt57_A50_20261207T093651Z/A_more_FP_001963.png) · [A erkennt mehr bewegte Punkte](../decoder_comparison_Alt57_A50_20261207T093651Z/A_extra_TP_001644.png)

[Framemetriken](../decoder_comparison_Alt57_A50_20261207T093651Z/frame_metriken.csv) · [Blockmetriken](../decoder_comparison_Alt57_A50_20261207T093651Z/block_metriken.csv) · [Paarfehler je Frame](../decoder_comparison_Alt57_A50_20261207T093651Z/paarfehler_frame.csv) · [Paarfehler je Block](../decoder_comparison_Alt57_A50_20261207T093651Z/paarfehler_block.csv) · [Paarfehler gepoolt](../decoder_comparison_Alt57_A50_20261207T093651Z/paarfehler_gesamt.csv) · [Ursprüngliches A-Zwischenergebnis](Zwischenergebnis_A_Alt_Epoche50.md)

## Integration von B und C

B und C starten den MOS-Decoder mit dem unskalierten Delta auf 8×256. Die drei SalsaNext-UpBlocks liefern 16×512, 32×1024 und 64×2048. Der finale MOS-Kopf schreibt zwei Logits bei 64×2048. B übergibt drei Current-Skips. C projiziert Current und History für den ersten Skip gemeinsam von 256 auf 64 Kanäle. Dort vergleicht eine lokale Cross-Attention die Features und eine 1×1-Projektion führt Vergleich und Current-Detail zusammen. Radius 4 auf 16×512 entspricht maximal 16 Eingabepixeln pro Achse, horizontal 2,8125° und 81 Kandidaten pro Position zuzüglich No-Match-Token. Die Skips auf 32×1024 und 64×2048 bleiben Current-only.

| Arm | Modell | Parameter | Peak CUDA-Allokation | Loss des Trainingsbatches |
|---|---|---:|---:|---:|
| B | `salsanext_temporal_delta_decoder_current_skips` | 3.065.922 | 7,69 GiB | 1,44455 |
| C | `salsanext_temporal_delta_decoder_temporal_skip` | 3.190.274 | 8,64 GiB | 1,44703 |

Die FP32-Smoke-Tests liefen nacheinander bei 64×2048 mit je einer Batch aus zwei echten Trainingssamples. Beide Modelle aktualisierten ihre Kopfgewichte, lieferten endliche Gradienten im zentralen Vergleich und luden ihren Checkpoint strikt wieder. Bei C lief der Gradient auch durch Query, Change-Projektion und Fusion des Skips. Die Hooks bestätigten, dass die beiden feineren Skips bei allen Interventionen bitgleich bleiben. Der gezielte Donor-Tausch änderte den ersten Skip und die finalen Logits, während das zentrale Delta bitgleich blieb. Die reguläre Maskierung und Vertauschung erreichten bei C beide historischen Pfade. Dies sind Architekturprüfungen mit einem Update.

Bei Seed 42 waren 241 gemeinsame State-Tensoren von B und C bitgleich. Der SHA-256 ihres gemeinsamen Initialzustands ist `1c57ca429e5155f3b3e8534e12eeb7f20414f232ba1ff1cccef3d53548987f4a`. Die erste augmentierte Batch war für B und C identisch. Der erste augmentierte Sample stimmte auch mit A überein. Alle drei Varianten nutzen den gleich gesetzten DataLoader-Generator und dieselbe LMNet-Augmentation. Mit Batch 2 auf einer GPU ohne Akkumulation bleiben auch die BatchNorm-Batchgröße und der LMNet-Warmup-Zeitplan wie bei A. BatchNorm der neuen UpBlocks sieht die zwei Currents je Batch. Die Historienmessung verwendet dieselben 123 archivierten Frames bei Update 0, Update 300 und am Ende jeder Epoche.

Die bisherigen acht History-Ablationstests bestanden. Beim alten A-Pilotcheck waren die Logits in 144 Fallkombinationen weiter bitgleich. Für Alt lud das Epoche-57-Archiv strikt für einen Kompatibilitäts-Forward bei 64×2048. Im ersten B-Smoke-Versuch wertete der TensorBoard-Export die textuelle Modellspalte als Skalar aus. Nach der Korrektur schrieben beide Smoke-Tests ihre Checkpoints vollständig.

[B-Smoke-Log](smoke_batch2/salsanext_temporal_delta_decoder_current_skips.log) · [C-Smoke-Log](smoke_batch2/salsanext_temporal_delta_decoder_temporal_skip.log) · [Gradienten, Formen, Prüfsummen und Hooks](smoke_batch2/verification.json) · [Rückwärtskompatibilität](compatibility/verification.json)

## Reguläre Trainingsaufrufe

Aus `/home/devuser/workspace` ausführen. B vollständig abschließen, bevor C auf derselben GPU startet. Die YAMLs starten jeweils frisch mit 50 Epochen. Die Checkpoints tragen den vollständigen Modellnamen und die Epochenzahl.

```sh
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py \
  --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_current_skips.yaml --device cuda
```

```sh
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py \
  --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_temporal_skip.yaml --device cuda
```

Nach beiden Läufen `B_RUN` und `C_RUN` auf die beiden Pfade aus den jeweiligen `run=`-Zeilen setzen. Die Evaluation lädt A, B und C aus Epoche 50 und Alt aus Epoche 57 strikt, vergleicht dieselben Punkte und prüft bei C zusätzlich den gezielten Donor-Tausch am 16×512-Skip.

```sh
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/compare_temporal_delta_decoders.py \
  --alt-epoch 57 \
  --b "$B_RUN/checkpoints/salsanext_temporal_delta_decoder_current_skips_epoch_050.pt" \
  --c "$C_RUN/checkpoints/salsanext_temporal_delta_decoder_temporal_skip_epoch_050.pt" \
  --output "experiments/temporal_delta_fulltrain/decoder_final_$(date -u +%Y%m%dT%H%M%SZ)" \
  --detach
```

Der Vergleich B gegen A und C gegen B bleibt bis zu den regulären Epoche-50-Checkpoints offen. Die Smoke-Metriken zeigen, dass der Versuchsaufbau funktioniert. Die Entscheidung über räumliche Segmentierung und Mehrwert des zeitlichen Skips beruht auf den späteren Punktmetriken bei korrekter History und dem Fehlerprofil.
