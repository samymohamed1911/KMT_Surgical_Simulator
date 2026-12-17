# Produktbeschreibung: Surgical Training Simulator

Stand 17.12.2026, für das Statusinterview am 18.12.2026. Erstellt von Samy mit Claude, Entscheidungen vom Team am 15. und 16.12.2026 bestätigt (siehe `arbeitslog.md`).

So ist das Dokument zu lesen:

* **Q01 bis Q29** verweisen auf `quellen/quellen.md`.
* **Annahme** bedeutet: unsere eigene Festlegung oder Herleitung, kein Literaturwert.
* **Einstufung** der Umsetzbarkeit: realistisch, mühsam oder sehr schwierig (Übersicht in Abschnitt 12).

## 1. Das Produkt in drei Sätzen

Wir bauen ein Trainingsspiel für angehende Chirurginnen und Chirurgen, die die Schlüssellochchirurgie (Laparoskopie) lernen. Gesteuert wird es mit einem selbstgebauten Stab, der wie ein echtes Instrument durch einen Drehpunkt in einer geschlossenen Box geführt wird. Das Spiel misst jede Bewegung, vergleicht sie mit dem Lauf eines Experten und zeigt danach verständlich, was gut lief und wo Fehler passiert sind.

## 2. Warum? Das Problem

Bei der Laparoskopie arbeitet die Chirurgin durch kleine Schnitte in der Bauchdecke. Die Instrumente laufen durch eine Hülse, den Trokar, und die Chirurgin sieht nur ein 2D Kamerabild auf dem Monitor (Q13).

Der Trokar wirkt wie der Drehpunkt einer Wippe. Bewegt man die Hand nach links, wandert die Instrumentenspitze im Bauch nach rechts. Je tiefer das Instrument steckt, desto weiter bewegt sich die Spitze. Diese Umkehr heißt **Fulcrum Effekt**. Sie gilt als größtes Einzelproblem beim Erlernen der Laparoskopie, noch vor der fehlenden Tiefenwahrnehmung, und lässt sich nicht durch Aufmerksamkeit ausgleichen, sondern nur durch lange Übung automatisieren (Q01, Q02). Zusammen mit der Skalierung gehört sie zu den Hauptgründen für die lange Lernkurve (Q01, Q14).

Diese Grundfertigkeit sollte man üben, bevor man am Patienten arbeitet: Komplikationen treten am häufigsten bei den ersten 10 Eingriffen auf (Q01). Dafür wurden Trainingsprogramme wie FLS mit Übungen in Trainingsboxen entwickelt (Q10, Q11). Einfache Boxen zeigen aber nur ein Kamerabild und messen nichts automatisch; die Bewertung braucht eine Aufsichtsperson (Q11). Virtuelle Simulatoren messen viel, sind aber teuer (Q08: etwa 1.000 bis über 50.000 Euro; Q14).

**Unsere Lücke:** ein günstiges Gerät (unter 50 €), das die echte Handbewegung am Drehpunkt verlangt, die Leistung objektiv misst und daraus Feedback macht.

## 3. Wofür? Zweck, Zielgruppe, Abgrenzung

| | |
|---|---|
| Trainingsziel | Instrumentenspitze trotz Spiegelung und Skalierung präzise führen, Ziele treffen, kritische Strukturen meiden |
| Zielgruppe | Laparoskopie Anfänger: Medizinstudierende und Ärztinnen und Ärzte am Anfang der Weiterbildung. Einteilung der Erfahrung wie in Q06: keine Eingriffe, 10 bis 100, über 100 |
| Einsatzort | Skills Lab oder Schreibtisch, an jedem Laptop mit USB |
| Was es nicht ist | kein Medizinprodukt (Zweck ist Lehre, keine Diagnose oder Therapie), keine Kraftrückmeldung, kein verformbares Gewebe, kein Ersatz für die Beurteilung durch Ausbilder (Q08: Bewegungsanalyse allein zeigt keine vollständige chirurgische Kompetenz) |

## 4. Die rote Linie: Umfang des Produkts

