# Test 6 · Residualabdeckung auf SemanticKITTI 08

**1. D1 schließt Offset-8-Lücken.** In der Reproduktionsmenge werden **479.222 von 537.510** ursprünglich fehlenden bewegten Pixeln gültig (**89,16 %**). **238.025** erhalten mindestens ein hohes Residual (**44,28 %** der M8-Pixel).

**2. Restlücken mit acht Kanälen.** Auf der gemeinsamen Datenmenge bleiben mit D1 **57.867** von 1.264.223 bewegten Pixeln vollständig ohne Vergleich (**4,58 %**). Die Spannweite über die Achtervarianten reicht von **4,58 %** (D1) bis **16,55 %** (SER5).

**3. Zusätzliche Abdeckung und Verluste.** Netto gewinnen gegenüber D1 keine der Reihen. Den größten Bruttogewinn hat SER3 mit 18.279 zusätzlich gültigen bewegten Pixeln bei 93.342 Verlusten. Den größten Verlust hat SER5 mit 169.160 zuvor gültigen Pixeln. Gültige D1-Vergleiche gehen bei MP2, MP3, MP4, MP5, SER2, SER3, SER4, SER5, SWAP30 verloren.

**4. Hohe Signale bei statischer Ground Truth.** D1 liefert bei **11,82 %** der statischen Pixel mindestens ein hohes Residual. Der höchste Anteil beträgt **13,99 %** (MP4). Gemessen wird eine geometrische Änderung.

**5. Schwerpunkt.** Selbst D1 lässt 57.867 bewegte Pixel vollständig ohne Vergleich. Weitere 463.036 bewegte Pixel haben mindestens einen gültigen Vergleich und erreichen die hohe Schwelle mit keinem Kanal. Damit sind gültige, aber durchweg unterhalb der hohen Schwelle liegende Signale häufiger als vollständige Lücken. Beide Fallgruppen bleiben für die weitere Analyse relevant.

## Versuchsaufbau

Die Reproduktion verwendet 4.063 Currents im Bereich 000008–004070. Der gemeinsame Vergleich verwendet 4.031 Currents im Bereich 000040–004070. Frames vor 000040 gehören ausschließlich zur Reproduktionsmenge. Gezählt werden sichtbare Current-Gewinner mit gültigem MOS-Label in LMNet 64×2048 bei −25° bis +3°. Die historische Punktwolke wird vor Projektion ins Current-System transformiert.

Beide Residual-Ranges werden vor der Pixelbelegung strikt auf 2 < Range < 50 m beschränkt. Für die Referenzprojektion gilt die volle positive Range. Ein Vergleich wird dem sichtbaren Current-Punkt zugeordnet, wenn dieser in beiden Projektionen gewinnt und beide gefilterten Messungen vorhanden sind. Abweichende History-Gewinner werden separat gezählt. R = |Current − History| / max(Current, 1e-6). Die Analyse verwendet die ungeclippten Werte. Die festen Grenzen sind ≤ 0.004103800747543573 und ≥ 0.21650098264217377.

Jeder Offset bezeichnet t gegen t−k. Alle Kanäle einer Variante teilen denselben Current. In der Sequenz liegt keine Zeitstempeldatei vor. Zeitabstände werden deshalb nur in Scans ausgewiesen.

| Variante | Offsets | Herkunft |
|---|---|---|
| D1 | 1, 2, 3, 4, 5, 6, 7, 8 | Gemeinsame Schrittweite 1 |
| MP2 | 1, 3, 5, 7, 9, 11, 13, 15 | Paralleler Generator |
| MP3 | 1, 4, 7, 10, 13, 16, 19, 22 | Paralleler Generator |
| MP4 | 1, 5, 9, 13, 17, 21, 25, 29 | Fortsetzung der jeweiligen Formel nach Schrittweiten aus Tabelle V |
| MP5 | 1, 6, 11, 16, 21, 26, 31, 36 | Fortsetzung der jeweiligen Formel nach Schrittweiten aus Tabelle V |
| SER2 | 2, 4, 6, 8, 10, 12, 14, 16 | Serieller Generator |
| SER3 | 3, 6, 9, 12, 15, 18, 21, 24 | Serieller Generator |
| SER4 | 4, 8, 12, 16, 20, 24, 28, 32 | Fortsetzung der jeweiligen Formel nach Schrittweiten aus Tabelle V |
| SER5 | 5, 10, 15, 20, 25, 30, 35, 40 | Fortsetzung der jeweiligen Formel nach Schrittweiten aus Tabelle V |
| SWAP30 | 1, 2, 3, 4, 5, 6, 7, 30 | Projekteigene Kontrolle |
| O1_8 | 1, 8 | Projekteigene Kontrolle |

