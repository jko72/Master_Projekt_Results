# Definition des MF-MOS-Residuals

Verwendet wird der NumPy-Pfad des bestehenden Cache-Generators,
`helper.residual_helper.compute_residual_image` und `project_range_for_residual`.
Das dimensionslose Signal lautet $R=|r_t-r_{t-8→t}|/\max(r_t,10^{-6})$.
Die Eingänge sind metrische Ranges. Das Residual ist nichtnegativ und wird
numerisch nicht geclippt. Der Maximalwert der Farbskala stellt nur die Anzeige ein.

Die History wird vor Projektion und Range-Filterung in LiDAR-Koordinaten des
Current transformiert. Die Residualfunktion benutzt die Inverse der Current-Pose
mal History-Pose. Die Modellpipeline löst das äquivalente lineare Gleichungssystem.
Beide nutzen LMNet mit 64×2048 und einem vertikalen Sichtfeld von −25° bis +3°.
In einem mehrfach belegten Pixel gewinnt jeweils der nächste zulässige Punkt.

MF-MOS filtert strikt auf 2 < Range < 50 m **vor** der Pixelbelegung und lässt die
Intensität unberücksichtigt. Das Modell nutzt die volle positive Range und prüft
die Intensität auf Endlichkeit. Seine normalisierten XYZRI-Features und Masken
wurden für beide Eingabescans gegen den Benchmark-Einstieg geprüft.
Ungefilterte und gefilterte Rangebilder, Gewinner-IDs und gültige Pixel bleiben
separat erhalten. Die absolute metrische Differenz wird nur für beidseitig
belegte Pixel berechnet. Es gibt je eine ungefilterte und eine MF-MOS-gefilterte
Variante dieser Diagnose.

Die Gültigkeitscodes markieren 0 beidseitig leer, 1 nur Current, 2 nur History
und 3 beidseitig belegt. MF-MOS speichert ungültige Werte als null und führt
eine separate boolesche Maske. Nullwerte werden nur bei gültigem Residual
als geringe Veränderung gezählt. H1 bis H4 erfordern denselben Current-Gewinner
im Modell und im Residual. Auf Originalpunkten wird das Residual nur dem
tatsächlichen Current-Gewinner zugeschrieben. Andere Originalpunkte zählen
bei den MOS-Punktmetriken regulär und bleiben für Residualstatistiken ohne
passenden Rangevergleich.

Für Vorhersagen wird das Argmax der zwei Logits verwendet. Die Moving-
Wahrscheinlichkeit ist die Moving-Spalte nach einmaliger Softmax. Die
History-Maske aus dem Benchmark setzt nur frühere normalisierte Features auf
null und deren Belegung auf False. Current, Zeitoffset und geometrisches
Residual bleiben gleich. Positive Differenzen sind korrekt minus maskiert.