| Muss (ohne das gilt das Projekt als nicht erfüllt) | Soll (geplant) | Kann (wenn Zeit bleibt) | Bewusst nicht |
|---|---|---|---|
| Controller misst zwei Kippwinkel | Einschubtiefe per ToF Sensor | Greifen per Taster am Griff | Kraftrückmeldung |
| 2D Spiel mit 5 Leveln, Zielen und Hindernissen | Ghost Vergleich per DTW | Modus mit wechselnder Bildspiegelung (Q02) | 3D Darstellung |
| Kollisionserkennung | Replay und Fehlerkarte | Klassifikator Anfänger/Geübt (Q06) | zwei Instrumente gleichzeitig |
| Aufzeichnung mit Zeitstempel (CSV) | Referenzdaten von einem geübten Teammitglied | Rotation um die Schaftachse per Maussensor (Q13) | atmender Patient, Stressmessung, Webcam (zurückgestellt) |
| Score und Auswertung nach jedem Lauf | Lernkurve über mehrere Versuche | | |
| Ghost als Wiedergabe eines Referenzlaufs | | | |
| Maus als Vergleich und Plan B | | | |

## 5. Das System im Überblick

Skizzen zu Controller, Signalweg, Spielbildschirm und Leveln: `konzept/skizzen/`.

```mermaid
flowchart LR
    H["Hand am Griff"] ==> S["Stab im Kardangelenk"]
    S ==> P["2 Potentiometer: Kippwinkel"]
    S ==> T["VL53L1X: Einschubtiefe"]
    S ==> B["Taster: Greifen (Kann)"]
    P ==> N["Arduino Nano V3: Abtastung 100 Hz"]
    T ==> N
    B ==> N
    N ==>|"USB, seriell"| PC["PC: Python Programm"]
    M["Maus (Plan B)"] ==> PC
    PC ==> G["Spiel: Draufsicht, Ziele, Hindernisse, Ghost"]
    PC ==> C["CSV Aufzeichnung"]
    C ==> A["Auswertung: Metriken, Score, DTW"]
    A ==> F["Feedback: Score, Fehlerkarte, Replay"]
```

Ablauf einer Trainingseinheit:

1. Pseudonym, Erfahrungsstufe und Eingabegerät eingeben; Einwilligung bestätigen.
2. Kalibrieren: Stab senkrecht halten, dann in eine Winkellehre legen.
3. Level wählen, Ghost an oder aus.
4. Lauf spielen. Die Software zeichnet alles mit Zeitstempel auf.
5. Auswertung lesen: Score, Vergleich mit dem Experten, Fehlerkarte, Replay.
6. Nächster Versuch oder nächstes Level.

## 6. Der Controller (Hardware)

### 6.1 Aufbau

Eine geschlossene Box stellt den Bauch dar. In ihrem Deckel sitzt ein Kardangelenk, das den Trokar nachbildet. Durch das Gelenk wird ein Stab geführt, der wie ein Instrument geschwenkt, eingeschoben und gedreht werden kann. Die Nutzerin sieht nicht in die Box, sondern nur auf den Bildschirm, wie im OP.

Vorbilder aus der Literatur:

* **TrEndo (Q13):** Kardangelenk mit optischen Sensoren in einer Trainingsbox
* **ADEPT (Q08):** Potentiometer im Kardangelenk
* **LAPKaans (Q14):** ToF Sensor für die Tiefe, Arduino, unter 200 USD

### 6.2 Freiheitsgrade

| Freiheitsgrad | Messung | Priorität | Begründung |
|---|---|---|---|
| Kippen links/rechts | Drehpotentiometer an der inneren Achse | Muss | bestimmt die Position der Spitze, trägt den Fulcrum Effekt |
| Kippen vor/zurück | Drehpotentiometer an der äußeren Achse | Muss | wie oben |
| Einschubtiefe | VL53L1X misst den Abstand zu einer Scheibe am Stab | Soll | Skalierung: Je tiefer der Stab steckt, desto weiter bewegt sich die Spitze (Q14) |
| Greifen | Taster am Griff | Kann | Objekte aufnehmen wie beim Peg Transfer (Q11) |
| Rotation um die Schaftachse | nicht gemessen | später | in 2D kaum sichtbar; Ausbaustufe mit optischem Maussensor (Q13) |

### 6.3 Materialien und Teile

