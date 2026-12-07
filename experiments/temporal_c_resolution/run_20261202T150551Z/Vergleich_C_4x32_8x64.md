# Vergleich C-4×32 und C-8×64

Die neue Referenz weicht in einzelnen Punktzählern vom Archiv ab.

## 1. Reproduktion und gespeicherte Gewichte

Exakte Übereinstimmung in **0/144** Frame-Bedingungen. Moving-IoU über die exportierten Frames 12.00 % im Archiv und 14.67 % im neuen 4×32-Lauf. Die maximale absolute Loss-Abweichung an den gemeinsamen Messschritten beträgt 0.134.

| Clip | Archiv-TP mit echter History | Neue 4×32-TP |
|---|---:|---:|
| 08/000212 | 0 | 0 |
| 08/002004 | 0 | 0 |
| 08/001637 | 51549 | 51073 |

Abweichende historische Anker sind oben ausgewiesen. Verifiziert wurden die wirksame Konfiguration, die separate Initialisierung, die Reset-Seeds, alle Batch-IDs und die ursprüngliche Punkt- und Donor-Basis. Die Architekturvergleiche unten beziehen sich auf die neuen Läufe. Für abweichende Clips bleibt die historische Übertragbarkeit offen.

Die reale C-Initialisierung war im Original unabhängig vom synthetischen Test und von A. Der Encoder und die Attention wurden aus Seed 42 und derselben A-Initialisierung aufgebaut. Der MOS-Kopf wurde in derselben RNG-Reihenfolge erzeugt. Vor dem Training wurde der RNG mit 10042 zurückgesetzt. Alle gemeinsamen Parameter und Buffer wurden zu Beginn bitgleich geprüft. Die feinere Variante endet nach der dritten Poolingstufe und lässt Encoderblöcke 4 und 5 weg. Die Vergleichsbreite bleibt 256. Gemeinsame Parameter behalten ihre Form. Suchradius und Kandidatenzahl ändern sich ohne neue gelernte Parameter. Das Weglassen späterer Dropout-Schichten ändert den RNG-Verbrauch nach dem ersten Trainings-Forward.

| Variante | Checkpoint | SHA-256 | max. Abs. Abweichung nativ / hochskaliert |
|---|---|---|---:|
| C_4x32 | `C_4x32/checkpoint_final.pt` | `ccb623584c0dea818507dcd6a90189c96a59fb5041e20a3fd1e5c3f96564b30f` | 0 / 0 |
| C_8x64 | `C_8x64/checkpoint_final.pt` | `1ec00fa612f62f7062573a8838124878398ab958d5df91cfc088ea65a99b2e83` | 0 / 0 |

Striktes Laden in je einem neuen Prozess. Diagnoseframes 000212 und 002005 in allen drei Modi. FP32-Vergleich mit atol 10⁻⁶ und rtol 0. Die nativen Logits wurden am räumlichen Kopf abgegriffen, die hochskalierten Logits direkt aus dem Modell. Alle exportierten Punktzähler wurden im Anschluss ohne Modell-Forward reproduziert.

## 2. Suchfenster und Gesamtleistung

Die Hooks bestätigen jeweils 256 Delta- und zwei Logit-Kanäle auf 4×32 bzw. 8×64. Der Code prüft alle räumlichen Kandidatenoffsets. Radius 1 bzw. 2 entspricht maximal 16 Eingabepixeln in jeder Achse. Die quadratischen Fenster liefern 9 bzw. 25 räumliche Positionen pro History-Frame und einen zusätzlichen No-Match-Token. Azimut wird zirkulär behandelt. Elevation außerhalb des Rasters und ungültige History-Zellen werden maskiert. Die feinere Variante vergleicht frühere Merkmale und tastet das Fenster dichter ab. Beide Unterschiede gehen in das Ergebnis ein.

| Variante | Clip | History | TP / FP / FN | Moving-IoU | Precision | Recall | AP |
|---|---|---|---:|---:|---:|---:|---:|
| C_4x32 | 08/000212 | full | 0 / 63932 / 21397 | 0.00 % | 0.00 % | 0.00 % | 0.82 % |
| C_4x32 | 08/001637 | full | 51073 / 98558 / 11879 | 31.62 % | 34.13 % | 81.13 % | 59.25 % |
| C_4x32 | 08/002004 | full | 0 / 12274 / 24606 | 0.00 % | 0.00 % | 0.00 % | 1.43 % |
| C_4x32 | 08/003237 | full | 28902 / 218453 / 13902 | 11.06 % | 11.68 % | 67.52 % | 29.41 % |
| C_4x32 | all | full | 79975 / 393217 / 71784 | 14.67 % | 16.90 % | 52.70 % | 31.04 % |
| C_4x32 | all | mask_history | 96037 / 564881 / 55722 | 13.40 % | 14.53 % | 63.28 % | 37.06 % |
| C_4x32 | all | alternate_history | 91899 / 416797 / 59860 | 16.16 % | 18.07 % | 60.56 % | 35.07 % |
| C_8x64 | 08/000212 | full | 0 / 21902 / 21397 | 0.00 % | 0.00 % | 0.00 % | 1.22 % |
| C_8x64 | 08/001637 | full | 59604 / 70994 / 3348 | 44.50 % | 45.64 % | 94.68 % | 82.61 % |
| C_8x64 | 08/002004 | full | 1254 / 65935 / 23352 | 1.39 % | 1.87 % | 5.10 % | 2.02 % |
| C_8x64 | 08/003237 | full | 31004 / 169743 / 11800 | 14.59 % | 15.44 % | 72.43 % | 48.98 % |
| C_8x64 | all | full | 91862 / 328574 / 59897 | 19.12 % | 21.85 % | 60.53 % | 49.86 % |
| C_8x64 | all | mask_history | 101760 / 1721324 / 49999 | 5.43 % | 5.58 % | 67.05 % | 23.06 % |
| C_8x64 | all | alternate_history | 90254 / 461846 / 61505 | 14.71 % | 16.35 % | 59.47 % | 39.07 % |

