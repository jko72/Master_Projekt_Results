# Validierung C-4×32 und C-8×64 auf Sequenz 08

**Architekturgewinn mit echter History auf den zusätzlichen Frames.** Seed 42 +0.28 Prozentpunkte, Seed 43 -0.06 Prozentpunkte. Die Seeds zeigen unterschiedliche Richtungen.

**Nutzen passender History in C-8×64 auf den zusätzlichen Frames.** Seed 42 +0.51 Prozentpunkte, Seed 43 +0.64 Prozentpunkte. In beiden Seeds positiv.

**Entscheidung.** Die beiden Hauptvorteile sind über die Seeds noch nicht gemeinsam bestätigt. Die Evidenz stammt aus zwei Trainingsseeds und derselben Validierungssequenz.

## Haupttabelle

IoU und AP sind über Punkte gepoolt. Identische Float32-Margins werden bei der AP gemeinsam ausgewertet. Pro Pixel werden die exakten Moving- und Static-Punktzahlen als Gewichte verwendet.

| Seed | Variante | Menge | History | Frames | TP / FP / FN | IoU | Precision | Recall | AP |
|---:|---|---|---|---:|---:|---:|---:|---:|---:|
| 42 | C_4x32 | diagnostic | full | 48 | 79,975 / 393,217 / 71,784 | 14.67 % | 16.90 % | 52.70 % | 31.04 % |
| 42 | C_4x32 | diagnostic | mask_history | 48 | 96,037 / 564,881 / 55,722 | 13.40 % | 14.53 % | 63.28 % | 37.06 % |
| 42 | C_4x32 | diagnostic | alternate_history | 48 | 91,899 / 416,797 / 59,860 | 16.16 % | 18.07 % | 60.56 % | 35.07 % |
| 42 | C_4x32 | other | full | 4015 | 239,597 / 32,736,535 / 1,261,617 | 0.70 % | 0.73 % | 15.96 % | 0.49 % |
| 42 | C_4x32 | other | mask_history | 4015 | 355,582 / 54,136,278 / 1,145,632 | 0.64 % | 0.65 % | 23.69 % | 0.49 % |
| 42 | C_4x32 | other | alternate_history | 4015 | 260,187 / 39,943,578 / 1,241,027 | 0.63 % | 0.65 % | 17.33 % | 0.45 % |
| 42 | C_4x32 | all | full | 4063 | 319,572 / 33,129,752 / 1,333,401 | 0.92 % | 0.96 % | 19.33 % | 0.63 % |
| 42 | C_4x32 | all | mask_history | 4063 | 451,619 / 54,701,159 / 1,201,354 | 0.80 % | 0.82 % | 27.32 % | 0.66 % |
| 42 | C_4x32 | all | alternate_history | 4063 | 352,086 / 40,360,375 / 1,300,887 | 0.84 % | 0.86 % | 21.30 % | 0.58 % |
| 42 | C_8x64 | diagnostic | full | 48 | 91,862 / 328,574 / 59,897 | 19.12 % | 21.85 % | 60.53 % | 49.86 % |
| 42 | C_8x64 | diagnostic | mask_history | 48 | 101,760 / 1,721,324 / 49,999 | 5.43 % | 5.58 % | 67.05 % | 23.06 % |
| 42 | C_8x64 | diagnostic | alternate_history | 48 | 90,254 / 461,846 / 61,505 | 14.71 % | 16.35 % | 59.47 % | 39.07 % |
| 42 | C_8x64 | other | full | 4015 | 331,939 / 32,282,912 / 1,169,275 | 0.98 % | 1.02 % | 22.11 % | 3.96 % |
| 42 | C_8x64 | other | mask_history | 4015 | 645,827 / 141,623,403 / 855,387 | 0.45 % | 0.45 % | 43.02 % | 0.47 % |
| 42 | C_8x64 | other | alternate_history | 4015 | 257,880 / 53,412,535 / 1,243,334 | 0.47 % | 0.48 % | 17.18 % | 0.40 % |
| 42 | C_8x64 | all | full | 4063 | 423,801 / 32,611,486 / 1,229,172 | 1.24 % | 1.28 % | 25.64 % | 6.26 % |
| 42 | C_8x64 | all | mask_history | 4063 | 747,587 / 143,344,727 / 905,386 | 0.52 % | 0.52 % | 45.23 % | 0.59 % |
| 42 | C_8x64 | all | alternate_history | 4063 | 348,134 / 53,874,381 / 1,304,839 | 0.63 % | 0.64 % | 21.06 % | 0.51 % |
| 43 | C_4x32 | diagnostic | full | 48 | 85,261 / 302,689 / 66,498 | 18.76 % | 21.98 % | 56.18 % | 42.01 % |
| 43 | C_4x32 | diagnostic | mask_history | 48 | 97,038 / 838,522 / 54,721 | 9.80 % | 10.37 % | 63.94 % | 39.98 % |
| 43 | C_4x32 | diagnostic | alternate_history | 48 | 87,789 / 482,875 / 63,970 | 13.83 % | 15.38 % | 57.85 % | 37.40 % |
| 43 | C_4x32 | other | full | 4015 | 270,642 / 23,655,201 / 1,230,572 | 1.08 % | 1.13 % | 18.03 % | 0.72 % |
| 43 | C_4x32 | other | mask_history | 4015 | 404,510 / 78,273,514 / 1,096,704 | 0.51 % | 0.51 % | 26.95 % | 0.53 % |
| 43 | C_4x32 | other | alternate_history | 4015 | 277,522 / 58,982,127 / 1,223,692 | 0.46 % | 0.47 % | 18.49 % | 0.39 % |
| 43 | C_4x32 | all | full | 4063 | 355,903 / 23,957,890 / 1,297,070 | 1.39 % | 1.46 % | 21.53 % | 1.18 % |
| 43 | C_4x32 | all | mask_history | 4063 | 501,548 / 79,112,036 / 1,151,425 | 0.62 % | 0.63 % | 30.34 % | 0.79 % |
| 43 | C_4x32 | all | alternate_history | 4063 | 365,311 / 59,465,002 / 1,287,662 | 0.60 % | 0.61 % | 22.10 % | 0.53 % |
| 43 | C_8x64 | diagnostic | full | 48 | 95,631 / 417,217 / 56,128 | 16.81 % | 18.65 % | 63.02 % | 47.84 % |
| 43 | C_8x64 | diagnostic | mask_history | 48 | 98,072 / 1,159,015 / 53,687 | 7.48 % | 7.80 % | 64.62 % | 35.34 % |
| 43 | C_8x64 | diagnostic | alternate_history | 48 | 96,739 / 646,173 / 55,020 | 12.12 % | 13.02 % | 63.75 % | 41.47 % |
| 43 | C_8x64 | other | full | 4015 | 360,214 / 34,051,794 / 1,141,000 | 1.01 % | 1.05 % | 23.99 % | 1.02 % |
| 43 | C_8x64 | other | mask_history | 4015 | 377,937 / 93,810,043 / 1,123,277 | 0.40 % | 0.40 % | 25.18 % | 0.39 % |
| 43 | C_8x64 | other | alternate_history | 4015 | 255,968 / 67,221,814 / 1,245,246 | 0.37 % | 0.38 % | 17.05 % | 0.35 % |
| 43 | C_8x64 | all | full | 4063 | 455,845 / 34,469,011 / 1,197,128 | 1.26 % | 1.31 % | 27.58 % | 2.00 % |
| 43 | C_8x64 | all | mask_history | 4063 | 476,009 / 94,969,058 / 1,176,964 | 0.49 % | 0.50 % | 28.80 % | 0.54 % |
| 43 | C_8x64 | all | alternate_history | 4063 | 352,707 / 67,867,987 / 1,300,266 | 0.51 % | 0.52 % | 21.34 % | 0.47 % |

