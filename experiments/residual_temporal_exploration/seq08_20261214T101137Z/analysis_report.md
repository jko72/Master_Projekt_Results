# Explorative Untersuchung von Range-Residuals und zeitlichem Scanvergleich

## 1. Ziel der Untersuchung

Die gezielt ausgewählten Fälle prüfen, wo das explizite geometrische Range-Residual und die Vorhersagen der gelernten Scanvergleiche unterschiedliche Hinweise auf Bewegung liefern.

## 2. Tatsächlicher Versuchsaufbau

35 ausgewählte Currents aus Sequenz 08 in 5 Clips. History-Offset 8, 64×2048, native LMNet-Inferenz ohne Augmentation. Modell A ist der direkte Delta-Kopf. Modell C ergänzt den Decoder um einen zeitlichen Skip. B und Alt dienen als Zusatzreferenzen, soweit verfügbar.

| Arm | Modell | Epoche |
|---|---|---:|
| A | salsanext_temporal_delta | 50 |
| C | salsanext_temporal_delta_decoder_temporal_skip | 50 |
| B | salsanext_temporal_delta_decoder_current_skips | 50 |
| Alt | salsanext_temporal_e2e | 57 |

Das MF-MOS-Residual ist der Betrag der metrischen Range-Differenz geteilt durch Current-Range. Beide Residual-Ranges werden auf 2 < Range < 50 m gefiltert, vor der Pixelbelegung. Die ungefilterte Modellprojektion bleibt für Inferenz und direkte Punktrückprojektion erhalten.

Die Quantile basieren auf 1.653.051 gemeinsam gültigen Residualpixeln. Der Nullanteil unter gültigen Werten beträgt 0,00 %, der Anteil ungültiger Vergleiche über das gesamte Raster 63,97 %. Die gemeinsame Grenze für geringe Residuals ist **≤ 0.004104** und für hohe Residuals **≥ 0.216501**.
Die Quantile wurden aus allen gemeinsam gültigen Pixeln berechnet. [Residualdefinition](residual_definition.md) · [Quantile und Nenner](residual_statistics.csv) · [Checkpointmanifest](checkpoint_manifest.json)

## 3. Validierung

**1.119 von 1.140** Punktzählern reproduzieren ihre Referenz exakt. Der Bericht weist alle verbleibenden Unterschiede aus. Pixelmetriken bewerten den sichtbaren Gewinner. Punktmetriken projizieren den Pixelentscheid auf alle gültigen Originalpunkte zurück. Bewegungs-IoU, Recall und Precision ohne Nenner sind n. d.
[Validierungsbericht](validation_report.md) · [Frame-/History-Zuordnung](scan_manifest.json)

## 4. Einzelanalyse der fünf Referenzfälle


### 001644 · History 001636

Sichtbare bewegte Ground Truth umfasst moving-car (5.470 Pixel), moving-bicyclist (130 Pixel).
Von 5.600 bewegten Pixeln haben 0 ein geringes, 18 ein mittleres und 2.717 ein hohes Residual. Bei 2.865 Pixeln fehlt ein zuordenbarer Vergleich.

| Modell | TP korrekt | TP maskiert | FP korrekt | FP maskiert | FN korrekt | Punkt-IoU |
|---|---:|---:|---:|---:|---:|---:|
| A | 6.657 | 168 | 2.182 | 20 | 21 | 75,14 % |
| C | 2.086 | 172 | 40 | 40 | 4.592 | 31,05 % |
| B | 172 | 172 | 32 | 34 | 6.506 | 2,56 % |
| Alt | 172 | 172 | 22 | 22 | 6.506 | 2,57 % |

**A, sichtbare Pixel.** Die korrekte History gewinnt 5.454 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 1 Fehlalarme und erzeugt 871. Von 883 FP liegen 758 im äußeren Bewegungsring und 515 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 127 geringe, 403 mittlere und 124 hohe Werte sowie 229 ohne zuordenbaren Vergleich. Bei 229 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 3.654, 5 und 127 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind vegetation (337), sidewalk (200), other-object (120).

**C, sichtbare Pixel.** Die korrekte History gewinnt 1.621 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 0 Fehlalarme und erzeugt 0. Von 23 FP liegen 6 im äußeren Bewegungsring und 5 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 7 geringe, 4 mittlere und 4 hohe Werte sowie 8 ohne zuordenbaren Vergleich. Bei 8 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 3.774, 1.972 und 0 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind road (14), car (9).

