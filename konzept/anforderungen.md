# Anforderungen

Entwurf vom 16.12.2026, erstellt von Samy mit Claude. Das WAS und WARUM steht in `produktbeschreibung.md`, hier steht, WIE GUT, WIE VIEL und WIE GEPRÜFT.

**Stand der Prüfung:** Es gibt noch keinen Prototyp. Alle Anforderungen sind formuliert, aber noch nicht getestet. Die Tests laufen bis zur Abgabe am 20.01.2027.

So ist die Tabelle zu lesen:

* **Priorität:** Muss, Soll oder Kann. Steht „Muss / Soll“ da, gehört der erste Wert zu Muss und der zweite zu Soll.
* **Q01 bis Q29** verweisen auf `quellen/quellen.md`. Was daran noch zu prüfen ist, steht in Abschnitt 9.
* **Annahme** bedeutet: unsere eigene Festlegung. **Herleitung** bedeutet: von uns aus anderen Werten berechnet.
* **Referenz** bedeutet: der Lauf eines geübten Teammitglieds, nicht eines Chirurgen (Produktbeschreibung, Abschnitt 9).
* **Bezug** nennt den Abschnitt der Produktbeschreibung.
* A1 bis A8 behalten ihre Nummern, weil die Produktbeschreibung darauf verweist.

## 1. Festlegungen, auf denen die Werte beruhen

Alle Werte sind Annahmen vom 16.12.2026 und vom Team noch zu bestätigen.

| Größe | Wert | Warum |
|---|---|---|
| Virtueller Boden | 150 mm unter dem Drehpunkt | Bei ±30° in beiden Achsen braucht der Stab dafür 200 mm im Gerät. Vom 350 mm langen Stab bleiben dann 150 mm für Sensorabstand, Scheibe und Griff. |
| Instrumentenspitze | Kreis mit 2,5 mm Radius | entspricht einem 5 mm Instrument (Q13) |
| Treffer | Spitze bleibt 0,5 s ohne Unterbrechung im Zielkreis | funktioniert auch ohne Tiefensensor |
| Neue Kollision | erst, wenn die Spitze vorher mindestens 0,2 s außerhalb der Zone war | Zittern am Rand soll nicht mehrfach zählen |
| Kleinstes Ziel, engster Korridor | Ø 10 mm, 12 mm breit | Ein Winkelfehler von 1° verschiebt die Spitze um 2,6 mm. Das Ziel ist also fast viermal so groß wie dieser Fehler. |
| Score | Grenzzeit gleich dreifache Referenzzeit, 5 Punkte Abzug je Kollision, 2 Punkte je Sekunde in der Sperrzone, Ende bei der Grenzzeit, nie unter 0 | von Paket 2 festgelegt (O5), Begründung in Abschnitt 8.3 |

## 2. Controller (Hardware)