**Architekturvergleich mit echter History.** Über alle Clips ändert sich die aus Punktzählern gebildete IoU um +4.45 Prozentpunkte und die Zahl der Fehlalarme um -64,643.

**History-Nutzen innerhalb einer Variante.** Die vollständigen Clip-Zähler für die beiden Interventionen stehen in `clip_metriken.csv` und ihre paarweisen Differenzen in `clip_vergleiche.csv`.
- C_4x32 · IoU-Differenz echt gegenüber mask_history +1.27, alternate_history -1.49 Prozentpunkte.
- C_8x64 · IoU-Differenz echt gegenüber mask_history +13.69, alternate_history +4.42 Prozentpunkte.

## 3. Instanzen und Entscheidung

Die Margins sind Moving-Logit minus Static-Logit auf derselben 3D-Punktbasis. Der Ring ist zweipixelbreit und enthält gültige statische Punkte um die aktuelle projizierte Objektkontur. Die Tabelle zeigt Frame-Mediane für die Margins und gepoolte Zähler bei derselben ursprünglichen Entscheidungsregel. Die Zuordnung derselben historischen Instanz zum Fenster dient der Geometrieauswertung und verwendet keine Attention-Gewichte.

| Clip / Instanz | Variante | History | Objekt / Ring / Differenz | Recall | Ring-FP / Ringpunkte | Zellen mit gleicher historischer ID |
|---|---|---|---:|---:|---:|---:|
| 08/002004 / 13 | C_4x32 | full | -6.46 / -6.11 / -0.333 | 0.00 % | 0 / 13334 | 64.63 % |
| 08/002004 / 13 | C_4x32 | mask_history | -8.7 / -8.18 / -0.389 | 0.00 % | 0 / 13334 | 64.63 % |
| 08/002004 / 13 | C_4x32 | alternate_history | -11 / -10.3 / -0.566 | 0.00 % | 0 / 13334 | 64.63 % |
| 08/002004 / 13 | C_8x64 | full | -6.91 / -8.28 / 0.793 | 6.14 % | 178 / 13334 | 58.82 % |
| 08/002004 / 13 | C_8x64 | mask_history | -2.84 / -3 / 0.104 | 0.47 % | 390 / 13334 | 58.82 % |
| 08/002004 / 13 | C_8x64 | alternate_history | -10.8 / -10.5 / -0.377 | 0.13 % | 38 / 13334 | 58.82 % |
| 08/002004 / 14 | C_4x32 | full | -7.42 / -7.21 / 0.119 | 0.00 % | 0 / 7269 | 51.35 % |
| 08/002004 / 14 | C_4x32 | mask_history | -3.24 / -3.32 / 0.0336 | 0.00 % | 0 / 7269 | 51.35 % |
| 08/002004 / 14 | C_4x32 | alternate_history | -6.98 / -6.7 / 0.261 | 0.00 % | 0 / 7269 | 51.35 % |
| 08/002004 / 14 | C_8x64 | full | -4.66 / -5 / 0.22 | 0.00 % | 0 / 7269 | 50.75 % |
| 08/002004 / 14 | C_8x64 | mask_history | -3.02 / -3.76 / 0.249 | 0.05 % | 272 / 7269 | 50.75 % |
| 08/002004 / 14 | C_8x64 | alternate_history | -3.48 / -3.62 / 0.261 | 0.00 % | 0 / 7269 | 50.75 % |
| 08/000212 / 7 | C_4x32 | full | -16.4 / -15.7 / -0.663 | 0.00 % | 0 / 18782 | 0.00 % |
| 08/000212 / 7 | C_4x32 | mask_history | -9.3 / -8.73 / -0.51 | 0.00 % | 0 / 18782 | 0.00 % |
| 08/000212 / 7 | C_4x32 | alternate_history | -12.6 / -11.8 / -0.652 | 0.00 % | 0 / 18782 | 0.00 % |
| 08/000212 / 7 | C_8x64 | full | -8.39 / -8.7 / -0.247 | 0.00 % | 0 / 18782 | 0.00 % |
| 08/000212 / 7 | C_8x64 | mask_history | -2.85 / -3.21 / 0.278 | 0.00 % | 0 / 18782 | 0.00 % |
| 08/000212 / 7 | C_8x64 | alternate_history | -12.6 / -12.3 / 0.0507 | 0.00 % | 0 / 18782 | 0.00 % |
| 08/001637 / 11 | C_4x32 | full | 4.58 / 1.71 / 2.43 | 83.87 % | 13390 / 20732 | 52.22 % |
| 08/001637 / 11 | C_4x32 | mask_history | 5.85 / 3.29 / 2.41 | 99.97 % | 19808 / 20732 | 52.22 % |
| 08/001637 / 11 | C_4x32 | alternate_history | 4.63 / 1.41 / 3.14 | 95.46 % | 13861 / 20732 | 52.22 % |
| 08/001637 / 11 | C_8x64 | full | 6.32 / 3.2 / 3.6 | 97.88 % | 17130 / 20732 | 45.81 % |
| 08/001637 / 11 | C_8x64 | mask_history | 5.09 / 3.54 / 1.88 | 99.42 % | 18745 / 20732 | 45.81 % |
| 08/001637 / 11 | C_8x64 | alternate_history | 4.44 / 0.628 / 3.72 | 95.28 % | 11458 / 20732 | 45.81 % |