## Gepaarte Unterschiede

| Seed | Menge | Vergleich | Variante | Δ IoU in Prozentpunkten | Δ TP | Δ FP |
|---:|---|---|---|---:|---:|---:|
| 42 | other | 8×64 minus 4×32, korrekte History | beide | +0.28 | +92,342 | -453,623 |
| 42 | other | korrekt minus fremd | C_4x32 | +0.07 | -20,590 | -7,207,043 |
| 42 | other | korrekt minus maskiert | C_4x32 | +0.06 | -115,985 | -21,399,743 |
| 42 | other | korrekt minus fremd | C_8x64 | +0.51 | +74,059 | -21,129,623 |
| 42 | other | korrekt minus maskiert | C_8x64 | +0.53 | -313,888 | -109,340,491 |
| 42 | all | 8×64 minus 4×32, korrekte History | beide | +0.32 | +104,229 | -518,266 |
| 42 | all | korrekt minus fremd | C_4x32 | +0.08 | -32,514 | -7,230,623 |
| 42 | all | korrekt minus maskiert | C_4x32 | +0.12 | -132,047 | -21,571,407 |
| 42 | all | korrekt minus fremd | C_8x64 | +0.61 | +75,667 | -21,262,895 |
| 42 | all | korrekt minus maskiert | C_8x64 | +0.72 | -323,786 | -110,733,241 |
| 43 | other | 8×64 minus 4×32, korrekte History | beide | -0.06 | +89,572 | +10,396,593 |
| 43 | other | korrekt minus fremd | C_4x32 | +0.62 | -6,880 | -35,326,926 |
| 43 | other | korrekt minus maskiert | C_4x32 | +0.57 | -133,868 | -54,618,313 |
| 43 | other | korrekt minus fremd | C_8x64 | +0.64 | +104,246 | -33,170,020 |
| 43 | other | korrekt minus maskiert | C_8x64 | +0.62 | -17,723 | -59,758,249 |
| 43 | all | 8×64 minus 4×32, korrekte History | beide | -0.13 | +99,942 | +10,511,121 |
| 43 | all | korrekt minus fremd | C_4x32 | +0.79 | -9,408 | -35,507,112 |
| 43 | all | korrekt minus maskiert | C_4x32 | +0.77 | -145,645 | -55,154,146 |
| 43 | all | korrekt minus fremd | C_8x64 | +0.75 | +103,138 | -33,398,976 |
| 43 | all | korrekt minus maskiert | C_8x64 | +0.77 | -20,164 | -60,500,047 |

