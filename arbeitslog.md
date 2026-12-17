# Arbeitslog

Jede Sitzung bekommt eine Zeile, die neueste steht unten. Arbeit mit einer KI verweist auf die Datei in `ki_chats/`.

| Datum | Wer | Was | Ergebnis / Dateien |
|---|---|---|---|
| bis 06.11.2026 | alle | Team gefunden und im eLearning gewählt | |
| bis 11.11.2026 | alle | In die Themen eingelesen, Prioritätenliste eingetragen: 3, 2, 7, 4, 6, 1, 8 (Thema 5 bewusst weggelassen) | |
| 13.11.2026 | alle | Themenvergabe im Seminar: Thema 2 Surgical Training Simulator zugeteilt | |
| 03.12.2026 | Samy | Aufgabenstellung mit KI analysiert, Zeitplan bis zum Statusinterview und Doku Struktur geplant | `ki_chats/20261203_Claude_Opus5.5_Samy_Aufgabenanalyse_und_Rechercheplan.pdf` |
| 03.12.2026 | Samy | Projektidee erarbeitet: Laparoskopie Controller und Ghost Modus (siehe Entscheidungen) | gleicher Chat |
| 04.12.2026 | Samy | Rechercheplan für drei Personen erstellt, neun Einstiegsquellen gesammelt, Repository angelegt | Rechercheplan (Claude Doc, Link im README), `quellen/quellen.md` |
| 05.12.2026 | Mariam mit Claude | Paket 1 übernommen; Rechercheplan und Seminarfolien ausgewertet; Einstiegsquellen Paket 1 geprüft. Dabei gefunden: „Gallagher et al. 2000“ im Rechercheplan ist Jordan et al. 2000 (Erstautor Jordan) | `ki_chats/20261205_Claude_Opus5.5_Mariam_Paket1_Medizin_und_Lernen.pdf` |
| 05.12.2026 | Mariam | Quellen beschafft: Peters 2004 über OVGU-VPN (eduVPN), Fried 2004 frei über PMC; Gallagher 1998 und Jordan 2000 laut EZB ohne OVGU-Zugang | heutige Q10 und Q11 als PDF |
| 07.12.2026 | Mariam mit Claude | Volltexte Gallagher 1998 und Jordan 2000 über die Med. Fakultät Magdeburg beschafft; alle vier Volltexte ausgewertet; Paket 1 ausgearbeitet (Grundlagen, Lernprobleme, Studien, FLS, Trainingsmodus, Zielgruppe, Folgerungen für Anforderungen, Grenzen); Vorschlag Peg Transfer wegen Übertrag aufs Knoten (Q11) | `konzept/paket1_medizin_lernen.md`, gleicher KI Chat |
| 10.12.2026 | alle | Spielkonzept im Team festgelegt (siehe Entscheidungen) | |
| 10.12.2026 | Mariam | Paket 1 und Quellen-PDFs an Samy übergeben | `konzept/paket1_medizin_lernen.md` |
| 11.12.2026 | Samy | Paket 3: Quellen für Hardware Anforderungen gesucht (Arbeitsraum am Trokar, Genauigkeit, Abtastrate, Latenz, Sensorvergleich), fünf Paper und zwei Datenblätter ausgewählt | heute Q12 bis Q18 in `quellen/quellen.md`, `ki_chats/20261211_Claude_Opus5.5_Samy_Quellensuche_Hardware_Technik.pdf` |
| 14.12.2026 | Samy | Quellenliste mit Claude geprüft und bereinigt: sieben Dubletten zusammengeführt, doppelte Nummer Q24 aufgelöst, ohne Lücken neu nummeriert (jetzt Q01 bis Q21), Angaben vereinheitlicht und korrigiert (Q03 Band 171, Q09 DOI, Journal bei Q10 und Q11). Zuordnung alt zu neu siehe unten | `quellen/quellen.md`, gleicher KI Chat wie am 11.12.2026 |
| 14. bis 15.12.2026 | Samy mit Claude, Entscheidungen im Team | 18 Quell PDFs ausgewertet, Sensorik und Software entschieden (siehe Entscheidungen), Entwurf der Produktbeschreibung für das Statusinterview erstellt. Dabei gefunden: Anforderung A4 (Tiefe ≤ 2 mm) ist durch keine Quelle gedeckt (Q14 misst Linienlängen, nicht die Tiefe; Q18 nennt bis ±20 mm); Quellennummern in `konzept/anforderungen.md` sind seit der Umnummerierung veraltet; Score Vorschlag nach MISTELS (Q11). Offen: Score Details, Level Begründung, A4, Expertendaten | `konzept/produktbeschreibung.md`, `ki_chats/20261214_Claude_Opus5.5_Samy_Produktbeschreibung.pdf` |
| 16.12.2026 | Samy mit Claude, Entscheidungen im Team | Offene Punkte der Produktbeschreibung entschieden (Score, Level, A4, ein Instrument; siehe Entscheidungen). Anforderungen Paket 3 angepasst (A4, Quellennummern korrigiert), Notiz zu Q14 korrigiert, nicht gewählte Varianten in `verworfen/` eingetragen, Tabelle „Offene Punkte“ angelegt | `konzept/produktbeschreibung.md`, `konzept/anforderungen.md`, `quellen/quellen.md`, `verworfen/verworfen.md`, gleicher KI Chat |
| 16.12.2026 | Saif mit Claude | Paket 2: zwei Quellen ergänzt, Derossis 1998 für Grenzzeit und Strafwerte des Scores (O5) und Winter 2009 für Butterworth Tiefpass und Grenzfrequenz | Q22 und Q23 in `quellen/quellen.md`, wieder entfernt (siehe nächste Zeile) |
| 16.12.2026 | Saif mit Claude | Offener Punkt O3 teilweise: Fitts 1954 (Q22) und SUS nach Brooke 1996 (Q23) als Quellen ergänzt. Sie ersetzen die kurz zuvor eingetragenen Q22 (Derossis 1998) und Q23 (Winter 2009). Fitts und Posner 1967 und die Datenblätter ATmega328P und Poti waren kurz als Q23 bis Q26 eingetragen und wurden wieder entfernt, sie bleiben in O3 offen | Q22 und Q23 in `quellen/quellen.md` |
| 16.12.2026 | Saif mit Claude | Offene Punkte bearbeitet: Vorschlag für Grenzzeit und Strafwerte (O5), Teileliste (O7), Quellenverweise Q22 (Fitts, Level 2) und Q23 (SUS) in der Produktbeschreibung nachgetragen. Auf Saifs Entscheidung O3 abgeschlossen: Fitts und Posner 1967 (Q24), Datenblätter ATmega328P (Q25) und Poti (Q26) wieder ergänzt; Entwurf der Level Begründung (O4) | `konzept/produktbeschreibung.md`, `konzept/teileliste.md`, `quellen/quellen.md` |
| 16.12.2026 | Saif mit Claude | O5 Abzüge als Punkte formuliert; O9 verworfen: Expertendaten aus der Uniklinik gestrichen, Referenz durch geübtes Teammitglied | `konzept/produktbeschreibung.md`, `verworfen/verworfen.md` |
| 16.12.2026 | Saif mit Claude | Vier Skizzen erstellt: Aufbau des Controllers, Systemübersicht, Spielbildschirm, Level | `konzept/skizzen/` |
| 16.12.2026 | Mariam mit Claude | Quellennummern in Paket 1 an die Umnummerierung angepasst; Q01 und Q02 als PDF abgelegt (O2); Level Begründung in Produktbeschreibung 7.4 geprüft und überarbeitet (O4); KI Chats abgelegt (gekürzt um private Teile wie Login und VPN Einrichtung) | `quellen/pdfs/`, `konzept/produktbeschreibung.md`, `ki_chats/20261216_Claude_Opus5.5_Mariam_Paket1_Review.pdf` |
| 16.12.2026 | Mariam mit Claude | Produktbeschreibung aus Sicht Paket 1 geprüft: Quellenbereich korrigiert, Aussage zu Trainingsboxen berichtigt, Fulcrum Effekt und Komplikationen belegt (Q01, Q02), Feedback und Grenzen ergänzt, 7.4 präzisiert | `konzept/produktbeschreibung.md` |
| 16.12.2026 | Samy mit Claude | Anforderungen A1 bis A37 mit Wert, Testmethode, Begründung und Quelle formuliert, A1 bis A8 überarbeitet. Produktbeschreibung (6.5, 6.7, 7.3, 8.1, 12) und Beschriftungen in Skizze 1 und 3 angeglichen, Quellen Q27 bis Q29 und Termine im README ergänzt, KI Chats von Samy abgelegt | `konzept/anforderungen.md`, `konzept/produktbeschreibung.md`, `konzept/skizzen/`, `quellen/quellen.md`, `ki_chats/20261216_Claude_Opus5.5_Samy_Anforderungen.pdf` |
| 17.12.2026 | Samy mit Claude | Vorbereitung auf das Statusinterview (Pitch, Kernzahlen, mögliche Fragen, Quiz). Doku angeglichen: Nummern der offenen Punkte in Anforderungen und Teileliste korrigiert, erledigten Hinweis zum PDF von Q01 entfernt, fehlendes PDF zu Q21 als O10 aufgenommen, Quellenbereich (Q01 bis Q29), Testbereich (A1 bis A37) und Status der Scorewerte in der Produktbeschreibung aktualisiert | `konzept/anforderungen.md`, `konzept/teileliste.md`, `konzept/produktbeschreibung.md`, `arbeitslog.md`, gleicher KI Chat wie am 14.12.2026 |

