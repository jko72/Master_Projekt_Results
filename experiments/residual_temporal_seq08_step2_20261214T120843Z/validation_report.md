# Validierung der Sequenzanalyse

Laufstatus **VALIDATION_ISSUES**. 4063 von 4.063 Current-IDs sind enthalten. Die Pilotframes stehen genau einmal in den Ergebnissen. Das archivierte Frame-/History-Manifest stimmt überein: True.

Synthetische Prüfungen umfassen Projektion, Ego-Kompensation, exakte Range-Grenzen, gültige und ungültige Null, die Ursachenpriorität, alle acht Übergänge, den zyklischen Azimut, beide vertikalen Grenzen und die fünf exakten Radien. Auf jedem Frame wurden Ursachen- und Gruppensummen, Konfusionsmatrizen, Nettoeffekte, Distanzsummen und kumulative Zähler geprüft.

| Pilotanker | Soll | Ist | Differenz | Zulässige Differenz |
|---|---:|---:|---:|---:|
| pilot_frames | 35 | 35 | 0 | 0 |
| moving_pixels | 76803 | 76803 | 0 | 0 |
| moving_low | 483 | 483 | 0 | 0 |
| moving_middle | 6735 | 6735 | 0 | 0 |
| moving_high | 31830 | 31830 | 0 | 0 |
| moving_missing | 37755 | 37755 | 0 | 0 |
| frame_001644_moving_missing | 2865 | 2865 | 0 | 0 |
| A_moving_tp_missing | 22810 | 22810 | 0 | 0 |
| A_frame_001644_tp_missing | 2851 | 2851 | 0 | 0 |
| A_frame_002530_fp | 1380 | 1380 | 0 | 0 |
| A_frame_002530_fp_raw_history_missing | 1082 | 1082 | 0 | 0 |

Die Modelle wurden mit den SHA-256-identischen Checkpoints aus Schritt 1 strikt geladen. Die normalisierten Eingaben der rekonstruierten Modellprojektion wurden frameweise gegen den Benchmark-Einstieg geprüft. An den fünf Zentralframes wurde die Modellinferenz vor und nach der separaten Residualberechnung verglichen. [Logit-Prüfung](pilot_logit_check.json)

Auf den 35 Pilotframes stimmen Geometrie, Gewinner und Labels mit den archivierten NPZs überein. Auf GT-gültigen Pixeln änderten sich zwischen den GPU-Läufen 12 Entscheidungen über beide Modelle und Bedingungen. Die größte absolute Logitmarge an einem Wechselpixel beträgt 0.00118725. Die beiden FP-Anker in 002530 erlauben je ein Pixel Differenz, sofern der pixelgenaue Vergleich einen Wechsel nahe der Entscheidungsgrenze findet. Die Auswertung verwendet die neu berechneten Zähler. [Archivierter Pixelabgleich](pilot_archive_comparison.json)

## Direkte Rückprojektion auf Originalpunkte

| Modell | History | Zähler | Soll | Ist | Ist−Soll | Frames mit Abweichung | Max. Betrag pro Frame | Summe absoluter Frame-Differenzen |
|---|---|---|---:|---:|---:|---:|---:|---:|
| A | full | tp_moving | 1040485 | 1040490 | 5 | 28 | 3 | 37 |
| A | full | fp_moving | 649933 | 649924 | -9 | 66 | 4 | 87 |
| A | full | fn_moving | 612488 | 612483 | -5 | 28 | 3 | 37 |
| A | full | tn_static | 482935780 | 482935789 | 9 | 66 | 4 | 87 |
| A | full | n_gt_valid | 485238686 | 485238686 | 0 | 0 | 0 | 0 |
| A | mask_history | tp_moving | 568371 | 568383 | 12 | 21 | 4 | 30 |
| A | mask_history | fp_moving | 1830586 | 1830789 | 203 | 233 | 16 | 447 |
| A | mask_history | fn_moving | 1084602 | 1084590 | -12 | 21 | 4 | 30 |
| A | mask_history | tn_static | 481755127 | 481754924 | -203 | 233 | 16 | 447 |
| A | mask_history | n_gt_valid | 485238686 | 485238686 | 0 | 0 | 0 | 0 |
| C | full | tp_moving | 794351 | 794359 | 8 | 32 | 3 | 44 |
| C | full | fp_moving | 315364 | 315373 | 9 | 63 | 4 | 87 |
| C | full | fn_moving | 858622 | 858614 | -8 | 32 | 3 | 44 |
| C | full | tn_static | 483270349 | 483270340 | -9 | 63 | 4 | 87 |
| C | full | n_gt_valid | 485238686 | 485238686 | 0 | 0 | 0 | 0 |
| C | mask_history | tp_moving | 458336 | 458331 | -5 | 31 | 2 | 41 |
| C | mask_history | fp_moving | 368015 | 367984 | -31 | 69 | 3 | 95 |
| C | mask_history | fn_moving | 1194637 | 1194642 | 5 | 31 | 2 | 41 |
| C | mask_history | tn_static | 483217698 | 483217729 | 31 | 69 | 3 | 95 |
| C | mask_history | n_gt_valid | 485238686 | 485238686 | 0 | 0 | 0 | 0 |

Abklärungsschwellen für kleine numerische Abweichungen sind max(10 Punkte, 0,01 % des Referenzzählers) gepoolt und 15 Punkte je Frame. Der Nenner gültiger Originalpunkte muss exakt reproduziert werden.
2 Zähler überschreiten die Prüfkriterien. Die Tabelle weist auch Abweichungen darunter aus.

[Maschinenlesbarer Benchmark-Abgleich](benchmark_validation.csv) · [Laufmanifest](run_manifest.json) · [Frame-Manifest](frame_manifest.json)