| ID | Anforderung | Wert und Einheit | Priorität | Testmethode | Begründung | Quelle | Bezug |
|---|---|---|---|---|---|---|---|
| A1 | Der Controller erfasst Kippwinkel in zwei Achsen | mind. ±30° je Achse / mind. ±45° seitlich | Muss / Soll | Stab in jeder Achse an beide Endanschläge führen, Winkel mit unabhängigem Winkelmesser ablesen, je 3 Wiederholungen. Bestanden, wenn jeder Anschlag den Wert erreicht. | 30 Chirurgen arbeiteten am Tiermodell 95 % der Zeit in einem Kegel mit 60° Öffnung. Der ganze Bauchraum brauchte bei einer Messung am Menschen seitlich 90°. | Q12 | 6.3 |
| A2 | Der Controller löst kleine Winkeländerungen auf | ≤ 0,5° pro Schritt | Soll | Rohwerte bei ±30° aus der Kalibrierung ablesen und 60° durch ihre Differenz teilen. Bestanden, wenn das Ergebnis in beiden Achsen ≤ 0,5° ist. | Erwartet werden 0,26° bis 0,28° (Poti mit 270° bis 290° Drehwinkel, 10 Bit Wandler). TrEndo erreicht 0,23°. | Q13, Q25, Q26, Herleitung | 6.6 |
| A3 | Der gemessene Winkel stimmt mit dem wahren Winkel überein | mittlerer Betragsfehler ≤ 2° / ≤ 1° | Muss / Soll | Bei ±30° kalibrieren, danach 0°, +15° und minus 15° je Achse 10 mal anfahren, abwechselnd von links und rechts. Vergleich mit einem Winkelmesser, der nicht die Kalibrierlehre ist. Bestanden, wenn jeder Prüfwinkel den Wert einhält. | 2° sind an der Spitze 5,2 mm, etwa der Radius des kleinsten Ziels. Das Anfahren von beiden Seiten deckt auch das Spiel im Gelenk auf. Würde man mit der Kalibrierlehre testen, bliebe ein Fehler der Lehre unsichtbar. Zum Vergleich: eine IMU lag bis 6,4° daneben. | Q15, Herleitung | 6.3, 6.7 |
| A4 | Der Tiefensensor misst die Einschubtiefe ausreichend genau | mittlerer Fehler ≤ 10 mm, Ausgabe in 1 mm Schritten (vorläufig, O6) | Soll | Nach der Kalibrierung 100, 125, 150, 175 und 200 mm mit dem Messschieber einstellen, je 10 Messungen bei normalem Raumlicht. Bestanden, wenn der mittlere Fehler an jeder Stelle ≤ 10 mm ist. | Bei 30° verschiebt ein Tiefenfehler von 10 mm die Spitze um 5 mm, also um den Radius des kleinsten Ziels. Das Datenblatt nennt bis ±25 mm bei Umgebungslicht. Ob die Kalibrierung reicht, zeigt erst die Messung. Wenn nicht, gilt der Betrieb mit fester Tiefe. | Q18, Herleitung | 6.2, 12 |
| A5 | Der Controller liefert Winkelwerte schnell genug | ≥ 50 Hz / 100 Hz | Muss / Soll | 60 s aufzeichnen, Abstände der Zeitstempel auswerten, 3 Wiederholungen. Bestanden, wenn der mittlere Abstand ≤ 20 ms (Muss) oder ≤ 10,5 ms (Soll) ist. | SPARC wertet bis 10 Hz aus, dafür reichen nach dem Abtasttheorem 20 Hz. TrEndo und Heiliger nutzen 100 Hz. Der Tiefensensor schafft höchstens 50 Hz und darf langsamer sein. | Q04, Q13, Q15, Q18 | 6.5 |
| A6 | Die Anzeige folgt der Bewegung ohne störende Verzögerung | < 100 ms / ≤ 50 ms | Muss / Soll | Stab und Bildschirm zusammen mit 240 Bildern pro Sekunde filmen, 10 ruckartige Bewegungen, Bilder zählen (1 Bild sind 4,2 ms). Bestanden, wenn der Mittelwert den Wert einhält. | Die Leistung sinkt ab 105 ms zusätzlicher Latenz, das sind dort 160 ms insgesamt. Anfänger bemerken die Verzögerung ab 45 ms zusätzlich, also etwa 100 ms insgesamt. | Q16 | 7.1 |
| A7 | Der Nullpunkt bleibt stabil | Abweichung ≤ 1° | Soll | Stab 5 min in der 0° Lehre fixieren, danach 20 volle Schwenks, zurück in die Lehre. Bestanden, wenn der Winkel zu keinem dieser Zeitpunkte mehr als 1° vom Startwert abweicht. | Potis driften nicht wie eine IMU, aber die Verbindung zwischen Achse und Poti kann durchrutschen. 1° sind an der Spitze 2,6 mm. | Annahme, Herleitung | 6.3 |
| A8 | Der Tiefensensor arbeitet nur in seinem gültigen Bereich | Abstand zur Scheibe ≥ 40 mm in jeder Stellung | Muss, sobald der Sensor eingebaut ist | In der CAD Zeichnung prüfen und am Aufbau bei ganz eingeschobenem Stab in 5 Kippstellungen messen. Bestanden, wenn alle Abstände ≥ 40 mm sind. | Unter 4 cm misst der Sensor laut Datenblatt nicht genau. | Q18 | 6.7 |
| A9 | Der Messbereich der Einschubtiefe passt zum Spielfeld | 100 bis 200 mm unter dem Drehpunkt | Soll | Stab mit dem Messschieber auf 100 und 200 mm stellen, je 3 mal. Bestanden, wenn beide Stellungen erreichbar sind und einen gültigen Messwert liefern. | 200 mm braucht man, um den Boden auch bei ±30° in beiden Achsen zu erreichen. 100 mm erlaubt, die Spitze in der Mitte 50 mm anzuheben. Bei 45° seitlich wären es 245 mm, dann muss der Stab länger werden. | Herleitung | 6.6 |
| A10 | Die Spitze zittert in Ruhe nicht | Standardabweichung ≤ 1 mm je Achse bei 150 mm Tiefe / Scheinweg nach Filterung ≤ 5 mm pro Sekunde | Muss / Soll | Stab fixieren, 10 s aufzeichnen, in 5 Stellungen. Bestanden, wenn alle 5 Stellungen den Wert einhalten. | Ein Wandlerschritt sind 0,7 mm an der Spitze. Schon das Flackern um einen Schritt erzeugt ungefiltert rund 60 mm Scheinweg pro Sekunde, mit 6 Hz Tiefpass etwa 3 mm (eigene Simulation). Auch LAPKaans fand Rauschen bei ruhendem Instrument. | Q14, Q25, Herleitung | 6.5, 8.2 |
| A11 | Der Stab gleitet leicht durch die Führung | Kraft ≤ 3 N | Soll | Stab mit einer Federwaage langsam ziehen und schieben, je 10 mal über 100 mm. Bestanden, wenn kein Wert über 3 N liegt. | Echte Trokare haben 0,25 bis 3,0 N Reibung. Mehr wäre unrealistisch schwer. | Q28 | 6.3 |
| A12 | Der Controller ist schnell einsatzbereit | Kalibrierung ≤ 2 min, vom Einstecken bis zum Spielstart ≤ 5 min | Soll | 3 Personen, die das Gerät nicht gebaut haben, folgen nur der Anleitung auf dem Bildschirm. Bestanden, wenn alle beide Zeiten einhalten. | Die Kalibrierung hat 7 Stellungen. 2 min sind etwa 17 s pro Stellung. Mit 30 s wären es nur 4 s pro Stellung. | Annahme | 6.7 |
| A13 | Vom Gerät geht keine Verletzungsgefahr aus | Laserklasse 1 ohne Zusatzoptik, Kantenradius ≥ 1 mm, nur USB Versorgung mit ≤ 500 mA, Box verrutscht ≤ 2 mm | Muss | Checkliste: Datenblatt und Einbau prüfen, alle Kanten abtasten, Strom mit USB Messgerät messen, 20 volle Schwenks bis zum Anschlag. Bestanden, wenn alle 4 Punkte erfüllt sind. | Der Sensor ist Klasse 1 nach IEC 60825-1, solange keine Optik den Strahl bündelt. Die übrigen Werte sind Annahmen. | Q18, Annahme | 6.3, 6.4 |
| A14 | Der Controller bleibt günstig | Summe aller gekauften Teile < 50 €, Arduino Nano vorhanden und nicht mitgerechnet | Muss | In `teileliste.md` für jedes gekaufte Teil Preis und Beleg eintragen, auch Kabel und Schrauben. Bestanden, wenn die Summe < 50 € ist. | Der niedrige Preis ist der Kern unserer Lücke gegenüber Simulatoren ab etwa 1.000 €. Der Nano steht in der Teileliste als vorhanden, so bleibt die Rechnung offen. Die Teileliste schätzt 30 bis 55 €. Die Grenze hält also nur, wenn Holz, Druck oder Kleinteile aus der Uni kommen. | Q08, Annahme | 2, 6.3 |

