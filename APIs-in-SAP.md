## Was ist eine API?

Eine API (Application Programming Interface) ist eine **Schnittstelle zwischen
zwei Systemen** – sie ermöglicht es Anwendungen miteinander zu kommunizieren,
ohne dass sie wissen müssen wie die andere Seite intern funktioniert.

In einer SAP-Landschaft kommunizieren über APIs zum Beispiel:
- SAP S/4HANA mit SAP SuccessFactors
- SAP BTP-Apps mit On-Premise-Systemen
- SAP-Systeme mit Drittanbieter-Lösungen (z.B. Salesforce)

---

## API-Typen

| Typ | Beschreibung |
|---|---|
| **REST** | Häufigster Standard, HTTP-basiert, einfach und flexibel |
| **SOAP** | Älter, XML-basiert, noch in vielen SAP-Altsystemen vorhanden |
| **OData** | SAP-spezifische Erweiterung von REST – SAP-Standard |
| **GraphQL** | Modern und flexibel, in SAP weniger verbreitet |

---

## OData – Der SAP-Standard

OData ist besonders relevant weil es in SAP **überall** vorkommt –
Fiori-Apps, CAP-Services und RAP-Services nutzen alle OData.

Es basiert auf REST, erweitert es aber um praktische Abfragefunktionen
direkt in der URL:

| Funktion | Beispiel |
|---|---|
| **Filtern** | `?$filter=price gt 100` |
| **Sortieren** | `?$orderby=name` |
| **Felder auswählen** | `?$select=name,price` |

> 💡 Wenn du mit CAP oder RAP einen Service baust, wird daraus
> automatisch ein OData-Service generiert – du musst OData nicht
> manuell implementieren.

---

## SAP Business Accelerator Hub

Der SAP Business Accelerator Hub ([api.sap.com](https://api.sap.com)) ist
das zentrale **API-Verzeichnis von SAP**.

Als Developer kannst du dort:
- Alle verfügbaren SAP-APIs durchsuchen (S/4HANA, SuccessFactors, BTP, Concur etc.)
- API-Dokumentation und Schemas lesen
- APIs direkt im Browser ausprobieren (Sandbox mit Testdaten)
- API Keys zur Authentifizierung generieren

> 💡 Vergleichbar mit Swagger UI – aber für alle SAP-Produkte gleichzeitig.
> Wenn du nicht weißt welche APIs SAP für ein bestimmtes System anbietet,
> schaust du zuerst hier nach.