| Teil | Material / Bauteil | Begründung | Kosten |
|---|---|---|---|
| Box | Sperrholz oder MDF aus der Werkstatt, Karton als erster Prototyp; ca. 40 × 30 × 25 cm (Annahme) | stabil, undurchsichtig, Deckel trägt das Gelenk | 0 bis 10 € (Schätzung) |
| Kardangelenk | 3D Druck (PETG oder PLA), zwei Ringe, Achsen in Kugellagern | Gelenk ist einfach und günstig herzustellen (Q08); Lager gegen Spiel | Filament ca. 5 € (Schätzung), Lager ca. 4 € (Schätzung) |
| Winkelbereich | mindestens ±30° (Muss), ±45° (Soll), mit Endanschlägen | 95 % der Arbeit liegen in einem 60° Kegel, der ganze Bauch braucht 90° seitlich (Q12); TrEndo schafft ±70° (Q13) | |
| Stab (Instrument) | Aluminiumstab oder rohr, Ø 5 bis 10 mm, ca. 35 cm lang (Annahme) | echte Instrumente haben meist 5 mm Durchmesser (Q13) | ca. 3 bis 5 € (Schätzung) |
| Führungshülse | 3D gedruckte Buchse mit Gleitrohr im inneren Ring | Stab soll leicht gleiten und drehen | im Filament enthalten |
| Winkelsensoren | 2 × Drehpotentiometer 10 kΩ linear (B10K) | absolut, keine Drift, direkt am Analogeingang | unter 1 € pro Stück im Handel |
| Tiefensensor | VL53L1X auf einer Platine mit Spannungsregler | der Sensor verträgt höchstens 3,5 V (Q18), der Nano arbeitet mit 5 V; Ausgabe in ganzen Millimetern (Q18) | ca. 14 bis 23 € im Handel |
| Reflektorscheibe | 3D gedruckte flache Scheibe oben am Stab, wie in Q14 | der ToF Sensor braucht eine flache Zielfläche (Q14) | im Filament enthalten |
| Greifer (Kann) | Mikrotaster im 3D gedruckten Griff | 5. Freiheitsgrad echter Instrumente: Griff öffnen und schließen (Q08) | unter 1 € (Schätzung) |
| Mikrocontroller | Arduino Nano V3 | vorhanden | 0 € |
| Kalibrierlehre | 3D gedruckte Winkellehre 0°, ±15°, ±30° | Kalibrierung ist nötig (Q13, Q14) | im Filament enthalten |

Gesamt: ca. 30 bis 50 €. Druck und Holz aus der Uni drücken die Kosten nach unten. Die genaue Teileliste steht in `konzept/teileliste.md`.

### 6.4 Elektrik

| Pin am Nano | Anschluss |
|---|---|
| A0 | Poti links/rechts (Schleifer), Enden an 5 V und GND |
| A1 | Poti vor/zurück |
| A4 (SDA), A5 (SCL) | VL53L1X über I²C |
| D2 | Taster gegen GND, interner Pullup |
| USB | Stromversorgung und Daten zum PC |

### 6.5 Firmware und Signalweg

1. Der Nano liest beide Potis 100 mal pro Sekunde. 100 Hz nutzen auch TrEndo und Heiliger (Q13, Q15).
2. Der VL53L1X liefert höchstens 50 Hz (Q18). Seinen letzten Wert schickt die Firmware mit einer Markierung „neu“ oder „alt“ mit.
3. Jede Zeile geht als Text über USB: `nr,t_ms,adc_lr,adc_vz,tiefe_mm,tiefe_neu,taster`. An der laufenden Nummer `nr` erkennt die Software fehlende Zeilen (A22), `tiefe_neu` ist 1 für einen neuen und 0 für einen alten Tiefenwert.
4. Die Firmware filtert nicht. Rohdaten bleiben erhalten, gefiltert wird erst in der Auswertung.

Grund für Punkt 4: LAPKaans speichert nur Punkte, die mindestens 3,1 mm auseinanderliegen (Q14). Das würde genau das feine Zittern löschen, das die Glättemaße messen sollen.