## 3. Spiel

| ID | Anforderung | Wert und Einheit | Priorität | Testmethode | Begründung | Quelle | Bezug |
|---|---|---|---|---|---|---|---|
| A15 | Das Spiel bildet den Fulcrum Effekt in beiden Achsen richtig ab | 4 von 4 Richtungen gespiegelt, berechnete Spitze weicht ≤ 0,1 mm von der Handrechnung ab | Muss | Hand nach links, rechts, vorn und hinten bewegen und die Richtung am Bildschirm notieren. Dazu 9 Winkelpaare automatisch gegen die Formel aus 6.6 rechnen. Bestanden, wenn alles stimmt. | Das ist das zentrale Trainingsziel. In 6.6 steht das Minuszeichen nur bei x, das Vorzeichen von y hängt vom Einbau ab und wird leicht falsch. | Q01, Q14 | 2, 6.6 |
| A16 | Das Bild läuft flüssig | ≥ 30 / ≥ 60 Bilder pro Sekunde | Muss / Soll | Bildzeiten in Level 3 und 5 mit Ghost mitschreiben, je 3 Läufe auf einem normalen Laptop. Bestanden, wenn 95 % der Bilder ≤ 33,3 ms (Muss) oder ≤ 16,7 ms plus 2 ms Toleranz (Soll) brauchen. | 33 ms pro Bild passen zusammen mit 10 ms Abtastung und 3 ms Übertragung in die Grenze von A6. | Q16, Herleitung | 7.1 |
| A17 | Kollisionen werden richtig erkannt und gezählt | Toleranz 0,5 mm, bis 500 mm/s, Anzeige im nächsten Bild, Aufenthaltsdauer auf 0,05 s genau | Muss | 30 programmierte Pfade: 10 dringen 0,5 mm ein, 10 laufen mit 0,5 mm Abstand vorbei, 10 queren eine Zone mit 500 mm/s. Dazu Wiedereintritt nach 0,1 s (zählt nicht) und 0,3 s (zählt) sowie 1 s Aufenthalt in einer Zone. Bestanden, wenn alle Ergebnisse stimmen. | Bei 500 mm/s und 100 Hz liegen 5 mm zwischen zwei Messpunkten, eine dünne Nervenlinie würde übersprungen. Deshalb muss die Strecke zwischen den Punkten geprüft werden, nicht nur der Punkt. Die Dauer zählt, weil jede Sekunde in der Zone 2 Punkte kostet. | Herleitung, Annahme | 7.3, 8.3 |
| A18 | Treffer werden nach einer festen Regel gezählt | 0,5 s ohne Unterbrechung im Zielkreis. Mit Tiefensensor zusätzlich höchstens 10 mm über dem Boden. | Muss | Je 10 programmierte Aufenthalte von 0,4 s und 0,6 s. Bestanden, wenn nur die 10 langen zählen. | Die Regel funktioniert auch ohne Tiefensensor, der nur Soll ist. Die 10 mm entsprechen dem erlaubten Fehler aus A4. | Annahme | 7.3, 7.4 |
| A19 | Jedes Level ist lösbar | kleinstes Ziel Ø ≥ 10 mm, Korridor ≥ 12 mm, alle Ziele innerhalb von ±65 mm um die Mitte | Muss | Ein Skript prüft die Daten aller 5 Level. Bestanden, wenn kein Wert verletzt ist. | Mit ±30° und fester Tiefe von 150 mm sind mindestens ±75 mm mal ±65 mm erreichbar. Im Korridor bleiben der 5 mm breiten Spitze 3,5 mm Luft je Seite. Kleinere Ziele machen die Aufgabe schwerer (Fitts). | Q22, Herleitung | 7.4 |
| A20 | Der Ghost zeigt den Referenzlauf zeitgleich | Abweichung ≤ 33 ms und ≤ 1 mm gegenüber der Aufzeichnung | Muss | Ghost Position bei 3 Läufen mitschreiben und mit der CSV des Referenzlaufs vergleichen. Bestanden, wenn beide Werte immer eingehalten sind. | Ein zu schneller oder verschobener Ghost wäre ein falsches Vorbild. 33 ms sind ein Bild. | Annahme | 7.3, 9 |
| A21 | Das Spiel läuft vollständig mit der Maus | alle 5 Level ohne Arduino spielbar, mit CSV und Score | Muss | Arduino abziehen, jedes Level einmal durchspielen. Bestanden, wenn es 5 gültige Läufe mit CSV und Score gibt. | Absicherung, falls der Controller nicht rechtzeitig fertig wird. Die Maus ist außerdem der Vergleich in A35. | Annahme | 6.8 |

