## 1. Side-by-Side Extensibility

In SAP S/4HANA Cloud kann man den Kern nicht mehr direkt mit eigenem Code erweitern. Das führt zum Prinzip **"Keep the Core Clean"** – Erweiterungen leben als separate Apps neben dem SAP-Kern und kommunizieren über APIs.

- Einfache Anpassungen (z.B. eigene Felder in Fiori) → **Key-User Extensibility** (kein Code nötig)
- Komplexe Businesslogik → **Side-by-Side Extensibility auf SAP BTP**

---

## 2. RAP vs. CAP

Es gibt zwei Wege, Erweiterungen auf der BTP zu bauen:

| | RAP | CAP |
|---|---|---|
| Voller Name | ABAP RESTful Application Programming Model | Cloud Application Programming Model |
| Sprache | ABAP | Node.js / Java / TypeScript |
| Fokus | S/4HANA Extensions (bleibt in der ABAP-Welt) | Multimicroservice SaaS & S/4HANA Extensions |
| Runtime | ABAP Environment | Cloud Foundry / Kyma |

> **Multimicroservice** = App aus vielen kleinen, unabhängigen Services statt einem großen Block.

---

## 3. Cloud Foundry vs. Kyma Runtime

Eine **Runtime** ist die verwaltete Infrastruktur auf der BTP, in der dein Code läuft. Für CAP stehen zwei Optionen zur Verfügung:

| | Cloud Foundry | Kyma |
|---|---|---|
| Konzept | Platform-as-a-Service | Kubernetes-basiert |
| Einstieg | Einfach – Code pushen, SAP managed den Rest | Komplexer, mehr Kontrolle |
| Typisch für | Standard CAP Apps | Container-native Microservices |

**Für den CAP-Einstieg:** Cloud Foundry ist der Standard.

---

## 4. CAP – Komponenten & Architektur

CAP ist ein **Full-Stack Framework** mit einem eingebauten **"Golden Path"** – bewährte Best Practices sind direkt Teil des Frameworks.

| Komponente | Beschreibung |
|---|---|
| **CDS** (Core Data Services) | Herzstück – Datenmodelle & Services in eigener Sprache (CDL). Vergleichbar mit `@Entity` in JPA, aber mächtiger. |
| **Service SDKs** | Bibliotheken für Java & Node.js. Fertige Integration für Auth, SaaS-Onboarding etc. |
| **Datenbank** | Primär SAP HANA Cloud. Auch PostgreSQL oder SQLite (lokal) möglich. |
| **Frontend** | SAP Fiori empfohlen, aber auch React, Angular, Vue.js möglich. |
| **Dev Tools** | SAP Business Application Studio (webbasiert) oder VS Code lokal. |
| **Runtimes** | Cloud Foundry oder Kyma. |

---

## 5. SAP BTP Developer's Guide

Um in der Fülle der BTP-Optionen nicht den Überblick zu verlieren, gibt es den **SAP BTP Developer's Guide** – kein Framework, sondern ein offizieller Blueprint mit Best Practices für die BTP-Entwicklung.


---

*Quelle: SAP Learning – "Develop extensions with CAP following the SAP BTP Developer's Guide"*
