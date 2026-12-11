# Vergleich Delta-Decoder und Skips

## Checkpoints und Auswertungsbasis

Alt ist das archivierte `salsanext_temporal_e2e` aus Job 5779. Verfügbar sind `best_mean_iou.pt` (Epoche 57), `best_moving_iou.pt` (Epoche 57), `last.pt` (Epoche 100).
Alt wurde mit Gewichten aus Epoche 57 bewertet. A verwendet Epoche 50.
Die Raster-IoU aus Epoche 50 identifiziert Alt mit 53,82 % und A mit 49,19 %. Alt verwendete 19.130 Trainingsbeispiele und 1.196 Updates je Epoche. A verwendete 19.050 und 9.525 Updates. Beide Eingänge sind LMNet XYZRI, 64×2048, papiernormalisiert und ego-kompensiert mit Offset 8. Alt vergleicht auf dem vierten Poolingraster 4×128 mit Radius 1. A vergleicht auf 8×256 mit Radius 2.

Monitoranker A · gemessene TP/FP/FN (32538, 20115, 28994), Referenz (32538, 20113, 28994).
Die Punktmetriken verwenden alle gültigen Originalpunkt-IDs, direkte LMNet-Rückprojektion und argmax. Mehrere Originalpunkte im selben Pixel teilen eine Vorhersage. AP ist gepoolt über die kontinuierliche Logitdifferenz und gewichtet mit der Zahl der Originalpunkte pro Pixel.

Ausgewählter Alt-Checkpoint `best_moving_iou.pt` mit SHA-256 `0641c3790222e5d0f7150245a37df8ccf5c5d51be957f00a6c53fac92bb78fed`. Die archivierte Raster-IoU von Alt in Epoche 57 beträgt 61.363 %.

Alt und A stammen aus dem abgeschlossenen Referenzvergleich. B und C wurden auf demselben Frame-/Donor-Manifest ausgewertet. [Referenzbericht](../decoder_comparison_Alt57_A50_20261207T093651Z/Vergleich_Delta_Decoder_Skips.md)

| Arm | Modell | Epoche | History | Frames | IoU | Precision | Recall | AP | TP | FP | FN |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | `salsanext_temporal_delta` | 50 | full | 4063 | 45.181 % | 61.552 % | 62.946 % | 60.129 % | 1040485 | 649933 | 612488 |
| A | `salsanext_temporal_delta` | 50 | mask_history | 4063 | 16.316 % | 23.692 % | 34.385 % | 26.075 % | 568371 | 1830586 | 1084602 |
| A | `salsanext_temporal_delta` | 50 | alternate_history | 4063 | 1.771 % | 1.803 % | 50.523 % | 2.530 % | 835127 | 45492686 | 817846 |
| Alt | `salsanext_temporal_e2e` | 57 | full | 4063 | 55.112 % | 70.868 % | 71.255 % | 67.603 % | 1177833 | 484176 | 475140 |
| Alt | `salsanext_temporal_e2e` | 57 | mask_history | 4063 | 55.112 % | 70.868 % | 71.255 % | 67.603 % | 1177831 | 484182 | 475142 |
| Alt | `salsanext_temporal_e2e` | 57 | alternate_history | 4063 | 55.112 % | 70.868 % | 71.255 % | 67.603 % | 1177831 | 484179 | 475142 |
| B | `salsanext_temporal_delta_decoder_current_skips` | 50 | full | 4063 | 33.908 % | 74.783 % | 38.286 % | 58.769 % | 632861 | 213406 | 1020112 |
| B | `salsanext_temporal_delta_decoder_current_skips` | 50 | mask_history | 4063 | 20.845 % | 65.507 % | 23.415 % | 40.032 % | 387043 | 203801 | 1265930 |
| B | `salsanext_temporal_delta_decoder_current_skips` | 50 | alternate_history | 4063 | 9.741 % | 12.440 % | 30.991 % | 15.435 % | 512265 | 3605675 | 1140708 |
| C | `salsanext_temporal_delta_decoder_temporal_skip` | 50 | full | 4063 | 40.356 % | 71.582 % | 48.056 % | 57.069 % | 794351 | 315364 | 858622 |
| C | `salsanext_temporal_delta_decoder_temporal_skip` | 50 | mask_history | 4063 | 22.679 % | 55.465 % | 27.728 % | 33.610 % | 458336 | 368015 | 1194637 |
| C | `salsanext_temporal_delta_decoder_temporal_skip` | 50 | alternate_history | 4063 | 4.044 % | 4.310 % | 39.638 % | 10.965 % | 655206 | 14547450 | 997767 |
| C | `salsanext_temporal_delta_decoder_temporal_skip` | 50 | donor_at_skip_only | 4063 | 20.525 % | 24.603 % | 55.328 % | 29.956 % | 914551 | 2802714 | 738422 |

