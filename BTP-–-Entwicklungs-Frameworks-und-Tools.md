Dieses Kapitel gibt einen Überblick über wichtige Entwicklungs-Frameworks
und Tools auf der SAP Business Technology Platform.

| Bereich | Frameworks / Tools |
|---|---|
| **Frontend / UI** | SAPUI5, OpenUI5, SAP Fiori |
| **Backend / App** | Java + Spring, CAP, RAP |
| **Mobile** | MDK, iOS SDK, Android SDK |
| **IDE / Tools** | BAS, ABAP Dev Tools, BTP Cockpit |
| **Orientierung** | SAP BTP Guidance Framework |


---
## 1. Überblick

SAP will eine gemeinsame Entwickler-Erfahrung schaffen für:
- Business Experts
- Citizen Developers
- Professional Developers

| Rolle | Wer? | Aufgaben |
|---|---|---|
| **Professional Developer** | Softwareentwickler | Komplexe Apps und Services entwickeln, gesamter Dev-Lifecycle (Design, Code, Testing, Versioning), komplexe Business-Logik implementieren |
| **Citizen Developer** | Business-Experten | Prozesse im eigenen Bereich verbessern, Apps und Workflows mit Low-Code/AI-Tools bauen, ohne tiefes Tech-Wissen |
| **IT Administrator** | Basis-Admin | Governance, Security, Monitoring, Lifecycle-Management, Deployments koordinieren, BTP-Plattform verwalten |

Fusion Teams = alle drei Rollen arbeiten zusammen an einem Projekt.

Dafür gibt es verschiedene Frameworks und Tools für Frontend, Backend,
Daten, Workflows und mobile Entwicklung.

---

## 2. Frontend & UI

### SAPUI5 / OpenUI5

SAPUI5 ist ein Frontend Framework für Web-Anwendungen. OpenUI5 ist die Open-Source-Variante davon. 

Es basiert typischerweise auf dem MVC-Prinzip (Model-View-Controller), bei dem die Benutzeroberfläche meist in XML-Views definiert wird, die Logik in JavaScript oder zunehmend TypeScript in Controllern liegt und Daten über Modelle wie JSON oder häufig OData aus Backend-Systemen eingebunden werden. Durch Data Binding werden UI und Daten automatisch synchronisiert. Eine UI5-Anwendung ist oft über Dateien wie `manifest.json` und `Component.js` strukturiert und unterstützt Routing für Navigation zwischen Views. OpenUI5 liefert den offenen Kern mit diesen Grundprinzipien, während SAPUI5 zusätzliche SAP-spezifische Erweiterungen und Fiori-Komponenten für Enterprise-Anwendungen bietet.

### SAP Fiori
SAP Fiori ist das **Design-System** von SAP. Es definiert:
- Look & Feel
- UI-Komponenten und Design-Richtlinien
- Benutzerfreundliche Geschäftsoberflächen

Verfügbar für: Web, iOS, Android und Conversational Interfaces.

> 💡 Wichtig: Fiori = Design-System, SAPUI5 = Technologie mit der
> man Fiori-Apps baut.

---

## 3. Backend & App Development

### Java und Spring auf SAP BTP
Mit Cloud Foundry oder Kyma kann man Java-Anwendungen direkt auf
SAP BTP entwickeln und betreiben – mit Spring oder CAP als Framework.

Vorteile:
- Gute Integration mit SAP-Systemen
- Nutzung von SAP BTP Services
- Klassische Enterprise-Entwicklung

### SAP Cloud Application Programming Model (CAP)
CAP ist ein sehr wichtiges Framework für **cloud-native Business Apps**. Es kann kombiniert werden mit: SAP Fiori, SAP HANA, SAP Build, React, Angular, Vue.js

Unterstützt: **Node.js** und **Java**

Bausteine:
- CDS Datenmodelle
- Services
- Event Handler
- Business Logic

Typischer Ablauf:
1. Projekt anlegen
2. Daten mit CDS modellieren
3. Business Logik implementieren
4. Deployment auf SAP BTP

**CDS (Core Data Services) ist eine Sprache um Datenmodelle zu definieren:**
```java
// So definierst du ein Datenmodell in Spring/JPA
@Entity
public class Order {
    @Id
    private Long id;
    private String customer;
    private Double amount;
}
```

```cds
//In CAP mit CDS sieht das so aus:
entity Orders {
    key ID       : Integer;
        customer : String;
        amount   : Decimal;
}
```


### ABAP RESTful Application Programming Model (RAP)
RAP ist das moderne Framework für **ABAP-Entwickler**.
Damit kann man:
- OData Services bauen
- Fiori-Apps entwickeln
- CRUD-Prozesse umsetzen

Wichtige Bausteine:
- CDS (Core Data Services)
- Behavior Definitions
- Service Models
- ABAP Business Logic

### RAP vs. CAP

| | RAP | CAP |
|---|---|---|
| **Sprache** | ABAP | Java / Node.js |
| **Zielgruppe** | ABAP Entwickler | Cloud-native Entwickler |
| **Umgebung** | ABAP Environment | Cloud Foundry / Kyma |

---

## 4. Mobile Entwicklung

| Tool | Beschreibung |
|---|---|
| **SAP Mobile Development Kit (MDK)** | JavaScript-basiert, läuft auf iOS, Android und Web |
| **SAP BTP SDK for iOS** | Native Apps mit Swift |
| **SAP BTP SDK for Android** | Native Android Apps |

---

## 5. Tools & Entwicklungsumgebungen

| Tool | Beschreibung |
|---|---|
| **SAP Business Application Studio (BAS)** | Cloud-basierte IDE für App-Entwicklung, Extensions und Full-Stack-Entwicklung |
| **ABAP Development Tools** | ABAP-Entwicklung in Eclipse |
| **SAP BTP Cockpit** | Zentrale Verwaltungsoberfläche für SAP BTP |

---

## 6. SAP BTP Guidance Framework

Das SAP BTP Guidance Framework ist ein **Kompass für Architektur und
Entwicklung** auf BTP. Es bietet:
- Entscheidungsleitfäden
- Referenzarchitekturen
- Best Practices und Methodiken
- Technologie-Empfehlungen
- DevOps-Prinzipien

> 💡 Kein Entwicklungstool – sondern Orientierungshilfe bei der Frage:
> Welche Technologie und Architektur passt zu meinem Use Case?


