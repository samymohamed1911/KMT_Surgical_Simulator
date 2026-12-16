# Paket 1: Medizin und Lernen

Verantwortlich: Mariam · Stand: 16.12.2026 (Quellennummern nach Umnummerierung vom 14.12.2026; nach Review korrigiert)
Ziel: Anwendungskontext (Folie 16) + medizinische Begründung für Übung und Controller

Legende: **[Qxx]** = Quelle in quellen.md (Volltext gelesen) · **[prüfen]** = Quelle fehlt noch · **[Annahme]** = eigene Festlegung

---

## 1. Laparoskopie: Grundlagen

- Minimalinvasive Chirurgie: Instrumente und Kamera über Trokare (Zugänge in der Bauchwand), Bild auf einem Monitor [Q01, Q11]
- Typische Eingriffe: Gallenblase (Cholezystektomie), Leistenhernie, Fundoplicatio, gynäkologische OPs [Q02, Q11]
- Bei der Gallenblasen-OP hatte die Laparoskopie die offene OP schon 1998 fast ersetzt [Q01]
- Freiheitsgrade: Trokare sind fest in der Bauchwand → weniger Freiheitsgrade als bei offener OP [Q11]
  - 2× Schwenken, Drehen, Einschieben (+ Greifen) [prüfen: genaue Zählung]

## 2. Warum das Lernen schwer ist

| Problem | Erklärung | Quelle |
|---|---|---|
| Fulcrum-Effekt | Bauchwand/Trokar = Drehpunkt → Hand nach rechts = Spitze nach links, auch vor/zurück umgekehrt | [Q01, Q02] |
| Monokulares Bild | Kein binokulares Sehen → Tiefe muss aus 2D-Monitor erschlossen werden | [Q01, Q02, Q11] |
| Fehlende Haptik | Lange Instrumente → kaum Tastrückmeldung | [Q01, Q11] |
| Verstärkung | Lange Instrumente verstärken Zittern und Bewegungen | [Q11] |
| Weniger Freiheitsgrade | Feste Trokarposition | [Q11] |

- **Der Fulcrum-Effekt ist das größte Problem**, nicht die fehlende 3D-Sicht [Q01, Q02]
- Er erzeugt einen Konflikt zwischen dem, was man sieht, und dem, was der Körper spürt (Propriozeption) [Q01, Q02]
- Er lässt sich **nicht durch Aufmerksamkeit ausgleichen**, nur durch Automatisierung über lange Übung [Q02]
- Komplikationen passieren am häufigsten bei den **ersten 10 Eingriffen** [Q01, Q02]; 90 % der Gallengangsverletzungen in den ersten 30 Fällen (Southern Surgeons Club 1995, zitiert in Q02)
- Ca. 10 % der Menschen lernen es sehr schnell, 80 % langsam aber stetig, ca. 10 % kommen mit der 2D-Umgebung grundsätzlich nicht zurecht (Tendick, zitiert in [Q10])
- → Diese Fähigkeiten sollten **außerhalb des OPs** gelernt werden [Q02, Q10, Q11]

### Q01: Gallagher et al. 1998 (Volltext)

- 22 Laien (11 Frauen, 11 Männer, Ø 23 Jahre), keine Endoskopie-Erfahrung, nur Rechtshänder
- Psychometrische Tests vorher (Händigkeit, Auge-Hand-Koordination, Geschicklichkeit, Raumvorstellung) → Gruppen gleich
- Aufgabe: in 2 Minuten so viele Schnitte wie möglich in 1-cm-Felder auf Papier, in einer Laparoskopie-Box
- Studie 1: 16 Personen, 10 Durchgänge · Studie 2: 6 Personen, 50 Durchgänge (5 pro Tag, 10 Tage)
- Gruppe „normales Bild“ vs. „y-Achse gespiegelt“ (gleicht den Fulcrum-Effekt aus)
- **Ergebnis:**
  - Gespiegelte Gruppe: deutlich mehr korrekte Schnitte (p = 0,0001), besserer Start und schnelleres Lernen
  - Normale Gruppe: in den ersten 10 Durchgängen fast so viele falsche wie richtige Schnitte
  - Vorteil hielt über alle 50 Durchgänge an → das Gehirn kann den Effekt nur schwer durch Übung ausgleichen
- **Erklärung:** Das gespiegelte Bild passt zur Propriozeption (Körpergefühl): Hand geht nach rechts, Bild auch

### Q02: Jordan et al. 2000 (Volltext)