| Arm | Korrekt minus | IoU in pp | ΔTP | ΔFP | ΔRing-FP |
|---|---|---:|---:|---:|---:|
| A | mask_history | +28.866 | +472114 | -1180653 | – |
| A | alternate_history | +43.410 | +205358 | -44842753 | – |
| Alt | mask_history | +0.000 | +2 | -6 | – |
| Alt | alternate_history | +0.000 | +2 | -3 | – |
| B | mask_history | +13.064 | +245818 | +9605 | – |
| B | alternate_history | +24.167 | +120596 | -3392269 | – |
| C | mask_history | +17.678 | +336015 | -52651 | – |
| C | alternate_history | +36.312 | +139145 | -14232086 | – |
| C | donor_at_skip_only | +19.831 | -120200 | -2487350 | -8329 |

Beim gezielten Donor-Tausch von C war das zentrale Delta auf allen gemeinsamen Frames bitgleich. Der Vergleich misst den Beitrag der History im 16×512-Skip bei festem grobem Vergleich.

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
| B | ring | 27991 | 1025669 | 2.7290 % |
| B | background | 87709 | 340168176 | 0.0258 % |
| B | no_moving_gt | 11042 | 142171140 | 0.0078 % |
| B | moving_pixel_collision | 86664 | 220728 | 39.2628 % |
| C | ring | 45789 | 1025669 | 4.4643 % |
| C | background | 165539 | 340168176 | 0.0487 % |
| C | no_moving_gt | 24473 | 142171140 | 0.0172 % |
| C | moving_pixel_collision | 79563 | 220728 | 36.0457 % |

| Vergleich | FP nur erstes / nur zweites / beide | TP nur erstes / nur zweites / beide |
|---|---:|---:|
| A vs Alt | 448381 / 282624 / 201552 | 171184 / 308532 / 869301 |
| C vs B | 188560 / 86602 / 126804 | 228167 / 66677 / 566184 |

A minus Alt bei korrekter History ergibt -9.931 pp punktweise Moving-IoU. Die Netto-FP-Differenzen betragen im Ring +215809, im übrigen Hintergrund -15231, auf Frames ohne bewegte Ground Truth -9803 und in Pixeln mit statischen Kollisionen hinter bewegter Ground Truth -25018.
In 31 von 37 Blöcken mit gültigen statischen Ringpunkten hat A mehr Ring-FP, in 5 gleich viele und in 1 weniger. Der Vergleich verbindet verschieden trainierte Checkpoints und lässt den isolierten Architekturbeitrag offen.

Die Blöcke folgen den eingefrorenen 100er-Intervallen. In den gepaarten Beispielbildern wird der Frame mit größtem FP-Überschuss bei geringerer IoU sowie der Frame mit den meisten zusätzlich erkannten bewegten Punkten der zuerst genannten Variante gezeigt.

[Gesamtmetriken](gesamtmetriken.csv) · [Framemetriken](frame_metriken.csv) · [Blockmetriken](block_metriken.csv) · [Checkpointinventar](inventar.json)

[C_extra_TP_000044](C_extra_TP_000044.png) · [C_more_FP_003067](C_more_FP_003067.png)

[Exklusive Fehler je Frame](paarfehler_frame.csv) · [Exklusive Fehler je Block](paarfehler_block.csv) · [Exklusive Fehler gesamt](paarfehler_gesamt.csv)

## Decodervergleich

B gegenüber A bei korrekter History · IoU -11.273 pp, Precision +13.231 pp, Recall -24.660 pp, TP -407624, FP -436527, Ring-FP -239924.
C gegenüber B bei korrekter History · IoU +6.448 pp, Precision -3.201 pp, Recall +9.770 pp, TP +161490, FP +101958, Ring-FP +17798.
C gegenüber A bei korrekter History · IoU -4.825 pp, Precision +10.030 pp, Recall -14.890 pp, TP -246134, FP -334569, Ring-FP -222126.

Der History-Vorteil korrekt gegenüber fremd beträgt +24.167 pp für B und +36.312 pp für C. Für C beträgt der Effekt des isolierten Skip-Donors bei festem zentralen Delta +19.831 pp zugunsten der passenden Skip-History, mit Vorzeichen gemäß der Tabelle.

[Decoderunterschiede gesamt](decoder_vergleiche.csv) · [Decoderunterschiede je Frame](decoder_vergleiche_frame.csv) · [Decoderunterschiede je Block](decoder_vergleiche_block.csv)

A erreicht unter den drei gleichartig trainierten Epoche-50-Varianten die höchste punktweise Moving-IoU mit korrekter History. Die Precision-/Recall- und Fehlerdifferenzen zeigen die jeweiligen Zielkonflikte. Der Vergleich beruht auf einem Trainingsseed. Bei vergleichbarer Leistung der Decoder ist B die einfachere Variante.

## Reguläre Trainingsaufrufe

Nacheinander aus dem Repository ausführen. Beide YAMLs starten frisch mit 50 Epochen.

```sh
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py --device cuda --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_current_skips.yaml
OMP_NUM_THREADS=2 /home/devuser/conda/bin/python -u tools/train_temporal_mos_e2e.py --device cuda --cfg_path src/configs/mos_semanticKitti_temporal_delta_decoder_temporal_skip.yaml
```
