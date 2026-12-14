# Range-Residuals und History auf Sequenz 08

**Test 1.** Ein zuordenbares Residual fehlt bei **39,98 %** der bewegten und **58,10 %** der statischen sichtbaren Pixel. Davon entfallen 519.325 bewegte und 216.204.920 statische Pixel auf Ursache 3.

**Test 2.** Korrekte gegenüber maskierter History, jeweils ΔRecall und ΔFPR in Prozentpunkten. **A** insgesamt 29,31 / -0,22 pp, ohne zuordenbares Residual 20,57 / -0,33 pp. **C** insgesamt 21,24 / -0,02 pp, ohne zuordenbares Residual 16,63 / -0,00 pp.

**Test 3.** Die nachstehenden Endpunkte vergleichen Abstand 1 mit der Gruppe ohne gültigen Nachbarn bis 16 Pixel für alle fehlenden Vergleiche. Bei **A** beträgt ΔRecall 28,26 gegenüber 1,45 pp, ΔFPR -0,82 gegenüber -0,01 pp. Bei **C** beträgt ΔRecall 24,76 gegenüber -0,25 pp, ΔFPR 0,04 gegenüber -0,00 pp.

**Einschränkung.** Laufstatus `VALIDATION_ISSUES`. Details zum Checkpoint- und Benchmark-Abgleich stehen im Validierungsbericht.

## Aufbau und Nenner

SemanticKITTI 08, 000008–004070, LMNet 64×2048 und Offset 8. A verwendet den direkten Delta-Kopf, C den Decoder mit zeitlichem Skip. Beide Modelle stammen aus Epoche 50. Die Modelle erhalten ihre archivierten Eingaben. Die History-Intervention nullt ausschließlich die normalisierten History-Features und deren Belegung.

Das Residual vergleicht metrische Entfernungen des Current und der ego-kompensierten History am gleichen Pixel. Der MF-MOS-Pfad filtert beide Rohpunktwolken vor der Pixelbelegung auf 2 < Range < 50 m. Die Modellprojektion verarbeitet die volle positive Range. Der Quotient abs(r_current − r_history) / max(r_current, 1e-6) geht ohne visuelles Clipping ein. Ein zuordenbares Residual erfordert zwei gefilterte Messungen und denselben Current-Gewinner. Abweichende History-Gewinner werden getrennt gezählt. Der Wert null ist bei einem gültigen Vergleich gering. Ungültige Nullfüllung zählt als fehlend.

Die festen Grenzen aus dem Pilot sind 0.004103800747543573 (gering, inklusive) und 0.21650098264217377 (hoch, inklusive). Der mittlere Bereich liegt strikt dazwischen. Die Hauptanalyse zählt jedes sichtbare, gültig gelabelte Current-Pixel einmal. Ausgeschlossen sind 148.502.847 leere und 9.205.100 ignorierte Pixel. Gepoolte Raten verwenden gepoolte Zähler. Die separate Benchmark-Kontrolle projiziert direkt auf gültige Originalpunkte zurück.

## Test 1 · Residualabdeckung

| Gruppe | Moving | Anteil Moving | Static | Anteil Static |
|---|---:|---:|---:|---:|
| Gesamt | 1.344.453 | 100,00 % | 373.493.136 | 100,00 % |
| Gering | 59.582 | 4,43 % | 37.154.135 | 9,95 % |
| Mittel | 276.348 | 20,55 % | 104.623.769 | 28,01 % |
| Hoch | 471.013 | 35,03 % | 14.698.219 | 3,94 % |
| Fehlend | 537.510 | 39,98 % | 217.017.013 | 58,10 % |

| Ursache | Moving | Anteil an fehlenden Moving | Static | Anteil an fehlenden Static |
|---|---:|---:|---:|---:|
| Current gefiltert | 522 | 0,10 % | 135.471 | 0,06 % |
| Anderer Current-Gewinner | 3 | 0,00 % | 375 | 0,00 % |
| History ungefiltert leer | 519.325 | 96,62 % | 216.204.920 | 99,63 % |
| History gefiltert | 17.660 | 3,29 % | 676.247 | 0,31 % |
| Sonstiges | 0 | 0,00 % | 0 | 0,00 % |

