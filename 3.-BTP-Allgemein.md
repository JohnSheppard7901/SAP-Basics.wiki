## Was ist SAP BTP?

BTP steht für Business Technology Platform.
SAP BTP ist SAPs **Entwicklerplattform** – also die Umgebung auf der Entwickler
eigene Anwendungen bauen, SAP-Systeme erweitern und integrieren können.

In Cloud-Begriffen ist SAP BTP ein **PaaS (Platform as a Service)** – du bekommst
eine fertige Plattform mit allen nötigen Tools, ohne dich um Server oder
Betriebssysteme kümmern zu müssen.

---

## Die drei Cloud-Modelle im Überblick

Zum Verständnis wo BTP einzuordnen ist:

| Modell | Was bekommst du? | SAP-Beispiel |
|---|---|---|
| **IaaS** – Infrastructure as a Service | Nur der Server, alles andere selbst | - |
| **PaaS** – Platform as a Service | Fertige Entwicklungsplattform | **SAP BTP** |
| **SaaS** – Software as a Service | Fertige Software, einfach nutzen | SAP S/4HANA Cloud, SAP SuccessFactors |

---

## Wofür wird SAP BTP genutzt?

- Eigene Apps entwickeln die auf SAP-Daten zugreifen
- SAP-Systeme erweitern ohne den „Clean Core" zu verändern
- Verschiedene SAP und Nicht-SAP-Systeme integrieren
- Mobile Apps bauen die mit SAP kommunizieren


**Die 4 Säulen von SAP BTP:**

| Säule | Was steckt dahinter? |
|---|---|
| **App Development & Automation** | Schnelle Entwicklung eigener Apps, Low-Code-Tools (SAP Build) |
| **Data & Analytics** | Datenanalyse und datengestützte Entscheidungen |
| **Integration** | Verbindung zwischen SAP- und Drittanbieter-Systemen |
| **Artificial Intelligence** | KI direkt in Geschäftsprozesse eingebettet |



> 💡 **Für Entwickler:** SAP BTP ist der Ort wo du als SAP-Developer
> arbeiten wirst – nicht direkt im ERP-System, sondern drumherum.

---

## Verbindung zu anderen SAP-Produkten

- **SAP S/4HANA** (das ERP) läuft als SaaS – du nutzt es
- **SAP BTP** (die Plattform) läuft als PaaS – du entwickelst darauf
- Beide sind Teil der **SAP Business Suite**

---


## Cloud Architektur – Public vs. Private Edition

SAP S/4HANA gibt es in zwei Varianten:

**SAP S/4HANA Cloud Public Edition (Multi-Tenant)**
Wie ein Hochhaus – viele Unternehmen teilen dieselbe SAP-Installation.
Jeder hat seine eigenen Daten, aber die Software darunter ist für alle gleich.
Wenig Anpassungsmöglichkeiten direkt im System.

**SAP S/4HANA Cloud Private Edition (Single-Tenant)**
Wie ein eigenes Haus – ein Unternehmen hat seine eigene SAP-Installation
mit mehr Kontrolle und Anpassungsmöglichkeiten.

SAP Private Edition läuft nicht zwingend auf SAP-eigenen Servern – SAP kann die Infrastruktur auch bei einem Anbieter wie Azure und AWS mieten (IaaS) und darauf dann S/4HANA betreiben.

---

## Clean Core

Egal ob Public oder Private Edition – SAP empfiehlt heute das
**Clean Core Prinzip**: Der SAP-Kern wird nicht direkt verändert.

Früher hat man SAP-Standardcode direkt modifiziert – das führte dazu dass
Updates von SAP nicht mehr funktionierten oder sehr aufwändig waren.

Heute gilt: Erweiterungen werden **außerhalb des Kerns** entwickelt,
entweder auf SAP BTP oder mit moderner ABAP-Entwicklung (**ABAP Cloud**).



*Letzte Aktualisierung: April 2026*