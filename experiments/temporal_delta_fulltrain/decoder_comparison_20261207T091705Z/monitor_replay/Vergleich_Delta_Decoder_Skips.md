# Vergleich Delta-Decoder und Skips

## Epoche 50 · Checkpoints und Auswertungsbasis

Alt ist das archivierte `salsanext_temporal_e2e` aus Job 5779. Verfügbar sind `best_mean_iou.pt` (Epoche 57), `best_moving_iou.pt` (Epoche 57), `last.pt` (Epoche 100).
Der Alt-Checkpoint für Epoche 50 fehlt. Der punktweise Abstand und die exklusiven Fehler von Alt/A bleiben offen.
Die Raster-IoU aus Epoche 50 identifiziert Alt mit 53,82 % und A mit 49,19 %. Alt verwendete 19.130 Trainingsbeispiele und 1.196 Updates je Epoche. A verwendete 19.050 und 9.525 Updates. Beide Eingänge sind LMNet XYZRI, 64×2048, papiernormalisiert und ego-kompensiert mit Offset 8. Alt vergleicht auf dem vierten Poolingraster 4×128 mit Radius 1. A vergleicht auf 8×256 mit Radius 2.

Monitoranker A · gemessene TP/FP/FN (32537, 20112, 28995), Referenz (32538, 20113, 28994).
Die Punktmetriken verwenden alle gültigen Originalpunkt-IDs, direkte LMNet-Rückprojektion und argmax. Mehrere Originalpunkte im selben Pixel teilen eine Vorhersage. AP ist gepoolt über die kontinuierliche Logitdifferenz und gewichtet mit der Zahl der Originalpunkte pro Pixel.

| Arm | Modell | History | Frames | IoU | Precision | Recall | AP | TP | FP | FN |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | `salsanext_temporal_delta` | full | 123 | 39.852 % | 61.800 % | 52.878 % | 57.469 % | 32537 | 20112 | 28995 |
| A | `salsanext_temporal_delta` | mask_history | 123 | 15.697 % | 29.644 % | 25.018 % | 21.533 % | 15394 | 36535 | 46138 |
| A | `salsanext_temporal_delta` | alternate_history | 123 | 2.003 % | 2.048 % | 47.998 % | 2.153 % | 29534 | 1412828 | 31998 |

| Arm | Korrekt minus | IoU in pp | ΔTP | ΔFP | ΔRing-FP |
|---|---|---:|---:|---:|---:|
| A | mask_history | +24.155 | +17143 | -16423 | – |
| A | alternate_history | +37.849 | +3003 | -1392716 | – |

## Fehlalarme bei korrekter History

Der Ring umfasst die äußeren zwei Pixel in Chebyshev-Distanz um sichtbare bewegte Pixel. Azimut ist zirkulär, die Vertikale endet am Rasterrand. Die sichtbare Ground Truth verwendet den LMNet-Pixelgewinner mit der kleinsten Range. Gültige statische Kollisionspunkte hinter einem bewegten Pixel werden separat gezählt. Hintergrund und Ring gehören zu Frames mit bewegter Ground Truth. Die FP-Raten teilen durch die Zahl gültiger statischer Originalpunkte im jeweiligen Bereich.

| Arm | Bereich | FP | Statische Punkte | FP-Rate |
|---|---|---:|---:|---:|
| A | ring | 6664 | 36980 | 18.0206 % |
| A | background | 9265 | 11198506 | 0.0827 % |
| A | no_moving_gt | 704 | 3402286 | 0.0207 % |
| A | moving_pixel_collision | 3479 | 7303 | 47.6380 % |

Die lokale Ringrate von A beschreibt die Konzentration seiner Fehler. Ein Überschuss gegenüber Alt und die Ursache möglicher Konturfehler lassen sich ohne dessen Epoche-50-Vorhersagen nicht feststellen.

Die Blöcke folgen den eingefrorenen 100er-Intervallen. Die Beispielbilder zeigen den Frame mit den meisten Ring-FP und den mit den meisten TP von A. Mit Alt werden stattdessen der IoU-schlechtere Frame mit dem größten FP-Überschuss von A und der Frame mit den meisten nur von A erkannten TP gewählt.

[Gesamtmetriken](gesamtmetriken.csv) · [Framemetriken](frame_metriken.csv) · [Blockmetriken](block_metriken.csv) · [Checkpointinventar](inventar.json)

B und C warten auf ihre regulären Epoche-50-Checkpoints.

## Reguläre Trainingsaufrufe

Nacheinander aus dem Repository ausführen. Beide YAMLs starten frisch mit 50 Epochen.

```sh
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py --device cuda --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_current_skips.yaml
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py --device cuda --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_temporal_skip.yaml
```
