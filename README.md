[README-2.md](https://github.com/user-attachments/files/36283525/README-2.md)
<div align="center">

# ORIGIN

### Open-Source Shareholder Intelligence Tool for Pre-Seed & Seed Investor Research

*From historical shareholder lists to visual ownership structures.*

![Platform: macOS](https://img.shields.io/badge/Platform-macOS-222222?style=flat-square&logo=apple&logoColor=white)
![Python 3.12–3.13](https://img.shields.io/badge/Python-3.12%20%7C%203.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Obsidian Canvas](https://img.shields.io/badge/Visualization-Obsidian%20Canvas-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
![OpenAI API](https://img.shields.io/badge/AI-OpenAI%20API-222222?style=flat-square)
![Status: Experimental RC1](https://img.shields.io/badge/Status-Experimental%20RC1-64748B?style=flat-square)

**Local Execution · AI-powered Extraction · Historical Shareholder Mapping**

[Visual Preview](#visual-preview) · [Über ORIGIN](#über-origin) · [Workflow](#workflow) · [Installation](#1-installation-und-vorbereitung-macos) · [User Guide](#3-shareholder-research-durchführen) · [Hinweise](#hinweise-und-limitationen)

</div>

---

## Visual Preview

<!-- Vor der Veröffentlichung: anonymisierten Screenshot mit fiktiven bzw. vollständig anonymisierten Namen unter assets/origin-preview.png ablegen. -->

![ORIGIN – Historical Shareholder Mapping in Obsidian Canvas](https://github.com/OliverGerd98/origin/blob/main/Bildschirmfoto%202026-12-13%20um%2013.16.08.png)

*Beispielhafte Visualisierung einer historischen Gesellschafterstruktur in Obsidian Canvas. Die Darstellung verbindet das Unternehmen mit datierten Gesellschafterlisten und den darin aufgeführten Gesellschaftern. Grün markiert erstmals in einer späteren analysierten Liste beobachtete Gesellschafter, nicht bestätigte Investmentzeitpunkte.*

---

## Hintergrund und Problemstellung

Die Identifikation früher Investoren deutscher Start-ups ist häufig mit erheblichem manuellem Rechercheaufwand verbunden. Historische Gesellschafterlisten müssen im Handelsregister recherchiert, einzeln heruntergeladen und ausgewertet werden. Die darin aufgeführten Gesellschafter werden anschließend manuell erfasst. Eine strukturierte Visualisierung ihrer historischen Entwicklung fehlt dabei häufig.

## Über ORIGIN

ORIGIN ist ein kostenloses, lokal ausgeführtes und KI-gestütztes Shareholder Intelligence Tool zur Analyse und Visualisierung historischer Gesellschafterstrukturen deutscher Unternehmen.

Der Fokus liegt auf den **bis zu vier ältesten unterschiedlichen, datierten Gesellschafterlisten unter den gefundenen Dokumenten**, um insbesondere potenzielle Pre-Seed- und Seed-Investoren zu identifizieren. Die Auswahl erfolgt nach dem Datum der Registeraufnahme.

### Key Features

| Feature | Funktion |
| :--- | :--- |
| **Automated Document Retrieval** | Gezielter Abruf historischer Gesellschafterlisten aus dem deutschen Handelsregister. |
| **AI-powered Extraction** | Extraktion natürlicher Personen und Gesellschaften mittels OpenAI API. |
| **Historical Shareholder Mapping** | Chronologische Darstellung historischer Gesellschafterstrukturen. |
| **Interactive Visualization** | Gemeinsame Visualisierung der analysierten Listen in Obsidian Canvas. |
| **Source Traceability** | Verlinkung der Original-PDFs und Angabe der jeweiligen PDF-Seiten. |
| **Local Data Storage** | Lokale Speicherung von Dokumenten und Analyseergebnissen. |
| **Bring Your Own API Key** | Nutzung eines persönlichen OpenAI API-Schlüssels. |

**Zielgruppe:** Venture-Capital-Investoren · Business Angels · Gründerinnen und Gründer · Investment Professionals · M&A- und Research-Analysten.

## Workflow

```mermaid
flowchart LR
    A["01 · Firmierung"] --> B["02 · Handelsregister"]
    B --> C["03 · Original-PDFs"]
    C --> D["04 · OpenAI API"]
    D --> E["05 · Obsidian Canvas"]
    F["Manueller PDF-Import"] --> C
```

### Visualisierung

Eine gemeinsame Analyse-Canvas zeigt die ausgewerteten Gesellschafterlisten mit den zugehörigen natürlichen Personen und Gesellschaften. Jede Liste ist mit dem Original-PDF verknüpft.

---
## 1. Installation und Vorbereitung (macOS)

### 1.1 ORIGIN herunterladen

Das vollständige ORIGIN-Softwarepaket für macOS über den folgenden Link herunterladen:

[**Download ORIGIN – Public Beta RC1 (.zip)**](https://github.com/OliverGerd98/origin/raw/refs/heads/main/ORIGIN_Public_RC1_Mac.zip)

Das Paket enthält sämtliche erforderlichen ORIGIN-Programmdateien. Eine bestehende ORIGIN-Installation ist nicht erforderlich.

### 1.2 Python installieren

Die reguläre macOS-Version von Python 3.13.x herunterladen und installieren (Python 3.12.x wird ebenfalls unterstützt). Anschließend im Finder unter **Programme → Python 3.13** beziehungsweise **Python 3.12** die Datei `Install Certificates.command` ausführen.

[Python herunterladen](https://www.python.org/downloads/macos/)

Es werden keine zusätzlichen Python-Pakete, keine Conda-Umgebung und keine bestehende ORIGIN-Installation benötigt.

### 1.3 Obsidian installieren

Obsidian herunterladen und installieren. Die für die Visualisierung erforderliche Canvas-Funktion ist bereits integriert.

[Obsidian herunterladen](https://obsidian.md/download)

### 1.4 OpenAI API-Key erstellen

Einen persönlichen API-Key erstellen, die API-Abrechnung einrichten und sicherstellen, dass das Modell `gpt-5.6-terra` über die Responses API verfügbar ist. Ein ChatGPT-Abonnement ersetzt die API-Abrechnung nicht.

[OpenAI API-Key erstellen](https://platform.openai.com/api-keys)

Den Schlüssel vertraulich behandeln. Für den Offline-Demo-Modus wird kein API-Key benötigt.

### 1.5 ORIGIN initialisieren

1. Die heruntergeladene ZIP-Datei entpacken.
2. Den entpackten ORIGIN-Ordner auf den Schreibtisch verschieben. Die interne Ordnerstruktur unverändert lassen.
3. `ORIGIN Offline-Demo.command` per Doppelklick öffnen (empfohlener Ersttest). Alternativ `ORIGIN starten.command` öffnen; nach Erstellung des Vaults kann der erste Dialog abgebrochen werden.

Die erforderliche Ordnerstruktur wird automatisch erstellt. Die Offline-Demo verwendet ausschließlich fiktive Daten und simulierte KI-Ergebnisse; sie führt keine Netzwerkanfragen aus.

## 2. ORIGIN mit Obsidian verknüpfen

1. Obsidian öffnen.
2. Unten links auf den Namen des aktuellen Vaults klicken und **Vaults verwalten** auswählen. Falls noch kein Vault geöffnet ist, direkt zur Vault-Auswahl wechseln.
3. Bei **Ordner als Vault öffnen** (Open folder as vault) auf **Öffnen** klicken.
4. Zum entpackten ORIGIN-Ordner auf dem Schreibtisch navigieren.
5. Den darin enthaltenen Ordner `ORIGIN Vault` öffnen bzw. im Auswahldialog markieren.
6. Sobald die vier unten gezeigten Unterordner sichtbar sind, **keinen davon auswählen**, sondern direkt auf **Öffnen** klicken.

```text
ORIGIN/
└── ORIGIN Vault/         ← Diesen Ordner als Vault öffnen
    ├── Companies/
    ├── Documents/
    ├── Investors/
    └── Network/
```

7. Unter **Einstellungen → Kern-Erweiterungen** (Core plugins) prüfen, ob Canvas aktiviert ist.

ORIGIN und Obsidian greifen jetzt auf denselben lokalen Ordner zu. Eine zusätzliche API-Verknüpfung oder ein Community-Plugin ist nicht erforderlich.

| Ordner | Inhalt |
| :--- | :--- |
| `Companies` | Generierte Unternehmens- und Analyse-Canvas-Dateien |
| `Documents` | Original-PDFs, Registerarchive und strukturierte Analyseergebnisse |
| `Investors` | Reserviert für mögliche spätere Erweiterungen |
| `Network` | Reserviert für mögliche spätere Erweiterungen |

Falls die Offline-Demo ausgeführt wurde, befindet sich unter `Companies` bereits eine fiktive Analyse-Canvas zur Überprüfung der Visualisierung und PDF-Verlinkung.

---

## 3. Shareholder Research durchführen

### 3.1 ORIGIN starten

`ORIGIN starten.command` per Doppelklick öffnen. Im Fenster **Was möchtest du tun?** stehen drei Funktionen zur Verfügung:

| Modus | Anwendungsfall |
| :--- | :--- |
| **Handelsregister: gezielter Listenabruf und Analyse** | Neue Unternehmensrecherche |
| Archivierte Register-PDFs analysieren | Bereits lokal archivierte Dokumente erneut analysieren |
| PDFs vom Mac analysieren (ohne Registerabruf) | Eigene Gesellschafterlisten importieren und analysieren |

Für eine neue Registerrecherche die erste Option auswählen und auf **Weiter** klicken. Die Hinweise zur zulässigen Nutzung beachten.

### 3.2 Unternehmen identifizieren

1. Die Website des zu analysierenden Unternehmens öffnen.
2. Die vollständige Firmierung aus dem Impressum entnehmen (z. B. `Beispiel GmbH`).
3. Die Firmierung in ORIGIN eingeben und auf **Weiter** klicken.
4. Die Hinweise zur Einzelabfrage lesen und bestätigen, sofern die Nutzung zulässig ist.

### 3.3 Rechtsträger auswählen

1. Den entsprechenden Rechtsträger aus den Suchergebnissen auswählen und auf **Weiter** klicken.
2. Firmierung, Registergericht und Registernummer mit den Angaben im Impressum abgleichen.
3. Bei Übereinstimmung die Auswahl bestätigen.

### 3.4 Historische Gesellschafterlisten abrufen

ORIGIN durchsucht gezielt den relevanten Dokumentenbereich des Handelsregisters und identifiziert historische Gesellschafterlisten.

Die Hinweise zum Umfang der Suche prüfen und bestätigen. Anschließend lädt ORIGIN bis zu vier der ältesten unterschiedlichen, datierten Gesellschafterlisten unter den gefundenen Dokumenten herunter und archiviert diese lokal.

Nach Abschluss der Archivierung die Ergebnismeldung prüfen und auf **OK** klicken.

### 3.5 KI-gestützte Dokumentenanalyse starten

1. **Neues Registerarchiv gefunden. Jetzt KI-Analyse starten?** bestätigen.
2. Die Hinweise zur Übermittlung der vollständigen PDFs an die OpenAI API lesen und bestätigen, sofern die Verarbeitung zulässig ist.
3. Den persönlichen OpenAI API-Schlüssel verdeckt eingeben und auf **Weiter** klicken.
4. ORIGIN analysiert die Dokumente und extrahiert die aufgeführten natürlichen Personen und Gesellschaften.
5. Sobald **Analyse erstellt** erscheint, auf **OK** klicken.

### 3.6 Visualisierung in Obsidian öffnen

1. Obsidian öffnen und den ORIGIN Vault auswählen.
2. Zum Unterordner `Companies` navigieren.
3. Die neu erstellte **Analyse-Canvas** des Unternehmens öffnen.

Die historische Gesellschafterstruktur steht nun als gemeinsame Visualisierung inklusive chronologischer Dokumentenzuordnung und Verlinkung der Original-PDFs zur Verfügung.

> **Tipp:** Falls die API-Analyse abbricht, ORIGIN neu starten und „Archivierte Register-PDFs analysieren“ auswählen. Die bereits gespeicherten PDFs müssen nicht erneut aus dem Handelsregister abgerufen werden.

---

## Technische Architektur

| Komponente | Technologie |
| :--- | :--- |
| Benutzeroberfläche | macOS / AppleScript |
| Registerabruf | Python-Standardbibliothek / HTTPS |
| Dokumentenanalyse | OpenAI Responses API |
| Visualisierung | Obsidian Canvas / JSON |
| Datenspeicherung | Lokales Dateisystem |

## Hinweise und Limitationen

- **Rechercheumfang:** Die gezielte Suche kann ältere Listen außerhalb des durchsuchten Bereichs übersehen. Das Registeraufnahmedatum ist kein Investmentdatum.
- **Datenqualität:** Dokumentierte Gesellschafter sind nicht automatisch bestätigte Pre-Seed- oder Seed-Investoren. Alle extrahierten Angaben sind anhand der Originaldokumente zu prüfen.
- **Datenschutz:** Originale und Ergebnisse werden lokal gespeichert. Bei der KI-Analyse werden vollständige PDFs nach ausdrücklicher Bestätigung an OpenAI übermittelt. `store=false` schließt nicht sämtliche Aufbewahrungsmechanismen aus. Der API-Key wird vom Programm nicht dauerhaft gespeichert. API-Kosten können entstehen.
- **Registerzugang:** ORIGIN ist auf Einzelabfragen ausgelegt und nutzt ein vorsorgliches lokales HTTP-Abruflimit. Dieses ersetzt keine rechtliche Prüfung. Schutzmaßnahmen dürfen nicht umgangen werden; eine systematische Sammlung zum Aufbau paralleler Register ist nicht vorgesehen. Die [Nutzungsordnung des Registerportals](https://www.handelsregister.de/rp_web/information/welcome.xhtml) und geltende Datenschutzbestimmungen sind zu beachten.

### Entwicklungsstatus

ORIGIN befindet sich im experimentellen Release-Candidate-Stadium für macOS. Die Kernfunktionen der lokalen Vorläuferversionen wurden live erprobt. Eine umfassende Validierung der eigenständigen Public Edition auf unterschiedlichen Systemkonfigurationen steht noch aus. Der automatisierte Registerabruf ist vor öffentlicher Freigabe rechtlich zu prüfen. Falls dies nicht geklärt ist, sollte zunächst nur der PDF-Import veröffentlicht werden.

### Lizenz und Attribution

Der Register-Retriever basiert auf [handelsregister-cli](https://github.com/DespotB/handelsregister-cli) von Despot Bitschnau (MIT-Lizenz). Der ursprüngliche Lizenzhinweis bleibt erhalten: [MIT-Lizenz des Retrievers](Engine/origin_retriever/LICENSE). Weitere Informationen: [Third-Party Notices](THIRD_PARTY_NOTICES.md).

Die Lizenzierung der eigenen ORIGIN-Komponenten ist vor dem öffentlichen Release abschließend festzulegen.

---

<div align="center">

**ORIGIN** · From historical shareholder lists to visual ownership structures.

</div>


## Development & Credits

**ORIGIN**

Developed by Oliver Schüürmann.

Konzeption, Prozessautomatisierung, KI-gestützte Dokumentenanalyse und Visualisierung historischer Gesellschafterstrukturen.

**Third-Party Attribution**

Die technische Grundlage des Handelsregister-Retrievers basiert auf dem Open-Source-Projekt [handelsregister-cli](https://github.com/DespotB/handelsregister-cli) von Despot Bitschnau, veröffentlicht unter der MIT-Lizenz.

Der Retriever wurde für den spezifischen Anwendungsfall von ORIGIN angepasst und um eine KI-gestützte Analyse-Engine sowie eine automatisierte Obsidian-Canvas-Integration ergänzt.

Copyright © 2026 Despot Bitschnau (handelsregister-cli).

Die ursprünglichen Lizenz- und Copyright-Hinweise sind im Softwarepaket enthalten.