Die Geometriespalte bezieht sich in jeder Zeile auf die echte History. Gültige Unterstützung und statischer Anteil stehen frameweise in den Instanztabellen. Die Gegenprüfungen zeigen darin die Fensterabdeckung für ID 7 und den Recall für ID 11.

- ID 13 · feines gegen grobes Raster bei echter History. Median der gepaarten Änderung des Objekt-Ring-Abstands 1.3. Recall 0.00 % → 6.14 %, Ring-FP 0 → 178. Beim feinen Raster beträgt die Änderung durch echte gegenüber maskierter bzw. fremder History 0.598 bzw. 1.39.
- ID 14 · feines gegen grobes Raster bei echter History. Median der gepaarten Änderung des Objekt-Ring-Abstands 0.0539. Recall 0.00 % → 0.00 %, Ring-FP 0 → 0. Beim feinen Raster beträgt die Änderung durch echte gegenüber maskierter bzw. fremder History -0.0502 bzw. 0.201.

C-8×64 ist der bevorzugte Kandidat für den nächsten Piloten. Beide primären Objekt-Ring-Abstände steigen, die Gesamt-IoU steigt und der Recall von ID 11 fällt um höchstens fünf Prozentpunkte.
Die Aussage gilt für einen Trainingsseed und vier kurze Clips.

## Reproduktion

Basiscommit `fd2e1121c6e37a10be5664a5ecc0377627e8f3d6`. Seed 42, 300 Updates, Batchgröße 4, Offset 8. SGD mit Spitzen-LR 0,01, Momentum 0,9, Weight Decay 10⁻⁴, 10 Warmup-Updates und Decay-Faktor 0,99 über das Updatebudget. Pixelweiser CE + Lovász mit Klassengewichten 1,02099 und 296,437, deaktivierter Augmentation und direkter LMNet-Rückprojektion. Argmax entscheidet bei Gleichstand für statisch. AP verwendet den Moving-Logit-Abstand mit zusammengefassten Score-Gleichständen. Der Moving-Anteil steht als AP-Referenz in der Clip-CSV. Das Manifest enthält Checkpoints und alle Logit- und Zuordnungsdateien mit SHA-256.

Abbildungen wählen pro Clip denselben Frame nahe dem Median der Moving-Punktzahl, bei Gleichstand die kleinere ID. Alle Moving-Wahrscheinlichkeiten verwenden dieselbe Skala von 0 bis 1.

- Clip 08/000212, Frame 000216 · `clip_000212.png`
- Clip 08/001637, Frame 001640 · `clip_001637.png`
- Clip 08/002004, Frame 002005 · `clip_002004.png`
- Clip 08/003237, Frame 003238 · `clip_003237.png`

Training und Export in einem neuen Ausgabeordner

```sh
/home/devuser/conda/bin/python /home/devuser/workspace/tools/compare_temporal_c_resolution.py run --archive experiments/temporal_mos_short_training/run_20261202T135525Z --dataset-root data/datasets/SemanticKitti --output experiments/temporal_c_resolution/run_20261202T150551Z --device cuda
```

Reine Auswertung aus dem gespeicherten Export

```sh
/home/devuser/conda/bin/python /home/devuser/workspace/tools/compare_temporal_c_resolution.py evaluate --output /home/devuser/workspace/experiments/temporal_c_resolution/run_20261202T150551Z --analysis-output /home/devuser/workspace/experiments/temporal_c_resolution/run_20261202T150551Z/analysis_replay
```