Das starke Bewegungsplus durch History muss hier zusammen mit der Residualabdeckung gelesen werden. Die H1-Zahl prüft genau den Bereich mit schwachem, gültigem Residual. Ein starkes Signal in Teilen der Fahrzeugkontur und fehlende Korrespondenz im Rest können im selben Objekt vorkommen.

[Geometrie](frame_001644/geometry.png) · [History-Effekt A](frame_001644/model_A_history_effect.png) · [A und C](frame_001644/model_comparison.png) · [H1 bis H4](frame_001644/residual_model_comparison.png) · [Lage der Ausschnitte](frame_001644/overview_rois.png) · [Sieben-Frame-Verlauf](frame_001644/clip_overview.png) · [B und Alt](frame_001644/optional_model_comparison.png) · [Detail 01](frame_001644/roi_01.png) · [Detail 02](frame_001644/roi_02.png) · [Detail 03](frame_001644/roi_03.png)

### 001963 · History 001955

Sichtbare bewegte Ground Truth umfasst moving-car (686 Pixel), moving-person (382 Pixel).
Von 1.068 bewegten Pixeln haben 49 ein geringes, 348 ein mittleres und 484 ein hohes Residual. Bei 187 Pixeln fehlt ein zuordenbarer Vergleich.

| Modell | TP korrekt | TP maskiert | FP korrekt | FP maskiert | FN korrekt | Punkt-IoU |
|---|---:|---:|---:|---:|---:|---:|
| A | 1.021 | 133 | 2.254 | 47 | 390 | 27,86 % |
| C | 1.257 | 373 | 253 | 288 | 154 | 75,54 % |
| B | 989 | 343 | 112 | 53 | 422 | 64,94 % |
| Alt | 649 | 649 | 59 | 59 | 762 | 44,15 % |

**A, sichtbare Pixel.** Die korrekte History gewinnt 686 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 3 Fehlalarme und erzeugt 1.647. Von 1.672 FP liegen 161 im äußeren Bewegungsring und 406 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 236 geringe, 659 mittlere und 195 hohe Werte sowie 582 ohne zuordenbaren Vergleich. Bei 579 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 2.843, 35 und 230 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind car (1.095), vegetation (261), other-object (78).

**C, sichtbare Pixel.** Die korrekte History gewinnt 692 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 97 Fehlalarme und erzeugt 43. Von 145 FP liegen 78 im äußeren Bewegungsring und 23 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 62 geringe, 58 mittlere und 19 hohe Werte sowie 6 ohne zuordenbaren Vergleich. Bei 6 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 1, 3.019, 9 und 17 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind other-object (83), building (27), pole (13).

Bei A liegen 1.511 sichtbare FP außerhalb des Zwei-Pixel-Rings. In der Fehlerkarte reicht die Aktivierung damit räumlich über den unmittelbaren Rand der bewegten Ground Truth hinaus.

[Geometrie](frame_001963/geometry.png) · [History-Effekt A](frame_001963/model_A_history_effect.png) · [A und C](frame_001963/model_comparison.png) · [H1 bis H4](frame_001963/residual_model_comparison.png) · [Lage der Ausschnitte](frame_001963/overview_rois.png) · [Sieben-Frame-Verlauf](frame_001963/clip_overview.png) · [B und Alt](frame_001963/optional_model_comparison.png) · [Detail 01](frame_001963/roi_01.png) · [Detail 02](frame_001963/roi_02.png) · [Detail 03](frame_001963/roi_03.png)

### 002005 · History 001997

Sichtbare bewegte Ground Truth umfasst moving-car (12 Pixel), moving-person (1.711 Pixel).
Von 1.723 bewegten Pixeln haben 1 ein geringes, 15 ein mittleres und 616 ein hohes Residual. Bei 1.091 Pixeln fehlt ein zuordenbarer Vergleich.

| Modell | TP korrekt | TP maskiert | FP korrekt | FP maskiert | FN korrekt | Punkt-IoU |
|---|---:|---:|---:|---:|---:|---:|
| A | 2.049 | 1.948 | 1.372 | 1.158 | 30 | 59,37 % |
| C | 0 | 0 | 0 | 0 | 2.079 | 0,00 % |
| B | 525 | 353 | 148 | 95 | 1.554 | 23,57 % |
| Alt | 2.052 | 2.052 | 641 | 641 | 27 | 75,44 % |