## Entscheidungen

| Datum | Entscheidung | Begründung | Wer | Status |
|---|---|---|---|---|
| 03.12.2026 | Steuerung über einen selbstgebauten Laparoskopie Controller statt Maus und Tastatur | Ein Trainingsgerät soll dieselben Bewegungen verlangen wie der echte Eingriff. Der Maus fehlen der Drehpunkt am Trokar und die spiegelverkehrte Bewegung (Fulcrum Effekt). | Samy | vom Team bestätigt |
| 03.12.2026 | Ghost Modus als Teil des Feedbacks | Lernende sehen direkt, wo und wie sie von einem Referenzlauf abweichen, statt nur einen Score zu bekommen. | Samy | vom Team bestätigt |
| 03.12.2026 | Maus bleibt als Vergleich und Plan B | Der Vergleich Maus gegen Controller wird ein Testpunkt; außerdem Absicherung, falls die Hardware ausfällt. | Samy | vom Team bestätigt |
| 10.12.2026 | Spielkonzept: Trokar an einer Box, Ziele und Hindernisse als kritische Strukturen, Score auf Basis der Expertenzeit, Training der invertierten Bewegung, voraussichtlich 5 Level | Das Spiel soll genau die Fertigkeit trainieren, die den Einstieg in die Laparoskopie erschwert: die spiegelverkehrte Bewegung am Drehpunkt (Fulcrum Effekt) | Team | beschlossen |
| 14.12.2026 | Quellenliste bereinigt und ohne Lücken neu nummeriert | Dubletten und eine doppelte Nummer hätten zu falschen Verweisen geführt. Neu nummeriert wurde jetzt, weil noch keine PDFs abgelegt waren und die Anforderungen ohnehin neu erarbeitet werden. | Samy | umgesetzt, Team informieren |
| 15.12.2026 | Freiheitsgrade: zwei Kippwinkel Muss, Einschubtiefe Soll, Greifen per Taster Kann, Rotation um die Schaftachse vorerst nicht | Für die Position der Spitze im 2D Spiel reichen die Winkel; die Tiefe bringt die Skalierung (Q14); die Rotation ist in 2D kaum sichtbar | Team | beschlossen |
| 15.12.2026 | Sensorik Variante B: zwei Potentiometer im Kardangelenk für die Kippwinkel, VL53L1X für die Tiefe | Winkel absolut und ohne Drift, so gebaut beim ADEPT (Q08); eine IMU driftet und braucht Sensorfusion (Q15, Q17); die Mechanik ist mühsam, aber mit 3D Drucker und Werkstatt lösbar | Team | beschlossen |
| 15.12.2026 | Software in Python mit Pygame | Claude Code kann reinen Code selbst schreiben, starten und testen; Spiel, Aufzeichnung und Auswertung laufen in einer Sprache; Unity und Godot sind stark auf ihren Editor ausgerichtet | Team | beschlossen |
| 16.12.2026 | Score nach dem MISTELS Prinzip: 100 · (Grenzzeit − eigene Zeit − Strafpunkte) / Wert des Experten; Weglänge, Glätte und DTW getrennt als Bewegungsprofil | validiertes Verfahren aus FLS (Q11); eigene Gewichte wären nicht begründbar; Grenzzeit und Strafwerte legt Paket 2 fest | Team | beschlossen |
| 16.12.2026 | 5 Level: Orientierung, Präzision, Sperrzonen, Gefäß folgen, Transfer | steigende Schwierigkeit, Level 5 angelehnt an den Peg Transfer (Q11) | Team | beschlossen, Begründung durch Paket 1 am 16.12.2026 geprüft (Q01, Q02, Q11, Q22, Q24) |
| 16.12.2026 | A4 Tiefengenauigkeit von Muss auf Soll, Zielwert nach eigener Messung am Prototyp | keine Quelle deckt 2 mm; Datenblatt nennt bis ±20 mm (Q18); die 0,94 mm aus Q14 gelten nicht für die Tiefe | Team | beschlossen |
| 16.12.2026 | Nur ein Instrument, als Grenze dokumentiert | Fokus auf den Fulcrum Effekt, Budget unter 50 €; FLS Übungen sind beidhändig (Q11) | Team | beschlossen |
| 16.12.2026 | Keine Expertendaten aus der Uniklinik; Referenz für Ghost und Score liefert ein Teammitglied nach Training bis zum Plateau, gekennzeichnet als „geübter Nutzer“ | Ethik, Einwilligung und Kliniktermine sind im Projektzeitraum kaum zu schaffen; Grenze in der Produktbeschreibung dokumentiert | Saif | vom Team bestätigt |