Bei 40 bewegten und 35.740 statischen sichtbaren Pixeln unterscheiden sich die History-Gewinner der beiden Projektionen bei beidseitiger History-Belegung. Davon haben 40 beziehungsweise 35.740 ein zuordenbares Residual. Die disjunkten Ursachen stehen in Prioritätsreihenfolge. Überlappende Merkmale stehen separat in der CSV. Ungeklärt bleiben 0 Pixel. Die CSV zählt bei diesen Fällen zusätzlich, ob beide gefilterten Messungen vorliegen und ob eine gefilterte History ohne Rohbelegung vorliegt.

![Residualabdeckung und Ursachen](figures/test1_residualabdeckung.png)

## Test 2 · History-Wechsel und Hypothesen

| Modell | Residualgruppe | N Moving | FN→TP | TP→FN | ΔRecall [pp] | N Static | TN→FP | FP→TN | ΔFPR [pp] |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | gesamt | 1.344.453 | 428.589 | 34.492 | 29,31 | 373.493.136 | 214.515 | 1.044.791 | -0,22 |
| A | gering | 59.582 | 4.034 | 1.107 | 4,91 | 37.154.135 | 34.553 | 22.412 | 0,03 |
| A | mittel | 276.348 | 61.516 | 7.171 | 19,67 | 104.623.769 | 69.197 | 101.447 | -0,03 |
| A | hoch | 471.013 | 232.599 | 6.337 | 48,04 | 14.698.219 | 24.028 | 124.680 | -0,68 |
| A | fehlend | 537.510 | 130.440 | 19.877 | 20,57 | 217.017.013 | 86.737 | 796.252 | -0,33 |
| A | history_ungefiltert_leer | 519.325 | 123.846 | 19.673 | 20,06 | 216.204.920 | 84.408 | 795.502 | -0,33 |
| C | gesamt | 1.344.453 | 328.483 | 42.881 | 21,24 | 373.493.136 | 95.068 | 162.652 | -0,02 |
| C | gering | 59.582 | 2.178 | 10.743 | -14,38 | 37.154.135 | 12.889 | 59.742 | -0,13 |
| C | mittel | 276.348 | 41.854 | 18.367 | 8,50 | 104.623.769 | 24.408 | 43.010 | -0,02 |
| C | hoch | 471.013 | 184.529 | 3.240 | 38,49 | 14.698.219 | 13.564 | 6.206 | 0,05 |
| C | fehlend | 537.510 | 99.922 | 10.531 | 16,63 | 217.017.013 | 44.207 | 53.694 | -0,00 |
| C | history_ungefiltert_leer | 519.325 | 95.132 | 10.007 | 16,39 | 216.204.920 | 42.288 | 51.602 | -0,00 |

![Recall und FPR für beide Bedingungen](figures/test2_history_wechsel.png)

| Modell | History | TP | FP | FN | Moving IoU | Precision | Recall | FPR Static |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| A | korrekt | 852.700 | 389.089 | 491.753 | 49,19 % | 68,67 % | 63,42 % | 0,10 % |
| A | maskiert | 458.603 | 1.219.365 | 885.850 | 17,89 % | 27,33 % | 34,11 % | 0,33 % |
| C | korrekt | 646.201 | 170.686 | 698.252 | 42,65 % | 79,11 % | 48,06 % | 0,05 % |
| C | maskiert | 360.599 | 238.270 | 983.854 | 22,78 % | 60,21 % | 26,82 % | 0,06 % |

### Modell A

