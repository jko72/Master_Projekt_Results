# Integration der Stride-16-Varianten

## Architektur und Smoke-Tests

Alle drei Varianten verwenden den vollständigen geteilten Legacy-SalsaNext-Encoder. Hooks bestätigten am echten Input den vierten Pool und den darauffolgenden Bottleneck-Block. Die Attention erhält exakt dessen Current- und History-Features. Zentraler Radius 1 auf 4×128 bedeutet 9 räumliche Kandidaten und einen No-Match-Token. Die bestehenden Stride-8-Modelle vergleichen mit Radius 2 auf 8×256 und 25 räumlichen Kandidaten plus No-Match. Die maximale Distanz der Kandidatenzentren beträgt in beiden Fällen 16 Eingabepixel je Achse.

| Arm | Modell | Tensorformen mit Batch 2 | Parameter | Peak CUDA allokiert / reserviert | Ergebnis |
|---|---|---|---:|---:|---|
| A tief | `salsanext_temporal_delta_stride16` | Delta `[2,256,4,128]`, native Logits `[2,2,4,128]`, final `[2,2,64,2048]` | 5.723.618 | 9,34 / 9,41 GiB | MOS-Loss 1,26336, ein Optimizer-Update, strikt wieder geladen |
| B tief | `salsanext_temporal_delta_decoder_current_skips_stride16` | Delta `[2,256,4,128]`, UpBlocks `[2,128,8,256]`, `[2,128,16,512]`, `[2,64,32,1024]`, `[2,32,64,2048]`, final `[2,2,64,2048]` | 7.075.906 | 7,66 / 7,75 GiB | MOS-Loss 1,44397, ein Optimizer-Update, strikt wieder geladen |
| C tief | `salsanext_temporal_delta_decoder_temporal_skip_stride16` | Delta und UpBlocks wie B. Zusätzliches Skip-Delta `[2,64,16,512]` an Stufe 2 | 7.200.258 | 8,62 / 8,70 GiB | MOS-Loss 1,45311, ein Optimizer-Update, strikt wieder geladen |

Die drei Prüfungen liefen mit je einem echten Batch im regulären Trainer. Loss und Gradienten am zentralen Vergleich und MOS-Kopf waren endlich. Der C-Skip erhielt zusätzliche endliche Gradienten. Alle MOS-Köpfe änderten ihre Gewichte. Die Speicherwerte sind die mit PyTorch gemessenen Spitzen dieses Batches. Batchgröße 2, Gradientenakkumulation 1 und FP32 passen auf der getesteten RTX 4070 Ti.

Die Hooks für C bestätigen, dass der reine Skip-Donor die Stufe auf 16×512 mit Radius 4 und den finalen MOS-Ausgang beeinflusst. Das zentrale Delta und die drei Current-only-Skips sind in dieser Intervention bitgleich. Maskierte und fremde History erreichen beide Vergleiche. Der zweite UpBlock erhält den kombinierten Skip. Die übrigen Stufen erhalten Current-Features auf 8×256, 32×1024 und 64×2048. [Prüfprotokoll mit Shapes, Gradienten, Referenzen und SHA-256](verification.json)

## Vergleichsprotokoll

Die YAMLs wurden aus den archivierten 50-Epochen-Konfigurationen der jeweiligen Arme abgeleitet und gegen die effektiven Konfigurationen geprüft. Seed 42, Offset 8, vollständiger Offset-8-Trainingssplit mit 19.050 Frames, Batch 2, FP32, Label-Mapping, LMNet-Augmentation, Normalisierung, Loss, Klassengewichte, Optimierer, Lernratenplan und Validierung entsprechen den Referenzen. Der erste augmentierte Trainingsbatch stimmt je Armpaar bitgleich überein. Alle drei produktiven YAMLs verwenden die archivierten 123 Monitorframes und dieselben Donoren. Messpunkte sind Update 0, Update 300 und jedes Epochenende.

