# KMT Surgical Training Simulator

Teamprojekt im Seminar „Klinische Medizintechnik“, WiSe 2026/27, Otto-von-Guericke-Universität Magdeburg.
Thema 2: Surgical Training Simulator.

## Team

| Name | Paket | Kontakt |
|---|---|---|
| Samy | 3 | samy.mohamed@st.ovgu.de |
| Saif | 2 | saif.mansour@st.ovgu.de |
| Mariam | 1 | mariam.nasr@st.ovgu.de |

Pakete: 1 Medizin und Lernen, 2 Bewertung und Algorithmen, 3 Hardware und Technik. Anforderungen, Validierung, Tests und Grenzen bearbeiten alle gemeinsam.

## Projektidee

Ein virtueller Simulator zum Training laparoskopischer Grundfertigkeiten. Gesteuert wird über einen selbstgebauten Laparoskopie Controller: ein Stab, der durch einen Drehpunkt (Trokar) geführt wird und dessen Bewegung ein Sensor misst. Die Maus dient als Vergleich und als Plan B.

Während der Übung zeichnet die Software die Bewegung des Instruments auf. Danach analysiert sie die Leistung und gibt Feedback, unter anderem über einen Ghost Modus, der den Lauf mit einem Referenzlauf vergleicht.

## Termine

| Datum | Was |
|---|---|
| 13.11.2026 | Themenvergabe, Thema 2 zugeteilt |
| 16.12.2026 | Abgabe der Dokumentation für das Statusinterview (Mail oder eLearning) |
| 18.12.2026 | Statusinterview (Stand, Plan, Doku) |
| 15.01.2027 | Konsultation im Seminarraum (optional) |
| 20.01.2027 | Abgabe der finalen Dokumentation im eLearning |
| 22.01. und 29.01.2027 | Abschlussinterviews |

## Ordnerstruktur

| Ordner / Datei | Inhalt |
|---|---|
| `arbeitslog.md` | Wer hat wann was gemacht, dazu alle Entscheidungen |
| `quellen/quellen.md` | Liste aller Quellen mit Nummer |
| `quellen/pdfs/` | Heruntergeladene Paper, benannt wie `Q01_Autor_Jahr.pdf` |
| `ki_chats/` | Alle KI Chats als PDF |
| `konzept/` | Anforderungen, Skizzen, Entwürfe |
| `verworfen/` | Verworfene und zurückgestellte Ideen mit Begründung |
| `code/` | Prototyp (Simulator und Controller Firmware) |

## Zusammenarbeit

| Was | Wie |
|---|---|
| Kommunikation | Whatsapp Gruppe/Zoom Meetings |
| Aufgabenverteilung | Rechercheplan als Claude Doc: https://claude.ai/artifact/CwhmvhvyMeyNyBjdLCq2QK |
| Versionierung | dieses git Repository, jede Sitzung endet mit einem Commit |

## Regeln für die Doku

1. **Quelle:** eine Zeile in `quellen/quellen.md`, das PDF mit derselben Nummer in `quellen/pdfs/`.
2. **KI Chat:** am Ende als PDF drucken und in `ki_chats/` ablegen, Name nach dem Muster `JJJJMMTT_Tool_Modell_Person_Thema.pdf`.
3. **Arbeitslog:** nach jeder Sitzung eine Zeile in `arbeitslog.md`.
4. **Entscheidungen:** mit Datum und Begründung im Arbeitslog, verworfene Ideen in `verworfen/`.
5. **Commit Nachricht:** sagt, was passiert ist, zum Beispiel „Quelle Q10 ergänzt“.

## Verwendete KI Tools

| Tool | Modell | Wofür | Wer |
|---|---|---|---|
| Claude (claude.ai) | Claude Opus 5.5 | Aufgabenanalyse, Zeitplan, Rechercheplan, Projektidee, Repository Struktur | Samy |
| Claude (claude.ai) | Claude Opus 5.5 | Paket 2 (Metriken, Ghost, Feedback), Quellensuche, offene Punkte, Score Regel, Skizzen | Saif |
| Claude (claude.ai) | Claude Opus 5.5 | Paket 1 (Medizin und Lernen): Quellenbeschaffung und -auswertung, Ausarbeitung, Recherche, Interviewvorbereitung | Mariam |
