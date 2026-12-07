# Integration des direkten zeitlichen Delta-Zweigs

## Prüfungen

| Prüfung | Beobachtung |
|---|---|
| FP32-Parität bei 64×512 | Seed-42-Pilot C-8×64 strikt mit identischen State-Dict-Schlüsseln geladen. In 144 Frame-Bedingungen waren native und hochskalierte Logits bitgleich mit dem Export. Maximale absolute Abweichung jeweils 0 bei Referenztoleranz 10⁻⁶. Alle Punktzähler stimmen überein. |
| Rückwärtskompatibilität | Die alte YAML aus Job 8228 erzeugt `SalsaNextTemporalE2E`. Der zugehörige Checkpoint lud strikt und lieferte auf 08/000212 endliche Logits der Form `[1,2,64,2048]`. Acht bestehende Ablationstests bestanden. |
| Echter Trainingsschritt bei 64×2048 | Ein Batch mit zwei Beispielen ergibt einen Optimizer-Schritt. Native Tensoren `delta=[2,256,8,256]`, `logits=[2,2,8,256]`, final `[2,2,64,2048]`. Loss 1,191401. Gradient-RMS an Query, Change und Kopf 2,47·10⁻⁵, 3,27·10⁻⁴ und 9,40·10⁻⁴. Kopfgewichte änderten sich. |
| Validierung bei 64×2048 | Der Trainer wertete vier reale Currents mit korrekter, fremder und maskierter History aus. Checkpoint-Reload mit direkter Rückprojektion und Maskierung lief auch im Benchmark. Die abschließende History-Auswertung mit Bericht und Lernkurve wurde separat auf einem Vier-Frame-Ausschnitt geprüft. |

[Prüfprotokoll und Checkpoint-SHA-256](verification.json) · [Punktzähler je Pilotfall](pilot_parity.csv) · [Training und Gradienten](smoke_batch2_final.log) · [Benchmark](benchmark_smoke.log)

## Produktiver Lauf

Referenz für den Trainingsablauf ist die Legacy-Konfiguration von Job 8228. Beibehalten sind LMNet-Projektion, Papiernormalisierung, Range View 64×2048, das Offset-8-Paar, der vollständige reguläre Trainingssplit, gewichteter pixelweiser CE + Lovász und SGD mit LMNet-Warmup. Die Online-Projektion verwendet eine gemeinsame Spiegelung und Translation für ausgerichtete History und Current. Punktlöschung am Current wird auf dessen Labels angewandt. Die Masken entstehen danach aus den jeweils transformierten Punktwolken. Eine Prüfung mit fest vorgegebener Geometrie bestätigt diese Zuordnung.

Der Pilot nutzte 64×512, wenige Trainingsclips, Batch 4, 300 Updates und keine räumliche Augmentation. Der produktive Run verwendet Seed 42 aus frischer Initialisierung, fünf Epochen und Warmup über **eine Epoche in Optimizer-Updates**. Er trainiert auf **19.050** regulären Beispielen mit verfügbarem Offset-8-Scan. Die jeweils ersten acht Currents der zehn Trainingssequenzen bilden die 80 ausgeschlossenen Starts. Sequenz 08 wird ausschließlich zur Validierung verwendet. Ihre ersten acht Frames entfallen im History-Protokoll, sodass 4.063 auswertbare Frames bleiben.

Die FP32-Versuche mit Batch 8 und 4 überschritten den lokal verfügbaren CUDA-Speicher. Der produktive Run verwendet auf einer GPU **Batch 2 ohne Gradientenakkumulation**. Geplant sind 9.525 Optimizer-Updates pro Epoche, 9.525 Warmup-Updates und insgesamt 47.625 Updates. Die initiale Lernrate des SGD-Plans stammt aus der regulären YAML. BatchNorm und Loss arbeiten mit der lokalen Batchgröße. BatchNorm sieht vier Scans je Forward, im 8228-Layout waren es 16 pro GPU. [OOM mit Batch 8](smoke_8.log) · [OOM mit Batch 4](smoke_4.log)

Radius 2 bedeutet bei beiden Rastergrößen maximal 16 Eingabepixel Distanz je Achse. Die horizontale Reichweite fällt von 11,25° bei 64×512 auf 2,8125° bei 64×2048. Die volle Auflösung ergibt ein natives Raster von 8×256. Der eingefrorene Gamma-Schlüssel dient der strikten Checkpoint-Kompatibilität. Der Kopf liest direkt das Delta und erhält keine Current-Skips.

## History-Messung

Der reguläre Forward des neuen Modells läuft in allen drei Bedingungen. Der alte Feature-Probe-Pfad ruft intern den alten Decoder auf und bleibt für diese Messung deaktiviert. Der feste Ausschnitt umfasst **123 Frames** über 41 Zeitblöcke, davon 95 mit und 28 ohne bewegte Ground Truth. Auswahl und Donoren werden vor dem ersten Trainings-Forward im Laufverzeichnis gespeichert. Vier zusätzliche feste Diagnoseframes liefern native Logits. Die Messpunkte liegen bei Update 0, Update 300 und am Ende jeder Epoche. Die Auswertung nutzt Eval-Modus, prüft Modell-Buffer und erhält die RNG-Zustände. Alle fünf Epochen erhalten einen Checkpoint. Der Abschluss wertet Epoche 5 strikt geladen auf Sequenz 08 aus.
