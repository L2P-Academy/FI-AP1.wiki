--- Disclaimer ---
Die Grafiken sind nicht ausschließlich selbst erstellt und dienen Bildungszwecken. Es liegt kein Diebstahl geistigen Eigentums vor, teilweise handelt es sich um Screenshots aus Prüfungsvorbereitungsbüchern, welche zu Erklärungszwecken verwendet werden. Die Rechte der jeweiligen Urheber sind davon unberührt. Bei Fragen oder Problemen wenden Sie sich bitte umgehend an info@l2p-academy.com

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

Definition: Systematische Planung und Steuerung von Prozessen/Abläufen (im Projekt), die dafür zuständig ist, die gewünschte Produkt- und Dienstleistungsqualität zu erreichen -> Teil des Managements. Dazu gehören alle organisatorischen Maßnahmen (Überwachung, Verbesserung, Qualitätsprüfung)

Grundsätze:

* Kundenorientierung
* Verantwortlichkeit der Führung
* Einbeziehung der beteiligten Personen
* Prozessorientierter Ansatz
* Kontinuierliche Verbesserung
* Sachbezogener Entscheidungsfindungsansatz (Erst informieren, dann entscheiden)
* Lieferantenbeziehungen zum gegenseitigen Nutzen (Langfristigkeit)

