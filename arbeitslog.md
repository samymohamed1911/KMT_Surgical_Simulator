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
| 11.12.2026 | Samy | Paket 3: Quellen für Hardware Anforderungen gesucht (Arbeitsraum am Trokar, Genauigkeit, Abtastrate, Latenz, Sensorvergleich), fünf Paper und zwei Datenblätter ausgewählt | heute Q12 bis Q18 in `quellen/quellen.md`, `ki_chats/20261211_Claude_Opus5.5_Samy_Quellensuche_Hardware_Technik.pdf` |
| 14.12.2026 | Samy | Quellenliste mit Claude geprüft und bereinigt: sieben Dubletten zusammengeführt, doppelte Nummer Q24 aufgelöst, ohne Lücken neu nummeriert (jetzt Q01 bis Q21), Angaben vereinheitlicht und korrigiert (Q03 Band 171, Q09 DOI, Journal bei Q10 und Q11). Zuordnung alt zu neu siehe unten | `quellen/quellen.md`, gleicher KI Chat wie am 11.12.2026 |

## Entscheidungen

| Datum | Entscheidung | Begründung | Wer | Status |
|---|---|---|---|---|
| 03.12.2026 | Steuerung über einen selbstgebauten Laparoskopie Controller statt Maus und Tastatur | Ein Trainingsgerät soll dieselben Bewegungen verlangen wie der echte Eingriff. Der Maus fehlen der Drehpunkt am Trokar und die spiegelverkehrte Bewegung (Fulcrum Effekt). | Samy | vom Team zu bestätigen |
| 03.12.2026 | Ghost Modus als Teil des Feedbacks | Lernende sehen direkt, wo und wie sie von einem Referenzlauf abweichen, statt nur einen Score zu bekommen. | Samy | vom Team zu bestätigen |
| 03.12.2026 | Maus bleibt als Vergleich und Plan B | Der Vergleich Maus gegen Controller wird ein Testpunkt; außerdem Absicherung, falls die Hardware ausfällt. | Samy | vom Team zu bestätigen |
| 14.12.2026 | Quellenliste bereinigt und ohne Lücken neu nummeriert | Dubletten und eine doppelte Nummer hätten zu falschen Verweisen geführt. Neu nummeriert wurde jetzt, weil noch keine PDFs abgelegt waren und die Anforderungen ohnehin neu erarbeitet werden. | Samy | umgesetzt, Team informieren |

## Umnummerierung der Quellen am 14.12.2026

KI Chats und Notizen vor diesem Datum verwenden noch die alten Nummern.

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
