# Validierung · Test 6

Status **COMPLETED**.

- Reproduktion (000008–004070): **4063 / 4.063** eindeutige Currents.
- Gemeinsamer Vergleich (000040–004070): **4031 / 4.031** eindeutige Currents.
- Scan-/Pose-/Kalibrierprotokoll und Offset-8-Paarung mit dem archivierten Frame-Manifest abgeglichen.
- Offset-8-Gruppen, Ursachen und überlappende Merkmale je Frame gegen Test 1 geprüft. Bei vollständiger Sequenz stimmen auch sämtliche gepoolten Test-1-Zähler exakt.
- Synthetische Prüfungen für Offsetformeln, History-IDs, Tie-Break, Ego-Pose, 2–50-m-Grenzen, gültige Null, fehlende Null, einzelne gültige Kanäle und gemischte Residualwerte bestanden.
- Probe auf 001644 und 002530 gegen vorhandene NumPy-Residualfunktion und archivierte Pixelwerte.
- Pro Frame sind die GT-Gruppen disjunkt und vollständig. Die Ursachen summieren sich zur fehlenden Gruppe. Kanalzahlen und Präfixe erfüllen die Gültigkeits- und Monotonieinvarianten. Alle M8-Teilmengen und gepaarten Marginalsummen wurden geprüft.

| GT | Offset-8-Anker | Soll | Ist | Differenz |
|---|---|---:|---:|---:|
| Static | gesamt | 373.493.136 | 373.493.136 | 0 |
| Static | gering | 37.154.135 | 37.154.135 | 0 |
| Static | mittel | 104.623.769 | 104.623.769 | 0 |
| Static | hoch | 14.698.219 | 14.698.219 | 0 |
| Static | fehlend | 217.017.013 | 217.017.013 | 0 |
| Static | history_ungefiltert_leer | 216.204.920 | 216.204.920 | 0 |
| Moving | gesamt | 1.344.453 | 1.344.453 | 0 |
| Moving | gering | 59.582 | 59.582 | 0 |
| Moving | mittel | 276.348 | 276.348 | 0 |
| Moving | hoch | 471.013 | 471.013 | 0 |
| Moving | fehlend | 537.510 | 537.510 | 0 |
| Moving | history_ungefiltert_leer | 519.325 | 519.325 | 0 |

## Datenlücken und unterstützende Dateien

- reproduktion · 0 ausgeschlossene Frames. 148.502.847 leere und 9.205.100 ignorierte Current-Pixel.
- gemeinsam · 0 ausgeschlossene Frames. 147.466.703 leere und 9.057.678 ignorierte Current-Pixel.

Die Fenster, Quelldateien, Offsets, Detailkoordinaten und gegebenenfalls Gründe für Ausschlüsse sind im Frame-Manifest abgelegt. Das Laufmanifest enthält Code-Hashes und Softwareversionen. Die frameweisen Rohzähler stehen separat in `frame_counts.csv.gz`. `offset8_counts_json` enthält GT-Nenner, leere und ignorierte Pixel sowie Offset-8-Gruppen, Ursachen und Merkmale. `test6_counts_json` enthält die übrigen Einzeloffsets, Gruppen pro Stack, Präfixe, Kanalhistogramme, M8-Teilmengen und gepaarte 2×2-Zähler. Klassenreihenfolge ist Static, Moving. Bei 2×2-Tabellen lautet die Reihenfolge beide negativ, nur Alternative positiv, nur Referenz positiv und beide positiv.

[Laufmanifest](run_manifest.json) · [Frame-Manifest](frame_manifest.json) · [Offset-8-Validierung](offset8_validation.json)
