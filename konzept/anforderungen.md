# Anforderungen

Jede Anforderung ist prüfbar: Sie hat einen Wert mit Einheit und eine Testmethode. Priorität: Muss, Soll oder Kann.

| ID | Anforderung | Wert und Einheit | Testmethode | Priorität | Begründung / Quelle |
|---|---|---|---|---|---|
| A01 | Beispiel, bitte ersetzen: Kollisionen mit kritischen Strukturen werden erkannt | mindestens 30 Messungen pro Sekunde | Testlauf mit protokollierter Abtastrate | Muss | |

## Anforderungen Paket 3: Hardware und Technik

Die Zahlen in der Spalte „Vorschlag“ sind von uns aus den Quellen abgeleitet und keine Literaturwerte. Quellennummern am 16.12.2026 an die neue Nummerierung in `quellen/quellen.md` angepasst.

| ID | Anforderung | Vorschlag (Prio) | Begründung | Quelle | Testmethode |
|---|---|---|---|---|---|
| A1 | Kippwinkel am Trokar (zwei Achsen) | mind. ±30° (Muss), ±45° seitlich (Soll) | 60° Kegel deckt 95 % der Arbeit ab, ganzer Bauch braucht 90° seitlich | Q12 | Endanschläge mit Winkelmesser prüfen |
| A2 | Winkelauflösung | ≤ 0,5° (Soll) | TrEndo erreicht 0,23° | Q13 | Kleinste erkennbare Änderung an Winkellehre |
| A3 | Winkelgenauigkeit | ≤ 2° (Muss), ≤ 1° (Soll) | reine IMU liegt bei bis zu 6,4°, das wollen wir unterbieten | Q15, Q17 | 10 Wiederholungen gegen Winkellehre, mittlerer Fehler |
| A4 | Tiefenauflösung und Tiefengenauigkeit | Auflösung 1 mm (Soll), Genauigkeit: Zielwert wird nach der ersten Messung am Prototyp festgelegt (Soll) | Der VL53L1X gibt ganze Millimeter aus und garantiert bis ±20 mm (Q18). Die 0,94 mm aus LAPKaans sind Fehler gezeichneter Linienlängen in der x/y Ebene, keine Tiefengenauigkeit (Q14). TrEndo löst 60 µm auf, aber mit optischem Sensor (Q13). Änderung von Muss auf Soll am 16.12.2026 | Q13, Q14, Q18 | Messschieber, 10 Wiederholungen |
| A5 | Abtastrate | ≥ 50 Hz (Muss), 100 Hz (Soll) | TrEndo und Heiliger arbeiten mit 100 Hz, BNO055 liefert 100 Hz, VL53L1X maximal 50 Hz (Engpass); SPARC wertet bis 10 Hz aus, nach dem Abtasttheorem reichen dafür 20 Hz | Q04, Q13, Q15, Q17, Q18 | Zeitstempel in der CSV, mittleren Abstand und Streuung auswerten |
| A6 | Latenz von Bewegung bis Bildschirm | < 100 ms (Muss), ≤ 50 ms (Soll) | Verschlechterung ab 105 ms zusätzlicher Latenz | Q16 | Zeitlupenvideo (z. B. 240 fps) von Stab und Bildschirm, Frames zählen |
| A7 | Drift in Ruhe | ≤ 1° in 5 min (Soll) | IMU Fehler wachsen mit der Zeit, Gyro Offset bis ±3 °/s ohne Kompensation | Q15, Q17 | Stab 5 min fixieren, Winkelverlauf aufzeichnen |
| A8 | Einbau ToF Sensor | Abstand zur Messfläche immer ≥ 4 cm (Muss, falls ToF) | darunter misst der Sensor nicht verlässlich | Q18 | Prüfung in der CAD Zeichnung und am Aufbau |

Offen, ohne belastbaren Literaturwert: Messbereich der Einschubtiefe und Bereich der Rotation um die Schaftachse. Beides wird aus Boxhöhe und Stablänge abgeleitet und als Annahme gekennzeichnet.