**A, sichtbare Pixel.** Die korrekte History gewinnt 91 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 27 Fehlalarme und erzeugt 192. Von 810 FP liegen 576 im äußeren Bewegungsring und 278 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 52 geringe, 181 mittlere und 38 hohe Werte sowie 539 ohne zuordenbaren Vergleich. Bei 539 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 6.019, 14 und 11 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind sidewalk (197), vegetation (146), building (134).

**C, sichtbare Pixel.** Die korrekte History gewinnt 0 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 0 Fehlalarme und erzeugt 0. Von 0 FP liegen 0 im äußeren Bewegungsring und 0 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 0 geringe, 0 mittlere und 0 hohe Werte sowie 0 ohne zuordenbaren Vergleich. Bei 0 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 6.057, 616 und 0 sichtbare Pixel.

A erkennt schon unter der Maskierung 1.948 Originalpunkte und gewinnt netto 101 durch passende History. C erreicht hier mit korrekter History 0 TP. Die stark residualhaltigen, von C übersehenen Pixel sind für H3 besonders relevant.

[Geometrie](frame_002005/geometry.png) · [History-Effekt A](frame_002005/model_A_history_effect.png) · [A und C](frame_002005/model_comparison.png) · [H1 bis H4](frame_002005/residual_model_comparison.png) · [Lage der Ausschnitte](frame_002005/overview_rois.png) · [Sieben-Frame-Verlauf](frame_002005/clip_overview.png) · [B und Alt](frame_002005/optional_model_comparison.png) · [Detail 01](frame_002005/roi_01.png) · [Detail 02](frame_002005/roi_02.png) · [Detail 03](frame_002005/roi_03.png)

### 002530 · History 002522

In der sichtbaren Ground Truth gibt es keine bewegten Pixel.

| Modell | TP korrekt | TP maskiert | FP korrekt | FP maskiert | FN korrekt | Punkt-IoU |
|---|---:|---:|---:|---:|---:|---:|
| A | 0 | 0 | 1.601 | 0 | 0 | 0,00 % |
| C | 0 | 0 | 28 | 0 | 0 | 0,00 % |
| B | 0 | 0 | 0 | 0 | 0 | n. d. |
| Alt | 0 | 0 | 0 | 0 | 0 | n. d. |

**A, sichtbare Pixel.** Die korrekte History gewinnt 0 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 0 Fehlalarme und erzeugt 1.380. Von 1.380 FP liegen 0 im äußeren Bewegungsring und 52 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 48 geringe, 224 mittlere und 26 hohe Werte sowie 1.082 ohne zuordenbaren Vergleich. Bei 1.082 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 2.460, 0 und 48 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind car (1.204), building (119), road (57).

**C, sichtbare Pixel.** Die korrekte History gewinnt 0 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 0 Fehlalarme und erzeugt 25. Von 25 FP liegen 0 im äußeren Bewegungsring und 0 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 2 geringe, 4 mittlere und 0 hohe Werte sowie 19 ohne zuordenbaren Vergleich. Bei 19 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 2.486, 0 und 2 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind car (25).

Bei 78,41 % der sichtbaren A-Fehlalarme fehlt in der ungefilterten History die Messung im selben Pixel. Debugkandidaten sind daher die Belegungslücken und ihre Nachbarschaft. Möglich sind Verdeckungen oder veränderte Abtastung. Die Ansichten weisen die Ursache der fehlenden Korrespondenz nicht eindeutig nach. C reagiert deutlich schwächer auf diese Situation. Aus dem Modellvergleich allein lässt sich die Ursache dieses Unterschieds nicht auf den Decoder oder den zeitlichen Skip zurückführen.

Über den Clip ergeben sich für A folgende FP-Zahlen auf Originalpunkten. 002527 → 622, 002528 → 1.082, 002529 → 1.229, 002530 → 1.601, 002531 → 920, 002532 → 0, 002533 → 0. Die FP-Flächen auf aufeinanderfolgenden Rangeviews überschneiden sich im Median zu 38,35 % (IoU im festen Azimut-/Elevationsraster). Das beschreibt räumliche Wiederkehr im Raster. Eine Zuordnung derselben Weltoberfläche über die Currents erfordert eine zusätzliche Registrierung.

Über den Clip ergeben sich für C folgende FP-Zahlen auf Originalpunkten. 002527 → 25, 002528 → 0, 002529 → 0, 002530 → 28, 002531 → 0, 002532 → 0, 002533 → 0. Die FP-Flächen auf aufeinanderfolgenden Rangeviews überschneiden sich im Median zu 0,00 % (IoU im festen Azimut-/Elevationsraster). Das beschreibt räumliche Wiederkehr im Raster. Eine Zuordnung derselben Weltoberfläche über die Currents erfordert eine zusätzliche Registrierung.