## Zeitblöcke

Die Blöcke von 100 ursprünglichen Frame-IDs wurden vor Inferenz eingefroren. Im primären Split bleiben die übrigen Frames innerhalb der ursprünglichen Blockgrenzen. Blöcke ohne bewegte Ground Truth sind in den CSVs gekennzeichnet. Die folgende Tabelle zählt die Richtung in Blöcken mit bewegter Ground Truth. Die letzte Spalte berechnet die gepoolte Differenz erneut, nachdem in beiden Armen dieselben bis zu drei Blöcke mit der größten positiven Block-IoU-Differenz entfernt wurden.

| Seed | Menge | Vergleich | Variante | + / 0 / − | Blöcke ohne Moving-GT | Pooled Δ nach Weglassen, pp |
|---:|---|---|---|---:|---:|---:|
| 42 | other | architecture | C_8x64 | 15 / 14 / 8 | 4 | -0.02 |
| 42 | other | matching_history | C_4x32 | 9 / 13 / 15 | 4 | -0.04 |
| 42 | other | matching_history | C_8x64 | 16 / 12 / 9 | 4 | +0.41 |
| 42 | all | architecture | C_8x64 | 15 / 14 / 8 | 4 | -0.01 |
| 42 | all | matching_history | C_4x32 | 9 / 13 / 15 | 4 | -0.03 |
| 42 | all | matching_history | C_8x64 | 16 / 12 / 9 | 4 | +0.44 |
| 43 | other | architecture | C_8x64 | 13 / 10 / 14 | 4 | -0.01 |
| 43 | other | matching_history | C_4x32 | 15 / 8 / 14 | 4 | +0.49 |
| 43 | other | matching_history | C_8x64 | 19 / 10 / 8 | 4 | +0.15 |
| 43 | all | architecture | C_8x64 | 13 / 10 / 14 | 4 | -0.01 |
| 43 | all | matching_history | C_4x32 | 15 / 8 / 14 | 4 | +0.53 |
| 43 | all | matching_history | C_8x64 | 19 / 10 / 8 | 4 | +0.19 |