- **H1.** ΔRecall bei schwachem Residual ist positiv (4,91 pp). 4.034 Verbesserungen stehen 1.107 Verschlechterungen gegenüber.
- **H2.** Bei hohem Residual verschwinden 124.680 Fehlalarme. 24.028 kommen hinzu. ΔFPR beträgt -0,68 pp.
- **H3.** Mit korrekter History bleiben 76.061 von 471.013 bewegten Pixeln mit hohem Residual unerkannt. 69.724 bleiben FN und 6.337 wechseln von TP zu FN. 394.952 werden mit korrekter History erkannt.
- **H4.** Bei geringem Residual entstehen 34.553 neue Fehlalarme (0,093 % aller statischen Pixel der Gruppe). 22.412 Fehlalarme verschwinden.
- **H5.** ΔRecall ohne Vergleich beträgt 20,57 pp. In Ursache 3 sind es 20,06 pp. 130.440 von 428.589 FN→TP-Wechseln insgesamt (30,43 %) liegen ohne Vergleich.
- **H6.** Bei Ursache 3 liegt die Rate neuer Fehlalarme bei 0,039 % von 216.204.920 statischen Pixeln. Bei gültigen Vergleichen sind es 0,082 % von 156.476.123. ΔFPR beträgt -0,329 pp beziehungsweise -0,077 pp.

### Modell C

- **H1.** ΔRecall bei schwachem Residual ist nicht positiv (-14,38 pp). 2.178 Verbesserungen stehen 10.743 Verschlechterungen gegenüber.
- **H2.** Bei hohem Residual verschwinden 6.206 Fehlalarme. 13.564 kommen hinzu. ΔFPR beträgt 0,05 pp.
- **H3.** Mit korrekter History bleiben 165.461 von 471.013 bewegten Pixeln mit hohem Residual unerkannt. 162.221 bleiben FN und 3.240 wechseln von TP zu FN. 305.552 werden mit korrekter History erkannt.
- **H4.** Bei geringem Residual entstehen 12.889 neue Fehlalarme (0,035 % aller statischen Pixel der Gruppe). 59.742 Fehlalarme verschwinden.
- **H5.** ΔRecall ohne Vergleich beträgt 16,63 pp. In Ursache 3 sind es 16,39 pp. 99.922 von 328.483 FN→TP-Wechseln insgesamt (30,42 %) liegen ohne Vergleich.
- **H6.** Bei Ursache 3 liegt die Rate neuer Fehlalarme bei 0,020 % von 216.204.920 statischen Pixeln. Bei gültigen Vergleichen sind es 0,033 % von 156.476.123. ΔFPR beträgt -0,004 pp beziehungsweise -0,037 pp.

## Test 3 · Abstand zum nächsten starken Residual

Die Nachbarsuche nutzt ausschließlich die Residualgeometrie. Azimut ist zyklisch. Vertikal endet das Fenster am Bildrand. Die Distanz ist das Maximum aus zyklischem horizontalem und vertikalem Abstand. Jedes Zielpixel zählt in genau eine Distanzgruppe. Ursache 3 ist eine Teilmenge und wird separat ausgewiesen. Kumulative Anteile überlappen.

![Räumliche Nachbarschaft und Nettoeffekte](figures/test3_nachbarschaft.png)

![Kumulative Abdeckung](figures/test3_kumulative_abdeckung.png)

Reihenfolge der Werte in den folgenden Listen: 1, 2, 3–4, 5–8, 9–16 Pixel, nur gültiger Nachbar bis 16 Pixel, kein gültiger Nachbar bis 16 Pixel.

### Alle ohne zuordenbares Residual

N Moving: 205.580 / 76.797 / 87.122 / 81.516 / 60.733 / 21.707 / 4.055.
N Static: 14.019.274 / 11.386.997 / 18.699.915 / 29.067.538 / 46.964.541 / 90.382.051 / 6.496.697.