## 4. Datenaufzeichnung

| ID | Anforderung | Wert und Einheit | Priorität | Testmethode | Begründung | Quelle | Bezug |
|---|---|---|---|---|---|---|---|
| A22 | Bei der Übertragung gehen kaum Daten verloren | ≤ 1 % fehlende Zeilen, keine Lücke > 100 ms | Muss | Jede Zeile bekommt eine laufende Nummer. 3 Aufzeichnungen von je 5 min, fehlende Nummern zählen. Bestanden, wenn beide Werte eingehalten sind. | Eine Zeile hat etwa 34 Byte, bei 100 Hz also 3.400 Byte pro Sekunde. 9.600 Baud schaffen nur 960, deshalb sind 115.200 Baud nötig. | Herleitung, Annahme | 6.5 |
| A23 | Ein abgezogenes USB Kabel führt nicht zu Datenverlust oder Absturz | Meldung nach ≤ 1 s, Lauf pausiert und wird als ungültig markiert, bisherige Daten bleiben gespeichert | Muss | Kabel 5 mal mitten im Lauf abziehen. Bestanden, wenn das Programm jedes Mal weiterläuft und die CSV lesbar ist. | Ein unbemerkter Abriss würde wie eine ruhige Hand aussehen und den Score verfälschen. | Annahme | 6.5, 8.1 |
| A24 | Jeder Lauf ist allein aus seiner CSV nachvollziehbar | Winkel und Spitze ≤ 0,1 mm, Score ≤ 0,1 Punkte Abweichung beim Nachrechnen | Muss | 5 Läufe (3 Controller, 2 Maus) nur aus der CSV neu berechnen. Bestanden, wenn alle Werte passen und keine Datei überschrieben wurde. | Pflichtinhalt siehe unter der Tabelle. 6.5 verlangt, dass Rohdaten erhalten bleiben. Ohne Rohwerte und Kalibrierung ließe sich ein Lauf später nicht nachrechnen. | Annahme | 6.5, 8.1 |
| A25 | Die Auswertung ist schnell verfügbar | ≤ 5 s nach dem Lauf, mit Score, Fehlerkarte und Replay | Soll | Wartezeit bei 10 Läufen stoppen, davon einer bis zur Grenzzeit. Bestanden, wenn alle ≤ 5 s bleiben. | Wer lange wartet, verliert den Bezug zum Lauf. Risiko DTW: Ein Lauf von 180 s gegen 60 s Referenz braucht in reinem Python auch mit Band etwa 7 s. Mit 20 statt 100 Punkten pro Sekunde sind es 0,5 s (eigene Messung). Die CSV behält alle Punkte. | Q19, Annahme, Herleitung | 7.2, 8.2 |

