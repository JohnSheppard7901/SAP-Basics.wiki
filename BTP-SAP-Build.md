SAP Build ist SAPs **zentrale Plattform für App-Entwicklung, Automatisierung
und digitale Workspaces** auf BTP. Es kombiniert Low-Code-Tools mit
professioneller Entwicklung und KI – und stellt sicher dass Erweiterungen
außerhalb des SAP-Kerns gebaut werden (Clean Core).

---
## Unterschied zwischen SAP Build und BTP

```  
┌─────────────────────────────────────────┐
│              SAP BTP                    │
│  (die gesamte Entwicklerplattform)      │
│                                         │
│  ┌─────────────┐  ┌─────────────────┐   │
│  │  SAP Build  │  │  andere BTP     │   │
│  │  (Low-Code  │  │  Services       │   │
│  │  + AI Tools)│  │  (HANA, CAP,    │   │
│  └─────────────┘  │  Security...)   │   │
│                   └─────────────────┘   │
└─────────────────────────────────────────┘
```
SAP BTP ist die gesamte Plattform – sie stellt bereit:

* Laufzeitumgebungen (Cloud Foundry, Kyma, ABAP)
* Datenbankservices (HANA Cloud)
* Security-Services
* Connectivity
* Und vieles mehr...

SAP Build ist eine Tool-Suite auf BTP – speziell für:

* App-Entwicklung (visuell + Code)
* Prozessautomatisierung
* KI-Agenten bauen

---
## Die 4 Hauptkomponenten

### SAP Build Apps
Entwicklungsumgebung für Cloud-Apps und Erweiterungen – sowohl visuell
(Low-Code) als auch mit Code (CAP, ABAP Cloud).
Primäre IDE: **SAP Business Application Studio (BAS)**

### SAP Build Process Automation
Automatisierung von Workflows und Prozessen per **Drag-and-Drop**.
- Citizen Developer können ohne tiefes IT-Wissen Prozesse bauen
- Enthält RPA (Robotic Process Automation) für repetitive Aufgaben
- Wiederverwendbare Komponenten wie Bots und Workflow-Bausteine

### SAP Build Work Zone
Ein **digitaler Arbeitsplatz** – eine zentrale Oberfläche von der aus
Mitarbeiter alle ihre Apps, Aufgaben und Informationen erreichen.
Vergleichbar mit einem personalisierten, intelligenten Intranet-Portal.

### Joule Studio & AI Agents
Umgebung zum Bauen von KI-gestützten Skills und autonomen Agenten.

| Baustein | Beschreibung |
|---|---|
| **Joule Skills** | Einfache, regelbasierte Einzelschritte |
| **AI Agents** | Komplexe, mehrstufige Prozesse die selbst planen und entscheiden |

Beispiele:
- Lebensläufe screenen und Interviews planen (HR)
- Lieferverzögerungen analysieren und Lösungen vorschlagen (Logistik)
- Lieferantenperformance überwachen (Procurement)
- Finanzbetrug erkennen

> 💡 Ein **Skill** macht genau eine definierte Sache. Ein **Agent**
> entscheidet selbst welche Schritte er braucht um ein Ziel zu erreichen –
> wie ein digitaler Mitarbeiter.

---

## SAP Build Code – Für Professional Developers

SAP Build Code ist SAPs **turn-key Entwicklungsumgebung** für professionelle
Entwickler. Es kombiniert alle nötigen Tools in einer Cloud-basierten Umgebung.

### Enthaltene Technologien

| Bereich | Technologie |
|---|---|
| **IDE** | SAP Business Application Studio (BAS) |
| **Backend** | SAP Cloud Application Programming Model (CAP) |
| **Frontend** | SAPUI5, SAP Fiori Elements |
| **Mobile** | SAP Mobile Services, iOS/Android SDKs |
| **Datenbank** | SAP HANA Cloud |
| **CI/CD** | SAP Continuous Integration & Delivery |
| **Security** | SAP Authorization and Trust Management |
| **KI-Copilot** | Joule |

### Was du damit bauen kannst
- SAP Fiori / SAPUI5 Web-Apps
- Mobile Apps (hybrid und native)
- SAP HANA Native Applications
- Multi-Tenant SaaS Apps
- Side-by-Side Extensions (Clean Core)

### Joule als Coding-Copilot
Joule unterstützt dich aktiv beim Entwickeln:
1. Du beschreibst deinen Use Case in natürlicher Sprache
2. Joule generiert Datenmodell und Services
3. Du kannst Business-Logik per Prompt hinzufügen lassen
4. Joule generiert und führt Unit Tests aus
5. Joule kann eine Fiori-UI daraus erstellen

> 💡 Du musst nicht alles von Grund auf selbst schreiben –
> Joule übernimmt repetitive und strukturierte Teile, du fokussierst
> dich auf die eigentliche Business-Logik.

---

## Zusammenfassung

| Komponente | Zielgruppe | Zweck |
|---|---|---|
| **SAP Build Apps** | Alle Rollen | Apps visuell oder per Code bauen |
| **SAP Build Process Automation** | Citizen Developer | Workflows und RPA automatisieren |
| **SAP Build Work Zone** | End-User / Admins | Zentraler digitaler Arbeitsplatz |
| **Joule Studio** | Alle Rollen | KI-Skills und Agenten bauen |
| **SAP Build Code** | Professional Developer | Vollständige Cloud-Entwicklungsumgebung |

