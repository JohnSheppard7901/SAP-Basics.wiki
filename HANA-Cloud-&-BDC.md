# SAP HANA Cloud & SAP Business Data Cloud

Beide Themen hängen eng zusammen und bilden gemeinsam die
**Daten-Grundlage** für SAP BTP, KI-Anwendungen und die SAP Business Suite.

---

## Das Zusammenspiel

```
SAP Business Data Cloud (BDC)
(vereinheitlicht, organisiert & kontextualisiert Daten)
        │
        │ speichert auf / basiert auf
        ▼
SAP HANA Cloud
(die eigentliche Datenbank & Verarbeitungs-Engine)
        │
        │ liefert Daten an
        ▼
SAP Business AI / Joule / BTP Apps
```

---

## SAP HANA Cloud

SAP HANA Cloud ist SAPs **vollständig verwaltete Cloud-Datenbank** –
aber deutlich mehr als eine normale Datenbank. Sie ist speziell für
KI-Szenarien und Hochleistungsverarbeitung ausgelegt.

### Was macht sie besonders?

**In-Memory Verarbeitung**
Daten werden im Arbeitsspeicher gehalten statt auf der Festplatte –
das macht Abfragen extrem schnell.

**Multi-Model Datenbank**
Eine einzige Datenbank verarbeitet verschiedene Datentypen:

| Datentyp | Beispiel |
|---|---|
| **Transaktional** | Normale Geschäftsdaten (Bestellungen, Rechnungen) |
| **Analytisch** | Auswertungen und Reports |
| **Graph** | Vernetzte Daten (z.B. Lieferketten) |
| **Spatial** | Geografische Daten |
| **Vector** | KI-Embeddings für semantische Suche |
| **Predictive** | Machine Learning direkt in der Datenbank |

**Pushed-Down Processing**
Die Datenverarbeitung passiert direkt **in der Datenbank** –
die App bekommt schon das fertige Ergebnis statt rohe Daten.
Das macht Apps schlanker und schneller.

### HANA Cloud als KI-Fundament

| Funktion | Beschreibung |
|---|---|
| **Vector Engine** | KI-Embeddings für semantische Suche nativ in der DB |
| **Agentic Memory** | Joule Agents können Kontext aus früheren Gesprächen merken |
| **MCP Support** | KI-Agenten kommunizieren direkt mit der Datenbank |

---

## SAP Business Data Cloud (BDC)

SAP BDC ist SAPs **Daten-Management-Plattform** – sie vereinheitlicht
alle Unternehmensdaten aus verschiedenen SAP-Apps und macht sie für
KI und Analytics nutzbar.

### Was macht BDC?
- Daten aus allen SAP-Modulen zusammenführen
  (S/4HANA, SuccessFactors, Ariba, Concur etc.)
- Auch Daten aus **Nicht-SAP-Systemen** integrieren
- Daten **semantisch anreichern** – die KI versteht nicht nur
  Zahlen sondern auch deren Bedeutung im Geschäftskontext
- Einheitliche Datenbasis für Analytics und KI bereitstellen

### BDC im Flywheel
BDC ist der **Daten-Layer im SAP Flywheel**:
```
Apps ──erzeugen──► Daten (BDC) ──verbessern──► KI ──verbessert──► Apps
```

---

## Der Unterschied auf einen Blick

| | SAP HANA Cloud | SAP BDC |
|---|---|---|
| **Was ist es?** | Die Datenbank | Die Daten-Plattform |
| **Aufgabe** | Daten speichern & verarbeiten | Daten vereinheitlichen & für KI aufbereiten |
| **Ebene** | Technisch (Datenbank-Service) | Fachlich (Datenstrategie & Governance) |
| **Analogie** | Die Festplatte | Das Betriebssystem darüber |

> 💡 Kurz gesagt: HANA Cloud ist **wo** die Daten liegen.
> BDC ist **wie** sie organisiert, vereinheitlicht und
> nutzbar gemacht werden.