**Pflichtinhalt jeder CSV (A24):**

1. Kopf: Pseudonym, Level, Versuch, Eingabegerät, Datum und Uhrzeit, Softwareversion, Kalibrierwerte, Tiefensensor an oder aus, gültig oder ungültig.
2. Spalten: laufende Nummer, Zeit in ms, beide Rohwerte, beide Winkel in Grad, Tiefe in mm, Markierung neu oder alt, Spitze x, y, z in mm, Taster, aktives Ziel, Kollision.
3. Dateiname mit Eingabegerät, zum Beispiel `P07_L3_V02_controller.csv`. Sonst überschreiben sich Läufe mit Maus und Controller.

## 5. Bewertung und Feedback

| ID | Anforderung | Wert und Einheit | Priorität | Testmethode | Begründung | Quelle | Bezug |
|---|---|---|---|---|---|---|---|
| A26 | Zeit, Weglänge, Kollisionen und Score werden richtig berechnet | Abweichung ≤ 1 % vom bekannten Ergebnis | Muss | 5 künstliche Läufe mit bekannter Lösung. Beispiel Weg: Kreis mit 50 mm Radius ergibt 314,2 mm. Beispiel Score aus 8.3: Referenz 20 s, Grenzzeit 60 s, eigener Lauf 35 s mit 2 Kollisionen und 1 s in der Sperrzone ergibt 13 Punkte und einen Score von 32,5. Bestanden, wenn alle 5 stimmen. | Ein Rechenfehler im Score macht jedes Feedback falsch. Die Beispiele lassen sich von Hand nachrechnen. | Q06, Q11 | 8.2, 8.3 |
| A27 | Die Glätte (SPARC) stimmt mit dem Referenzcode überein | Abweichung ≤ 1 % | Soll | 10 Geschwindigkeitsprofile mit unserem Code und dem Code der Autoren rechnen, gleiche Einstellungen (Schwelle 0,05, Grenze 20π). Bestanden, wenn alle 10 passen. | Die Formel ist anspruchsvoll, der Referenzcode ist öffentlich: https://github.com/siva82kb/SPARC | Q04 | 8.2 |
| A28 | Die Abweichung zum Ghost (DTW) liefert bei bekannten Kurven das erwartete Ergebnis | gleiche Kurve 0 mm, gleicher Weg mit halbem Tempo ≤ 0,5 mm, um 10 mm versetzte Gerade 10 mm ± 1 %, jeweils Mittel pro Punktpaar | Soll | 3 Testkurven automatisch rechnen. Bestanden, wenn alle 3 stimmen. | DTW soll den Weg vergleichen, nicht das Tempo. Das Band muss sich nach der Länge der Läufe richten, weil ein Lauf bis zur dreifachen Referenzzeit dauern darf. | Q19, Herleitung | 8.2 |
| A29 | Der Referenzlauf ergibt 100 Punkte | Score 100 ± 0,1, Referenzlauf ohne Kollision, Lauf bis zur Grenzzeit ergibt 0 | Muss | Den Ghost Lauf jedes Levels selbst auswerten lassen, dazu einen Lauf bis zur Grenzzeit. Bestanden, wenn 100 und 0 herauskommen. | MISTELS setzt 100 gleich einer ausgezeichneten Leistung, abgeleitet aus Ergebnissen sehr guter Assistenzärzte am Ende der Weiterbildung und Fellows. Bei uns heißt 100 nur: so gut wie der geübte Nutzer. Der Ghost Lauf muss auch der Bezugswert im Score sein, und ein Vorbild sollte keine Zone berühren. | Q11, Annahme | 8.3, 9 |
| A30 | Der Score ist bei Wiederholung stabil | Standardabweichung ≤ 10 Punkte | Soll | Eine geübte Person spielt Level 3 nach 3 Eingewöhnungsläufen 5 mal. Bestanden, wenn die Streuung ≤ 10 Punkte ist. | Aus den MISTELS Werten (ICC 0,892, Streuung 21 Punkte) folgt grob ein Messfehler von 7 Punkten. Achtung: Die 5 Punkte Abzug je Kollision sind Rohpunkte. Bei 20 s Referenzzeit senken sie den Score um 12,5, bei 60 s nur um 4,2. | Q11, Herleitung | 8.3, 10 |
| A31 | Das Feedback ist verständlich | mind. 4 von 5 Personen beantworten 3 von 3 Fragen richtig, in ≤ 2 min | Muss | 5 Personen ohne Vorwissen lesen ihre Auswertung und beantworten ohne Hilfe: Wie gut war ich im Vergleich zur Referenz? Was war meine größte Schwäche? Was soll ich beim nächsten Mal ändern? Bestanden, wenn mind. 4 alles richtig beantworten. | Verständliches Feedback ist Teil der Seminaraufgabe. Gemessen wird, ob Nutzer es richtig verstehen, nicht ob es ihnen gefällt. | Annahme | 8.4 |

