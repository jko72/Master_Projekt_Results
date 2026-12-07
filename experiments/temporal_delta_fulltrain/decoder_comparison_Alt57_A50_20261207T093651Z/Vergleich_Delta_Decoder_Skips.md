# Vergleich Delta-Decoder und Skips

## Checkpoints und Auswertungsbasis

Alt ist das archivierte `salsanext_temporal_e2e` aus Job 5779. Verfügbar sind `best_mean_iou.pt` (Epoche 57), `best_moving_iou.pt` (Epoche 57), `last.pt` (Epoche 100).
Alt wurde mit Gewichten aus Epoche 57 bewertet. A verwendet Epoche 50.
Die Raster-IoU aus Epoche 50 identifiziert Alt mit 53,82 % und A mit 49,19 %. Alt verwendete 19.130 Trainingsbeispiele und 1.196 Updates je Epoche. A verwendete 19.050 und 9.525 Updates. Beide Eingänge sind LMNet XYZRI, 64×2048, papiernormalisiert und ego-kompensiert mit Offset 8. Alt vergleicht auf dem vierten Poolingraster 4×128 mit Radius 1. A vergleicht auf 8×256 mit Radius 2.

Monitoranker A · gemessene TP/FP/FN (32538, 20115, 28994), Referenz (32538, 20113, 28994).
Die Punktmetriken verwenden alle gültigen Originalpunkt-IDs, direkte LMNet-Rückprojektion und argmax. Mehrere Originalpunkte im selben Pixel teilen eine Vorhersage. AP ist gepoolt über die kontinuierliche Logitdifferenz und gewichtet mit der Zahl der Originalpunkte pro Pixel.

Ausgewählter Alt-Checkpoint `best_moving_iou.pt` mit SHA-256 `0641c3790222e5d0f7150245a37df8ccf5c5d51be957f00a6c53fac92bb78fed`. Die archivierte Raster-IoU von Alt in Epoche 57 beträgt 61.363 %.

| Arm | Modell | Epoche | History | Frames | IoU | Precision | Recall | AP | TP | FP | FN |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | `salsanext_temporal_delta` | 50 | full | 4063 | 45.181 % | 61.552 % | 62.946 % | 60.129 % | 1040485 | 649933 | 612488 |
| A | `salsanext_temporal_delta` | 50 | mask_history | 4063 | 16.316 % | 23.692 % | 34.385 % | 26.075 % | 568371 | 1830586 | 1084602 |
| A | `salsanext_temporal_delta` | 50 | alternate_history | 4063 | 1.771 % | 1.803 % | 50.523 % | 2.530 % | 835127 | 45492686 | 817846 |
| Alt | `salsanext_temporal_e2e` | 57 | full | 4063 | 55.112 % | 70.868 % | 71.255 % | 67.603 % | 1177833 | 484176 | 475140 |
| Alt | `salsanext_temporal_e2e` | 57 | mask_history | 4063 | 55.112 % | 70.868 % | 71.255 % | 67.603 % | 1177831 | 484182 | 475142 |
| Alt | `salsanext_temporal_e2e` | 57 | alternate_history | 4063 | 55.112 % | 70.868 % | 71.255 % | 67.603 % | 1177831 | 484179 | 475142 |

| Arm | Korrekt minus | IoU in pp | ΔTP | ΔFP | ΔRing-FP |
|---|---|---:|---:|---:|---:|
| A | mask_history | +28.866 | +472114 | -1180653 | – |
| A | alternate_history | +43.410 | +205358 | -44842753 | – |
| Alt | mask_history | +0.000 | +2 | -6 | – |
| Alt | alternate_history | +0.000 | +2 | -3 | – |

## Fehlalarme bei korrekter History

Der Ring umfasst die äußeren zwei Pixel in Chebyshev-Distanz um sichtbare bewegte Pixel. Azimut ist zirkulär, die Vertikale endet am Rasterrand. Die sichtbare Ground Truth verwendet den LMNet-Pixelgewinner mit der kleinsten Range. Gültige statische Kollisionspunkte hinter einem bewegten Pixel werden separat gezählt. Hintergrund und Ring gehören zu Frames mit bewegter Ground Truth. Die FP-Raten teilen durch die Zahl gültiger statischer Originalpunkte im jeweiligen Bereich.

| Arm | Bereich | FP | Statische Punkte | FP-Rate |
|---|---|---:|---:|---:|
| A | ring | 267915 | 1025669 | 26.1210 % |
| A | background | 210246 | 340168176 | 0.0618 % |
| A | no_moving_gt | 28796 | 142171140 | 0.0203 % |
| A | moving_pixel_collision | 142976 | 220728 | 64.7747 % |
| Alt | ring | 52106 | 1025669 | 5.0802 % |
| Alt | background | 225477 | 340168176 | 0.0663 % |
| Alt | no_moving_gt | 38599 | 142171140 | 0.0271 % |
| Alt | moving_pixel_collision | 167994 | 220728 | 76.1091 % |

| Vergleich | FP nur erstes / nur zweites / beide | TP nur erstes / nur zweites / beide |
|---|---:|---:|
| A vs Alt | 448381 / 282624 / 201552 | 171184 / 308532 / 869301 |

A minus Alt bei korrekter History ergibt -9.931 pp punktweise Moving-IoU. Die Netto-FP-Differenzen betragen im Ring +215809, im übrigen Hintergrund -15231, auf Frames ohne bewegte Ground Truth -9803 und in Pixeln mit statischen Kollisionen hinter bewegter Ground Truth -25018.
In 31 von 37 Blöcken mit gültigen statischen Ringpunkten hat A mehr Ring-FP, in 5 gleich viele und in 1 weniger. Der Vergleich verbindet verschieden trainierte Checkpoints und lässt den isolierten Architekturbeitrag offen.

Die Blöcke folgen den eingefrorenen 100er-Intervallen. Die Beispielbilder zeigen den Frame mit den meisten Ring-FP und den mit den meisten TP von A. Mit Alt werden stattdessen der IoU-schlechtere Frame mit dem größten FP-Überschuss von A und der Frame mit den meisten nur von A erkannten TP gewählt.

[Gesamtmetriken](gesamtmetriken.csv) · [Framemetriken](frame_metriken.csv) · [Blockmetriken](block_metriken.csv) · [Checkpointinventar](inventar.json)

B und C warten auf ihre regulären Epoche-50-Checkpoints.

## Reguläre Trainingsaufrufe

Nacheinander aus dem Repository ausführen. Beide YAMLs starten frisch mit 50 Epochen.

```sh
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py --device cuda --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_current_skips.yaml
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py --device cuda --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_temporal_skip.yaml
```