Das Paper zeigt acht Residualbilder mit Δt = 1, 2 und 3 und prüft weitere Verteilungen bis 4 und 5. Die beste Zeile in Tabelle V nutzt 0,50 / 0,25 / 0,25 für Δt = 1 / 2 / 3. Der Test simuliert keine dieser Trainingswahrscheinlichkeiten. [Cheng et al., ICRA 2024, III-A, III-C und Tabelle V](https://arxiv.org/html/2401.17023v1)

Der parallele Generator erzeugt 1 + i·Δt für i = 0,…,7. Der serielle Generator erzeugt i·Δt für i = 1,…,8. Die lokale Referenz von MF-MOS ist auf Commit `0c702445a39b978efc107cf7d0a2a33246f857ba` festgelegt. In `third_party/mfmos/reference/common/dataset/kitti/parser.py` lädt `SemanticKitti.__getitem__` aus `residual_images_{i+1}`. Mit Augmentation zieht das Training Δt = 1, 2, 3 mit 0,50 / 0,25 / 0,25. Die Validierung nutzt das konfigurierte `valid_residual_delta_t` (Parser-Standard 1). Ohne Augmentation verwenden beide D1. Die Ordnerwahl entspricht damit MP. Der lokale Adapter `src/helper/mfmos_reference.py` (`AuthorResidualDataset.__init__`) setzt acht Kanäle, `residual_aug=False` und Validierungsschrittweite 1. Er lädt in Training und Validierung konkret die Ordner `residual_images_1` bis `residual_images_8` (D1). Die effektive Kanalauswahl des veröffentlichten Checkpoints wurde hier nicht aus einem Checkpoint oder dessen Laufkonfiguration verifiziert. [Paralleler Generator](https://github.com/SCNU-RISLAB/MF-MOS/blob/main/utils/auto_gen_residual_images_mp.py#L136-L149) · [Serieller Generator](https://github.com/SCNU-RISLAB/MF-MOS/blob/main/utils/auto_gen_residual_images.py#L131-L142) · [Parser der Referenzversion](https://github.com/SCNU-RISLAB/MF-MOS/blob/0c702445a39b978efc107cf7d0a2a33246f857ba/common/dataset/kitti/parser.py)

## Einzeloffsets auf der gemeinsamen Datenmenge

| Offset | GT | N | Gültig | Hoch | Fehlend | History ungefiltert leer |
|---:|---|---:|---:|---:|---:|---:|
| 1 | Static | 370.562.628 | 283.433.358 (76,49 %) | 8.544.556 (2,31 %) | 87.129.270 (23,51 %) | 86.536.155 (23,35 %) |
| 1 | Moving | 1.264.223 | 957.774 (75,76 %) | 160.677 (12,71 %) | 306.449 (24,24 %) | 298.188 (23,59 %) |
| 2 | Static | 370.562.628 | 251.155.207 (67,78 %) | 9.965.793 (2,69 %) | 119.407.421 (32,22 %) | 118.778.401 (32,05 %) |
| 2 | Moving | 1.264.223 | 901.918 (71,34 %) | 256.842 (20,32 %) | 362.305 (28,66 %) | 351.885 (27,83 %) |
| 4 | Static | 370.562.628 | 207.461.769 (55,99 %) | 12.331.249 (3,33 %) | 163.100.859 (44,01 %) | 162.404.542 (43,83 %) |
| 4 | Moving | 1.264.223 | 837.599 (66,25 %) | 381.503 (30,18 %) | 426.624 (33,75 %) | 412.646 (32,64 %) |
| 8 | Static | 370.562.628 | 154.614.897 (41,72 %) | 14.645.684 (3,95 %) | 215.947.731 (58,28 %) | 215.148.083 (58,06 %) |
| 8 | Moving | 1.264.223 | 744.896 (58,92 %) | 458.482 (36,27 %) | 519.327 (41,08 %) | 501.650 (39,68 %) |

## Verfügbarkeit und Signalstärke nach Variante

| Reihe | GT | Kein Wert | Nur gering | Mittel ohne hoch | Mindestens ein hoch | Mindestens zwei hoch | Mittlerer Anteil gültiger Kanäle |
|---|---|---:|---:|---:|---:|---:|---:|
| D1 | Static | 20.221.895 (5,46 %) | 23.569.296 (6,36 %) | 282.983.968 (76,37 %) | 43.787.469 (11,82 %) | 24.362.308 (6,57 %) | 55,89 % |
| D1 | Moving | 57.867 (4,58 %) | 22.010 (1,74 %) | 441.026 (34,89 %) | 743.320 (58,80 %) | 613.005 (48,49 %) | 66,00 % |
| MP2 | Static | 25.827.387 (6,97 %) | 27.471.303 (7,41 %) | 267.211.412 (72,11 %) | 50.052.526 (13,51 %) | 26.652.143 (7,19 %) | 46,10 % |
| MP2 | Moving | 63.809 (5,05 %) | 20.674 (1,64 %) | 361.060 (28,56 %) | 818.680 (64,76 %) | 663.267 (52,46 %) | 60,16 % |
| MP3 | Static | 33.190.837 (8,96 %) | 31.419.029 (8,48 %) | 254.147.969 (68,58 %) | 51.804.793 (13,98 %) | 26.342.098 (7,11 %) | 39,86 % |
| MP3 | Moving | 75.760 (5,99 %) | 21.281 (1,68 %) | 334.179 (26,43 %) | 833.003 (65,89 %) | 659.867 (52,20 %) | 55,61 % |
| MP4 | Static | 39.696.342 (10,71 %) | 35.207.031 (9,50 %) | 243.815.409 (65,80 %) | 51.843.846 (13,99 %) | 25.301.926 (6,83 %) | 35,34 % |
| MP4 | Moving | 87.838 (6,95 %) | 22.993 (1,82 %) | 322.745 (25,53 %) | 830.647 (65,70 %) | 639.763 (50,61 %) | 51,60 % |
| MP5 | Static | 45.079.451 (12,17 %) | 38.620.559 (10,42 %) | 235.789.656 (63,63 %) | 51.072.962 (13,78 %) | 24.022.417 (6,48 %) | 31,88 % |
| MP5 | Moving | 98.459 (7,79 %) | 25.466 (2,01 %) | 317.430 (25,11 %) | 822.868 (65,09 %) | 615.397 (48,68 %) | 47,92 % |
| SER2 | Static | 42.481.323 (11,46 %) | 26.142.209 (7,05 %) | 251.456.142 (67,86 %) | 50.482.954 (13,62 %) | 27.278.883 (7,36 %) | 42,69 % |
| SER2 | Moving | 93.871 (7,43 %) | 15.726 (1,24 %) | 330.308 (26,13 %) | 824.318 (65,20 %) | 671.859 (53,14 %) | 58,21 % |
| SER3 | Static | 68.051.303 (18,36 %) | 26.634.233 (7,19 %) | 224.110.085 (60,48 %) | 51.767.007 (13,97 %) | 26.859.560 (7,25 %) | 34,70 % |
| SER3 | Moving | 132.930 (10,51 %) | 12.627 (1,00 %) | 283.386 (22,42 %) | 835.280 (66,07 %) | 665.452 (52,64 %) | 52,37 % |
| SER4 | Static | 91.965.706 (24,82 %) | 26.050.666 (7,03 %) | 201.362.064 (54,34 %) | 51.184.192 (13,81 %) | 25.579.955 (6,90 %) | 29,10 % |
| SER4 | Moving | 172.465 (13,64 %) | 10.414 (0,82 %) | 253.974 (20,09 %) | 827.370 (65,44 %) | 639.292 (50,57 %) | 47,28 % |
| SER5 | Static | 113.565.412 (30,65 %) | 25.088.171 (6,77 %) | 182.106.953 (49,14 %) | 49.802.092 (13,44 %) | 24.068.490 (6,50 %) | 24,91 % |
| SER5 | Moving | 209.266 (16,55 %) | 9.434 (0,75 %) | 229.631 (18,16 %) | 815.892 (64,54 %) | 612.251 (48,43 %) | 42,69 % |
| SWAP30 | Static | 21.276.402 (5,74 %) | 23.711.415 (6,40 %) | 278.198.639 (75,07 %) | 47.376.172 (12,78 %) | 22.764.361 (6,14 %) | 52,63 % |
| SWAP30 | Moving | 59.321 (4,69 %) | 17.969 (1,42 %) | 401.138 (31,73 %) | 785.795 (62,16 %) | 596.724 (47,20 %) | 62,91 % |
| O1_8 | Static | 65.597.271 (17,70 %) | 66.415.581 (17,92 %) | 217.634.828 (58,73 %) | 20.914.948 (5,64 %) | 2.275.292 (0,61 %) | 59,11 % |
| O1_8 | Moving | 177.774 (14,06 %) | 78.949 (6,24 %) | 482.091 (38,13 %) | 525.409 (41,56 %) | 93.750 (7,42 %) | 67,34 % |

![Vier Residualgruppen](figures/signalgruppen.png)

![Verteilung der gültigen Kanäle](figures/kanalverteilung.png)

Bei vollständig fehlendem Vergleich hat ein ausgeschlossener Current Vorrang. Dann folgt die Kategorie, in der für sämtliche Offsets bereits die ungefilterte History im Pixel leer ist. Andere oder gemischte Ursachen bilden die dritte Kategorie. Die Tabelle weist diese Nenner und Ursachen für jede Variante separat aus.

## Lücken aus Offset 8 und Beitrag zusätzlicher Kanäle

| Reihe | GT | Ziel | Nenner Ziel | Neu gültig | Neu hoch | Weiter fehlend | Weiter fehlend / alle GT |
|---|---|---|---:|---:|---:|---:|---:|
| D1 | Static | M8 | 215.947.731 | 195.725.836 (90,64 %) | 16.696.359 (7,73 %) | 20.221.895 (9,36 %) | 5,46 % |
| D1 | Static | M8_ursache3 | 215.148.083 | 195.116.778 (90,69 %) | 16.589.963 (7,71 %) | 20.031.305 (9,31 %) | 5,41 % |
| MP2 | Static | M8 | 215.947.731 | 192.092.427 (88,95 %) | 19.389.533 (8,98 %) | 23.855.304 (11,05 %) | 6,44 % |
| MP2 | Static | M8_ursache3 | 215.148.083 | 191.479.297 (89,00 %) | 19.243.370 (8,94 %) | 23.668.786 (11,00 %) | 6,39 % |
| MP3 | Static | M8 | 215.947.731 | 185.927.053 (86,10 %) | 18.943.976 (8,77 %) | 30.020.678 (13,90 %) | 8,10 % |
| MP3 | Static | M8_ursache3 | 215.148.083 | 185.320.200 (86,14 %) | 18.793.687 (8,74 %) | 29.827.883 (13,86 %) | 8,05 % |
| MP4 | Static | M8 | 215.947.731 | 180.581.545 (83,62 %) | 18.032.646 (8,35 %) | 35.366.186 (16,38 %) | 9,54 % |
| MP4 | Static | M8_ursache3 | 215.148.083 | 179.981.195 (83,65 %) | 17.882.162 (8,31 %) | 35.166.888 (16,35 %) | 9,49 % |
| MP5 | Static | M8 | 215.947.731 | 176.369.712 (81,67 %) | 17.155.570 (7,94 %) | 39.578.019 (18,33 %) | 10,68 % |
| MP5 | Static | M8_ursache3 | 215.148.083 | 175.775.703 (81,70 %) | 17.007.568 (7,91 %) | 39.372.380 (18,30 %) | 10,63 % |
| SER2 | Static | M8 | 215.947.731 | 173.466.408 (80,33 %) | 18.026.712 (8,35 %) | 42.481.323 (19,67 %) | 11,46 % |
| SER2 | Static | M8_ursache3 | 215.148.083 | 172.875.588 (80,35 %) | 17.887.173 (8,31 %) | 42.272.495 (19,65 %) | 11,41 % |
| SER3 | Static | M8 | 215.947.731 | 154.747.697 (71,66 %) | 18.194.992 (8,43 %) | 61.200.034 (28,34 %) | 16,52 % |
| SER3 | Static | M8_ursache3 | 215.148.083 | 154.173.249 (71,66 %) | 18.043.882 (8,39 %) | 60.974.834 (28,34 %) | 16,45 % |
| SER4 | Static | M8 | 215.947.731 | 123.982.025 (57,41 %) | 15.020.640 (6,96 %) | 91.965.706 (42,59 %) | 24,82 % |
| SER4 | Static | M8_ursache3 | 215.148.083 | 123.455.076 (57,38 %) | 14.883.594 (6,92 %) | 91.693.007 (42,62 %) | 24,74 % |
| SER5 | Static | M8 | 215.947.731 | 118.232.938 (54,75 %) | 15.646.428 (7,25 %) | 97.714.793 (45,25 %) | 26,37 % |
| SER5 | Static | M8_ursache3 | 215.148.083 | 117.707.722 (54,71 %) | 15.501.414 (7,20 %) | 97.440.361 (45,29 %) | 26,30 % |
| SWAP30 | Static | M8 | 215.947.731 | 196.418.370 (90,96 %) | 18.410.884 (8,53 %) | 19.529.361 (9,04 %) | 5,27 % |
| SWAP30 | Static | M8_ursache3 | 215.148.083 | 195.801.024 (91,01 %) | 18.282.456 (8,50 %) | 19.347.059 (8,99 %) | 5,22 % |
| O1_8 | Static | M8 | 215.947.731 | 150.350.460 (69,62 %) | 4.008.821 (1,86 %) | 65.597.271 (30,38 %) | 17,70 % |
| O1_8 | Static | M8_ursache3 | 215.148.083 | 149.904.267 (69,67 %) | 3.984.691 (1,85 %) | 65.243.816 (30,33 %) | 17,61 % |
| D1 | Moving | M8 | 519.327 | 461.460 (88,86 %) | 235.094 (45,27 %) | 57.867 (11,14 %) | 4,58 % |
| D1 | Moving | M8_ursache3 | 501.650 | 448.581 (89,42 %) | 232.001 (46,25 %) | 53.069 (10,58 %) | 4,20 % |
| MP2 | Moving | M8 | 519.327 | 459.891 (88,56 %) | 270.916 (52,17 %) | 59.436 (11,44 %) | 4,70 % |
| MP2 | Moving | M8_ursache3 | 501.650 | 447.209 (89,15 %) | 266.724 (53,17 %) | 54.441 (10,85 %) | 4,31 % |
| MP3 | Moving | M8 | 519.327 | 450.407 (86,73 %) | 269.685 (51,93 %) | 68.920 (13,27 %) | 5,45 % |
| MP3 | Moving | M8_ursache3 | 501.650 | 437.847 (87,28 %) | 265.196 (52,86 %) | 63.803 (12,72 %) | 5,05 % |
| MP4 | Moving | M8 | 519.327 | 441.189 (84,95 %) | 262.601 (50,57 %) | 78.138 (15,05 %) | 6,18 % |
| MP4 | Moving | M8_ursache3 | 501.650 | 428.610 (85,44 %) | 257.650 (51,36 %) | 73.040 (14,56 %) | 5,78 % |
| MP5 | Moving | M8 | 519.327 | 433.601 (83,49 %) | 254.389 (48,98 %) | 85.726 (16,51 %) | 6,78 % |
| MP5 | Moving | M8_ursache3 | 501.650 | 421.159 (83,95 %) | 249.361 (49,71 %) | 80.491 (16,05 %) | 6,37 % |
| SER2 | Moving | M8 | 519.327 | 425.456 (81,92 %) | 262.730 (50,59 %) | 93.871 (18,08 %) | 7,43 % |
| SER2 | Moving | M8_ursache3 | 501.650 | 414.380 (82,60 %) | 258.725 (51,57 %) | 87.270 (17,40 %) | 6,90 % |
| SER3 | Moving | M8 | 519.327 | 398.299 (76,70 %) | 267.483 (51,51 %) | 121.028 (23,30 %) | 9,57 % |
| SER3 | Moving | M8_ursache3 | 501.650 | 388.466 (77,44 %) | 262.746 (52,38 %) | 113.184 (22,56 %) | 8,95 % |
| SER4 | Moving | M8 | 519.327 | 346.862 (66,79 %) | 237.369 (45,71 %) | 172.465 (33,21 %) | 13,64 % |
| SER4 | Moving | M8_ursache3 | 501.650 | 338.150 (67,41 %) | 232.706 (46,39 %) | 163.500 (32,59 %) | 12,93 % |
| SER5 | Moving | M8 | 519.327 | 339.795 (65,43 %) | 244.715 (47,12 %) | 179.532 (34,57 %) | 14,20 % |
| SER5 | Moving | M8_ursache3 | 501.650 | 331.222 (66,03 %) | 239.485 (47,74 %) | 170.428 (33,97 %) | 13,48 % |
| SWAP30 | Moving | M8 | 519.327 | 465.110 (89,56 %) | 256.817 (49,45 %) | 54.217 (10,44 %) | 4,29 % |
| SWAP30 | Moving | M8_ursache3 | 501.650 | 451.963 (90,10 %) | 252.777 (50,39 %) | 49.687 (9,90 %) | 3,93 % |
| O1_8 | Moving | M8 | 519.327 | 341.553 (65,77 %) | 59.301 (11,42 %) | 177.774 (34,23 %) | 14,06 % |
| O1_8 | Moving | M8_ursache3 | 501.650 | 331.375 (66,06 %) | 58.715 (11,70 %) | 170.275 (33,94 %) | 13,47 % |

![Schließung der ursprünglichen Offset-8-Lücken](figures/offset8_luecken.png)

Die Präfixe zeigen den inkrementellen Zuwachs plausibel gültiger oder hoher Werte pro zusätzlichem Zeitpunkt. Innerhalb einer Reihe wachsen Kanalzahl und zeitlicher Horizont gemeinsam. Eine höhere Zahl von Gelegenheiten für eine hohe Differenz betrifft auch statische Pixel.

![Zugewinn je zusätzlichem Kanal](figures/praefixgewinne.png)

## Gepaarte Vergleiche bei acht Kanälen

| Referenz | Alternative | GT | Signal | Dazu | Verloren | Netto [pp] |
|---|---|---|---|---:|---:|---:|
| D1 | MP2 | Static | valid | 5.660.802 | 11.266.294 | -1,513 |
| D1 | MP2 | Static | high | 13.616.447 | 7.351.390 | 1,691 |
| D1 | MP3 | Static | valid | 5.865.096 | 18.834.038 | -3,500 |
| D1 | MP3 | Static | high | 18.221.060 | 10.203.736 | 2,164 |
| D1 | MP4 | Static | valid | 5.898.151 | 25.372.598 | -5,255 |
| D1 | MP4 | Static | high | 21.118.369 | 13.061.992 | 2,174 |
| D1 | MP5 | Static | valid | 5.195.376 | 30.052.932 | -6,708 |
| D1 | MP5 | Static | high | 21.800.287 | 14.514.794 | 1,966 |
| D1 | SER2 | Static | valid | 5.592.423 | 27.851.851 | -6,007 |
| D1 | SER2 | Static | high | 14.277.202 | 7.581.717 | 1,807 |
| D1 | SER3 | Static | valid | 6.330.252 | 54.159.660 | -12,907 |
| D1 | SER3 | Static | high | 20.305.604 | 12.326.066 | 2,153 |
| D1 | SER4 | Static | valid | 5.267.923 | 77.011.734 | -19,361 |
| D1 | SER4 | Static | high | 21.480.532 | 14.083.809 | 1,996 |
| D1 | SER5 | Static | valid | 5.470.479 | 98.813.996 | -25,190 |
| D1 | SER5 | Static | high | 23.551.981 | 17.537.358 | 1,623 |
| D1 | SWAP30 | Static | valid | 692.534 | 1.747.041 | -0,285 |
| D1 | SWAP30 | Static | high | 6.813.756 | 3.225.053 | 0,968 |
| MP2 | SER2 | Static | valid | 13.141.591 | 29.795.527 | -4,494 |
| MP2 | SER2 | Static | high | 13.472.349 | 13.041.921 | 0,116 |
| MP3 | SER3 | Static | valid | 14.649.258 | 49.509.724 | -9,407 |
| MP3 | SER3 | Static | high | 14.358.052 | 14.395.838 | -0,010 |
| MP4 | SER4 | Static | valid | 14.994.997 | 67.264.361 | -14,105 |
| MP4 | SER4 | Static | high | 14.521.171 | 15.180.825 | -0,178 |
| MP5 | SER5 | Static | valid | 14.635.191 | 83.121.152 | -18,482 |
| MP5 | SER5 | Static | high | 14.386.122 | 15.656.992 | -0,343 |
| D1 | MP2 | Moving | valid | 15.404 | 21.346 | -0,470 |
| D1 | MP2 | Moving | high | 112.479 | 37.119 | 5,961 |
| D1 | MP3 | Moving | valid | 16.786 | 34.679 | -1,415 |
| D1 | MP3 | Moving | high | 145.078 | 55.395 | 7,094 |
| D1 | MP4 | Moving | valid | 17.501 | 47.472 | -2,371 |
| D1 | MP4 | Moving | high | 162.040 | 74.713 | 6,908 |
| D1 | MP5 | Moving | valid | 16.502 | 57.094 | -3,211 |
| D1 | MP5 | Moving | high | 168.380 | 88.832 | 6,292 |
| D1 | SER2 | Moving | valid | 15.557 | 51.561 | -2,848 |
| D1 | SER2 | Moving | high | 118.588 | 37.590 | 6,407 |
| D1 | SER3 | Moving | valid | 18.279 | 93.342 | -5,937 |
| D1 | SER3 | Moving | high | 156.826 | 64.866 | 7,274 |
| D1 | SER4 | Moving | valid | 16.588 | 131.186 | -9,065 |
| D1 | SER4 | Moving | high | 165.750 | 81.700 | 6,648 |
| D1 | SER5 | Moving | valid | 17.761 | 169.160 | -11,976 |
| D1 | SER5 | Moving | high | 178.926 | 106.354 | 5,740 |
| D1 | SWAP30 | Moving | valid | 3.650 | 5.104 | -0,115 |
| D1 | SWAP30 | Moving | high | 66.561 | 24.086 | 3,360 |
| MP2 | SER2 | Moving | valid | 27.083 | 57.145 | -2,378 |
| MP2 | SER2 | Moving | high | 71.460 | 65.822 | 0,446 |
| MP3 | SER3 | Moving | valid | 30.739 | 87.909 | -4,522 |
| MP3 | SER3 | Moving | high | 80.004 | 77.727 | 0,180 |
| MP4 | SER4 | Moving | valid | 33.209 | 117.836 | -6,694 |
| MP4 | SER4 | Moving | high | 86.909 | 90.186 | -0,259 |
| MP5 | SER5 | Moving | valid | 34.898 | 145.705 | -8,765 |
| MP5 | SER5 | Moving | high | 93.328 | 100.304 | -0,552 |

Die CSV enthält zusätzlich die beiden Übereinstimmungszellen (beide positiv, beide negativ) und die Anteile sämtlicher vier Zellen am jeweiligen GT-Nenner. Das Projektpaar {1, 8} hat zwei Kanäle. Der Tausch {1, …, 7, 30} hält die Kanalzahl konstant.

Der Tausch von Offset 8 gegen 30 gewinnt 3.650 gültige bewegte Pixel und verliert 5.104. Der Anteil statischer Pixel mit hohem Residual beträgt danach 12,78 % gegenüber 11,82 % mit D1.

## Rangeview-Details

![Frame 001644](figures/detail_001644.png)

![Frame 002530](figures/detail_002530.png)

Die Detailansichten verwenden den ersten archivierten Ausschnitt je Frame, mit zyklischer Spaltenauswahl. Blaugrau markiert fehlende Werte. Die Farbskala für R_max endet bei 0,6. Die numerische Analyse verwendet auch größere Werte. Werte außerhalb des GT-Supports sind schwarz.

## Grenzen der Interpretation

Gültigkeit entspricht einer geometrischen Messung im selben Pixel. Objektkorrespondenz und tatsächliche Bewegung sind davon getrennt. Statische Pixel können beispielsweise bei Tiefensprüngen oder einem Wechsel der sichtbaren Oberfläche starke Differenzen zeigen. Ob die beobachteten Residualsignale MOS verbessern oder einen gelernten Scanvergleich ergänzen, erfordert ein trainiertes Modell und eine passende Ablation. Die Objekt- und Zeitblockanalysen bleiben Aufgabe von Tests 4 und 5.

[Validierung](validation_report.md) · [Einzeloffsets](offset_coverage.csv) · [Stack-Abdeckung](stack_coverage.csv) · [Kanalhistogramme](validity_histograms.csv) · [Offset-8-Lücken](offset8_recovery.csv) · [Präfixe](prefix_gains.csv) · [Gepaarte Vergleiche](paired_comparisons.csv)