## 6. Bedienbarkeit

| ID | Anforderung | Wert und Einheit | Priorität | Testmethode | Begründung | Quelle | Bezug |
|---|---|---|---|---|---|---|---|
| A32 | Nutzer bewerten die Bedienbarkeit als gut | SUS Mittelwert ≥ 70 Punkte | Soll | Mind. 5 Personen füllen nach dem Training den SUS Fragebogen aus. Bestanden, wenn der Mittelwert ≥ 70 ist. | Der Durchschnitt über viele Studien liegt bei etwa 70, die Note „gut“ bei 71,4. Bei 5 Personen ist das nur eine Orientierung. | Q23, Q27 | 10 |
| A33 | Neue Nutzer kommen ohne Hilfe zurecht | Level 1 beendet ≤ 10 min nach dem ersten Programmstart | Soll | 5 Personen bekommen nur die Anleitung auf dem Bildschirm, das Team hilft nicht. Bestanden, wenn es mind. 4 schaffen. | Im Skills Lab üben Studierende oft allein. | Annahme | 3, 7.2 |

## 7. Validierung (Pilotstudie)

Diese beiden Punkte sind Erwartungen. Werden sie nicht erfüllt, ist das auch ein Ergebnis und gehört in die Dokumentation. Eine statistische Aussage ist mit so wenigen Personen nicht möglich.