- **A** · ΔRecall 28,26 / 19,72 / 17,82 / 14,37 / 10,66 / 16,38 / 1,45 pp. ΔFPR -0,82 / -0,60 / -0,51 / -0,48 / -0,33 / -0,15 / -0,01 pp. Rate neuer FP 0,14 / 0,11 / 0,09 / 0,06 / 0,03 / 0,01 / 0,00 %. Bei Abstand 1 liegt der Recall-Effekt höher und die Rate neuer FP höher als in der Gruppe ohne gültigen Nachbarn. Über die fünf Distanzbänder mit starkem Nachbarn verläuft ΔRecall monoton fallend.
- **C** · ΔRecall 24,76 / 17,30 / 15,49 / 10,62 / 3,35 / 4,74 / -0,25 pp. ΔFPR 0,04 / 0,02 / -0,01 / -0,02 / -0,01 / -0,01 / -0,00 pp. Rate neuer FP 0,08 / 0,06 / 0,05 / 0,03 / 0,01 / 0,00 / 0,00 %. Bei Abstand 1 liegt der Recall-Effekt höher und die Rate neuer FP höher als in der Gruppe ohne gültigen Nachbarn. Über die fünf Distanzbänder mit starkem Nachbarn verläuft ΔRecall monoton fallend.

### Ursache 3 · Ungefilterte History im Pixel leer

N Moving: 199.947 / 73.422 / 83.591 / 79.918 / 59.226 / 19.166 / 4.055.
N Static: 13.861.394 / 11.262.781 / 18.534.715 / 28.891.099 / 46.853.379 / 90.305.874 / 6.495.678.

- **A** · ΔRecall 28,11 / 19,10 / 17,38 / 14,15 / 9,97 / 11,23 / 1,45 pp. ΔFPR -0,83 / -0,61 / -0,52 / -0,48 / -0,33 / -0,15 / -0,01 pp. Rate neuer FP 0,14 / 0,11 / 0,09 / 0,06 / 0,03 / 0,01 / 0,00 %. Bei Abstand 1 liegt der Recall-Effekt höher und die Rate neuer FP höher als in der Gruppe ohne gültigen Nachbarn. Über die fünf Distanzbänder mit starkem Nachbarn verläuft ΔRecall monoton fallend.
- **C** · ΔRecall 24,66 / 16,88 / 15,02 / 10,46 / 3,00 / 3,91 / -0,25 pp. ΔFPR 0,04 / 0,01 / -0,01 / -0,02 / -0,01 / -0,01 / -0,00 pp. Rate neuer FP 0,08 / 0,06 / 0,04 / 0,03 / 0,01 / 0,00 / 0,00 %. Bei Abstand 1 liegt der Recall-Effekt höher und die Rate neuer FP höher als in der Gruppe ohne gültigen Nachbarn. Über die fünf Distanzbänder mit starkem Nachbarn verläuft ΔRecall monoton fallend.

## Einordnung und nächster Prüfschritt

Ein starkes Nachbarresidual kann zu einem anderen Objekt gehören. Die Pixelradien beschreiben geometrische Fenster im Rangeview. Aus ihnen lässt sich der intern genutzte Mechanismus der Cross-Attention nicht ableiten. Fehlende History-Belegung ist ein Messbefund. Verdeckung oder veränderte Abtastung wären mögliche Erklärungen.

Diese Inferenzanalyse vergleicht vorhandene Modelle und eine History-Maskierung, die die Verteilung der Eingaben ändern kann. Ein trainierter Residualpfad ist nötig, um seinen Zusatznutzen oder einen Fusionsgewinn zu messen. Test 4 müsste Objektklassen, Instanzen, Größen und Entfernungen trennen. Test 5 müsste zeitliche Stabilität und die Dominanz einzelner Clips einschließlich der Pilotclips prüfen.

Eine vertiefte Untersuchung fehlender Vergleiche ist naheliegend. A gewinnt bei Ursache 3 123.846 bewegte Pixel und verliert 19.673. In derselben Gruppe entstehen 84.408 Fehlalarme und 795.502 verschwinden. C gewinnt bei Ursache 3 95.132 bewegte Pixel und verliert 10.007. In derselben Gruppe entstehen 42.288 Fehlalarme und 51.602 verschwinden.

[Validierung](validation_report.md) · [Test 1](residual_coverage.csv) · [Test 2](history_transitions.csv) · [Test 3](neighborhood_effects.csv) · [Kumulative Nachbarschaft](neighborhood_coverage.csv)
