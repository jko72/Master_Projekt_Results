# Stride 16 gegen Stride 8 · Epoche 10

A ist der direkte Delta-Kopf, B der Decoder mit Current-Skips und C der Decoder mit zeitlichem Skip. Die Paare stehen jeweils bei Seed 42 und 95.250 Optimizer-Updates. Beide Strides verwenden 64×2048 und History-Offset 8. Das zentrale Raster ist 8×256 mit 25 Kandidaten bei Stride 8 und 4×128 mit 9 Kandidaten bei Stride 16, jeweils zuzüglich No-Match. Die maximale Suchdistanz beträgt 16 Eingabepixel.

## Archivierte Trainingsvalidierung

Die Rasterwerte stammen aus der regulären Validierung. Die Monitorwerte verwenden die 123 identischen Frames mit passender History.

| Arm | Stride | Raster-IoU E8 | Raster-IoU E9 | Raster-IoU E10 | Monitor-IoU E10 | Monitor-AP E10 | Monitor korrekt − fremd | Peak-Trainings-VRAM E10 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 8 | 32,43 % | 29,30 % | 37,23 % | 37,35 % | 56,30 % | +35,40 pp | 5,34 GiB |
| A | 16 | 13,43 % | 20,70 % | 25,87 % | 26,65 % | 52,70 % | +24,72 pp | 5,17 GiB |
| B | 8 | 34,20 % | 35,00 % | 46,22 % | 34,80 % | 60,94 % | +31,63 pp | 6,18 GiB |
| B | 16 | 13,87 % | 13,95 % | 40,05 % | 34,43 % | 57,97 % | +28,50 pp | 6,17 GiB |
| C | 8 | 31,86 % | 44,22 % | 20,79 % | 19,79 % | 58,37 % | +17,12 pp | 7,14 GiB |
| C | 16 | 27,26 % | 40,97 % | 23,01 % | 23,05 % | 59,57 % | +19,86 pp | 7,13 GiB |

## Punktvergleich auf Sequenz 08

Alle Bedingungen verwenden 4.063 Currents und 485.238.686 gültige Originalpunkte. Die Modelle verwenden dieselbe direkte LMNet-Rückprojektion und denselben Logit-Entscheid. IoU wird aus gepoolten Punktzählern berechnet. AP bewertet die Rangfolge der Logitdifferenzen.

| Arm | Stride | History | Moving-IoU | Precision | Recall | AP | TP | FP | FN |
|---|---:|---|---:|---:|---:|---:|---:|---:|---:|
| A | 8 | Korrekt | 34,83 % | 42,34 % | 66,25 % | 55,36 % | 1.095.148 | 1.491.595 | 557.825 |
| A | 8 | Maskiert | 15,17 % | 20,97 % | 35,41 % | 25,05 % | 585.338 | 2.206.448 | 1.067.635 |
| A | 8 | Fremd | 1,59 % | 1,62 % | 47,54 % | 1,48 % | 785.844 | 47.730.679 | 867.129 |
| A | 16 | Korrekt | 23,97 % | 27,32 % | 66,12 % | 47,12 % | 1.092.980 | 2.907.305 | 559.993 |
| A | 16 | Maskiert | 7,63 % | 7,91 % | 67,86 % | 19,63 % | 1.121.779 | 13.051.958 | 531.194 |
| A | 16 | Fremd | 1,86 % | 1,89 % | 51,62 % | 1,90 % | 853.198 | 44.313.039 | 799.775 |
| B | 8 | Korrekt | 41,80 % | 50,18 % | 71,46 % | 65,22 % | 1.181.202 | 1.172.929 | 471.771 |
| B | 8 | Maskiert | 23,77 % | 31,82 % | 48,46 % | 36,98 % | 801.000 | 1.716.448 | 851.973 |
| B | 8 | Fremd | 2,45 % | 2,51 % | 52,26 % | 6,44 % | 863.857 | 33.584.894 | 789.116 |
| B | 16 | Korrekt | 36,29 % | 41,51 % | 74,28 % | 60,53 % | 1.227.874 | 1.730.466 | 425.099 |
| B | 16 | Maskiert | 8,53 % | 8,71 % | 81,05 % | 44,98 % | 1.339.781 | 14.050.627 | 313.192 |
| B | 16 | Fremd | 5,28 % | 5,41 % | 68,86 % | 18,82 % | 1.138.178 | 19.889.694 | 514.795 |
| C | 8 | Korrekt | 19,17 % | 20,24 % | 78,43 % | 55,45 % | 1.296.387 | 5.110.099 | 356.586 |
| C | 8 | Maskiert | 11,83 % | 12,60 % | 65,89 % | 33,66 % | 1.089.197 | 7.557.472 | 563.776 |
| C | 8 | Fremd | 2,21 % | 2,24 % | 68,42 % | 3,80 % | 1.130.909 | 49.464.144 | 522.064 |
| C | 8 | Nur Skip fremd | 10,75 % | 10,98 % | 84,01 % | 35,58 % | 1.388.744 | 11.260.193 | 264.229 |
| C | 16 | Korrekt | 21,52 % | 23,08 % | 76,19 % | 55,01 % | 1.259.320 | 4.198.077 | 393.653 |
| C | 16 | Maskiert | 14,20 % | 15,44 % | 63,98 % | 35,71 % | 1.057.649 | 5.794.131 | 595.324 |
| C | 16 | Fremd | 2,60 % | 2,64 % | 67,46 % | 3,12 % | 1.115.157 | 41.190.542 | 537.816 |
| C | 16 | Nur Skip fremd | 2,60 % | 2,64 % | 67,46 % | 3,12 % | 1.115.136 | 41.189.654 | 537.837 |