- 32 Laien (16 Frauen, 16 Männer, Ø 21 Jahre)
- 4 Trainingsgruppen: binokular (direkte Sicht), gespiegelt, normal laparoskopisch, **zufällig wechselnd** (normal/gespiegelt)
- 10 × 2 Minuten Schneideübung, danach 1 Test unter **normalen** Laparoskopie-Bedingungen
- **Ergebnis:**
  - Im Training: binokular am besten, wechselnd am schlechtesten
  - **Im Test: wechselnd am besten**, dann normal, gespiegelt, binokular am schlechtesten
  - Direkte Sicht → kaum laparoskopisch nutzbare Fähigkeit gelernt
- **Erklärung der Autoren:**
  - Diskriminationslernen: Durch den Wechsel erkennt man den Unterschied und wird sich des Fulcrum-Effekts bewusst
  - Mehr Anstrengung im Training → besserer Transfer
- ⚠️ Im Rechercheplan steht „Gallagher et al. 2000“, Erstautor ist aber **Jordan**

**Wichtig für unser Design:**
- Wer im Training schlechter ist, kann im Test besser sein → Trainings-Score nicht mit Lernerfolg verwechseln
- Training muss mit Monitorbild stattfinden, nicht mit direkter Sicht [Q02]

## 3. Lerntheorie

**Automatisierung** [Q02]: Ziel ist, dass der Fulcrum-Effekt automatisch ausgeglichen wird, ohne nachzudenken

**Motorisches Lernen nach Fitts & Posner (1967)** [Q24]:
1. Kognitiv: bewusst, viele Fehler
2. Assoziativ: verfeinern
3. Autonom: automatisch

**Feedback:**
- Feedback gehört zu jedem Lernsystem, deshalb hat jede FLS-Übung Metriken [Q10]
- Formativ (Rückmeldung zum Lernen) vs. summativ (Abschlussbewertung) [Q11]
- Feedback muss **verständlich** sein: „Knoten ist gerutscht“ hilft, „Winkel-Weglänge zu lang“ nicht [Q11, Diskussionsbeitrag]
- Training bis zu einem **Zielniveau** (Kriterium), nicht für eine feste Zeit [Q11, Diskussionsbeitrag]
- Guidance-Hypothese: zu viel Feedback während der Übung macht abhängig [Q21]; Knowledge of Results / Knowledge of Performance [prüfen]

## 4. Etablierte Übungen: FLS

- FLS: Ende der 1990er von SAGES entwickelt [Q10]
- 4 Prinzipien [Q10]: Wissen + Handfertigkeit · nur was speziell für Laparoskopie ist · keine bestimmte OP oder Körperregion · Lernen **und** Bewertung
- Manueller Teil = MISTELS (McGill) [Q10, Q11]
- Ursprünglich 7 Übungen, 2 gestrichen (Clip, Netz), weil sie nichts Zusätzliches unterschieden und Verbrauchsmaterial kosteten [Q10, Q11]
- Physischer Simulator statt VR gewählt: günstig, tragbar, reproduzierbar, echte Instrumente [Q10, Q11]

| Übung | Was gemacht wird | Trainierte Fähigkeit | Quelle |
|---|---|---|---|
| Peg Transfer | 6 Ringe links greifen, in der Luft an die rechte Hand übergeben, rechts aufstecken, dann zurück | Tiefenwahrnehmung, räumliches Sehen, beidhändige Koordination; wie Nadelübergabe beim Nähen | [Q11] |
| Precision Cutting | Kreis aus aufgehängter Gaze schneiden | Präzision, Zug mit der nicht-dominanten Hand | [Q11] |
| Ligating Loop | Vorgebundene Schlinge auf Markierung setzen + zuziehen | Röhrenstrukturen sicher verschließen | [Q11] |
| Naht intrakorporal | Stich durch Zielpunkte, Knoten mit Instrumenten | Nähen, Knoten | [Q11] |
| Naht extrakorporal | Gleicher Stich, Knoten außen mit Knotenschieber | Knoten mit Knotenschieber | [Q11] |

**Bewertung [Q11]:**
- Pro Übung: Zeitlimit − benötigte Zeit − Fehlerabzüge (z. B. Ring außerhalb des Sichtfelds fallen gelassen)
- Normiert auf den Zielwert sehr guter Chief Residents (Assistenzärzt*innen im letzten Weiterbildungsjahr) und Fellows → 100 = sehr gut

**Belege, dass es funktioniert [Q11]:**
- Peg-Transfer-Score steigt mit Erfahrung: Assistenzärzt*innen im 1.–2. Jahr 42, im 3.–4. Jahr 65, Erfahrene 76 (n = 215)
- Gesamtscore korreliert mit OP-Leistung (r = 0,81 bei n = 19 → ca. 66 % erklärt)
- Zuverlässig: Interrater 0,998, Test-Retest 0,892 (n = 12)