Die Abtastrate von 100 Hz reicht für die Glätteanalyse. SPARC wertet das Spektrum höchstens bis 10 Hz aus (ωc max = 20π, Q04). Nach dem Abtasttheorem reichen dafür 20 Hz, 100 Hz geben also viel Reserve (Herleitung). Auch die 50 Hz des Tiefensensors liegen darüber.

### 6.6 Von Winkeln zur Spitze (Rechenweg)

Mit dem Winkel α (links/rechts), dem Winkel β (vor/zurück) und der eingeschobenen Länge d unterhalb des Drehpunkts gilt (Herleitung über Drehmatrizen wie in Q14, Vorzeichen je nach Einbau):

```
x = −d · sin α
y =  d · cos α · sin β
z = −d · cos α · cos β
```

Das Minuszeichen bei x ist der Fulcrum Effekt: Die Hand geht nach rechts, die Spitze nach links. Steckt der Stab tiefer, wächst d und damit der Ausschlag der Spitze. Das ist die Skalierung.

Fällt der Tiefensensor aus, rechnet die Software mit festem d weiter. Das Spiel funktioniert dann weiter, nur ohne Skalierung.

**Auflösung (Annahme, Herleitung):** Ein Poti mit etwa 270° Drehwinkel am 10 Bit Wandler des Nano ergibt ca. 0,26° pro Schritt. Das erfüllt A2 (≤ 0,5°). Quellen: 10 Bit Wandler des ATmega328P (Q25), Drehwinkel eines typischen B10K Potis 280° ±10° (Q26).

### 6.7 Kalibrierung

Vor jeder Sitzung, Dauer höchstens 2 Minuten (A12):

1. Stab senkrecht: Nullpunkt beider Winkel.
2. Stab in der Lehre bei +30° und −30°: Umrechnung von Wandlerwerten in Grad, getrennt für jede Achse.
3. Stab ganz herausgezogen und ganz eingeschoben: Offset der Tiefe.

Der VL53L1X misst erst ab 4 cm verlässlich (Q18). Der Einbau muss diesen Abstand auch bei ganz eingeschobenem Stab sicherstellen (A8).

### 6.8 Plan B

Die Maus bewegt die Spitze direkt, ohne Spiegelung. Optional lässt sich die Spiegelung einschalten. Der Vergleich Maus gegen Controller ist zugleich ein Testpunkt (Abschnitt 10).

## 7. Die Software (Frontend)

### 7.1 Technik

**Python mit Pygame.** Spiel, Aufzeichnung und Auswertung laufen in einem Programm und einer Sprache. Dazu kommen:

* pyserial für den Arduino
* NumPy und SciPy für Metriken und DTW
* Matplotlib für Grafiken in der Auswertung

**Begründung:** Der Code soll von einem KI Coding Agent (Claude Code) geschrieben, gestartet und getestet werden. Bei reinem Python Code geht das vollständig ohne grafischen Editor. Unity und Godot sind stark auf ihren Editor ausgerichtet.

**Latenz (Schätzung):** 10 ms für die Abtastung, ca. 17 ms für ein Bild bei 60 Bildern pro Sekunde und wenige Millisekunden für die serielle Übertragung. Das liegt deutlich unter 100 ms. Ab 105 ms zusätzlicher Latenz verschlechtern sich Leistung und Nutzererlebnis am Laparoskopie Trainer (Q16). Messung siehe A6.

### 7.2 Bildschirme

| Bildschirm | Inhalt |
|---|---|
| Start | Pseudonym (z. B. P07), Erfahrungsstufe, Eingabegerät, Haken für die Einwilligung |
| Kalibrierung | Schritt für Schritt Anleitung, Live Anzeige der Winkel und der Tiefe, Prüfung der Abtastrate |
| Levelauswahl | 5 Level mit Kurzbeschreibung, Ghost an oder aus, bisher bester Score |
| Spiel | Spielfeld, oben eine Leiste mit Zeit, Expertenzeit, Kollisionen und Fortschritt |
| Auswertung | Score, Vergleich mit dem Experten je Metrik, Fehlerkarte, Replay, ein konkreter Tipp |
| Verlauf (Soll) | Lernkurve: Score über alle Versuche je Level |

### 7.3 Das Spielfeld