## Stride 16 minus Stride 8 mit korrekter History

| Arm | ΔIoU | ΔPrecision | ΔRecall | ΔAP | ΔTP | ΔFP | Blöcke gewonnen / gleich / verloren |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | -10,86 pp | -15,01 pp | -0,13 pp | -8,24 pp | -2.168 | +1.415.710 | 2 / 4 / 31 |
| B | -5,51 pp | -8,67 pp | +2,82 pp | -4,69 pp | +46.672 | +557.537 | 8 / 3 / 26 |
| C | +2,35 pp | +2,84 pp | -2,24 pp | -0,43 pp | -37.067 | -912.022 | 17 / 3 / 17 |

Die gepoolte IoU gewichtet die Punktzähler. Die Blockzählung gewichtet jeden 100er-Block mit bewegter Ground Truth einmal.

## History-Interventionen

| Arm | Stride | Korrekt − fremd | Korrekt − maskiert | Nur Skip getauscht, ΔIoU | ΔTP | ΔFP |
|---|---:|---:|---:|---:|---:|---:|
| A | 8 | +33,24 pp | +19,66 pp | – | – | – |
| A | 16 | +22,11 pp | +16,34 pp | – | – | – |
| B | 8 | +39,35 pp | +18,03 pp | – | – | – |
| B | 16 | +31,01 pp | +27,76 pp | – | – | – |
| C | 8 | +16,96 pp | +7,34 pp | +8,41 pp | -92.357 | -6.150.094 |
| C | 16 | +18,92 pp | +7,32 pp | +18,92 pp | +144.184 | -36.991.577 |

Die Skip-Differenzen sind korrekt minus fremder Skip bei festgehaltener zentraler History. Bei beiden C-Modellen wurde das zentrale Delta auf allen Frames bitgleich geprüft.

## Fehlalarme bei korrekter History