Der positive Gesamteffekt bei Seed 42 für architecture verschwindet ohne die Blöcke ab 000000,001600,004000. Der Gewinn konzentriert sich in diesem Sinn auf wenige Blöcke.

## Ursprüngliche Diagnoseinstanzen

| Clip / Instanz | Seed | C-4×32 Recall | C-8×64 Recall |
|---|---:|---:|---:|
| 08/002004 / 13 | 42 | 0.00 % (0/20,434) | 6.14 % (1,254/20,434) |
| 08/002004 / 13 | 43 | 0.00 % (0/20,434) | 0.02 % (4/20,434) |
| 08/002004 / 14 | 42 | 0.00 % (0/4,148) | 0.00 % (0/4,148) |
| 08/002004 / 14 | 43 | 0.00 % (0/4,148) | 0.00 % (0/4,148) |
| 08/000212 / 7 | 42 | 0.00 % (0/21,397) | 0.00 % (0/21,397) |
| 08/000212 / 7 | 43 | 0.00 % (0/21,397) | 0.00 % (0/21,397) |
| 08/001637 / 11 | 42 | 83.87 % (51,073/60,898) | 97.88 % (59,604/60,898) |
| 08/001637 / 11 | 43 | 99.11 % (60,355/60,898) | 99.82 % (60,787/60,898) |

## Protokoll und Wiederholung

Auswertbare Frames 4063. Übersprungen 8. IDs und Gründe stehen im Manifest. Die 48 alten Donoren bleiben erhalten. Für weitere Frames wird die sortierte Liste auswertbarer Currents zyklisch um die halbe Listenlänge verschoben. Dadurch liegen die Donor-Currents 2031–2032 Frames entfernt. Der frühere Donor-Scan wird auf seinen eigenen Current ego-kompensiert und ersetzt die History des Ziel-Current bei unverändertem nominalen Offset 8. Alle Frames mit echter bzw. fremder History haben belegte History. Belegung und Current-Überdeckung stehen pro Frame in der CSV und als Median in der Haupttabelle.

Die Diagnoseframes wurden vor der erweiterten Seed-42-Auswertung gegen den gespeicherten neuen Vergleich geprüft. Alle drei Bedingungen verwenden direkte LMNet-Punktrückprojektion und Argmax mit statischer Klasse bei Gleichstand. Die restlichen Frames liegen in derselben Sequenz, teils unmittelbar neben den Diagnoseclips.

- Seed 42 · exakt reproduzierte Frame-Bedingungen 288/288.
- Seed 43 · 300 Updates, archivierte Batchfolge, Modellseed 43 und Trainings-RNG-Reset 10043. Strict Reload und Logit-Abweichungen stehen in `seed_43/evaluation.json`. Spätere Encoderblöcke entfallen bei 8×64, wodurch sich auch der Dropout-RNG-Verbrauch unterscheidet.

Startbefehle der Arbeitsschritte aus dem Protokoll

```sh
/home/devuser/conda/bin/python -u /home/devuser/workspace/tools/validate_temporal_c_seq08.py run --output /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z --comparison /home/devuser/workspace/experiments/temporal_c_resolution/run_20261202T150551Z --dataset-root /home/devuser/workspace/data/datasets/SemanticKitti --device cuda --detach
```

```sh
/home/devuser/conda/bin/python -u /home/devuser/workspace/tools/validate_temporal_c_seq08.py evaluate --output /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z --seed 42 --results /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z/replay/seed_42
```

```sh
/home/devuser/conda/bin/python -u /home/devuser/workspace/tools/validate_temporal_c_seq08.py train43 --output /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z --variant C_4x32
```

```sh
/home/devuser/conda/bin/python -u /home/devuser/workspace/tools/validate_temporal_c_seq08.py train43 --output /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z --variant C_8x64
```

```sh
/home/devuser/conda/bin/python -u /home/devuser/workspace/tools/validate_temporal_c_seq08.py evaluate --output /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z --seed 43 --results /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z/replay/seed_43
```

```sh
/home/devuser/conda/bin/python -u /home/devuser/workspace/tools/validate_temporal_c_seq08.py summarize --output /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z --results /home/devuser/workspace/experiments/temporal_c_seq08/run_20261202T153453Z/replay
```