**Perspektive:** Draufsicht, als würde die Kamera senkrecht auf den Arbeitsbereich schauen. Oben im Bild ist die Seite, die von der Nutzerin wegzeigt. Das Kamerabild ist im echten OP ebenfalls 2D (Q13), deshalb passt eine 2D Darstellung zur Realität.

**Spielelemente:**

* **Instrumentenspitze:** ein Punkt mit kurzem Schaftstrich.
* **Tiefenring (Soll):** ein Ring um die Spitze zeigt den Abstand zum „Boden“. Je kleiner der Ring, desto näher ist die Spitze am Boden. Mit Tiefensensor zählt ein Ziel nur, wenn die Spitze dabei höchstens 10 mm über dem Boden ist (A18).
* **Ziele:** grüne Kreise; ihre Größe hängt vom Level ab. Ein Ziel zählt, wenn die Spitze 0,5 s ohne Unterbrechung im Kreis bleibt (A18).
* **Kritische Strukturen:** rote Bänder (Gefäße) und gelbe Linien (Nerven) als Sperrzonen. Berührt die Spitze eine Sperrzone, zählt das als Kollision: Die Zone blinkt kurz und es gibt 5 Punkte Abzug.
* **Ghost:** halbtransparente Spitze, die den Expertenlauf zeitgleich nachfährt.

### 7.4 Level (vom Team beschlossen am 16.12.2026, Begründung mit Fitts und Posner durch Paket 1)

| Level | Aufgabe | Lernziel | Schwierigkeit steigt durch |
|---|---|---|---|
| 1 Orientierung | 5 große Ziele nacheinander antippen, keine Hindernisse | die Spiegelung verstehen | nichts, Einstieg |
| 2 Präzision | kleinere Ziele, größere Abstände | genaues Zielen | kleinere Ziele und längere Wege (Fitts Gesetz, Q22) |
| 3 Sperrzonen | Ziele zwischen Gefäßen und Nerven | kritische Strukturen meiden | enge Durchgänge |
| 4 Gefäß folgen | einem Pfad durch einen Korridor folgen, ohne die Wand zu berühren | ruhige, glatte Führung | schmaler Korridor, Kurven |
| 5 Transfer | Objekte greifen und an Hindernissen vorbei ablegen, angelehnt an den Peg Transfer aus FLS (Q11) | Ablauf aus mehreren Schritten | Hindernisse; optional wechselnde Bildspiegelung (Q02) |

**Begründung der Reihenfolge (geprüft durch Paket 1 am 16.12.2026; Q22 und Q24 noch nicht im Volltext geprüft):** Motorisches Lernen verläuft in drei Phasen: kognitiv, assoziativ, autonom (Q24). Level 1 dient der kognitiven Phase: Die Nutzer lernen die Bewegungsumkehr am Drehpunkt in beiden Achsen kennen (Q01, Q02). Level 2 bis 4 sollen die Bewegung in der assoziativen Phase präzisieren; Level 2 steigt nach dem Fitts-Gesetz an, da eine Zielbewegung schwerer wird, wenn das Ziel kleiner und weiter weg ist (Q22); Level 3 und 4 sind eigene Festlegungen (Annahme). Level 5 kombiniert mehrere Schritte und prüft, ob die Bewegung bereits automatisiert ist (Annahme); echte Automatisierung an den Fulcrum-Effekt braucht allerdings lange Übung (Q01, Q02). Ein Level gilt als bestanden, wenn ein Zielniveau erreicht ist, nicht nach fester Übungszeit (Q11, Diskussion). Ein zufälliger Wechsel zwischen normalem und gespiegeltem Bild ist in allen Levels optional; der Abschlusstest findet im Normalmodus statt (Q02). Da die Trainingsleistung im Wechselmodus schlechter ist (Q02), zählt für den Level-Aufstieg nur der Test im Normalmodus (Annahme, im Team bestätigen). Level 5 ist nur an den Peg Transfer angelehnt: Mit einem Instrument fehlt die Übergabe zwischen den Händen (Q11), siehe Grenzen.

Ohne Taster gilt ein Objekt als gegriffen, wenn die Spitze 0,5 s darauf verweilt (Annahme).

## 8. Messung, Bewertung und Feedback

### 8.1 Aufzeichnung

