SAP Integration Suite ist SAPs **Integrationsplattform (iPaaS)** auf SAP BTP.
Sie verbindet verschiedene Systeme miteinander und ist der zentrale Ort für
alle Integrations-Szenarien im SAP-Umfeld.

---

## Wofür wird sie genutzt?

| Szenario | Beispiel |
|---|---|
| **SAP ↔ SAP** | S/4HANA mit SuccessFactors verbinden |
| **SAP ↔ Non-SAP** | S/4HANA mit Salesforce oder ServiceNow |
| **Cloud ↔ On-Premise** | BTP-App mit lokalem SAP-System |
| **B2B** | Datenaustausch mit externen Partnern |

---

## Die 4 Kernkomponenten

### Cloud Integration
Fertige Integrations-Templates für SAP und Non-SAP Systeme.
Viele Standard-Integrationen gibt es bereits vorgefertigt –
du musst nicht alles selbst bauen.

### API Management
APIs designen, veröffentlichen, schützen und monitoren.
Du kannst damit kontrollieren:
- Wer deine APIs nutzen darf
- Wie oft sie aufgerufen werden dürfen
- Wie Traffic und Sicherheit gesteuert werden

### Open Connectors
Über **160 fertige Konnektoren** zu beliebten Drittanbieter-Apps
wie Salesforce, ServiceNow oder Slack – statt eine eigene
Integration zu bauen nimmst du einfach den fertigen Konnektor.

### Integration Advisor
KI-gestütztes Tool das bei der Entwicklung von Integrations-Mappings
hilft – also wenn Datenstrukturen zwischen zwei Systemen
unterschiedlich sind und angeglichen werden müssen.

---

## Zusätzliche Funktionen

| Funktion | Beschreibung |
|---|---|
| **Event Mesh** | Echtzeit-Datenaustausch über Events |
| **Graph** | Einheitliche API über mehrere SAP-Systeme hinweg |
| **Trading Partner Management** | B2B-Integrationen mit externen Partnern verwalten |
| **Migration Assessment** | Aufwand für Migration von alten Integrations-Szenarien einschätzen |

---

## Einordnung in SAP BTP

SAP Integration Suite ist ein **Service auf SAP BTP** – genauso wie SAP Build.

```
┌─────────────────────────────────────────────────┐
│                   SAP BTP                       │
│                                                 │
│  ┌─────────────┐  ┌──────────────────────────┐  │
│  │  SAP Build  │  │  SAP Integration Suite   │  │
│  │  (Apps &    │  │  (Integrationen & APIs)  │  │
│  │  Automation)│  │                          │  │
│  └─────────────┘  └──────────────────────────┘  │
│                                                 │
│  + HANA Cloud, Security Services, ...           │
└─────────────────────────────────────────────────┘
```

> 💡 SAP Build = du baust Apps und Automatisierungen.
> SAP Integration Suite = du verbindest Systeme miteinander.
> SAP BTP = die Plattform auf der beides läuft.

