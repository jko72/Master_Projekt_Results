# Vergleich Delta-Decoder und Skips

## Epoche 50 · Checkpoints und Auswertungsbasis

Alt ist das archivierte `salsanext_temporal_e2e` aus Job 5779. Verfügbar sind `best_mean_iou.pt` (Epoche 57), `best_moving_iou.pt` (Epoche 57), `last.pt` (Epoche 100).
Der Alt-Checkpoint für Epoche 50 fehlt. Der punktweise Abstand und die exklusiven Fehler von Alt/A bleiben offen.
Die Raster-IoU aus Epoche 50 identifiziert Alt mit 53,82 % und A mit 49,19 %. Alt verwendete 19.130 Trainingsbeispiele und 1.196 Updates je Epoche. A verwendete 19.050 und 9.525 Updates. Beide Eingänge sind LMNet XYZRI, 64×2048, papiernormalisiert und ego-kompensiert mit Offset 8. Alt vergleicht auf dem vierten Poolingraster 4×128 mit Radius 1. A vergleicht auf 8×256 mit Radius 2.

Monitoranker A · gemessene TP/FP/FN (32539, 20113, 28993), Referenz (32538, 20113, 28994).
Die Punktmetriken verwenden alle gültigen Originalpunkt-IDs, direkte LMNet-Rückprojektion und argmax. Mehrere Originalpunkte im selben Pixel teilen eine Vorhersage. AP ist gepoolt über die kontinuierliche Logitdifferenz und gewichtet mit der Zahl der Originalpunkte pro Pixel.

| Arm | Modell | History | Frames | IoU | Precision | Recall | AP | TP | FP | FN |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | `salsanext_temporal_delta` | full | 4063 | 45.181 % | 61.552 % | 62.946 % | 60.128 % | 1040482 | 649929 | 612491 |
| A | `salsanext_temporal_delta` | mask_history | 4063 | 16.314 % | 23.688 % | 34.386 % | 26.073 % | 568393 | 1831089 | 1084580 |
| A | `salsanext_temporal_delta` | alternate_history | 4063 | 1.771 % | 1.803 % | 50.524 % | 2.530 % | 835140 | 45491995 | 817833 |

| Arm | Korrekt minus | IoU in pp | ΔTP | ΔFP |
|---|---|---:|---:|---:|
| A | mask_history | +28.867 | +472089 | -1181160 |
| A | alternate_history | +43.410 | +205342 | -44842066 |

## Fehlalarme bei korrekter History

Der Ring umfasst die äußeren zwei Pixel in Chebyshev-Distanz um sichtbare bewegte Pixel. Azimut ist zirkulär, die Vertikale endet am Rasterrand. Die sichtbare Ground Truth verwendet den LMNet-Pixelgewinner mit der kleinsten Range. Gültige statische Kollisionspunkte hinter einem bewegten Pixel werden separat gezählt. Hintergrund und Ring gehören zu Frames mit bewegter Ground Truth. Die FP-Raten teilen durch die Zahl gültiger statischer Originalpunkte im jeweiligen Bereich.

| Arm | Bereich | FP | Statische Punkte | FP-Rate |
|---|---|---:|---:|---:|
| A | ring | 267915 | 1025669 | 26.1210 % |
| A | background | 210251 | 340168176 | 0.0618 % |
| A | no_moving_gt | 28788 | 142171140 | 0.0202 % |
| A | moving_pixel_collision | 142975 | 220728 | 64.7743 % |

Die lokale Ringrate von A beschreibt die Konzentration seiner Fehler. Ein Überschuss gegenüber Alt und die Ursache möglicher Konturfehler lassen sich ohne dessen Epoche-50-Vorhersagen nicht feststellen.

Die Blöcke folgen den eingefrorenen 100er-Intervallen. Die Beispielbilder zeigen den Frame mit den meisten Ring-FP und den mit den meisten TP von A. Mit Alt werden stattdessen der IoU-schlechtere Frame mit dem größten FP-Überschuss von A und der Frame mit den meisten nur von A erkannten TP gewählt.

[Gesamtmetriken](gesamtmetriken.csv) · [Framemetriken](frame_metriken.csv) · [Blockmetriken](block_metriken.csv) · [Checkpointinventar](inventar.json)

B und C warten auf ihre regulären Epoche-50-Checkpoints.