Pro Lauf entsteht eine CSV Datei, zum Beispiel `P07_L3_V02_controller.csv`. Das Eingabegerät steht im Namen, damit sich Läufe mit Maus und Controller nicht überschreiben.

Spalten: laufende Nummer, Zeit in ms, beide Rohwerte, beide Winkel in Grad, Tiefe in mm mit Markierung neu oder alt, Spitze x, y, z in mm, Taster, aktives Ziel, Kollision (0 oder 1). Im Kopf der Datei stehen unter anderem die Kalibrierwerte, damit jeder Lauf nachgerechnet werden kann (A24).

Dazu kommt eine Zusammenfassung pro Lauf: Level, Versuch, Eingabegerät, alle Metriken und der Score.

### 8.2 Metriken (Vorschlag, Ausarbeitung durch Paket 2)

| Metrik | Formel in Worten | Quelle |
|---|---|---|
| Zeit T | Dauer vom Start bis zum letzten Ziel in s | Q06, Q11 |
| Weglänge PL | Summe der Abstände zwischen aufeinanderfolgenden Spitzenpositionen in mm | Q06, Q03 |
| Tiefenweg DP | Summe der Tiefenänderungen in mm | Q06 |
| Kollisionen | Anzahl und Gesamtdauer in Sperrzonen | Strafprinzip wie Q11 |
| Glätte | SPARC auf dem Geschwindigkeitsprofil der Spitze; LDLJ als Alternative | Q04 |
| Winkelfläche AA (Kann) | Spannweite links/rechts mal Spannweite vor/zurück | Q06 |
| Abweichung zum Ghost | DTW Distanz zum Expertenpfad mit Sakoe Chiba Band; Fréchet Distanz als Alternative | Q19, Q20 |

Vor den Glättemaßen wird mit einem Tiefpass gefiltert, wie in Q06 (Butterworth). Die Grenzfrequenz legt Paket 2 fest.

### 8.3 Score

**Entscheidung vom 16.12.2026:** Wir übernehmen das validierte Prinzip von MISTELS, dem Bewertungsteil von FLS (Q11):

```
Rohscore = Grenzzeit − eigene Zeit − Strafpunkte
Score    = 100 · Rohscore / Rohscore des Experten
```

Ein Lauf auf Expertenniveau ergibt also etwa 100.

**Grenzzeit und Abzüge (festgelegt von Paket 2 am 16.12.2026, vom Team bestätigt, siehe O4 im Arbeitslog):**

So erklärt: Für jede Sekunde, die man unter der Grenzzeit bleibt, gibt es einen Punkt. Jede Kollision kostet 5 Punkte, jede Sekunde in einer Sperrzone 2 Punkte.

| Größe | Wert | Begründung |
|---|---|---|
| Grenzzeit je Level | 3 × Expertenzeit des Levels | MISTELS legt je Übung eine feste Grenzzeit fest (Q11). Wir haben noch keine eigenen Daten, deshalb hängt sie an der Expertenzeit: Auch langsame Anfänger bleiben darunter und bekommen einen Score über 0 |
| Abzug je Kollision | 5 Punkte | Eine Berührung soll spürbar kosten, ungefähr so viel wie ein kleiner Umweg. Annahme |
| Abzug für Zeit in der Sperrzone | 2 Punkte je Sekunde Aufenthalt | Wer lange in einem Gefäß bleibt, macht mehr Schaden als bei kurzer Berührung. Annahme |
| Abbruch | Wird die Grenzzeit erreicht, endet der Lauf, Rohscore = 0 | wie bei MISTELS: Zeit über der Grenzzeit gibt keine Punkte (Q11) |
| Untergrenze | Punkte und Score nicht unter 0 | negative Scores wären für Lernende verwirrend |
| Anzeige | Spieler sieht die gesammelten Punkte (Rohscore) und den Score im Vergleich zum Experten (Experte = 100) | Punkte sind sofort verständlich; der Score macht Level unterschiedlicher Länge vergleichbar, wie die Normierung bei MISTELS (Q11) |

