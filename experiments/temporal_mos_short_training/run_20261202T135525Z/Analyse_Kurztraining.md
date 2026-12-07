# Analyse des MOS-Kurztrainings

C löst gehaltene Paare reproduzierbar. Dieselbe Auslese erhält in der Gegenprobe gamma × delta.

## Paarleistung nach dem letzten Update

| Variante | Seed | 8 Trainingspaare | 64 Trainingspaare | 32 gehaltene Paare | Gehaltene Paare richtig geordnet | Median der Margin-Differenz |
|---|---:|---:|---:|---:|---:|---:|
| A | 42 | 0/8 | 0/64 | 0/32 | 37.5% | -5.57e-08 |
| B | 42 | 0/8 | 0/64 | 0/32 | 46.9% | -3.23e-08 |
| C | 42 | 8/8 | 63/64 | 31/32 | 100.0% | 40.9 |
| current_only | 42 | 0/8 | 0/64 | 0/32 | 0.0% | 0 |
| range_mlp | 42 | 8/8 | 64/64 | 32/32 | 100.0% | 16.5 |
| A | 43 | 0/8 | 0/64 | 0/32 | 53.1% | 7.43e-08 |
| B | 43 | 0/8 | 0/64 | 0/32 | 56.2% | 2.81e-08 |
| C | 43 | 5/8 | 60/64 | 29/32 | 100.0% | 23.1 |
| current_only | 43 | 0/8 | 0/64 | 0/32 | 0.0% | 0 |
| range_mlp | 43 | 8/8 | 64/64 | 32/32 | 100.0% | 15.4 |
| C_scaled | 42 | 0/8 | 0/64 | 0/32 | 75.0% | 3.65e-06 |
| C_scaled | 43 | 0/8 | 0/64 | 0/32 | 62.5% | 7.63e-06 |

## Lernkurven und MOS-Gradienten

Paarquote über die Updates 0, 1, 10, 25, 50, 100, 200. Die beiden Werte je Messpunkt im Generalisierungslauf sind Training und Validierung.

| Variante | Seed | Überanpassung, gelöste Paare | Generalisierung, gelöste Paare |
|---|---:|---|---|
| A | 42 | 0, 0, 0, 0, 0, 0, 0 | 0/0, 0/0, 0/0, 0/0, 0/0, 0/0, 0/0 |
| A | 43 | 0, 0, 0, 0, 0, 0, 0 | 0/0, 0/0, 0/0, 0/0, 0/0, 0/0, 0/0 |
| B | 42 | 0, 0, 0, 0, 0, 0, 0 | 0/0, 0/0, 0/0, 0/0, 0/0, 0/0, 0/0 |
| B | 43 | 0, 0, 0, 0, 0, 0, 0 | 0/0, 0/0, 0/0, 0/0, 0/0, 0/0, 0/0 |
| C | 42 | 0, 0, 0, 0, 0, 0, 8 | 0/0, 0/0, 0/0, 0/0, 7/3, 26/9, 63/31 |
| C | 43 | 0, 0, 0, 0, 0, 1, 5 | 0/0, 0/0, 0/0, 0/0, 20/5, 30/10, 60/29 |
| C_scaled | 42 | 0, 0, 0, 0, 0, 0, 0 | 0/0, 0/0, 0/0, 0/0, 0/0, 0/0, 0/0 |
| C_scaled | 43 | 0, 0, 0, 0, 0, 0, 0 | 0/0, 0/0, 0/0, 0/0, 0/0, 0/0, 0/0 |

| Variante | Seed | RMS ∂L/∂delta, Schritt 1 | RMS ∂L/∂fused, Schritt 1 | RMS ∂L/∂History-Feature, Schritt 1 | RMS Gamma-Gradient, Schritt 1 | Mittelwert abs(Gamma), letzter Schritt |
|---|---:|---:|---:|---:|---:|---:|
| A | 42 | 2.61e-08 | 2.61e-05 | 1.01e-09 | 3.41e-05 | 0.000998 |
| A | 43 | 2.28e-08 | 2.28e-05 | 8.58e-10 | 2.47e-05 | 0.000998 |
| B | 42 | 2.61e-06 | 2.61e-05 | 1.01e-07 | 3.4e-05 | 0.0998 |
| B | 43 | 2.29e-06 | 2.29e-05 | 8.63e-08 | 2.52e-05 | 0.0998 |
| C | 42 | 0.000119 | – | 6.71e-06 | – | 0.001 |
| C | 43 | 0.000132 | – | 6.74e-06 | – | 0.001 |
| C_scaled | 42 | 1.19e-07 | – | 6.7e-09 | 0.00015 | 0.00102 |
| C_scaled | 43 | 1.32e-07 | – | 6.75e-09 | 0.000158 | 0.00112 |

