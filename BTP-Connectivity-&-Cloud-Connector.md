## Warum braucht man Connectivity?

Als Developer baust du Erweiterungen und Apps **außerhalb des SAP-Kerns** (Clean Core).
Diese Apps müssen aber trotzdem auf SAP-Daten zugreifen – entweder aus dem Internet
oder aus einem lokalen On-Premise-System. Dafür bietet SAP BTP Connectivity-Funktionen.

---

## Die zwei Verbindungstypen

| Typ | Wann? | Wie? |
|---|---|---|
| **Internet Connectivity** | Deine App ruft eine externe API auf | Standard HTTPS |
| **Cloud-to-On-Premise** | Deine App braucht Daten aus einem lokalen SAP-System | Cloud Connector |

---

## Was ist der Cloud Connector?

Viele Unternehmen betreiben noch alte SAP-Systeme lokal auf eigenen Servern
(On-Premise). Diese sind nicht direkt über das Internet erreichbar – sie stehen
hinter einer Firewall.

Der **Cloud Connector** löst dieses Problem:
- Er wird **lokal im Unternehmensnetzwerk** installiert
- Er baut einen **verschlüsselten Tunnel** zwischen dem On-Premise-System und dem BTP Subaccount
- Nur explizit freigegebene Ressourcen sind über diesen Tunnel erreichbar
- Das interne Netzwerk bleibt dabei geschützt

> 💡 Vergleichbar mit einem VPN ins Firmennetzwerk – nur andersrum.
> Nicht das lokale System öffnet sich nach außen, sondern der
> Cloud Connector baut aktiv eine Verbindung zu BTP auf.

---

## Für Developer

Wenn du eine BTP-App entwickelst die auf On-Premise-Daten zugreift:
1. Der Basis-Admin richtet den Cloud Connector ein
2. Du konfigurierst eine **Destination** in deinem BTP Subaccount
3. Deine App ruft die Destination auf – der Rest passiert automatisch

> ⚠️ Du musst den Cloud Connector nicht selbst aufsetzen –
> aber du musst verstehen warum er da ist und wie die
> Verbindung in deiner App funktioniert.