Beispiel: Der Experte braucht 20 s ohne Kollision, also Grenzzeit 60 s und Rohscore des Experten 40. Eine Anfängerin braucht 35 s und hat 2 Kollisionen mit zusammen 1 s in der Sperrzone. Sie sammelt 60 − 35 = 25 Punkte für die Zeit, verliert 2 · 5 = 10 für die Kollisionen und 1 · 2 = 2 für die Sperrzone. Das ergibt 13 Punkte, der Experte hat 40. Score = 100 · 13 / 40 ≈ 33.

Die Abzüge sind Annahmen. Im Probelauf mit dem Prototyp prüfen wir, ob Anfänger und Geübte damit deutlich verschiedene Scores bekommen, und passen sie bei Bedarf an.

Die Bewegungsmetriken (Weglänge, Glätte, DTW) fließen zunächst nicht in den Score ein. Sie erscheinen getrennt als Bewegungsprofil im Vergleich zum Experten. Eigene Gewichte könnten wir ohne Validierung nicht begründen.

### 8.4 Feedback

| Zeitpunkt | Was die Nutzerin sieht | Begründung |
|---|---|---|
| während des Laufs | nur das Nötigste: Kollision blinkt, Zeit läuft; Ghost optional | Rückmeldung bei jedem Schritt kann abhängig machen (Guidance Hypothese, Q21, PDF fehlt noch) |
| nach dem Lauf | Score, Balken je Metrik im Vergleich zum Experten, ein konkreter Tipp zur größten Schwäche | zusammenfassendes Feedback nach der Übung (Q21); Tipp in Alltagssprache, weil reine Bewegungswerte wie Weglänge für Lernende schwer verständlich sind (Q11, Diskussion) |
| Fehlerkarte | Spielfeld mit allen Kollisionsorten; der eigene Pfad ist nach Abweichung zum Ghost eingefärbt | zeigt, wo genau Fehler passieren |
| Replay | eigener Lauf und Ghost gleichzeitig, mit Pause und Zeitleiste | Unterschiede werden sichtbar |

Der Ghost wird in den ersten Versuchen eines Levels gezeigt und kann später ausgeschaltet werden. So lernt man mit Hilfe, wird aber nicht von ihr abhängig (Q21).

## 9. Referenzdaten für den Ghost

**Entscheidung vom 16.12.2026:** Keine Messungen mit Chirurginnen und Chirurgen der Uniklinik (siehe `verworfen/verworfen.md`). Die Referenz liefert das Team selbst.

**Vorgehen:**

1. Ein Teammitglied trainiert jedes Level, bis sein Score über mehrere Läufe nicht mehr steigt (Plateau).
2. Danach macht es pro Level 3 gewertete Läufe.
3. Referenzzeit ist der Median der gewerteten Läufe.
4. Der Ghost ist der Lauf, der diesem Median am nächsten liegt.

Die Referenz wird überall klar als „geübter Nutzer“ gekennzeichnet, nicht als chirurgischer Experte. Wo in diesem Dokument „Experte“ steht, ist diese Referenz gemeint.

Vorteil: keine Ethik Freigabe und keine Termine in der Klinik nötig, die Daten liegen vor dem Abschlussinterview vor. Nachteil: Der Score sagt nur, wie nah man an einem geübten Laien ist, nicht an einem echten Chirurgen. Das steht als Grenze in Abschnitt 11.

## 10. Validierung und Tests

Wir sammeln Belege für die Gültigkeit unserer Bewertung nach dem Rahmen von Messick (Q09). Er hat fünf Quellen:

| Quelle der Evidenz | Unser Beleg |
|---|---|
| Inhalt | Level angelehnt an FLS (Q10, Q11) |
| Antwortprozess (Qualitätssicherung) | technische Tests A1 bis A37 (`anforderungen.md`), gleiche Anleitung für alle, Kalibrierprotokoll |
| Innere Struktur (Zuverlässigkeit) | Wiederholungsläufe derselben Person streuen wenig |
| Zusammenhang mit anderen Variablen | Geübte (Referenz nach Training) erzielen höhere Scores als Anfänger; Vergleich Maus gegen Controller |
| Konsequenzen | Score dient nur dem Training, nicht der Bewertung von Personen |

Testkonzept: Anfänger gegen Geübte, Maus gegen Controller, SUS Fragebogen zur Bedienbarkeit (Q23). Im Projektzeitraum ist eine Pilotstudie mit wenigen Personen realistisch, keine statistisch belastbare Studie.