## Grundlagen 1
* Qualitäts-Aspekte:
![grafik](https://github.com/user-attachments/assets/e50f5123-9057-4a68-bdde-32f648a3bdea)

* TQM: Total-Quality-Management
* EFQM: European Foundation for Quality Management -> Verbindung zu ISO 9000, 9001, 9004

## Grundlagen 2

![grafik](https://github.com/user-attachments/assets/cd0c8a05-507c-472b-9bce-85629ab5bc9b)

* Qualität: Grad, in dem ein Satz inhärenter Merkmale eines Objekts Anforderungen erfüllt (ISO 9000, inhärent = "inneres/innewohnend")
* DIN: Deutsche Institut für Normung
* EN: Europäisches Normungsinstitut
* ISO: International Organization for Standardization
* IEC: International Electrotechnical Commission

Allgemein: Vereinbarungen, die von Interessenten (z.B. Firmen, Institutionen, Bund usw.) getroffen werden und in einer Norm münden. Diese Normen können, müssen aber nicht verwendet werden (Ausnahmen bestehen!). Normalerweise erfolgt keine Strafverfolgung bei Nichteinhaltung.

## DIN EN ISO 9000ff.
* 9000: Grundbegriffe der gesamten Norm, nennt Grundsätze des QM
* 9001: Mindestanforderung an ein QM-System -> Grundlage für Zertifizierungen
* 9004: Steuerung ("Lenken & Leiten") einer Organisation im Sinne eines nachhaltigen Erfolgs -> Anknüpfung an TQM

## Qualitätsmanagementsysteme

![grafik](https://github.com/user-attachments/assets/cf704dd4-562f-4dd2-9370-15b97878f4cf)

## Total Quality Management

* Allgemein: Umfasst alle Bereiche des Unternehmens

* Total: Alle Abteilungen sind in den Prozess der QM eingebunden (z.B. Vertrieb, Marketing, Entwicklung, Finanzen, Design...) -> Verpflichtet, ihre Unternehmensabläufe zu verbessern und transparent zu gestalten, z.B. durch Dokumentation, Effizienzsteigerung, kurze Wege
* Management: Betrifft Führungskräfte und verpflichtet diese, die Qualität durch Prüfung, Finanzierung, Schulung, Personalplanung etc. zu verbessern

## Softwarequalität

Qualitätsmerkmale:
* Funktionalität (Functionality): Angemessenheit, Interoperabilität, Sicherheit
* Zuverlässigkeit (Reliability): Reife, Fehlertoleranz, Wiederherstellungsfähigkeit
* Benutzbarkeit (Usability): Benutzerfreundliche Bedienung (Intuitiv), Erlernbarkeit, Verständlichkeit
* Wartbarkeit (Maintainability): Änderungsmöglichkeiten, Analyse
* Übertragbarkeit (Portability): Kompatibilität - z.B. auf mehreren Systemen, Austauschfähigkeit, Einfache Installation
* Effizienz (Efficiency): Ressourcenverbrauch, Laufzeitverhalten, Wärmeentwicklung
* Verfügbarkeit (Availability): Erreichbarkeit, Verhältnis von UpTime zu DownTime

Möglichkeiten, die Qualität zu sichern (Softwareprojekt):
* Modultests - Tests einzelner Module bzw. Komponenten, z.B. mit JUnit
* Integrationstests - prüft einzelne Komponenten im Zusammenspiel
* Systemtests - Belastungstests auf einem Testsystem, was die realistische Umgebung nachbildet (z.B. auch Installation, Bedienung...)
* Abnahmetests - auch "User Acceptance Test" -> wird durch Key-User bzw. Auftraggeber durchgeführt

## Barrierefreiheit (in der IT)

* grundsätzliche Idee: uneingeschränkte/barrierefreie Gestaltung von Anwendungen (Richtlinie EU 2016/2102)
* Nutzen: Websites, Programme, Betriebssysteme usw. sollten so gestaltet sein, dass Sie auch von Menschen mit Einschränkungen bedient werden können
* Beispiele: Sprachassistenten bzw. Sprachsteuerung, einfache Bedienbarkeit, Schriftgröße, Schriftart, einfache Sprache im Text, einfache Navigation (z.B. ohne Maus), Bilder mit Tooltips bzw. Alternativtexten usw.

# Fachkompetenz Datenschutz & Datensicherheit

Datenschutz:
* Schutz einer Person vor Beeinträchtigungen ihrer Privatsphäre durch unbefugte Erhebung, Weitergabe und Speicherung von Daten
* nicht alle Daten dürfen erhoben werden (z.B. Religionszugehörigkeit, Gesundheitszustand/Schwangerschaft, Politischer Anschauung, Herkunft...)
* wird gewährleistet durch: BGB, ArbSchG, JArbSchG, MuschG, DSGVO, BDSG, individuelle Datenschutzerklärung

* DSGVO (EU): Datenschutzgrundverordnung - seit Mai 2018 regelt die DSGVO den Datenschutz zwischen Unternehmen/Organisationen und Privatpersonen
* BDSG (Deutschland): Bundesdatenschutzgesetz - auch Datenschutzrecht genannt - sind Anweisungen, wie personenbezogene Daten verarbeitet werden dürfen

Welche Rechte lassen sich hieraus ableiten?
Recht auf:
* -> Schutz (allgemein)
* **Auskunft**
* **Berichtigung**
* **Löschung**
* Verarbeitungsbeschränkung
* Widerspruch der Verarbeitung / Widerruf der Einwilligung
* Datenübertragbarkeit
* zweckgebundene Verarbeitung

-> Allgemein gibt das Grundgesetz, Art. 2 Abs. 1 das Recht auf informationelle Selbstbestimmung

Prinzipien (7): 
* Rechtmäßigkeit
* Zweckbindung
* Datenminimierung
* Richtigkeit
* Speicherbegrenzung
* Integrität und Vertraulichkeit
* Rechenschaftspflicht

## Standard-Datenschutzmodell

![grafik](https://github.com/user-attachments/assets/eb73de87-f2f7-4e9e-8f0b-50482b2f041d)

## Kontaktformular

![grafik](https://github.com/user-attachments/assets/663dd4fb-b9a6-4496-9369-2b49f81409bc)

# Fachkompetenz IT-Sicherheit 

## Gefährdung der IT-Sicherheit

### 1. Angriffsszenarien (Netzwerk)
* Man-in-the-Middle → Angreifer positioniert sich zwischen zwei „Parteien“ (z.B. Client/Server), Abfangen, Manipulation und Weiterleitung von Daten
* Sniffer → Echtzeit-Überwachung von Netzwerkdaten (z.B. WireShark)
* Phishing → Vortäuschen von seriösen Adressen/Websites, Nutzer wird bei Irreführung verleitet, persönliche Daten einzugeben
* Pharming: Weiterentwicklung von Phishing, Manipulation von DNS-Daten
* Vishing (Voice Phishing) → Anrufe mit dem Ziel, gezielt persönliche Daten zu erhalten
* SQL Injection (SQLi) → bösartige SQL-Query, die meist von einer Webanwendung in eine Datenbank eingefügt wird
* Dos/DDoS → verteilter Angriff mit dem Ziel der Netzwerküberlastung von (meist) mehreren Standorten)
* Zero-Day Exploits → Angriffe auf unbekannte Sicherheitslücken (z.B. Anwendungen, OS, ...)
* Ransomware → Malware, die den Zugriff auf Daten, Systeme/Server blockiert und Lösegeld o.ä. für Freigabe fordert
* Brute Force → Massenhaftes Eingeben von Passwörtern, automatisiert
* Social Engineering → Manipulation im sozialen Umfeld, um an sensible Informationen zu gelangen
* APT-Angriffe (Advanced Persistent Threats) → geplanter Cyberangriff mit verschiedenen Methoden

### 2. Maßnahmen gegen Gefährdung der IT-Sicherheit (Netzwerk)
* Man-in-the-Middle → Verschlüsselung, Abschirmung, SSL
* Sniffer → SSL/HTTPS, SSH, Netzwerksegmentierung
* Phishing / Pharming → Schulungen/Awareness, Filter, „Öffentliche“ Postausgangsserver, MFA (Multi-Faktor-Authentifizierung)
* Vishing (Voice Phishing) → Schulungen/Awareness, nicht reagieren
* SQL Injection (SQLi) → Eingabevalidierung, Prepared Statements
* Dos/DDoS → Traffic-Monitoring, Rate Limiting, Content Delivery Networks (CDN)
* Zero-Day Exploits → Patchen/Updaten, Intrusion Detection Systeme (IDS), Testing
* Ransomware → Anti-Malware-Software, Updates, Backups
* Brute Force→komplexe/starke Passwörter, MFA, Passwortcontainer, Anmeldeversuche begrenzen
* Social Engineering → Awareness/Vorsicht

### 3. Schadprogramme (Malware)
* Spyware: Spionage-Software
* Adware: Installation über Werbung
* Virus: Meist unbemerktes Einschleusen von Schadcode (Parasit), befällt gezielt Systeme bzw. Software, kann sich reproduzieren
* Wurm: ähnlich zu Virus, aber ohne andere Dateien oder den Bootsektor einzubeziehen
* Trojaner: gibt sich als nützliches Programm aus, führt im Hintergrund schädliche Aktivitäten aus (Datensammlung, Standortdaten...)
* Ransomware: verschlüsselt Daten auf Fremdsystemen und fordert Lösegeld zur Freigabe

### 4. Gegenmaßnahmen (Schadprogramme)
* Aktueller Virenscanner mit Phishing-Warnung installieren
* nur vertrauenswürdige Quellen und Zertifikate verwenden
* IT-Sicherheitsschulung
* Firewall-Einstellungen prüfen

## IT-Grundschutz

* offizielles Dokument (PDF) des BSI, welches Vorgaben für die IT-Sicherheit bietet
* Kurzfassung: https://www.bsi.bund.de/DE/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/IT-Grundschutz/it-grundschutz_node.html
* Umfangreiches Kompendium: https://www.bsi.bund.de/SharedDocs/Downloads/DE/BSI/Grundschutz/Kompendium/IT_Grundschutz_Kompendium_Edition2023.pdf?__blob=publicationFile&v=4#download=1

## Schutzbedarfsfeststellung

Nach folgenden Kriterien wird der Schutzbedarf festgestellt (Schutzziele):
* Vertraulichkeit
* Integrität
* Verfügbarkeit
Diese werden von "sehr niedrig" bis "sehr hoch" bewertet, je nach Verwendungszweck.

* normal: Die Schadensauswirkungen sind begrenzt und überschaubar
* sehr hoch: existentielle Bedrohung, katastrophales Ausmaß
* sehr niedrig: kaum Schutzmaßnahmen notwendig

## IT-Sicherheitsgesetz

* seit 2021 in Version 2.0 mit Verbesserungen des Sicherheitskonzepts

Es beinhaltet die folgenden Bereiche:
* Detektion & Abwehr
* Cybersicherheit in Mobilfunknetzen
* Verbraucherschutz
* Sicherheit für Unternehmen
* Zuständigkeit des BSI als nationale Behörde für Cybersicherheitszertifizierung (NCCA)

## Überblick IT-Sicherheit
![grafik](https://github.com/user-attachments/assets/8b289c52-fb93-4e1f-8f93-789c110a4caf)

## Verschlüsselungsverfahren (Kryptographie)

### Symmetrische Verschlüsselung
* Ver- und Entschlüsselung verwendet denselben (geheimen/privaten) Schlüssel
* Daten werden mit diesem ver- **und** entschlüsselt
* Verfahren ist sicher, so lange der Schlüssel geheim bleibt (d.h. nur den Partnern bekannt ist)
* Bsp.: **AES** (Advanced-Encryption-Standard), DES, 3DES, **Blowfish** (AES), **Twofish** (AES), **Serpent** (AES), **One-Time-Pad** (quantensicher), **OpenPGP** ("Pretty Good Privacy"), etc.
* Anwendungsgebiete:
* AES - Datenspeicherung, VPNs, drahtlose Netzwerke
* Twofish - Datenspeicherung, VPNs
* Serpent - Datenübertragung und -speicherung

### Asymmetrische Verschlüsselung
* 2 geteilte Schlüssel (privat & öffentlich)
* öffentlicher Schlüssel ist "frei" und muss nicht geheim bleiben -> Verschlüsselung
* privater Schlüssel muss geheim bleiben -> Entschlüsselung
* Bsp.: RSA, **Diffie-Hellman-Merkle**, **OpenPGP**, DSA ("Digital Signature Algorithm"), **ECC** (Elliptic Curve Cryptography)
* Anwendungsgebiete: 
* ECC - Schlüsselaustausch in modernen Protokollen wie TLS (HTTPS)
* Diffie-Hellman-Merkle - VPNs und TLS
* OpenPGP - E-Mail-Verschlüsselung, digitale Signaturen -> eindeutige Zuordnung von Schlüsseln zu Personen

Hinweis: OpenPGP gilt als sog. hybrides Verfahren, d.h. es verwendet sowohl symmetrisches als auch asymmetrische Verfahren

# Fachkompetenz IT-Systeme

## Datensicherungskonzept

### Vollständige Datensicherung/Vollsicherung (Full Backup)
* Speicherung der kompletten Daten (ganzer Datenträger oder auch Ordner/Verzeichnisse)

### Differenzielle Datensicherung (Differential Backup)
* Vergleich der veränderten Daten mit der Vollsicherung, nur veränderte Daten werden gesichert
* benötigt für Rekonstruktion ebenfalls die Vollsicherung
* ![grafik](https://github.com/user-attachments/assets/811c9b10-b2e6-4efe-839d-d256df223e5a)


### Inkrementelle Datensicherung (Incremental Backup)
* wie differenzielle Sicherung, mit Besonderheiten
* -> sichert nur Daten, die sich seit der Vollsicherung **und** den anschließenden differenziellen Sicherungen verändert hat
* schnellste Form der Datensicherung, insbesondere **für kleine Änderungen**
* benötigt für Rekonstruktion die Vollsicherung und alle inkrementellen Sicherungen danach
* ![grafik](https://github.com/user-attachments/assets/ad9a42e4-d420-42c7-97dc-2e07aa5a7290)

### Cloud-Backup
* externe Sicherung in einem Cloud-Speicher (wenn gewünscht, dann lokale Gesetze beachten!)

### Snapshots (nicht zwingend prüfungsrelevant)
* Momentaufnahmen eines Datenzustands, häufig in Virtualisierungsumgebungen verwendet
* häufig für Testdaten in der Entwicklung verwendet, z.B. Datenbanken

### Revisionssicherheit
* Vollständigkeit
* Unveränderbarkeit (Änderung bzw. Fälschung)
* Sicherung vor Verlust (z.B. Diebstahl/Angriff, technische Fehlfunktion, Beschädigung, Havarie)
* Nutzung nur durch Berechtigte
* Dokumentation des Verfahrens (lückenlose Nachvollziehbarkeit)
* Rechtssicherheit & Vertrauenswürdigkeit (Datenintegrität)

## Konzeption einer IT-Ausstattung
* stationärer, leistungsorientierter Einsatz: Desktop-PCs
* mobiler Einsatz: Laptops (leistungsfähige Modelle), Tablets (nur für Präsentationszwecke)

### Beispielaufgabe (Nutzwertanalyse von IT-Arbeitsplätzen)
* Nutzwertanalyse beschreibt gewichtete Kriterien, die Entscheidungen erleichtern
* Gewichtung erfolgt z.B. nach: Leistungsfähigkeit (20%), Wirtschaftlichkeit (50%), Erweiterbarkeit (15%), Zukunftsfähigkeit(15%)
* ![grafik](https://github.com/user-attachments/assets/cfbef40b-3f77-4a72-bf5f-cd13c6a77c89)
* Berechnung:
* Desktop: 20 * 10 = 200, 50 * 6 = 300, 15 * 10 = 150, 15 * 5 = 75 -> Summe aus allen Punkten: 200 + 300 + 150 + 75 = 725

### Wichtige Begriffe
* Open Source: freier Zugriff/öffentlicher Zugang zum Quellcode - je nach Lizenz frei verwendbar, veränderbar und sogar verkäuflich -> kann zu einem "eigenen Produkt" verändert werden
* GNU/GPL: **General Public License - Lizenzmodell**, dass den Nutzern die Möglichkeit bietet, **Software zu nutzen, zu ändern und zu verbreiten** - aber immer unter gleichen Lizenzbedingungen -> Bsp.: kommerzielle Nutzung möglich, aber nur unter den selben Bedingungen (-> keine proprietäre Lizenz usw.)
* Public Domain: frei verwendbar, ohne Urheberrechte -> untypisch im deutschsprachigen Raum, hierzulande: "Gemeinfreiheit"
* OEM: Original Equipment Manufacturer (Erstausstatter) -> häufig kein direkter Verkauf dieser Software, nur in Kombination mit anderen Produkten, wie z.B. Hardware, Zubehör wie Kameras, Beleuchtung..., oft keine direkte Trennung möglich
* EULA (International): End-User-License-Agreement = Endbenutzer-Lizenzvereinbarung -> regelt Rechte und Pflichten zwischen Endbenutzer und Unternehmen, meist am Anfang der Installation, Parallelen zu den AGB (Deutschland)
* AGB dürfen sich nicht benachteiligend, d.h. über rechtliche Vorschriften hinaus auswirken

## Installation von Hardware
* Parallele Datenübertragung: nebeneinander angeordnete Leitungen, die parallel einzelne Bits übertragen können, oftmals 8 Stück = 1 Byte
* Schwierigkeiten: Höhere Verluste durch lange Leitungen (steigender Widerstand) -> fehlerhafte Bits entstehen -> "Übersprechen"
* Serielle Datenübertragung: eine Leitung -> ein Bit nach dem anderen, geringere Fehleranfälligkeit, fehlerkorrigierende Algorithmen sind anwendbar
* Schwierigkeiten: Bandbreite/Geschwindigkeit ist beschränkt, Latenzen sind ggf. höher -> Ausnahme ist USB/Flash

## Umrechnung von Datenformaten
* Daten können in verschiedenen Einheiten angegeben und umgerechnet werden, z.B. KiB, MiB, GiB (2er Potenzen)... sowie kB, MB, GB ("glatte Zahlen")...
### Beispiel 1: 
* 12 GiB (GibiByte) Daten
* Frage: **Welche Upload-Leistung** wird über das Internet benötigt, um die Datenübertragung **in weniger als 2h** zu erledigen?
* Lösung:
* Schritt 1: Umrechnung der Einheiten in Basis-Einheiten (Bit, Sekunden)
*            Berechnung Größe: 12 * 1024 * 1024 * 1024 * 8 [GiB] = 103.079.215.104 Bit
*            Berechnung Zeit: 2 * 60 * 60 = 7200 s
* Schritt 2: Berechnung der Daten pro Zeiteinheit
*            103.079.215.104 Bit / 7200 s = 14.316.557 Bit/s -> ca. 14317 kbit/s (benötigte Datenübertragungsrate!)
* Schritt 3: Einordnung in die entsprechende Bandbreite des Anschlusses (je nach Aufgabenstellung):
*            VDSL50: max. 50 Mbit/s DL, 10 Mbit/s UL
*            ->   VDSL100: max. 100 Mbit/s DL, 40 Mbit/s UL
*            VDSL250: max. 250 Mbit/s DL, 50 Mbit/s UL

### Beispiel 2: 
* 128 MiB (MibiByte) Daten
* Frage: **Welche Upload-Leistung** wird über das Internet benötigt, um die Datenübertragung **in weniger als 3h** zu erledigen?
* Lösung:
* Umrechnung der Einheiten in Basis-Einheiten (Bit, Sekunden)
* Umrechnung in Bit: 128 * 1024 * 1024 * 8 = 1.073.741.824 Bit
* Umrechnung der Zeit in s: 3 * 60 * 60 = 10800 s
* 1.073.741.824 Bit / 10800 s = 99420 Bit/s -> 99,42 kbit/s (benötigte Datenübertragungsrate!)
* VDSL50: max. UL = 10Mbit/s -> ausreichend

### Beispiel 3:
* Anderer Sachverhalt: Datenübertragung über ein lokales Netzwerk, mit festgelegter Übertragungsrate und Datenmenge
* 8 GB Film sollen über das Netzwerk übertragen werden (Datei-Export/Import)
* Bandbreite im lokalen Netzwerk (DL = UL): 300 MBit/s
* Frage: **Wie lange dauert** die Datenübertragung von einem Gerät an das andere?
* Berechnung: 
* 8 GB = 8000 MByte * 8 = 64000 MBit
* 64000 MBit / 300 MBit/s = 213,3 s = 3,56 min.

## Beratung in IT-Grundlagen (Zahlensysteme)

1. Dezimal ("standardisiertes Zahlensystemen im Alltag")
* normale Zahlen, fortlaufend
* 0, 1, 2, 3...

2. Binär (Dualsystem)
* nur 0 und 1 ("off / on")
* 16, 64, 512, 1024, 2048...

3. Hexadezimal
* basiert auf **16 Werten** von 0-9 (wie Dezimal) und A-F

4. Übersichtstabelle
* Verbindung zwischen Hexadezimal, Dual und Dezimal

| Hexadezimal    | Dual (8 4 2 1) | Dezimal        |
| -------------- | -------------- | -------------- |
| 0              | 0 0 0 0        | 00             |
| 1              | 0 0 0 1        | 01             |
| 2              | 0 0 1 0        | 02             |
| 3              | 0 0 1 1        | 03             |
| -------------- | -------------- | -------------- |
| 4              | 0 1 0 0        | 04             |
| 5              | 0 1 0 1        | 05             |
| 6              | 0 1 1 0        | 06             |
| 7              | 0 1 1 1        | 07             |
| -------------- | -------------- | -------------- |
| 8              | 1 0 0 0        | 08             |
| 9              | 1 0 0 1        | 09             |
| A              | 1 0 1 0        | 10             |
| B              | 1 0 1 1        | 11             |
| -------------- | -------------- | -------------- |
| C              | 1 1 0 0        | 12             |
| D              | 1 1 0 1        | 13             |
| E              | 1 1 1 0        | 14             |
| F              | 1 1 1 1        | 15             |
* mittig: Darstellung in halben Bytes (4 Bit/4 binäre Stellen)
* Zweierpotenzen, die leicht zu merken sind: 
* 2^2 = 4 (wie 2*2)
* 2^4 = 16 (wie 4^2 = 4*4)
* 2^6 = **6**4
* 2^10 = **10**24

### Beispielaufgaben
* Berechnungsbeispiel: 1 1 0 1 -> Dezimal = 2^3 * 1 + 2^2 * 1 + 2^1 * 0 + 2^0 * 1 = 13
* Aufgabe aus dem Buch (2.5.4, Aufg. 2): 
* Bsp. Dualzahl zu Dezimal: 1100 1011 = 2^7 * 1 + 2^6 * 1 + 2^5 * 0 + 2^4 *0 + 2^3 * 1 + 2^2 *0 + 2^1 *1 + 2^0 * 1 = 203

* Berechnung von Binär in Hexadezimal
* Bsp. aus dem Buch (2.5.4, Aufg. 3):
* Dualzahl: 111110100001
* Schritt 1: Aufteilen in 4er Blöcke -> 1111 1010 0001
* Schritt 2: Jeden Block einzeln in Hexadezimal (über Dezimalzahl) umrechnen
* 1111 -> 15 -> F
* 1010 -> 10 -> A
* 0001 -> 01 -> 1
* Schritt 3: Zusammensetzen der Hexadezimalzahlen
* Lösung: F A 1

* Berechnung von Dezimalzahl in Dualzahl
* Bsp. aus dem Buch (2.5.4, Aufg. 1): Dezimalzahl 78 in Dualzahl umwandeln
* Variante 1: Teilen mit Rest -> Halbieren der vorherigen Werte, Rest -> Dualzahl
* ![grafik](https://github.com/user-attachments/assets/06a14740-5518-4657-a404-1d194e05a11d)
* Variante 2: Aufteilen in Zweierpotenzen (78)
* Schritt 1: Ermitteln der größtmöglichen Dualzahl/Potenz -> 64 = 2^6 -> erste 1 (links) -> Vorstellung: 10000000...
* Schritt 2: 
* Ermitteln der nächsten Dualzahl, notieren der Dualzahl: 0 (128*0) 1 (64*1) 0 (32*0) 0 (16*0) 1 (8*1) 1 (4*1) 1 (2*1) 0 (1*0)
* Ermitteln der Lösung/Probe: 64 + 8 + 4 + 2 = 78 -> 0100 1110

## Elektrotechnische Grundlagen
### Elektrische Arbeit (kWh)
* W = P * t
* Bsp. (Buch 2.3.5, Aufg. 4):
* 75 PCs, t = 8 h, P = 300 W
* Berechnung Elektrische Arbeit für 1 PC: 300 W * 8 h = 2400 Wh = 2,4 kWh
* Berechnung aller PCs: 2,4 kWh * 75 = **180 kWh** -> Verbrauch pro Tag

### Widerstand, Spannung, Stromstärke, Leistung
* R = U / I
* I = P / U
* Bsp. (Buch 2.3.5, Aufg. 5): P = 2400 W, U = 230 V -> Frage: Reicht eine 10A Sicherung aus?
* Berechnung Stromstärke: I = 2400 W / 230 V = 10,43 A -> Nein!

### Logikgatter
* AND (beide Eingänge 1 -> 1)
* NAND (Negation von AND, umgekehrte Ausgabe)
* OR (mind. 1 Eingang 1 -> 1)
* NOR (Negation von OR)
* XOR (beide Eingänge unterschiedlich)
* NOT (Inverter/kehrt Signale um)

### Schaltalgebra (Logikfunktion)
* ![grafik](https://github.com/user-attachments/assets/6ec9ea7f-ced6-4ffe-aa80-bad6553fd16c)
* Einordnung der Logikgatter:
* 2x AND
* 1x NOT
* 1x NOR
* Logikfunktion angeben:
* Ausgang = NICHT((A UND NICHT B) ODER (B UND C))
* Z = ~ ((A * ~B) + (B * C))
* Beispiel: A = 0, B = 1, C = 0
* Z = ~ ((0 * 0) + (1 * 0))
* Z = ~ (0 + 0)
* Z = ~ 0 = 1

## Beratung zu Dateiformaten und Codes
### Dateiformate
* Word-Dateien: DOCX
* Bilddaten ohne Verlust: TIFF, RAW
* Strukturierte Datenspeicherung: CSV, XML (Speicherung in Nodes), JSON
* Plattformunabhängige Speicherung: PDF, TXT
* Excel-Dateien: XLSX
* Open-Office-Dokumente: ODT
* Bilddateien ohne Verlust/ohne Hintergrund: PNG
* Komprimierte Audio- und Videodateien: MP4, WMV, AVI
* Speicherung von Bilddaten mit Verlusten: JPG
* Open-Office-Präsentationen: ODP
* Dateiformat zur Speicherung von Vektor-Dateien: SVG

### Beispiel Pixelberechnung:
* Foto: 30 x 18 cm
* Auflösung: 300 ppi (Pixel per Inch)
* Farbtiefe: 24 Bit
* Gesucht: Speicherbedarf in MiB
* Lösung: 
* Schritt 1: Umrechnung der Längeneinheiten -> 30 cm = 11,81", 18 cm = 7,09"
* Schritt 2: 11,81" * 300 ppi = 3543 px
* Schritt 3: 7,09" * 300 ppi = 2127 px
* Schritt 4: 3543 * 2127 = 7535961 px (Gesamtanzahl der Pixel)
* Schritt 5: Farbtiefe (pro Pixel) verwenden -> 7535961 px * 24Bit/px = 180863064 Bit / 8 / 1024 / 1024 = 21,56 MiB

### Codes/Codierung
* UTF-8, -16, -32 (normalerweise Anzahl der Bits)

## Einsatz von Cloud Computing
* Cloud allgemein: bei Zentralisierung ein stark gefährdetes Angriffsziel
* bei ausländischen Anbietern: Datenschutz ggf. nicht einhaltbar
* Gefahr des Zugriffs durch Dritte von Außen (Kontrolle wird erschwert)
* Cloud Computing: Bereitstellen von Rechenleistung über Cloud-Services (AWS, MS Azure, GCP)
* Cloud Storage: Bereitstellen von Speicherplatz über Cloud-Services (Google Drive, Dropbox, OneDrive)
* Nutzungsmodelle: Infrastructure/Software/Platform as a Service (IaaS, SaaS, PaaS)
* in der Prüfung: Vor- und Nachteile kennen

## Virtualisierung
* virtuelle Ebene, meist Software, die i.d.R. zwischen Hardware und Betriebssystem liegt
* Beispiele: Oracle VirtualBox, VMWare, Hyper-V, speziell bei Java: JVM
* es kann fast alles virtualisiert werden, darunter: Netzwerke, Festplatten, Desktop, Server...
* Grund: Isolation, bessere Ressourcenplanung, Sicherheit, Testumgebungen/Lernumgebungen, Skalierbarkeit, Flexibilität

## Schutzmaßnahmen nach DIN VDE 100-410
* wichtigste Norm für die Errichtung elektrischer Niederspannungsanlagen
* beschreibt die Schutzmaßnahmen gegen elektrische Schläge
* ![grafik](https://github.com/user-attachments/assets/b0b0d57b-a6db-4589-9681-89da77b1d108)

## Betriebssysteme
* Einordnung von OS (Operating Systems) je nach Einsatzbereich
* Desktop-PCs: Windows, Mac OS, Linux
* Server: Windows Server, Linux Server
* Mobile: iOS, Android, Windows, HarmonyOS (Huawei)

## Schnittstellen (= Hardwareanschlüsse)
* ![grafik](https://github.com/user-attachments/assets/3270937d-7a15-47c2-bb2f-aa37775041e2)
* Prüfungsrelevant: Einordnung der Anschlüsse nach Bildschirmauflösung und Soundübertragung (J/N)
* Datenübertragungsraten von USB-Anschlüssen anwenden/berechnen

## Industrie 4.0
* ![grafik](https://github.com/user-attachments/assets/c0376987-6e05-4216-93bb-06a698e73807)

## Anwendungssysteme
* Definition: Software, die für ein bestimmtes betriebliches Aufgabengebiet entwickelt wurde
* -> beinhaltet die gesamte IT-Infrastruktur (Server, Datenbanken etc.)
* Beispiele: 
* WWS: Warenwirtschaftssystem 
* CRM: Customer Relationship Management
* ERP: Enterprise Resource Planning
* SCM: Supply Chain Management

### Wichtige Befehle (Shell, CMD)
Windows:
* tree -> Darstellung des Verzeichnisbaums
* chkdsk -> "checkdisk", Prüfung eines Datenträgers
* diskpart -> Partionierung von Datenträgern
* del -> "delete", Löschen von Dateien & Ordnern
* cd -> "change directory", aktuellen Pfad ändern zu...
* shutdown -s -t 600 -> fährt das System nach einer vorgegebenen Zeit herunter 

Linux:
* pwd -> "print working directory", aktuelles Verzeichnis anzeigen
* df -> zeigt den freien Speicherplatz gemounteter Systeme an
* ls -> listet den Verzeichnisinhalt auf
* rm -> "remove", Löschen von Dateien/Ordnern

## Prozessoren und Speicher
Prozessor = Central Processing Unit (CPU)
* Kern: Logische, physische Einheit zur Verarbeitung von Signalen/Daten
* Thread: virtuelle Kerne, meist zur Übernahme paralleler Aufgaben verwendet
* Mehrkernprozessor: mehrere Kerne in einem Prozessor
* Mehrprozessorsystem: mehrere Prozessoren (meist auf einem Board), die voneinander unabhängig sind
* Takt/Frequenz (in MHz oder GHz): Anzahl der Impulse/Schwingungen pro Sekunde
* MHz = 1.000.000 Hz, GHz: 1.000.000.000 Hz

Speicher -> RAM (Random Access Memory)
* Unterschied SDR & DDR:
* SDR: Single Data Rate
* DDR: Double Data Rate -> bei steigender und fallender Taktflanke sind Daten übertragbar

Beispielrechnung:
* DDR4-3200 (Speichertakt 400 MHz, Prefetching-Faktor 8) -> Datenrate angegeben: 25,6 GB/s -> ist diese korrekt?
* Formel (vorgegeben): Übertragungsrate = Speichertakt * PFF * Busbreite (in Bit) / 8
* 400 * 8 * 64 / 8 = 25600 MB/s -> 25,6 GB/s
* für die Prüfung: Hardware einschätzen nach Zweck

## Datenspeicherung und Ausfallsicherheit
* RAID -> Redundant array of independent disks
* Sammlung von unabhängigen Datenträgern/Festplatten, steigert die Ausfallsicherheit, flexible Anpassungsmöglichkeiten
* besteht allgemein aus Festplatten & Raid-Controller
* wird in verschiedene Level unterteilt, Kombinationen davon sind ebenfalls möglich
* aktuelle/relevante RAID-Systeme: 0, 1 & 5 sowie 10
* Abgrenzung zu Datensicherung/Backup:
* RAID ist **keine** unabhängige Datensicherung -> kein externer Datenträger beteiligt
* bei Spiegelung werden auch alle fehlerhaften Daten gespiegelt, darunter beschädigte Dateien, Viren, usw.
* für weiterführende Informationen: https://de.wikipedia.org/wiki/RAID

## Künstliche Intelligenz – ChatGPT
* GPT: generative Pre-trained Transformer
* -> Sprachmodell (LLM - Large Language Model), basiert künstlichen neuronalen Netzen (KNN/ANN)
* ChatGPT: Kann Fragen beantworten, Internetrecherchen durchführen, Bilder erstellen, Analysieren, Programmierung...
* LLM: sehr großes Sprachmodell mit mehreren Milliarden Parametern
* die Eingabe erfolgt über sogenannte Prompts (wie Befehlszeile)

# Fachkompetenz Software
## Einordnung von Programmiersprachen
* Nicht alle "Sprachen" sind auch richtige Programmiersprachen

* Eigenschaft höherer / "richtiger" Programmiersprachen: 
* selbständige Ausführung / Plattformunabhängigkeit = Portabilität
* höhere Abstraktionsebene (z.B. "Denken in Objekten")
* hohe Lesbarkeit (englische Sprache, realitätsnah)
* bieten viele Anpassungsmöglichkeiten (APIs, Frameworks, Bibliotheken, Klassen, etc.)
* Wiederverwendbarkeit & Modularität (Methoden/Funktionen, Packages...)
* Starke Typisierung (Einteilung in Datentypen, z.B. int, String, float,...)
* Automatische Optimierung (Speicherverwaltung, Compilerwarnungen...)
* arbeiten mit Entwicklungsumgebungen (IDEs)

| Niedere Sprachen | Höhere Sprachen | Beschreibende "Sprachen" | Skriptsprachen         |
| ---------------- | --------------- | ------------------------ | ---------------------- |
| Assembler        | Python          | SQL                      | Javascript (Typescript)|
| Binärsprache     | Java            | HTML, XML                | Shell/Bash             |
| Maschinencode    | C/C#/C++        | CSS                      | PHP                    |

### Paradigmen in der Programmierung
* Imperativ
* -> Strukturiert
* -> Prozedural
* -> Modular
* Deklarativ
* -> Funktional
* -> Logisch
* -> Constraint
* Objektorientiert
* Generativ
* Multiparadigmatisch (mehrere der oben genannten)
 
## Pseudo-Code
* stark vereinfachter Code in möglichst leichter/deutscher Sprache
* vermeiden von "echten" Schlüsselwörtern, wie z.B. if, else, for, class...
* gibt es in verschiedenen Formen -> Pascal-Stil, Java-Stil, C-Stil... -> angelehnt an reale Programmiersprache

### Pascal-Stil (mit englischen Keywords)
* ![grafik](https://github.com/user-attachments/assets/ec0acd7d-61cc-47e7-8d71-30f9fe48da13)
* -> in der Prüfung: alles auf Deutsch!

### Beispiele für Pseudocode
* Echter Code:
* ![grafik](https://github.com/user-attachments/assets/203ee112-a097-46c4-8af5-44c42f5acf9a)
* Pseudocode:
* Methodendeklaration mit Pfad-Parameter und Rückgabewert JLabel
     * FESTLEGEN Variable ALS Typ ImageIcon und übergebe den Pfad-Parameter
     * FESTLEGEN Variable ALS Typ Image, befülle diese mit einem skalierten Bild aus dem Pfad (250x250px)
     * gib das neu erstellte Bild in einem JLabel zurück
* ![grafik](https://github.com/user-attachments/assets/be6728a0-f34b-4b23-b5d4-2769c3716031)
* WENN Zahl GLEICH 1 DANN
* Text erweitern mit ... (Anweisung)
* SONST 
* Text erweitern mit ... (Anweisung)
* FÜR STARTWERT 0 BIS ENDWERT Listenlänge MIT SCHRITTWEITE 1
* WENN STARTWERT GLEICH Listenlänge - 1 DANN
* Text erweitern mit ... (Anweisung)
* SONST
* Text erweitern mit ... (Anweisung)

## Algorithmus
* endliche Abfolge von Anweisungen und Schritten, die zur Lösung eines bestimmten Problems führen
* Eindeutigkeit (Determinismus): klare Definition & Struktur, keine mehrdeutigen Ergebnisse
* Endlichkeit (Terminierung): muss nach einer festgelegten Anzahl an Schritten beendet sein
* Eingabe: definierte Menge, z.B. Zahlen, Text usw.
* Ausgabe: Ergebnis der Berechnung
* Effektivität/Effizienz: so einfach wie möglich, so komplex wie nötig

Beispiele:
* Suchalgorithmus (z.B. Suche nach bestimmten Kriterien, Daten usw.)
* Sortieralgorithmus (Reihenfolge festlegen nach bestimmten Kriterien -> Bubble-Sort-Algorithmus, Quicksort...)
* Rechenalgorithmus (Rechnen, Zählen/Summe, Differenz, größte/kleinste gemeinsame Teiler...)

Beispiel (1):
* Feststellen, ob eine Zahl gerade oder ungerade ist:
1. Eingabe: Zahl n
2. Teile Zahl durch 2, prüfe Rest
3. Wenn Rest 0, dann Zahl gerade
4. Wenn Rest nicht 0 (bzw. Rest 1), dann Zahl ungerade
5. Ausgabe: "Gerade" oder "Ungerade"

Umschreiben in Pseudocode:
PROGRAMMSTART
    FESTLEGEN zahl ALS Ganzzahl (1.)

    WENN zahl mod 2 == 0 DANN
        AUSGABE: "Gerade"
    ENDE WENN
    SONST
        AUSGABE: "Ungerade"
    ENDE SONST
PROGRAMMENDE

Beispiel (2):
* Statt einer Zahl soll eine Liste von 10 Zahlen geprüft werden -> Ausgabe von Listen mit "Gerade" oder "Ungerade":

PROGRAMMSTART
   FESTLEGEN zahlenListe ALS Array
   FESTLEGEN listenLänge ALS Ganzzahl
   FESTLEGEN istGerade ALS Wahrheitswert

   listenLänge := zahlenListe.holeLänge

   FÜR 1 bis listenLänge MIT SCHRITTWEITE 1
   WENN zahl mod 2 == 0 DANN
        istGerade = Wahr
        AUSGABE: istGerade
   ENDE WENN
   SONST
        istGerade = Falsch
        AUSGABE: istGerade
   ENDE SONST
   ENDE FÜR
PROGRAMMENDE

-> erwartete Ausgabe: Liste mit Wahr oder Falsch (keine Zahlen!)

## XML

Beispiel für XML:
<?xml version="1.0" encoding="utf-8"?> ** -> Kennzeichnung der Datei als XML-Datei, Codierung in UTF-8**
<!-- Hole Layout von Android --> ** Kommentar / Info **
<androidx.drawerlayout.widget.DrawerLayout ** -> Start einer Node **
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
<!DOCTYPE kundendaten SYSTEM "kunden.csv"> ** Verweis auf eine externe Datei **
<adresse> ** -> Start einer Node **
<name> Chewbacca </name> ** Datenelement **
<strasse> Sternenstraße </strasse> ** Datenelement **
<hausnr> 1337 </hausnr> ** Datenelement **
<plz> 12345 </plz> ** Datenelement **
<wohnorte> ** -> Start einer Node **
    <wohnort> Titan </wohnort> ** -> Wiederholungselement**
    <wohnort> Erde </wohnort> ** -> Wiederholungselement**
    <wohnort> Mond </wohnort> ** -> Wiederholungselement**
</wohnorte> ** -> Ende einer Node **
</adresse>  ** -> Ende einer Node **
</androidx.drawerlayout.widget.DrawerLayout> ** -> Ende einer Node **

## HTML
<!DOCTYPE html> -> ** Definition als HTML-Datei **
<html> ** -> Beginn des HTML-Dokuments **
<head> ** Beginn des Header-Bereichs, "Kopf" mit Metadaten, z.B. Titel, Skalierung, Auflösung **
    <meta charset="UTF-8"> -> ** Codierung in UTF-8 **
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Meine erste Webseite</title> ** Webseitentitel **
</head> ** -> Ende des Headers **
<body> ** -> Beginn des Bodys, Hauptteil / eigentlicher Inhalt der Seite **
    <header> ** -> Beginn Header für den Hauptteil**
        <h1>Willkommen auf meiner Webseite!</h1>
    </header> ** -> Ende Header für den Hauptteil**
    
    <nav> ** -> Beginn der Navigationsleiste **
        <ul> ** -> Unsortierte Liste, Listenelemente Start **
            <li><a href="#about">Über mich</a></li> ** -> Listenelement mit einem Link zu "Über mich" **
            <li><a href="#projects">Projekte</a></li> -> Listenelement mit einem Link zu "Projekte" **
            <li><a href="#contact">Kontakt</a></li> -> Listenelement mit einem Link zu "Kontakt" **
        </ul> ** -> Listenelemente Ende **
    </nav>  ** -> Ende der Navigationsleiste **

    <section id="about"> ** -> Sektion / Bereich, erreichbar über den Link #about **
        <h2>Über mich</h2> ** -> Überschrift der 2. Ebene **
        <p>Hallo! Ich bin ein Webentwickler, der sich für moderne Technologien begeistert. In meiner Freizeit arbeite ich an verschiedenen Projekten und lerne immer neue Dinge.</p>  ** -> Beschreibung **
    </section>

    <section id="projects"> ** -> Sektion / Bereich, erreichbar über den Link #projects **
        <h2>Projekte</h2> ** -> Überschrift der 2. Ebene **
        <ul>
            <li>Projekt 1: Eine einfache Website</li>
            <li>Projekt 2: Ein kleines JavaScript-Spiel</li>
            <li>Projekt 3: Eine ToDo-App mit React</li>
        </ul>
    </section>

    <footer id="contact"> ** Fußzeile / Kontaktinformationen am Ende der Seite**
        <h2>Kontakt</h2>
        <p>Du kannst mich per E-Mail erreichen: <a href="mailto:email@example.com">email@example.com</a></p>
    </footer>
</body> ** -> Ende des Hauptteils **
</html> ** -> Ende des HTML-Dokuments **

## UML-Klassendiagramm
* UML steht für: Unified Modelling Language
* ![grafik](https://github.com/user-attachments/assets/4359ad54-5775-44fb-87fb-4214e67c8b68)
* Aufbau der Klasse: Klassenname, Attribute (Variablen), Methoden/Funktionen
* Beziehungen zwischen Klassen werden dargestellt -> Notation 1, 0, *
* ![grafik](https://github.com/user-attachments/assets/c348131b-2399-428c-be91-73e00ea24887)

## UML-Use-Case-Diagramm
* Use-Case: Unterteilt in User (Strichmännchen), Use-Cases: Mögliche Benutzererfahrung, Notationen von 0...* bzw. 1
* Durchgezogene Linie: Bezug zum User (von Use-Case zum Anwender bzw. umgekehrt)
* gestrichelte Pfeile: Verbindungen zwischen Use-Cases, ggf. mit Bedingung
* ![grafik](https://github.com/user-attachments/assets/155e0d0f-8c2c-47d5-a9ef-ea7336e4de05)
* Beispiel aus den Übungen:
* ![grafik](https://github.com/user-attachments/assets/9d896921-23db-45b6-bdb0-c12b62169871)

## Programmablaufplan – Refactoring
* Refactoring: flächendeckende Veränderung von Abläufen/Code
* Programmablaufplan (PAP): Muster für den optimalen Programmablauf
* -> Prüfung: Optimieren bestehender PAP
* Ausgangslage:
* ![grafik](https://github.com/user-attachments/assets/fa8f3b56-53fa-489c-a93c-120d9a60da43)
* Lösung:
* ![grafik](https://github.com/user-attachments/assets/589b663e-eb3f-498f-9852-6bbc6324668e)

## Einordnung Datenbankmodelle
* Prüfung: Einordnen, Beschreiben und Vergleichen von Modellen
* Eigenschaften:
* generische Datenstruktur (= Modell), generische Operatoren (Querys bzw. vorgefertigte Befehle), Integritätsbedingungen (eindeutige Bestimmung von Attributen, darunter Normalformen)
* ACID-Prinzip muss eingehalten werden (Transaktionsprinzip)

* Modelle:
* Relational
* Objektrelational
* Objektorientiert
* Netzwerk
* Hierarchisch
* Graph
* Dokumentenorientiert
* https://de.wikipedia.org/wiki/Datenbankmodell

## SQL-Abfragen
* -> siehe Dokument DB_Modelle.docx & Grundlagen_Datenbanken_DBMS.docx (Befehle) & Transaktionen_ACID.docx (Ordner Software/Datenbanken)

## Entity-Relationship-Diagramm (ERD)
* ![grafik](https://github.com/user-attachments/assets/b78c8e81-a2e7-4f0d-8910-1cabd80a2200)
* Erläuterung:
* Ovale: Attribute -> Unterstrichen = Primärschlüssel
* Rechtecke: Entitäten
* Rauten: Relationen

* Primärschlüssel (PK): pro Tabelle einmalig, normalerweise fortlaufender Index, kann aber auch zusammengesetzt sein (aus mehreren Attributen)
* Fremdschlüssel (FK): kann pro Tabelle mehrfach vorkommen, ist der Primärschlüssel einer fremden Tabelle -> stellt eine Relation her
* Sekundärschlüssel (SK): eine Art "Fremdschlüssel" -> **keine direkte Beziehung** zu einer anderen Tabelle, ist ein/e zusätzliche/s Attribut/Spalte, welches für Performance-Zwecke erstellt wird (z.B. bei Registrierungen: E-Mail-Adresse, zur Sortierung z.B. Ländercodes (DE, EN, US, RU...))

## Softwareentwicklungsprozess
* ![grafik](https://github.com/user-attachments/assets/2564a147-5288-42d5-91a8-cf525fc7544f)
* Quellcode: Sammlung logischer Ausdrücke
* Compiler: **Übersetzer** -> Logische Ausdrücke in Abstrakte Objekte bzw. Maschinencode, Bytecode etc. umwandeln -> für den Prozessor verständlich machen
* Objektcode: Abstrake Darstellung von Quellcode in Objekten
* Ausführbares Programm: auch Executable (.exe) genannt -> eigenständige Anwendung ("Standalone")
* Linker: verbindet ("linkt") Programm mit Bibliotheken, z.B. moduleinfo o.ä.
* Bibliotheken (Library): Sammlung von Quellcode/Klassen zu einem bestimmten Zweck, z.B. Schnittstellen/APIs, aber auch Standard-Bibliotheken (Math, Util, Matplotlib)

## Schlüsselwörter in der Programmierung:
* Zugriffs- & Rückgabeparameter:
* private: klassenweite Sichtbarkeit einer Variable, Methode etc.
* public: paketweite Sichtbarkeit --
* protected: strenger als private - nur lokal sichtbar, Variablen meistens nicht änderbar
* static (Java-bezogen): statische Variablen -> gehört genau zu einer Klasse, kann aber nicht instanziiert werden (objektunabhängig)
* final: unveränderbar, unabhängig von äußeren Zugriffen
* void: ohne Rückgabewert (Funktion gibt keinen Wert / kein return zurück)

* Bezeichner für Vererbung, Interfaces usw.
* extends -> Vererbung - Bsp.: public class Triangle **extends** Shape {} -> Elternklasse: Shape, Kindklasse: Triangle -> Attribute, Methoden usw.
* implements -> Interface - kombinierbar mit extends (z.B. public class Triangle extends Shape implements AreaCalculator -> Funktionalitäten, Methoden
*            -> erweitert die Funktionen einer Klasse um Attribute, Methoden, Eigenschaften allg...
* Vererbung funktioniert immer nur einmalig (von einer Klasse zur anderen - erweitert eine Klasse um eine weitere)
* Interfaces kann man (fast) unbegrenzt hinzufügen, um die Funktionen einer Klasse zu erweitern
* **E**xtends -> **E**lternklasse, **I**mplements -> **I**nterface

## Fehlersuche (Debugging)
* Bug: 
* Geschichte - 1940er Jahre - in einem der ersten Rechner hat sich eine Motte verfangen -> sorgte für eine Fehlfunktion, engl. Bug = dt. Käfer
* seitdem -> Bug ist ein Fehler jeglicher Form bzw. Fehlfunktion im Programm
* Debugger: ein Werkzeug/Tool zum Entfernen von Fehlfunktionen, heute in der Softwareentwicklung essenziell für Fehlersuche
* Debugging: zeilenweise/manuelle Ausführen von Code -> Variablenbelegungen, Methodenaufrufe usw.
* Breakpoint: selbst gesetzter Haltepunkt -> Markierung im Code für den Compiler, an dieser Stelle/Zeile zu stoppen (wenn möglich), können mit Bedingungen versehen werden

# Fachkompetenz Netzwerke
## OSI-Modell
* OSI = Open System Interconnection
* 7 Schichten, "Netzwerkmodell", klare Schnittstellen
* Eselsbrücke: „Alle Priester saufen Tequila nach der Predigt“ - "All People seem to need Data Processing"
* 1 - Bitübertragung (Physical L.)
* 2 - Sicherung (Data Link)
* 3 - Vermittlung/Paket (Network)
* 4 - Transport
* 5 - Sitzung (Session)
* 6 - Darstellung (Presentation)
* 7 - Anwendung (Application)

## Protokolle
* Layer 7, 6, 5: HTTPS, HTTP, DNS, SFTP, FTP, LDAP
* Layer 4: TCP/UDP
* Layer 3: IP, IPsec
* Layer 2: IEEE 802.3 Ethernet, IEEE 802.11 WLAN, Token Ring
* Layer 1: Token Ring
* https://de.wikipedia.org/wiki/OSI-Modell

## TCP/IP-Modell
* besteht aus 4 Schichten
* für Kommunikation im Netzwerk zuständig
* Anwendungsschicht (HTTPS, IMAP), Transportschicht (TCP, UDP), Internetschicht (IPv4, IPv6, ICMP), Netzzugangsschicht (WLAN, DSL)
* verwendet Protokolle TCP und IP
* DNS, SMTP, IMAP, POP3, TCP, UDP, Telnet, SSH, HTTPS, NFS, ICMP, DHCP

## Wireless Local Area Network (WLAN)
* Verschlüsselungsmethoden: WPA2/WPA3 -> basiert AES

### Switch: erhält Informationen über Ports, MAC-Adressen etc.
* Funktion: verbindet Geräte miteinander (arbeitet auf Schicht 2, Sicherung/Data Link - OSI), leitet Netzwerkverkehr/Pakete gezielt um/weiter
* Einsatzbereich: lokale Netzwerke

### Router: 
* Funktion: leitet Datenpakete zwischen Netzwerken weiter (z.B. LAN/Internet), bestimmt den besten Weg, Kanal, basierend auf IP-Adresse und Routing-Tabellen (arbeitet auf Schicht 3, Vermittlung/Network - OSI)
* Einsatzbereich: WANs

* Zusammenfassung:
*
| **Kriterium**          | **Switch**                                   | **Router**                                    |
|------------------------|----------------------------------------------|-----------------------------------------------|
| **OSI-Schicht**        | Schicht 2 (Sicherungsschicht)                | Schicht 3 (Netzwerkschicht)                   |
| **Adressierung **      | **MAC-Adressen** (physische Adressen)        | **IP-Adressen** (logische Adressen)           |
| **Aufgabe**            | Geräterverbindung im Netzwerk (LAN)          | Verbindet Netzwerke und ermöglicht Internetzugang |
| **Datenweiterleitung** | Sendet Datenpakete basierend auf MAC-Adresse | Leitet Daten zwischen Netzwerken basierend auf der IP-Adresse |
| **Verwendung**         | In **LANs** (z.B. Heim- oder Büronetzwerke)  | In **WANs** und für Internetverbindungen      |
| **Beispiel**           | Verbindet mehrere Computer in einem Büro     | Verbindet ein Heimnetzwerk mit dem Internet   |

## Gebäudeverkabelung & Übertragungsmedien
* Campusverkabelung, Primärverkabelung -> LwL (LichtwellenLeiter)
* Stockwerksverkabelung, Sekundärverkabelung -> LwL oder Kupferkabel
* Etagenverkabelung, Tertiärverkabelung -> Kupferkabel

## Konfiguration von IP-Adressen (IPv4)
### Subnetting - Allgemein
* wörtlich "Unternetze" -> Aufteilen eines großen Netzwerks in kleinere/effizientere Subnetzwerke
* Nutzen: bessere Verwaltung/Sicherheit von IP-Adressen und Geräten
* IPv4: 4 Oktette (0.0.0.0) -> 32 Bit
* IP-Adresse allg.: Netzwerkanteil (Welches Netzwerk?) + Hostanteil (lokale Adresszuweisung)
* Subnetzmaske: analog zu IP (32 Bit) -> Aufteilung der IP-Adresse (Netzwerk/Host)
*               Beispiel: 255.255.255.0 -> erste 24 Bit bilden den Netzwerkanteil, restliche 8 Bit den Hostanteil
* CIDR-Notation: 192.168.1.0**/24** -> Anzahl der Bits, die den Netzwerkanteil bilden

### Subnetting - Berechnung
* gegebene Informationen: Netzwerkadresse - 192.168.1.0/24, Anzahl der gewünschten Subnetze: 4
* Frage 1: Reicht die Anzahl der Bits für 4 Subnetze aus?
* -> zwei zusätzliche Bits notwendig (2^2 = 4)
* Subnetzmaske: 255.255.255.192
* Erklärung/Berechnung von Subnetzmasken (binär)
* Subnetzmaske /24 -> 255.255.255.0
* 255 = 1111 1111 (je 8 Bit)
* 255 = 1111 1111
* 255 = 1111 1111
* 0 = **00**00 0000 -> _**0 Bit**_

* Erweiterung Subnetzmaske auf /26 -> die ersten 2 Bits auf 1 setzen (vom letzten Oktett)
* 255 = 1111 1111 (je 8 Bit)
* 255 = 1111 1111
* 255 = 1111 1111
* 192 = **11**00 0000 -> _**2 Bit**_ -> (2^7 + 2^6 = 128 + 64) 

* Subnetzgröße, Subnetzmaske, Subnetz-Adressen
* Subnetzgröße = berechnet sich aus den verbliebenen Bits (6 Bits = 2^6 = 64 IP-Adressen - 2 reservierte Adressen = **62 übrige IPs** / Hosts)
* Zusammengefasst: 62 (Hosts) + 1 (Broadcast) + 1 (Netzwerk) = 64 -> Gesamtgröße des jeweiligen Netzwerks
* Reservierte Adressen: Netzwerkadresse & Broadcast
* Übersicht/Zuteilung der Subnetze, Netzwerkadressen und Hostadressen

| Subnetz | Netzwerkadresse   | Erste Hostadresse   | Letzte Hostadresse   | Broadcastadresse    |
|---------|-------------------|---------------------|----------------------|---------------------|
| 1       | 192.168.1.0/26    | 192.168.1.1         | 192.168.1.62         | 192.168.1.63        |
| 2       | 192.168.1.64/26   | 192.168.1.65        | 192.168.1.126        | 192.168.1.127       |
| 3       | 192.168.1.128/26  | 192.168.1.129       | 192.168.1.190        | 192.168.1.191       |
| 4       | 192.168.1.192/26  | 192.168.1.193       | 192.168.1.254        | 192.168.1.255       |

* Genauere Erklärung zum Thema Broadcasting:
* https://www.placetel.de/ratgeber/broadcast

## Internet Protokoll Version 6 (IPv6)
* besteht statt Dezimalzahlen aus Hexadezimalzahlen
* Blöcke heißen nicht Oktetten sondern Hextetten oder Sekstetten
* besteht aus 128-Bit, die in 8 Sekstetten aufgeteilt
* Trennung der Blöcke erfolgt nicht mit . sondern mit :
* Beispiel (ungekürzt): 0008:2001:3737:0000:f000:c0b0:0001:0020 
* Verkürzt: 8:2001:3737::f000:c0b0:1:20
* Beispiel (gekürzt): fe80:123:74:2000::
* Verlängert: fe80:0123:0074:2000:0000:0000:0000:0000

## Netzwerkverkabelung – Kupferkabel

## Fehlersuche im Netzwerk
* Im Netzwerk können Fehler in den IP-Konfigurationen auftreten
* ![grafik](https://github.com/user-attachments/assets/8634e85a-d4ed-4d0f-a65a-88d578b90c33)

## Fernwartung

# Fachkompetenz Arbeits- und Geschäftsprozesse

## Das Unternehmen und sein Umfeld
## Unternehmensziele und Wirtschaftlichkeitsüberlegungen
## Prozesse im Unternehmen – der Beschaffungsprozess
## Beschaffungs- und Absatzprozesse im Unternehmen – rechtliche Hintergründe
## Auftragseingangsprozesse im Unternehmen und Preisbildung