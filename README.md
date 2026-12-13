# ORIGIN | Installation & User Guide

## 1. Installation und Vorbereitung (macOS)

**1.1 ORIGIN herunterladen**

Das GitHub-Repository öffnen und über „Code → Download ZIP“ herunterladen.

[GitHub-Link]

**1.2 Python installieren**

Python 3.13.x herunterladen und installieren. Anschließend im Python-Programmordner die Datei „Install Certificates.command“ ausführen.

https://www.python.org/downloads/macos/

**1.3 Obsidian installieren**

Obsidian herunterladen und installieren. Die für die Visualisierung erforderliche Canvas-Funktion ist bereits in Obsidian integriert.

https://obsidian.md/download

**1.4 OpenAI API-Key erstellen**

Einen persönlichen OpenAI API-Key erstellen und die API-Abrechnung einrichten.

https://platform.openai.com/api-keys

**1.5 ORIGIN initialisieren**

- Die heruntergeladene ZIP-Datei entpacken.
- Den ORIGIN-Ordner auf den Schreibtisch verschieben.
- Die Datei „ORIGIN starten.command“ per Doppelklick öffnen.

Die erforderliche Ordnerstruktur wird automatisch erstellt.

## 2. ORIGIN mit Obsidian verknüpfen

1. Obsidian öffnen.
2. Unten links auf den Namen des aktuellen Vaults klicken.
3. „Vaults verwalten“ auswählen.
4. Bei „Ordner als Vault öffnen“ auf „Öffnen“ klicken.
5. Zum ORIGIN-Ordner auf dem Schreibtisch navigieren.
6. Den darin enthaltenen Ordner „ORIGIN Vault“ auswählen.
7. Innerhalb dieses Ordners befinden sich folgende Unterordner:

   - Companies
   - Documents
   - Investors
   - Network

8. Keinen dieser Unterordner auswählen, sondern direkt auf „Öffnen“ klicken.

ORIGIN und Obsidian sind nun über den gemeinsamen lokalen Vault miteinander verbunden.

## 3. Shareholder Research durchführen

**3.1 ORIGIN starten**

Die Datei „ORIGIN starten.command“ per Doppelklick öffnen.

Im Auswahlfenster „Was möchtest du tun?“ stehen drei Funktionen zur Verfügung:

- Handelsregister: gezielter Listenabruf und Analyse
- Archivierte Register-PDFs analysieren
- PDFs vom Mac analysieren (ohne Registerabruf)

Für eine neue Unternehmensrecherche die erste Option auswählen und auf „Weiter“ klicken.

**3.2 Unternehmen identifizieren**

- Die Website des zu analysierenden Unternehmens öffnen.
- Die vollständige Firmierung aus dem Impressum entnehmen.
- Die Firmierung in ORIGIN eingeben.
- Auf „Weiter“ klicken.
- Die Hinweise zur Einzelabfrage lesen und bestätigen.

**3.3 Rechtsträger auswählen**

- Den entsprechenden Rechtsträger aus den Suchergebnissen auswählen.
- Auf „Weiter“ klicken.
- Firmierung, Registergericht und Registernummer mit den Angaben im Impressum abgleichen.
- Bei Übereinstimmung die Auswahl bestätigen.

**3.4 Historische Gesellschafterlisten abrufen**

ORIGIN durchsucht den relevanten Dokumentenbereich des Handelsregisters und identifiziert die historischen Gesellschafterlisten.

Die Ergebnisse und Hinweise zum Umfang der Suche bestätigen. Anschließend lädt ORIGIN bis zu vier der ältesten unterschiedlichen, datierten Gesellschafterlisten aus den gefundenen Dokumenten herunter und archiviert diese lokal.

Nach erfolgreicher Archivierung auf „OK“ klicken.

**3.5 KI-gestützte Dokumentenanalyse starten**

- Die Aufforderung „Neues Registerarchiv gefunden. Jetzt KI-Analyse starten?“ bestätigen.
- Die Hinweise zur Übermittlung der PDFs an die OpenAI API lesen und bestätigen.
- Den persönlichen OpenAI API-Schlüssel eingeben.
- Auf „Weiter“ klicken.

ORIGIN analysiert die Dokumente, extrahiert die aufgeführten natürlichen Personen und Gesellschaften und erstellt eine gemeinsame Visualisierung der historischen Gesellschafterstruktur.

Sobald die Meldung „Analyse erstellt“ erscheint, auf „OK“ klicken.

**3.6 Visualisierung in Obsidian öffnen**

- Obsidian öffnen.
- Im ORIGIN Vault zum Unterordner „Companies“ navigieren.
- Die neu erstellte Analyse-Canvas des Unternehmens öffnen.

Die historische Gesellschafterstruktur steht nun als interaktives Organigramm einschließlich chronologischer Dokumentenzuordnung und Verlinkung der Original-PDFs zur Verfügung.

Die Analyse dient der Identifikation potenzieller Frühphaseninvestoren. Die extrahierten Angaben sind anhand der Originaldokumente zu überprüfen und stellen keinen eigenständigen Nachweis einer Pre-Seed- oder Seed-Investition dar.