Die ersten 95.250 LR-Werte vor und nach jedem Update stimmen für alle drei Arme exakt mit den archivierten Logs überein. Der LMNet-Scheduler führt 9.525 Warmup-Updates und insgesamt 9.525 Updates je Epoche aus. Die Lernrate beim ersten Update beträgt 0,0000010498687664. Nach dem zehnten Epochenende steht sie bei 0,00913517247482. Die Smoke-Tests begrenzen den Loader auf einen Batch. Der LR-Abgleich verwendete separat die volle Loaderlänge und das produktive Zehn-Epochen-Rezept.

Der geteilte Encoder sieht weiterhin vier Scans je Batch. Die Decoder sehen je zwei Currents. Die tiefen Modelle ergänzen Encoderblöcke und je nach Variante einen UpBlock. Die ersten drei Encoderstufen wurden je Stride-8/16-Armpaar identisch initialisiert. Die zusätzlichen Encoderblöcke verbrauchen RNG-Ziehungen vor der Initialisierung der zentralen Attention. Unter den drei tiefen Modellen sind 215 Encoder- und Attention-State-Tensoren identisch. B und C teilen 329 bitgleiche State-Tensoren einschließlich der Decodergewichte und BatchNorm-Buffer. C initialisiert seine Zusatzschicht in einem separaten RNG-Kontext.

Alle drei Stride-8-Referenzcheckpoints aus Epoche 10 liegen vor. Sie wurden strikt als die bisherigen Klassen geladen und enthalten jeweils 95.250 Updates. Ihre genauen Pfade und Prüfsummen stehen im Prüfprotokoll. [Referenzcheckpoints und Lernraten](verification.json)

Die acht bestehenden History-Ablationstests sind bestanden. Die 144 archivierten Pilotfälle von A reproduzieren ihre Logits bitgleich. Der separate Vergleichspfad wurde mit vier Frames und allen sechs Modelltypen geprüft. Die tiefen Modelle nutzten dafür die Ein-Update-Smoke-Checkpoints. [Rückwärtskompatibilität](legacy_compatibility/verification.json) · [Test des separaten Vergleichs](separate_evaluation_smoke.json)

## Launcher und separate Auswertung

Der lokale Launcher führt die Modelle in der Reihenfolge A, B, C über den regulären Trainer aus. Er verwendet eine eigene Sitzung und sperrt die Kette gegen einen doppelten Start. Der Fehlertest simulierte den Abbruch von B und bestätigte die Wiederverwendung von A beim nächsten Aufruf. Ein zuvor vollständig abgeschlossener Arm wird anhand seines Trainerabschlusses und seines strikt ladbaren Epoche-10-Checkpoints geprüft.

- Status der Kette und Pfade je Arm stehen in `experiments/temporal_delta_stride16/ten_epochs_seed42/summary.json`.
- Das Log der Kette steht im selben Ordner als `chain.log`. Pro Versuch gibt es ein separates `train.log` und einen `training/`-Ordner.
- Die regulären Checkpoints liegen pro Lauf unter `checkpoints/`. Der Epoche-10-Checkpoint heißt `<vollständiger Modellname>_epoch_010.pt`. Die Namen und SHA-256 stehen auch in der Zusammenfassung.

Der spätere Vergleich ist ein eigener Vorgang. Er nutzt die sechs Checkpoints der gewählten Epoche, die eingefrorenen 4.063 Currents und Donoren, die drei regulären History-Bedingungen und den isolierten Skip-Tausch für beide C-Varianten. Die CSVs enthalten Frame-, Block- und Gesamtmetriken, History-Differenzen und gepaarte Unterschiede Stride 16 minus Stride 8.

```sh
/home/devuser/conda/bin/python -u tools/evaluate_temporal_delta_stride16.py \
  --epoch 10 --output experiments/temporal_delta_stride16/comparison_epoch10
```

Epoche 8 und 9 lassen sich über denselben Auswertungspfad mit jeweils einem eigenen Ausgabeordner untersuchen.