[Geometrie](frame_002530/geometry.png) · [History-Effekt A](frame_002530/model_A_history_effect.png) · [A und C](frame_002530/model_comparison.png) · [H1 bis H4](frame_002530/residual_model_comparison.png) · [Lage der Ausschnitte](frame_002530/overview_rois.png) · [Sieben-Frame-Verlauf](frame_002530/clip_overview.png) · [B und Alt](frame_002530/optional_model_comparison.png) · [Detail 01](frame_002530/roi_01.png) · [Detail 02](frame_002530/roi_02.png) · [Detail 03](frame_002530/roi_03.png)

### 003246 · History 003238

Sichtbare bewegte Ground Truth umfasst moving-car (2.745 Pixel), moving-person (1.470 Pixel).
Von 4.215 bewegten Pixeln haben 30 ein geringes, 694 ein mittleres und 1.157 ein hohes Residual. Bei 2.334 Pixeln fehlt ein zuordenbarer Vergleich.

| Modell | TP korrekt | TP maskiert | FP korrekt | FP maskiert | FN korrekt | Punkt-IoU |
|---|---:|---:|---:|---:|---:|---:|
| A | 16 | 1.504 | 5 | 773 | 4.816 | 0,33 % |
| C | 16 | 16 | 1 | 18 | 4.816 | 0,33 % |
| B | 16 | 15 | 1 | 31 | 4.816 | 0,33 % |
| Alt | 1.687 | 1.687 | 422 | 422 | 3.145 | 32,11 % |

**A, sichtbare Pixel.** Die korrekte History gewinnt 6 bewegte Pixel und verliert 1.294. Bei statischen Pixeln unterdrückt sie 372 Fehlalarme und erzeugt 5. Von 5 FP liegen 5 im äußeren Bewegungsring und 4 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 0 geringe, 5 mittlere und 0 hohe Werte sowie 0 ohne zuordenbaren Vergleich. Bei 0 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 3.218, 1.157 und 0 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind road (5).

**C, sichtbare Pixel.** Die korrekte History gewinnt 0 bewegte Pixel und verliert 0. Bei statischen Pixeln unterdrückt sie 15 Fehlalarme und erzeugt 1. Von 1 FP liegen 1 im äußeren Bewegungsring und 1 an aktuell messbaren Tiefensprüngen ≥ 2 m. Die Residualstrata teilen diese FP in 0 geringe, 1 mittlere und 0 hohe Werte sowie 0 ohne zuordenbaren Vergleich. Bei 0 FP fehlt selbst im ungefilterten Pixel eine History-Messung.
H1 bis H4 zählen hier 0, 3.218, 1.157 und 0 sichtbare Pixel.
Die häufigsten semantischen Ground-Truth-Klassen in diesen FP-Pixeln sind road (1).

A verliert durch korrekte History netto 1.488 erkannte bewegte Originalpunkte. Zugleich entfallen netto 768 Fehlalarme. Die H3-Karte markiert gültige starke Residuals innerhalb der unterdrückten Bewegungsbereiche. Das ist ein Kandidat für einen Zusatznutzen von R. Eine gemeinsame Entscheidung aus R und T wurde hier nicht getestet.

[Geometrie](frame_003246/geometry.png) · [History-Effekt A](frame_003246/model_A_history_effect.png) · [A und C](frame_003246/model_comparison.png) · [H1 bis H4](frame_003246/residual_model_comparison.png) · [Lage der Ausschnitte](frame_003246/overview_rois.png) · [Sieben-Frame-Verlauf](frame_003246/clip_overview.png) · [B und Alt](frame_003246/optional_model_comparison.png) · [Detail 01](frame_003246/roi_01.png) · [Detail 02](frame_003246/roi_02.png) · [Detail 03](frame_003246/roi_03.png)

## 5. Bewertung der Hypothesen

Die Zähler sind sichtbare Pixelereignisse über die ausgewählten Frames. Wiederholte Sichtungen in einem Clip liefern keine unabhängigen Fälle. H1 bis H4 verwenden den jeweiligen GT- und Residualbereich als Nenner. Die CSV enthält diese Nenner pro Modell und Frame.

### H1 · History gewinnt bewegte Pixel mit schwachem Residual