## Offene Punkte

Erledigte Punkte bleiben stehen und bekommen das Datum in „Erledigt am“.

| Nr | Seit | Offener Punkt | Wer | Status | Erledigt am |
|---|---|---|---|---|---|
| O1 | 16.12.2026 | KI Chat vom 14. bis 16.12.2026 als PDF in `ki_chats/` ablegen | Samy | erledigt | 16.12.2026 |
| O2 | 15.12.2026 | Quellen ergänzen: Fitts, Fitts und Posner, SUS Fragebogen, Datenblätter ATmega328P und Poti | alle | erledigt: Q22 bis Q26, Poti Datenblatt stellvertretend bis das gekaufte Poti feststeht | 16.12.2026 |
| O3 | 16.12.2026 | Level mit Fitts und Posner begründen | Paket 1 | erledigt: Begründung in Produktbeschreibung 7.4 geprüft und überarbeitet(Q01, Q02, Q11); Q22 und Q24 noch nicht im Volltext geprüft | 16.12.2026 |
| O4 | 16.12.2026 | Grenzzeit und Strafwerte für den Score festlegen | Paket 2 | von Saif festgelegt (Produktbeschreibung 8.3): Grenzzeit 3 × Expertenzeit, 1 Punkt je Sekunde darunter, −5 Punkte je Kollision, −2 Punkte je Sekunde in der Sperrzone, Stopp bei der Grenzzeit, Anzeige als Punkte und als Score (Experte = 100); Bestätigt vom Team | 16.12.2026 |
| O5 | 16.12.2026 | Zielwert für A4 nach der ersten Messung am Prototyp festlegen | Paket 3 | offen | |
| O6 | 15.12.2026 | Teileliste erstellen und bestellen | Paket 3 | Teileliste erstellt (`konzept/teileliste.md`), Bestellung offen | |
| O7 | 15.12.2026 | Kardangelenk in CAD entwerfen, mit den Kontakten aus dem Maschinenbau | Paket 3 | offen | |
| O8 | 15.12.2026 | Expertendaten: Kontakt zur Uniklinik herstellen, Ethik und Einwilligung mit Knüppel klären | alle | entfällt: Idee verworfen, Referenz liefert ein geübtes Teammitglied (siehe Entscheidungen) | 16.12.2026 |
| O9 | 16.12.2026 | Status der Entscheidungen vom 03.12.2026 bestätigen | Team | erledigt | 14.12.2026 |
| O10 | 14.12.2026 | PDF zu Q21 (Salmoni 1984, Guidance Hypothese) beschaffen; Q01 und Q02 liegen seit 16.12.2026 vor | Paket 1 | offen | |