## 11. Datenschutz und Grenzen

**Datenschutz:**

* Nur Pseudonyme in den Dateien.
* Die Zuordnung zu Namen liegt getrennt auf Papier beim Team.
* Schriftliche Einwilligung mit Zweck und Datenarten (Bewegungsdaten, Erfahrungsstufe).
* Löschung nach Projektende (Annahme).
* Getestet wird nur mit Freiwilligen aus dem Studienumfeld, nicht mit Klinikpersonal oder Patienten.

**Grenzen:**

1. Keine Kraftrückmeldung, kein Gewebe, nur Kollision mit Zonen.
2. Nur ein Instrument. FLS Übungen sind beidhändig (Q11), unser Simulator trainiert nur eine Hand. Bewusste Entscheidung vom 16.12.2026: Fokus auf den Fulcrum Effekt und Budget unter 50 €.
3. Keine echte Kameraführung; die Sicht ist fest.
4. Die Tiefenmessung ist ungenauer als die Winkelmessung (Q18).
5. Bewegungsanalyse ersetzt keine Beurteilung durch Ausbilder (Q08).
6. Die Referenz ist ein geübter Laie, kein Chirurg. Der Score misst den Abstand zu diesem Laien, nicht zu echtem Expertenniveau.
7. Die Belege für den Trainingsmodus mit wechselndem Bild stammen aus einer kleinen Studie mit 32 Laien und einer einfachen Schneideaufgabe in einer echten Trainingsbox (Q02). Ob der Effekt auf unseren virtuellen Simulator übertragbar ist, ist nicht belegt.

## 12. Umsetzbarkeit nach den Quellen

| Komponente | Einstufung | Begründung |
|---|---|---|
| Box, Stab, Griff | realistisch | Werkstatt und Drucker vorhanden |
| Kardangelenk mit Lagern und Potis | mühsam | Spiel, Ausrichtung und Endanschläge müssen stimmen; Unterstützung aus dem Maschinenbau einplanen |
| Potis auslesen, Firmware, USB Übertragung | realistisch | zwei Analogeingänge, kein Sensorfusionsfilter nötig |
| Tiefenmessung mit VL53L1X | mühsam | laut Datenblatt bis ±25 mm Messfehler bei Umgebungslicht (die Scheibe sitzt oben am Stab, also außerhalb der Box) und ±20 mm im Dunkeln, erst ab 4 cm, höchstens 50 Hz (Q18); Sichtfeld 15° bis 27° verlangt eine ausreichend große Scheibe; LAPKaans zeigt, dass es grundsätzlich geht (Q14) |
| Kalibrierung mit Winkellehre | realistisch | einfaches Druckteil |
| Spiel mit 5 Leveln in Pygame | realistisch | 2D, reiner Code, gut durch Claude Code umsetzbar |
| CSV, Replay, Fehlerkarte | realistisch | Standardaufgaben |
| Zeit, Weglänge, Tiefenweg, Kollisionen, Score | realistisch | einfache Formeln (Q06, Q11) |
| SPARC Glätte | mühsam | Formel anspruchsvoll, Referenzcode der Autoren ist öffentlich (Q04) |
| DTW Ghost Vergleich | realistisch | bekannter Algorithmus, mit Band schnell (Q19) |
| Referenzdaten | realistisch | ein Teammitglied trainiert bis zum Plateau (Abschnitt 9); Messungen mit Chirurgen verworfen |
| Validierung mit belastbarer Statistik | sehr schwierig | zu wenige Teilnehmende im Projektzeitraum; Pilotstudie ist realistisch |
| Klassifikator Anfänger/Geübt | sehr schwierig | selbst Q06 ordnete mit 31 Personen nur 23 richtig ein |
| Rotation per optischem Maussensor | mühsam | Linsenabstand 2,25 bis 3 mm und raue Oberfläche nötig (Q13) |

## 13. Offene Punkte

Alle offenen Punkte stehen mit Datum, Zuständigkeit und Status in der Tabelle „Offene Punkte“ in `arbeitslog.md`. So gibt es nur eine Liste, und erledigte Punkte bleiben nachvollziehbar.