- **A · erste unterstützende Beobachtungen**. 42 von 483 zugehörigen Pixelereignissen in 6 Frames entsprechen der Suchkonstellation. Ergänzend 432 bewegte Pixel mit schwachem Residual bleiben mit History übersehen.
- **C · erste unterstützende Beobachtungen**. 78 von 483 zugehörigen Pixelereignissen in 7 Frames entsprechen der Suchkonstellation. Ergänzend 193 bewegte Pixel mit schwachem Residual bleiben mit History übersehen.

### H2 · Das Modell klassifiziert statische Pixel mit starkem Residual korrekt

- **A · erste unterstützende Beobachtungen**. 129.151 von 131.350 zugehörigen Pixelereignissen in 35 Frames entsprechen der Suchkonstellation. 1.035 der korrekten statischen Entscheidungen waren bei maskierter History FP. Ergänzend 2.199 statische Pixel mit starkem Residual werden trotzdem als bewegt klassifiziert.
- **C · erste unterstützende Beobachtungen**. 131.089 von 131.350 zugehörigen Pixelereignissen in 35 Frames entsprechen der Suchkonstellation. 10 der korrekten statischen Entscheidungen waren bei maskierter History FP. Ergänzend 261 statische Pixel mit starkem Residual werden trotzdem als bewegt klassifiziert.

### H3 · Starke Residuals liegen auch bei übersehener Bewegung vor

- **A · erste unterstützende Beobachtungen**. 9.535 von 31.830 zugehörigen Pixelereignissen in 28 Frames entsprechen der Suchkonstellation. Ergänzend 22.295 bewegte Pixel mit starkem Residual werden bereits erkannt.
- **C · erste unterstützende Beobachtungen**. 24.292 von 31.830 zugehörigen Pixelereignissen in 28 Frames entsprechen der Suchkonstellation. Ergänzend 7.538 bewegte Pixel mit starkem Residual werden bereits erkannt.

### H4 · History kann bei schwachem Residual statische Pixel fälschlich aktivieren

- **A · erste unterstützende Beobachtungen**. 2.313 von 412.157 zugehörigen Pixelereignissen in 28 Frames entsprechen der Suchkonstellation. Ergänzend 1.927 zusätzliche History-Fehlalarme liegen zugleich bei starkem Residual.
- **C · erste unterstützende Beobachtungen**. 284 von 412.157 zugehörigen Pixelereignissen in 12 Frames entsprechen der Suchkonstellation. Ergänzend 161 zusätzliche History-Fehlalarme liegen zugleich bei starkem Residual.

[Hypothesen und Nenner](hypothesis_counts.csv) · [Punkt- und Pixelmetriken](frame_metrics.csv)

## 6. Relevanz für R, T und S

H1 zeigt Fälle, in denen zur korrekt ausgerichteten History eine Bewegungsentscheidung hinzukommt, während das geometrische Residual am Pixel klein ist. H3 bezeichnet mögliche Ergänzungsbereiche für einen Residualpfad. H2 und H4 zeigen, warum die Gültigkeit und die räumliche Lage wichtig sind. Gemeinsame Fehlerquellen wie Verdeckungen oder Projektionskollisionen bleiben plausible Erklärungen. Die Fallauswertung misst die vorhandenen Signale. S und ein gemeinsamer R+T- oder S+R+T-Pfad sind in diesem Experiment ungetestet.

## 7. Anschließende quantitative Untersuchung

Für die vollständige Sequenz bieten sich getrennte Auswertungen nach gemeinsam gültigem Residual, fehlender History-Belegung, Randabstand, Rohreichweite und Kollisionsstatus an. Die Verteilung über Instanzen und Zeitblöcke kann zeigen, ob die beobachteten Fälle häufig sind. Für eine belastbare Fusionsaussage wären ein eigener Residualpfad und eine passende Current-only-Kontrolle zu vergleichen.

### Grenzen

Residualstärke misst geometrische Differenz, während MOS bewegte Punkte klassifiziert. Die History-Maskierung kann eine Verteilungsverschiebung auslösen. Alt ist ein bereits trainierter temporaler Referenzcheckpoint. Die Auswahl auffälliger Frames erlaubt keine repräsentative Aussage für Sequenz 08 und keinen Vergleich mit der vollständigen MF-MOS-Pipeline.

[Zeitliche FP-Überdeckung](temporal_fp_consistency.csv) · [Ausschnittskoordinaten](rois.csv)
