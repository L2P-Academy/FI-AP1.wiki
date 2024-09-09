# Fachkompetenz Projektmanagement

Managementbereiche:

* Qualitätsmanagement (Kennzahlen, Tests)
* Kommunikationsmanagement (Wer mit wem?)
* Risikomanagement (Welche Risiken, Wie viele Kosten?)
* Integrationsmanagement (Wie? - Technisch, Organisatorisch)
* Inhalts- und Umfangsmanagement (Was?)
* Terminmanagement (Wann?)
* Kostenmanagement (Wie viel, Wann?)
* Personalmanagement (Wer? Wie viele?)
* Beschaffungsmanagement (Was wird benötigt? - Materiell, Software etc.)

## Grundlagen 1

Ein Projekt ist ein **einmaliges** Vorhaben mit einem klaren Ziel sowie einem Anfangstermin und **festgelegtem** Endtermin.

![grafik](https://github.com/user-attachments/assets/6927c623-b654-4783-a1dc-582b42ad62a4)

Projekte sollten nach der SMART-Regel entwickelt werden. SMART steht für:

* Spezifisch
* Messbar
* Akzeptiert
* Realistisch
* Terminiert

## Grundlagen 2

PRINCE2 Definition:
A temporary organization that is created for the purpose of delivering one or more business products according to an agreed Business Case.

Übersetzung:
Eine temporäre Organisation, die zum Zweck der Lieferung eines oder mehrerer Produkte gemäß einem vereinbarten Geschäftsfall geschaffen wurde.

Stakeholder:

Personen oder Personengruppen, die ein berechtigtes Interesse am Verlauf und Ergebnis des Projekts haben. Dazu gehören:
* Projektauftraggeber (B2B-Kunde)
* Projektteam (z.B. Entwickler, Projektleiter, Teamleiter, Geschäftsführer, Mitarbeiter allg.)
* Benutzer (z.B. Lagermitarbeiter, Verkäufer...)
* Investoren bzw. Sponsoren
* Externe Berater / Entwickler

Projektphasen:
1. Projektauftrag / Projektdefinition -> Machbarkeitsstudie
2. Projektplanung -> Meilensteine, Gantt-Diagramm
3. Projektdurchführung -> Gantt-Diagramm (Meilensteine - nicht in Musterlösung)
4. Projektabschluss -> Abschlussbericht

## Grundlagen 3

Was unterscheidet eine Stakeholderanalyse von einer Machbarkeitsstudie?

Stakeholderanalyse:
Ermittlung wesentlicher Ziele, die Motivation und die Einstellung der Stakeholder im Zusammenhang mit dem geplanten Projekt. Zweck: Frühzeitige Analyse/Erkennung von Komplikationen/Hindernissen -> Gegner des Projekts, Konflikte, Anträge, Umweltschutz usw. (Teil der Risikoanalyse)

Machbarkeitsstudie:
Umfassende Ermittlung von Machbarkeit des Projekts aus verschiedenen Perspektiven. Wirtschaftlichkeit und technische Gegebenheiten stehen hierbei im Fokus. Die Stakeholderanalyse ist neben der Risikoanalyse ein Bestandteil der Machbarkeitsstudie.
Wirtschaftlichkeit: Die Einnahmen müssen die Ausgaben (ggf. deutlich) überschreiten.
Technische Gegebenheiten: Anlagen, Materialien, **Server/Cloud**, technische Infrastruktur (Versionsverwaltung, Softwarelizenzen, allg. Hardware, technische Kommunikationswege)

Risikoanalyse:
Die Risikoanalyse hilft bei der Identifizierung potenzieller Probleme, die während eines Projekts oder Prozesses auftreten können.

Die 5 Schritte des Risikomanagements:
* Identifizierung
* Analyse
* Priorisieren
* Behandlung
* Überwachung

Beispiel: Ticketsystem für Server bzw. Kunden
* Identifizierung: Meldung eines Problems
* Analyse: Schweregrad/Umfang (z.B. Verlangsamung, Totalausfall/Outage, Verbindungsprobleme, Cyberangriffe)
* Priorisieren: Skala zum Schweregrad (meist 0-7 bei SysLog), Zuordnung
* 0: Notfall/Emergency, 1: Alarm, 2: Kritisch/Critical, 3: Fehler/Error, 4: Warnung/Warning, 5: Hinweis/Hint, 6: Information, 7: Debug
* Behandlung: Gegenmaßnahmen einleiten, Betroffene informieren
* Überwachung: geeignete Werkzeuge/Software verwenden, z.B. checkMK, SolarWinds, Exchange Monitor, Zabbix, Cacti etc.

## Gantt-Diagramm

* werden für die Darstellung komplexer Projekte verwendet
* Unterteilung in zeitliche Blöcke mit Vorgängern
* Blöcke können je nach Vorgänger parallel laufen
* Pufferzeiten für unvorhersehbare Ereignisse sollten im Diagramm dargestellt sein
* der kritische Pfad muss mittels einer durchgehenden Linie angegeben werden

Eine Darstellung eines Projekts könnte wie folgt aussehen (Annahme: Zeitskala in Monaten):

![grafik](https://github.com/user-attachments/assets/6718ef64-ebf1-4355-90e4-10a3b628c4a7)

## Netzplan(-technik)

* Abgrenzung zur NPT: verwendet mehrere Netzpläne (ggf. übereinander)
* Netzplan: 
* Weiterentwicklung des Gantt-Diagramms, grafische Darstellung einzelner Vorgänge und logischer Abhängigkeiten, die die zeitliche Anordnung und die Dauer beinhalten
* ermöglicht die Berechnung von Anfangs- und Endzeitpunkten sowie die Kalkulation von Pufferzeiten
* Allgemein - Methode zur genauen Ablaufplanung eines Projekts

Vorgabe für Netzplanelemente:
* ![grafik](https://github.com/user-attachments/assets/61352760-ef9f-40ad-91bc-fbc84611ae7e)

Beispielaufgabe:
* Vorplanung der Projektphasen erfolgt analog zum Gantt-Diagramm (siehe oben, Tabelle) 
![grafik](https://github.com/user-attachments/assets/59a0d72c-bce1-4d6f-a37e-24dfec30ccf1)

## Wasserfallmodell
![grafik](https://github.com/user-attachments/assets/e34875ff-e372-4997-ac9b-9888963f4455)
* Dokumentation: Phasen müssen dokumentiert werden mittels Lasten- und Pflichtenheft
* Lastenheft: Beschreibung der Funktionen einer Software
* Pflichtenheft: Beschreibung, wie das Lastenheft umgesetzt wird (u.a. Bewertungen, Vorplanung usw.)
* Lasten- und Pflichtenheft müssen thematisch übereinstimmen
* wird im Normalfall vom Auftragnehmer bereitgestellt

Top-Down-Methode:
* Vorgehensweise -> **vom Allgemeinen zum Speziellen**
* In der Praxis: Erst planen/entwerfen, dann einzelne Module umsetzen -> Wasserfallmodell verfolgt diesen Ansatz immer!

Vor- und Nachteile des Modells:

| Vorteile       | Nachteile      |
| -------------- | -------------- |
| Einfache Struktur | Geringe/keine Flexibilität |
| geringer Mgm.-Aufwand | Keine Korrekturmöglichkeiten |
| Konsequente Dokumentation | späte Einführung ins Projekt |
| Leicht nachvollziehbar | Kunde nur geringfügig beteiligt (Anfang/Ende) |
| Kalkulierbare Kosten | keine Details, zu grobe Struktur |

## Agile Modelle / Agile Softwareentwicklung

* allgemein: einfach, übersichtlich, beweglich, unbürokratisch, flache Hierarchien, "flexibel"
* Ziel: Geschwindigkeit, Transparenz/Überblick, frühzeitige Auslieferung (z.B. Prototyp), Qualitätsverbesserung (schnelle Reaktionszeit), Selbstorganisation, Vermeidung von Verständnisproblemen, Flexible & nachvollziehbare Budget-Verteilung, Eingehen auf Kundenwünsche

* Agile Methode:
* Methode allg.: festgelegter Ablauf, der sich in der Vergangenheit bewährt hat
* Agil: richtet sich nach den Prinzipien der agilen/flexiblen Softwareentwicklung (z.B. Extreme Programming (XP), Feature Driven Development, Pair Programming, Scrum, Kanban...)

* Agiler Prozess: 
* Prozess allg.: Eine Entwicklung über einen bestimmten Zeitraum, die ein Ergebnis liefert
* Agil: Abstimmung mit dem Kunden wird vereinfacht, Vorstellung von Teilergebnissen, Schulung von Key-Usern im Projekt, Anwendung agiler Methoden

Wichtige Stichwörter:
* DevOps-Mentalität
* CI/CD (Continous Integration/Continous Deliver bzw. Deployment)
![grafik](https://github.com/user-attachments/assets/6581d44d-075c-46c8-b6e5-8de15204341d)

## SCRUM
* Framework im Projektmanagement
* Eigenschaften: schlanke Prozesse, schrittweise Entwicklung (Sprints), regelmäßiges Feedback, starke Zusammenarbeit im Team, klare Zuteilung von Aufgaben
* Sprint: kurzer zeitlicher Abschnitt, in sich geschlossene Phase -> Wiederholung von Sprints bis das gewünschte Ergebnis vorliegt

Vorteile:
* siehe oben (Transparenz etc.)
* Motivation (frühzeitiges Resultat)
* durchgehende Verbesserungs- und Lernprozess auf beiden Seiten
* hohe Usability durch Kundenfeedback

Begriffsklärung:
* Scrum Master: Einhaltung der Scrum-Regeln, Projektleitung
* Product Owner: Verantwortlicher für das Endprodukt
* Entwickler: Verantwortlich für die Funktionalität & Umsetzung der Kundenwünsche

# Fachkompetenz Qualitätsmanagement

## Grundlagen 1
## Grundlagen 2
## DIN EN ISO 9000ff.
## Qualitätsmanagementsysteme
## Total Quality Management
## Softwarequalität
## Barrierefreiheit

# Fachkompetenz Datenschutz

## Grundlagen 1
## Grundlagen 2
## Grundlagen 3
## Standard-Datenschutzmodell
## Kontaktformular

# Fachkompetenz IT-Sicherheit

## Gefährdung der IT-Sicherheit
## Maßnahmen gegen Gefährdung der IT-Sicherheit
## IT-Grundschutz
## Schutzbedarfsfeststellung
## IT-Sicherheitsgesetz
## Überblick IT-Sicherheit
## Verschlüsselungsverfahren

# Fachkompetenz IT-Systeme

## Datensicherungskonzept
## Konzeption einer IT-Ausstattung
## Installation von Hardware
## Beratung in IT-Grundlagen
## Beratung zu Dateiformaten und Codes
## Einsatz von Cloud Computing
## Virtualisierung
## Schutzmaßnahmen nach DIN VDE 100-410
## Betriebssysteme
## Schnittstellen
## Industrie 4.0
## Anwendungssysteme
## Prozessoren und Speicher
## Datenspeicherung und Ausfallsicherheit
## Künstliche Intelligenz – ChatGPT

# Fachkompetenz Software

## Einordnung von Programmiersprachen
## Pseudo-Code
## Algorithmus
## HTML und XML
## UML-Klassendiagramm
## UML-Use-Case-Diagramm
## Programmablaufplan – Refactoring
## Einordnung Datenbankaspekte
## Entity-Relationship-Diagramm

## SQL-Abfragen

## Softwareentwicklungsprozess
## Fehlersuche (Debugging)

# Fachkompetenz Netzwerke

## OSI-Modell, TCP/IP-Modell und Protokolle
## Wireless Local Area Network (WLAN)
## Gebäudeverkabelung
## Konfiguration von IP-Adressen
## Internet Protokoll Version 6
## Netzwerkverkabelung – Kupferkabel
## Fehlersuche im Netzwerk
## Fernwartung

# Fachkompetenz Arbeits- und Geschäftsprozesse

## Das Unternehmen und sein Umfeld
## Unternehmensziele und Wirtschaftlichkeitsüberlegungen
## Prozesse im Unternehmen – der Beschaffungsprozess
## Beschaffungs- und Absatzprozesse im Unternehmen – rechtliche Hintergründe
## Auftragseingangsprozesse im Unternehmen und Preisbildung