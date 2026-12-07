# History-Nutzung im 64×2048-Volltraining

Finaler Checkpoint `epoch_005.pt`, Epoche 5, SHA-256 `36f7ced94126b0616c9d0cb5e3f2ed9f6e37da61435cb7f0709911f7785325d1`.

Erster positiver Messpunkt bei 300 Updates.
Der Vorsprung bleibt an allen folgenden Messpunkten positiv. Am Ende von Epoche 5 beträgt korrekt minus fremd +26.4160 Prozentpunkte im festen Ausschnitt, ΔTP +13,378, ΔFP -1,532,747.

Auf der gesamten auswertbaren Sequenz 08 beträgt korrekt minus fremd +27.2440 Prozentpunkte, ΔTP +265,866, ΔFP -52,699,662. Korrekt minus maskiert ergibt +17.5302 Prozentpunkte.

| Messpunkt | Updates | IoU korrekt | Korrekt − fremd, pp | ΔTP | ΔFP | Korrekt − maskiert, pp |
|---|---:|---:|---:|---:|---:|---:|
| initial · Epoche 0 | 0 | 0.0000 % | +0.0000 | 0 | 0 | +0.0000 |
| update_300 · Epoche 1 | 300 | 1.2276 % | +1.2276 | 3387 | 56871 | +1.2276 |
| epoch_end · Epoche 1 | 9525 | 16.3706 % | +15.6141 | 8752 | -761577 | +16.2582 |
| epoch_end · Epoche 2 | 19050 | 21.6672 % | +21.3688 | 14455 | -1615521 | +21.4392 |
| epoch_end · Epoche 3 | 28575 | 25.6346 % | +24.6307 | 8688 | -1529811 | +20.0127 |
| epoch_end · Epoche 4 | 38100 | 21.2640 % | +20.3215 | 8063 | -2302973 | +13.8802 |
| epoch_end · Epoche 5 | 47625 | 27.4364 % | +26.4160 | 13378 | -1532747 | +20.0210 |

## Gesamte Sequenz 08

| History | Frames | TP / FP / FN | IoU | Precision | Recall | AP |
|---|---:|---:|---:|---:|---:|---:|
| full | 4063 | 919,136 / 1,582,060 / 733,837 | 28.4120 % | 36.7479 % | 55.6050 % | 46.5727 % |
| mask_history | 4063 | 510,838 / 3,041,457 / 1,142,135 | 10.8818 % | 14.3805 % | 30.9042 % | 19.4351 % |
| alternate_history | 4063 | 653,270 / 54,281,722 / 999,703 | 1.1679 % | 1.1892 % | 39.5209 % | 1.2525 % |

Die Vorsprünge gelten für die feste Schwelle und das eingefrorene Paarprotokoll. Ein isolierter Auflösungsvergleich benötigt einen gleich trainierten 64×512-Lauf.

[Lernkurven](history_validation/curves.png) · [Messwerte](history_validation/metrics.csv) · [Feste Frames](history_validation/fixed_monitor.json) · [Gesamtauswertung](history_validation/final_metrics.csv)