| ID | Anforderung | Wert und Einheit | Priorität | Testmethode | Begründung | Quelle | Bezug |
|---|---|---|---|---|---|---|---|
| A34 | Der Score unterscheidet Anfänger und Geübte | Median der Geübten höher in mind. 4 von 5 Leveln | Soll | Mind. 5 Anfänger und mind. 1 trainiertes Teammitglied, das nicht selbst die Referenz geliefert hat, je Level 1 Eingewöhnungslauf und 3 gewertete Läufe. Vorher festhalten, wer als geübt gilt. Bestanden, wenn der Median in mind. 4 Leveln höher ist. | Beleg nach Messick: Zusammenhang mit anderen Variablen. MISTELS zeigte denselben Unterschied. Die Referenzperson zählt nicht mit, weil sie per Definition bei etwa 100 liegt. | Q09, Q11 | 9, 10 |
| A35 | Der Controller fordert die Umkehrbewegung, die Maus nicht | mind. 4 von 5 Anfängern haben im ersten Lauf mit dem Controller einen niedrigeren Score als mit der Maus | Soll | 5 Anfänger spielen Level 1 mit beiden Geräten, die Reihenfolge wechselt von Person zu Person. Bestanden, wenn es bei mind. 4 Personen so ist. | Zeigt, dass der Controller den Fulcrum Effekt wirklich trainiert. Der Wechsel verhindert, dass Übung das Ergebnis verfälscht. | Q01, Q09 | 6.8, 10 |

## 8. Datenschutz

| ID | Anforderung | Wert und Einheit | Priorität | Testmethode | Begründung | Quelle | Bezug |
|---|---|---|---|---|---|---|---|
| A36 | Es werden keine Klarnamen gespeichert | Eingabe nur im Format P und zwei Ziffern, 0 Namen in allen Dateien | Muss | 10 ungültige Eingaben testen (zum Beispiel „Samy“, „P7“, leer). Danach den Datenordner nach den Namen aller Testpersonen durchsuchen. Bestanden, wenn alle abgelehnt werden und es 0 Treffer gibt. | Ein freies Textfeld lädt dazu ein, den Namen einzutragen. Pseudonyme Daten bleiben personenbezogen, die Namensliste liegt deshalb getrennt auf Papier. | Q29 | 11 |
| A37 | Ohne Einwilligung startet kein Lauf | 0 Läufe ohne Haken, 1 unterschriebenes Formular pro Pseudonym | Muss | 5 Startversuche ohne Haken. Am Ende Formulare und Pseudonyme zählen. Bestanden, wenn kein Lauf startet und beide Zahlen gleich sind. | Wer Daten auf Grundlage einer Einwilligung verarbeitet, muss sie nachweisen können. Der Haken allein belegt nicht, wer zugestimmt hat. | Q29 | 7.2, 11 |

## 9. Quellen, die noch zu prüfen sind

| Quelle | Was fehlt |
|---|---|
| Q01 | PDF fehlt noch (O2), betrifft A15 und A35 |
| Q28, Reibung in Trokaren | Nur die Zusammenfassung gelesen, Volltext noch prüfen, betrifft A11 |
| ISO/IEC/IEEE 29148, Requirements Engineering | Mögliche Grundlage für unsere Prüfkriterien. Noch nicht geprüft, deshalb noch ohne Nummer |

## 10. Umsetzbarkeit und Reihenfolge

| Einstufung | Anforderungen |
|---|---|
| realistisch | alle, die hier nicht genannt sind |
| mühsam | A3, A4, A7, A9, A10 (Mechanik und Rauschen), A14 (Kosten), A25 (DTW Laufzeit), A27 (SPARC), A30 (Kollisionen wiegen in kurzen Leveln schwer) |
| sehr schwierig | keine, seit die Messungen mit Chirurgen der Uniklinik entfallen sind |

**Ohne Controller sofort prüfbar (Software, Maus):** A15 (Rechenteil), A16 bis A21, A24 (Läufe mit Maus), A25 bis A29, A36, A37. Diese Punkte können vor und während der Weihnachtspause fertig werden.

**Erst mit Controller prüfbar:** A1 bis A14, A22, A23, A35 und der Richtungstest aus A15.

**Mit Testpersonen, ab etwa Mitte Januar:** A12, A30 bis A35.

## 11. Abdeckung der Muss Punkte aus Abschnitt 4 der Produktbeschreibung

| Muss Punkt | Anforderungen |
|---|---|
| Controller misst zwei Kippwinkel | A1, A3, A5, A10 |
| 2D Spiel mit 5 Leveln, Zielen und Hindernissen | A15, A16, A18, A19 |
| Kollisionserkennung | A17 |
| Aufzeichnung mit Zeitstempel (CSV) | A22, A23, A24 |
| Score und Auswertung nach jedem Lauf | A26, A29, A31 |
| Ghost als Wiedergabe eines Referenzlaufs | A20 |
| Maus als Vergleich und Plan B | A21 |
