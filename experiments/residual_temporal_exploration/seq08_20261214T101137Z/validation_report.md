# Validierung der Fallanalyse

Sequenz 08, History-Offset 8. 35 Currents wurden geprüft.

- Die verfügbaren Checkpoints wurden mit den gespeicherten Konfigurationen strikt geladen. Die Inferenz lief im Eval-Modus ohne Gradienten.
- Auflösung, Reihenfolge, Offset, Frame-IDs, Raw-Range und Masken stimmen mit dem LMNet-Benchmark überein. Die Rekonstruktion der normalisierten Modellinputs war für Current und History bitgleich.
- Die MF-MOS-Ranges und beide expliziten Belegungsmasken stimmen mit der Residualfunktion und ihren Projektionsgewinnern überein. Die Residualwerte wurden auf den gültigen Pixeln numerisch geprüft.
- Maximale absolute Differenz zwischen den beiden Poseberechnungen **9.63e-14**.
- Die History-Ablation verändert historische Features und deren Belegung. Das geometrische Signal liegt in beiden Bedingungen identisch vor. Die Wahrscheinlichkeiten stammen aus derselben aktuellen Pixelzuordnung.

| Current | Modell | Maximale Logitdifferenz vor/nach Residualberechnung | Geänderte Pixelentscheidungen |
|---|---|---:|---:|
| 001644 | A | 0 | 0 |
| 001644 | C | 0 | 0 |
| 001644 | B | 0 | 0 |
| 001644 | Alt | 0 | 0 |
| 001963 | A | 0 | 0 |
| 001963 | C | 0 | 0 |
| 001963 | B | 0 | 0 |
| 001963 | Alt | 0 | 0 |
| 002005 | A | 0 | 0 |
| 002005 | C | 0 | 0 |
| 002005 | B | 0 | 0 |
| 002005 | Alt | 0 | 0 |
| 002530 | A | 0 | 0 |
| 002530 | C | 0 | 0 |
| 002530 | B | 0 | 0 |
| 002530 | Alt | 0 | 0 |
| 003246 | A | 0 | 0 |
| 003246 | C | 0 | 0 |
| 003246 | B | 0 | 0 |
| 003246 | Alt | 0 | 0 |

**1.119 von 1.140** Einzelzählern stimmen exakt mit den archivierten CSVs und den vorgegebenen Zahlen überein. 0 Differenzen liegen über der markierten Prüftoleranz von max(5 Punkten, 0,1 % des Referenzzählers).

Die vollständige Differenzliste steht in der CSV. Kleine Zählerabweichungen können bei der GPU-Inferenz an der Entscheidungsgrenze auftreten. Alle Abweichungen bleiben ausweisbar.

| Current | Modell | History | Zähler | Referenz | Ist | Differenz |
|---|---|---|---|---:|---:|---:|
| 001641 | C | full | fp_moving | 143 | 142 | -1 |
| 001641 | C | full | tn_static | 111309 | 111310 | +1 |
| 001646 | A | full | fp_moving | 1405 | 1404 | -1 |
| 001646 | A | full | tn_static | 106817 | 106818 | +1 |
| 001960 | A | full | fp_moving | 1438 | 1439 | +1 |
| 001960 | A | full | tn_static | 116291 | 116290 | -1 |
| 001962 | A | mask_history | fp_moving | 52 | 50 | -2 |
| 001962 | A | mask_history | tn_static | 117231 | 117233 | +2 |
| 001963 | A | full | fp_moving | 2255 | 2254 | -1 |
| 001963 | A | full | tn_static | 114610 | 114611 | +1 |
| 001963 | Alt | full | tp_moving | 650 | 649 | -1 |
| 001963 | Alt | full | fn_moving | 761 | 762 | +1 |
| 001965 | A | full | fp_moving | 1477 | 1478 | +1 |
| 001965 | A | full | tn_static | 115042 | 115041 | -1 |
| 002003 | A | mask_history | fp_moving | 1803 | 1806 | +3 |
| 002003 | A | mask_history | tn_static | 116682 | 116679 | -3 |
| 002527 | C | mask_history | fp_moving | 82 | 81 | -1 |
| 002527 | C | mask_history | tn_static | 122162 | 122163 | +1 |
| 003249 | A | mask_history | fp_moving | 978 | 977 | -1 |
| 003249 | A | mask_history | tn_static | 112682 | 112683 | +1 |
| 001963 | A | full | fp_moving | 2255 | 2254 | -1 |

[Punktzähler-Abgleich](reference_validation.csv) · [Prüfprotokoll](validation.json) · [Checkpoints](checkpoint_manifest.json) · [Frame- und Posezuordnung](scan_manifest.json)