## 5. Welche Übung simulieren wir? (Teamentscheidung 16.12.2026)

**Peg Transfer** [im Team beschlossen am 16.12.2026: Level 5 angelehnt an Peg Transfer]
- Trainiert genau die Grundprobleme: Tiefe, Auge-Hand-Koordination, Instrumentenkontrolle, **Arbeiten mit dem Fulcrum-Effekt** [Q11]
- **Überträgt sich:** 20 Studierende randomisiert, 4 Wochen Peg Transfer → intrakorporales Knoten 12 → 51 Punkte, Kontrolle 1 → 7; Peg-Transfer-Übung war der einzige signifikante Faktor [Q11]
- Einschränkung: Beim extrakorporalen Knoten gab es keinen Vorteil gegenüber der Kontrollgruppe [Q11]
- Virtuell umsetzbar ohne verformbares Gewebe [Annahme]; Nähte sind in VR schwer realistisch darzustellen [Q11]

## 6. Trainingsmodus mit wechselndem Bild

- Zufälliger Wechsel normal/gespiegelt → beste Leistung im Test unter normalen Bedingungen [Q02]
- Ältere Grundlage: Smith & Wargo 1963, täglicher Wechsel war besser als nur gespiegelt (zitiert in Q02)
- → In unserer Software: Modus „Bild zufällig normal/gespiegelt“, am Ende Test im normalen Modus

## 7. Zielgruppe und Kontext

- **Wer:** Medizinstudierende und Assistenzärzt*innen am Anfang [Annahme]; laut Q11 brauchen auch erfahrene Chirurg*innen, die neu umsteigen, diese Fähigkeiten
- **Warum außerhalb des OPs:** weniger Arbeitszeit für Assistenzärzt*innen, teure OP-Zeit, ethisch problematisch, an Patienten zu üben [Q11]
- **Wo:** Skills Lab oder zu Hause; an der McGill University konnten Assistenzärzt*innen günstige Spiegel-Boxtrainer mit denselben Übungen ausleihen [Q11, Diskussionsbeitrag]
- **Vorkenntnisse:** Medizinwissen ja, laparoskopische Handfertigkeit nein [Annahme]

## 8. Was daraus für die Anforderungen folgt

| Folgerung | Quelle |
|---|---|
| Controller muss einen echten Drehpunkt (Trokar) haben → Fulcrum-Effekt | [Annahme, nach Q01, Q02] |
| Maus hat keinen Drehpunkt → nur Vergleich/Plan B | [Annahme, nach Q01, Q02] |
| Training nicht mit „direkter Sicht“, sonst lernt man kaum Laparoskopisches | [Q02] |
| Modus „zufällig gespiegelt“ + Abschlusstest im Normalmodus | [Q02] |
| Übung angelehnt an Peg Transfer; die Übergabe zwischen den Händen entfällt, da nur ein Instrument (Teamentscheidung 16.12.2026) | [Q11] |
| Score: Zeit + Fehlerabzüge, normiert auf Expertenwert | [Q11] |
| Feedback verständlich formulieren, nicht nur Rohwerte | [Q11, Diskussionsbeitrag] |
| Trainieren bis Zielniveau statt fester Zeit | [Q11, Diskussionsbeitrag] |
| Gefahr: Nutzer finden „Abkürzungen“ wie bei einem Videospiel, die gute Scores, aber schlechte Gewohnheiten bringen → Score so gestalten, dass Tricks nicht belohnt werden | [Q11, Diskussionsbeitrag] |

## 9. Grenzen (aus den Quellen)

- Keine Haptik, keine Kraftrückmeldung (VR-Systeme haben oft keine) [Q11]
- Nur Grundfähigkeiten; OP-Leistung hängt auch von Anatomie, Patient, Urteilsvermögen ab (ca. 1/3 nicht durch Simulator erklärt) [Q11, Diskussionsbeitrag]
- Die Studien Q01/Q02 nutzten nur eine einfache Schneideaufgabe mit Laien
- Nur ein Instrument: Ohne Übergabe zwischen den Händen wird die beidhändige Koordination nicht trainiert, obwohl sie ein Kernziel des Peg Transfer ist [Q11]

## 10. Offene Fragen

- Quelle für Knowledge of Results / Knowledge of Performance noch ergänzen
- Genaue Zählung der Freiheitsgrade mit Quelle belegen
- Zielgruppe mit Betreuer abklären