## Umnummerierung der Quellen am 14.12.2026

KI Chats und Notizen vor diesem Datum verwenden noch die alten Nummern.

Hinweis: `konzept/anforderungen.md` nutzte noch die Nummern aus dem KI Chat vom 11.12.2026 (dort Q10 bis Q16 für die heutigen Q12 bis Q18). Am 16.12.2026 korrigiert.

| Alte Nummer | Neue Nummer | Quelle |
|---|---|---|
| Q01 bis Q09 | unverändert | |
| Q10 | in Q01 aufgegangen | Gallagher 1998 |
| Q11 | in Q02 aufgegangen | Jordan 2000 |
| Q12 | Q10 | Peters 2004 |
| Q13 | Q11 | Fried 2004 |
| Q14 | Q12 | Lum 2006 |
| Q15 | Q13 | Chmarra 2006 (TrEndo) |
| Q16 | Q14 | Olivas-Alanis 2020 (LAPKaans) |
| Q17 | Q15 | Heiliger 2023 |
| Q18 | Q16 | Kumcu 2017 |
| Q19 | Q17 | Datenblatt BNO055 |
| Q20 | Q18 | Datenblatt VL53L1X |
| Q21 | in Q03 aufgegangen | Oropesa 2011 |
| Q22 | in Q04 aufgegangen | Balasubramanian 2015 |
| Q23 | in Q05 aufgegangen | Melendez-Calderon 2021 |
| Q24 (Chmarra 2010) | in Q06 aufgegangen | Chmarra 2010 |
| Q25 | in Q07 aufgegangen | Gao 2014 (JIGSAWS) |
| Q26 | Q19 | Sakoe, Chiba 1978 |
| Q27 | Q20 | Eiter, Mannila 1994 |
| Q24 (Salmoni 1984, doppelt vergeben) | Q21 | Salmoni et al. 1984 |