| Arm | Stride | Region | FP | Statische Punkte | FP-Rate |
|---|---:|---|---:|---:|---:|
| A | 8 | Zwei-Pixel-Ring | 352.463 | 1.025.669 | 34,3642 % |
| A | 8 | Übriger Hintergrund in Frames mit Bewegung | 763.671 | 340.168.176 | 0,2245 % |
| A | 8 | Frames ohne bewegte Ground Truth | 239.210 | 142.171.140 | 0,1683 % |
| A | 8 | Statische Kollisionen im bewegten Pixel | 136.251 | 220.728 | 61,7280 % |
| A | 16 | Zwei-Pixel-Ring | 447.712 | 1.025.669 | 43,6507 % |
| A | 16 | Übriger Hintergrund in Frames mit Bewegung | 1.918.912 | 340.168.176 | 0,5641 % |
| A | 16 | Frames ohne bewegte Ground Truth | 404.752 | 142.171.140 | 0,2847 % |
| A | 16 | Statische Kollisionen im bewegten Pixel | 135.929 | 220.728 | 61,5821 % |
| B | 8 | Zwei-Pixel-Ring | 152.379 | 1.025.669 | 14,8565 % |
| B | 8 | Übriger Hintergrund in Frames mit Bewegung | 723.930 | 340.168.176 | 0,2128 % |
| B | 8 | Frames ohne bewegte Ground Truth | 137.242 | 142.171.140 | 0,0965 % |
| B | 8 | Statische Kollisionen im bewegten Pixel | 159.378 | 220.728 | 72,2056 % |
| B | 16 | Zwei-Pixel-Ring | 263.580 | 1.025.669 | 25,6983 % |
| B | 16 | Übriger Hintergrund in Frames mit Bewegung | 1.063.814 | 340.168.176 | 0,3127 % |
| B | 16 | Frames ohne bewegte Ground Truth | 243.531 | 142.171.140 | 0,1713 % |
| B | 16 | Statische Kollisionen im bewegten Pixel | 159.541 | 220.728 | 72,2795 % |
| C | 8 | Zwei-Pixel-Ring | 160.113 | 1.025.669 | 15,6106 % |
| C | 8 | Übriger Hintergrund in Frames mit Bewegung | 3.322.417 | 340.168.176 | 0,9767 % |
| C | 8 | Frames ohne bewegte Ground Truth | 1.447.065 | 142.171.140 | 1,0178 % |
| C | 8 | Statische Kollisionen im bewegten Pixel | 180.504 | 220.728 | 81,7767 % |
| C | 16 | Zwei-Pixel-Ring | 180.130 | 1.025.669 | 17,5622 % |
| C | 16 | Übriger Hintergrund in Frames mit Bewegung | 2.682.375 | 340.168.176 | 0,7885 % |
| C | 16 | Frames ohne bewegte Ground Truth | 1.163.069 | 142.171.140 | 0,8181 % |
| C | 16 | Statische Kollisionen im bewegten Pixel | 172.503 | 220.728 | 78,1518 % |

Der Zwei-Pixel-Ring liegt außerhalb sichtbarer Bewegungs-Ground-Truth. Azimut wird zirkulär behandelt. Statische Punkte im selben Projektionspixel wie ein bewegter Punkt stehen separat.

## Einordnung

- **A**. Stride 16 ändert die IoU um -10,86 pp und die AP um -8,24 pp. Dabei ändert sich die Zahl der Fehlalarme im Randring um +95.249 und im übrigen Hintergrund derselben Frames um +1.155.241.
- **B**. Stride 16 ändert die IoU um -5,51 pp und die AP um -4,69 pp. Dabei ändert sich die Zahl der Fehlalarme im Randring um +111.201 und im übrigen Hintergrund derselben Frames um +339.884.
- **C**. Stride 16 ändert die IoU um +2,35 pp und die AP um -0,43 pp. Dabei ändert sich die Zahl der Fehlalarme im Randring um +20.017 und im übrigen Hintergrund derselben Frames um -640.042.

Die höchste punktweise Moving-IoU mit korrekter History erreicht **B, Stride 8, mit 41,80 %**. Der Vergleich gilt für einen Seed, eine Validierungssequenz und Epoche 10. Stride 16 verändert neben der Encoderstufe auch die Abtastung der Kandidaten. Bei B und C kommt eine Decoderstufe hinzu.

[Gesamtmetriken](sequenz08/gesamtmetriken.csv) · [Paardifferenzen](sequenz08/stride16_minus_stride8.csv) · [History-Differenzen](sequenz08/history_vergleiche.csv) · [Blöcke](sequenz08/block_metriken.csv) · [Frames](sequenz08/frame_metriken.csv) · [Checkpoints und Prüfsummen](sequenz08/inventar.json)