| Variante | Seed | Feature-Raster | Gültige Objektzellen im Mittel | History-Verschiebung in Feature-Zellen | RMS Δdelta | RMS nach Gamma |
|---|---:|---|---:|---:|---:|---:|
| A | 42 | 2 × 16 | 2.5 | 2 | 0.0127 | 1.27e-05 |
| A | 43 | 2 × 16 | 2.5 | 2 | 0.0131 | 1.31e-05 |
| B | 42 | 2 × 16 | 2.5 | 2 | 0.0124 | 0.00124 |
| B | 43 | 2 × 16 | 2.5 | 2 | 0.017 | 0.00169 |
| C | 42 | 2 × 16 | 2.5 | 2 | 0.896 | – |
| C | 43 | 2 × 16 | 2.5 | 2 | 0.538 | – |
| C_scaled | 42 | 2 × 16 | 2.5 | 2 | 0.0201 | 2.16e-05 |
| C_scaled | 43 | 2 × 16 | 2.5 | 2 | 0.0219 | 2.91e-05 |

Die Gradienten stammen aus dem MOS-Loss im regulären FP32-Trainingsgraphen. Der History-Gradient misst den Eingang der zeitlichen Attention. Die BatchNorm des gemeinsamen Encoders sieht beide Frames gemeinsam. A gegen B isoliert die Gamma-Initialisierung. C ändert Kopf, Current-Einspeisung und Gradientenpfad gemeinsam. Der MOS-Kopf von C enthält indirekt Current-Information aus dem Vergleich selbst, daher sind die Maskierungsinterventionen weiterhin entscheidend.
Die CSV protokolliert je Messpunkt den aktuellen MOS-Loss, die History- und Gamma-Pfade, die Optimizer-Zugehörigkeit und tatsächliche Schritte. Die Ablationen und das wiederholte Forward wurden auf dem ersten festen Batch jedes Splits im Eval-Modus gemessen. Die regulären Paarquoten umfassen den gesamten Split.

## Realer Pilot und Architekturentscheidung

Realer Pilot A und C mit 300 Updates, Offset 8, regulärem pixelweisem MOS-Loss und direkter LMNet-Rückprojektion. Die Clips aus Sequenz 08 wurden komplett zurückgehalten.

- A auf 48 Frames in 4 Clips. Echte History liefert Moving-IoU 12.92%, Recall 62.00% und Precision 14.03%. Maskierte History liefert Moving-IoU 12.92%. Differenz +0.0000 Prozentpunkte (Clip-Bootstrap +0.0000 bis +0.0000). Echte History korrigiert 0 bewegte und 0 statische Punkte und führt 0 bzw. 0 neue Fehler ein.

- C auf 48 Frames in 4 Clips. Echte History liefert Moving-IoU 12.00%, Recall 51.17% und Precision 13.55%. Maskierte History liefert Moving-IoU 6.38%. Differenz +5.6178 Prozentpunkte (Clip-Bootstrap -1.7423 bis +12.8742). Echte History korrigiert 6883 bewegte und 807409 statische Punkte und führt 20483 bzw. 24075 neue Fehler ein.

C bleibt der Kandidat aus dem synthetischen Test. Für die Fusion fehlt ein hinreichend klarer realer Nutzen.

## Reproduktion

Basiscommit `fd2e1121c6e37a10be5664a5ecc0377627e8f3d6`. CUDA-Gerät und Prüfsummen des Arbeitsstands stehen in `protocol.json`.
Die Szenen-Seeds sind 700 und 100700. Trainings-Seeds `[42, 43]`. Budget 200 Updates auf 32 × 256 bei Batchgröße 8. Zwei Mitglieder eines Paares teilen denselben Batch. Der zweite Trainingsseed nutzt dieselben Szenen. Gemeinsame Gewichte sind je Seed gehasht, die festen Batchsequenzen stehen in `batch_plan.json`. Positivkontrolle und Modellentscheidung verwenden dieselbe 0,5-Schwelle. Die vorab festgelegte Kandidatenschwelle sind mindestens 90 % gelöste gehaltene Paare je Seed.

```sh
/home/devuser/conda/bin/python /home/devuser/workspace/tools/run_temporal_mos_short_training.py --train-config HPC_logs_reference/mos/mos_semanticKitti_temporal_e2e_lmnet_movable_cb_gate/job-8228/MOS_temporal_e2e_lmnet_off8_movable_cb_gate_mfmos_w1_20261104_154338/config.yaml --dataset-root data/datasets/SemanticKitti --device cuda --seeds 42 43 --synthetic-updates 200 --real-updates 300 --output experiments/temporal_mos_short_training/run_20261202T135525Z
```

Die Dateien `train_trace.csv` und `pair_results.csv` enthalten die Einzelmessungen. Der vorangegangene Checkpoint mit semantischem Gate ist als Vorbefund in `Diagnose_zeitlicher_Scanvergleich.md` dokumentiert.
