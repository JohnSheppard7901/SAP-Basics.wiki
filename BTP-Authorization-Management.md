# SAP BTP – Sicherheit, Benutzer- und Berechtigungsverwaltung
 
## Einführung
 
SAP BTP (Business Technology Platform) bietet integrierte Mechanismen zur Verwaltung von Benutzern, Rollen und Berechtigungen. Dabei wird zwischen verschiedenen Benutzertypen unterschieden, und die Authentifizierung sowie Autorisierung wird durch ein Zusammenspiel mehrerer spezialisierter Dienste abgewickelt.
 
---
 
## Benutzertypen auf SAP BTP
 
SAP BTP unterscheidet grundlegend zwischen zwei Benutzertypen:
 
### Plattformbenutzer
Plattformbenutzer sind Administratoren, Entwickler oder DevOps-Mitarbeiter, die SAP BTP selbst verwalten und betreiben. Sie arbeiten direkt im BTP Cockpit, deployen Anwendungen, administrieren Services und verwalten andere Benutzer. Kurz gesagt: Sie kümmern sich darum, dass die Plattform läuft.
 
### Geschäftsbenutzer
Geschäftsbenutzer sind normale Mitarbeiter eines Unternehmens, die SAP-Anwendungen für ihre tägliche Arbeit nutzen – zum Beispiel das SAP Business Application Studio oder andere auf SAP BTP bereitgestellte Anwendungen. Sie haben keinen administrativen Zugriff auf die Plattform selbst, sondern nur auf die Anwendungen, für die sie berechtigt sind.
 
---
 
## Organisationsstruktur von SAP BTP
 
SAP BTP ist hierarchisch aufgebaut. Auf jeder Ebene werden eigene Benutzer und Berechtigungen verwaltet:
 
```
Globales Konto
└── Verzeichnisse (optional, zur besseren Strukturierung)
    └── Subaccounts
        └── Umgebungen (Cloud Foundry, Kyma, ABAP)
```
 
- **Globales Konto**: Entspricht dem SAP-Vertrag eines Unternehmens. Hier werden Entitlements (gebuchte Services und Ressourcen) sowie die Abrechnung verwaltet. Beim Vertragsabschluss wird automatisch ein globaler Administrator angelegt.
- **Verzeichnisse**: Optionale Zwischenebene zur Strukturierung vieler Subaccounts.
- **Subaccounts**: Hier werden Anwendungen und Services bereitgestellt. Subaccount-Administratoren verwalten Benutzer und Berechtigungen auf dieser Ebene.
- **Umgebungen**: Cloud Foundry, Kyma und ABAP sind die verfügbaren Laufzeitumgebungen innerhalb eines Subaccounts.
> **Wichtig:** Berechtigungen sind je Ebene getrennt. Rollensammlungen im globalen Konto sind im Subaccount nicht verfügbar und umgekehrt. Ein Subaccount-Administrator hat keine Adminrechte im globalen Konto.
 
---
 
## Das BTP Cockpit
 
Das **BTP Cockpit** ist die webbasierte Verwaltungsoberfläche von SAP BTP. Es ist die zentrale „Schaltzentrale" für Administratoren und kann mit einer Admin-Konsole verglichen werden. Im BTP Cockpit können unter anderem folgende Aufgaben erledigt werden:
 
- Globale Konten, Verzeichnisse und Subaccounts verwalten
- Entitlements (gebuchte Services) zuweisen und einsehen
- Services abonnieren und konfigurieren
- Benutzer anlegen und verwalten
- Rollen und Rollensammlungen erstellen und zuweisen
- Vertrauenskonfigurationen zu Identity Providern einrichten
Wichtig: Nicht jeder Geschäftsbenutzer benötigt Zugang zum BTP Cockpit. Wer nur eine einzelne Anwendung nutzt, greift direkt auf diese Anwendung zu – das Cockpit bleibt den Plattformbenutzern und Administratoren vorbehalten.
 
---
 
## Rollen und Berechtigungen
 
### Rollen
Rollen definieren konkrete Berechtigungen für bestimmte Ressourcen und Services auf SAP BTP. Sie werden von SAP oder den jeweiligen Service-Entwicklern bereitgestellt und können in vielen Fällen nicht direkt verändert werden.
 
### Rollensammlungen
Rollensammlungen bündeln mehrere Rollen zu einer Einheit. Benutzern werden ausschließlich Rollensammlungen zugewiesen – niemals einzelne Rollen direkt. SAP liefert vordefinierte Rollensammlungen mit, es können aber auch eigene erstellt werden.
 
Rollensammlungen werden im **BTP Cockpit** verwaltet und den Benutzern dort zugewiesen. Der Identity Provider (siehe nächster Abschnitt) speichert keine Rollen – er kennt nur die Identität eines Benutzers.
 
### Federation
Bei der Nutzung eines unternehmensinternen Identity Providers gibt es die Möglichkeit der **Federation**: Rollensammlungen werden nicht einzelnen Benutzern, sondern ganzen **Benutzergruppen** im Identity Provider zugewiesen. Wird ein neuer Mitarbeiter der entsprechenden Gruppe hinzugefügt, erhält er automatisch alle zugehörigen Berechtigungen – ohne manuellen Mehraufwand im BTP Cockpit.
 
---
 
## Identity Provider
 
Weder SAP BTP noch das BTP Cockpit speichern Benutzerinformationen direkt. Stattdessen wird die Authentifizierung an einen externen **Identity Provider (IdP)** weitergeleitet. Die Aufgabenteilung ist klar:
 
| Komponente | Aufgabe |
|---|---|
| **Identity Provider** | *Wer bist du?* – Speichert Benutzeridentitäten, Passwörter und Benutzergruppen |
| **BTP Cockpit** | *Was darfst du?* – Verwaltet Rollen und Rollensammlungen und weist sie Benutzern zu |
 
> **Analogie:** Der Identity Provider ist der **Personalausweis** – er bestätigt nur, wer du bist. Das BTP Cockpit ist der **Sicherheitsdienst** – er entscheidet, was du damit machen darfst.
 
### SAP ID Service
Der **SAP ID Service** (`account.sap.com`) ist der standardmäßig vorkonfigurierte Identity Provider in SAP BTP. Er wird vollständig von SAP verwaltet, ist für alle Kunden gemeinsam genutzt und verwaltet offizielle SAP-Benutzerkonten:
 
- **S-User**: SAP-Kundenbenutzer
- **P-User**: SAP-Partnerbenutzer
- **D-User**: SAP-Entwicklerbenutzer
Für normale Firmenmitarbeiter ist der SAP ID Service weniger geeignet, da Unternehmen ihre Benutzer in der Regel intern verwalten.
 
### Unternehmensinterner Identity Provider
Die meisten Unternehmen verwalten ihre Mitarbeiterdaten bereits intern, z.B. im **Microsoft Active Directory**. Diese Benutzerdaten bleiben dabei lokal im Unternehmen – SAP BTP greift nur zur Authentifizierung darauf zu.
 
---
 
## SAP Cloud Identity Services
 
SAP empfiehlt die Nutzung von **SAP Cloud Identity Services** als zentralen Vermittler (Hub) zwischen dem unternehmensinternen Identity Provider und SAP BTP. Der Service besteht aus zwei Komponenten:
 
### Identity Authentication (IAS)
IAS ist verantwortlich für **Authentifizierung und Single Sign-On (SSO)**. Es kann als einziger benutzerdefinierter IdP mit SAP BTP verbunden werden und gleichzeitig bestehende Unternehmens-IdPs integrieren. Wichtige Funktionen:
 
- Identity Federation basierend auf **SAML 2.0**
- Web-SSO und Desktop-SSO
- Zwei-Faktor-Authentifizierung und Social Login
- Passwort-Self-Service (Zurücksetzen, Registrierung, Profilpflege)
- Nutzung als IdP-Proxy zur Einbindung bestehender SSO-Infrastrukturen
> **SAML** (Security Assertion Markup Language) ist ein XML-basierter offener Standard zum Austausch von Authentifizierungs- und Autorisierungsdaten zwischen Identity Provider und Anwendungen.
 
> **SSO** (Single Sign-On) ermöglicht es Benutzern, sich einmalig anzumelden und danach auf mehrere Systeme zuzugreifen, ohne erneut Zugangsdaten eingeben zu müssen.
 
### Identity Provisioning (IPS)
IPS ist verantwortlich für das **Lifecycle-Management von Identitäten** – also das Anlegen, Ändern und Löschen von Benutzern und Gruppen, sowohl in der Cloud als auch On-Premise. Es ermöglicht:
 
- Zentrale, End-to-End-Verwaltung aller Unternehmensidentitäten
- Effizientes Benutzer-Onboarding
- Synchronisation zwischen verschiedenen Benutzerspeichern
---
 
## XSUAA – Authorization and Trust Management Service
 
**XSUAA** (SAP Authorization and Trust Management Service) ist ein SAP-interner Service innerhalb von SAP BTP, der den gesamten Authentifizierungs- und Autorisierungsfluss zwischen Benutzern, Identity Providern und Anwendungen steuert. Er basiert auf dem Open-Source-Projekt **UAA** aus Cloud Foundry und wurde von SAP um BTP-spezifische Funktionen erweitert.
 
> **Wichtig:** XSUAA speichert selbst keine Benutzerdaten. Es benötigt lediglich eine Vertrauensverbindung zu einem Identity Provider (SAP ID Service oder ein unternehmensinterner IdP via IAS).
 
### Authentifizierung mit OAuth und JWT
 
XSUAA nutzt **OAuth 2.0** als offenen Standard für die Autorisierung. OAuth funktioniert ohne direkte Passweitergabe zwischen Diensten – stattdessen werden **JWT-Token** (JSON Web Token, ausgesprochen „jot") verwendet.
 
So funktioniert der Ablauf vereinfacht:
1. Der Benutzer meldet sich an.
2. Der Identity Provider bestätigt die Identität.
3. XSUAA stellt einen **JWT-Token** aus – einen digitalen „Ausweis" mit Benutzerinformationen und Zugriffsrechten.
4. Mit diesem Token kann der Benutzer auf verschiedene Services zugreifen, ohne sich erneut anzumelden.
---

## xs-security.json – Sicherheitserklärung der Anwendung

Als Entwickler musst du XSUAA mitteilen, welche Berechtigungsstruktur
deine Anwendung hat. Das geschieht über die Datei `xs-security.json` –
die „Sicherheitserklärung" deiner App. XSUAA liest diese Datei beim
Deployment und weiß dadurch, welche Rollen und Berechtigungen es für
diese Anwendung verwalten soll.

Die Datei definiert drei Dinge:

- **xsappname**: Der eindeutige Name deiner Anwendung
- **Scopes**: Konkrete Einzelberechtigungen (z.B. `IncidentViewer`,
  `IncidentManager`). Scopes werden mit dem xsappname präfixiert,
  damit sie über mehrere Apps hinweg eindeutig bleiben.
- **Role-Templates**: Fassen mehrere Scopes zusammen und bilden die
  Grundlage für Rollen, die dann im BTP Cockpit zu Rollensammlungen
  gebündelt und Benutzern zugewiesen werden.

> **Roter Faden:** Entwickler definiert Scopes und Role-Templates in
> der `xs-security.json` → XSUAA registriert diese Struktur →
> Administrator bündelt Rollen zu Rollensammlungen im BTP Cockpit →
> Benutzer erhält Rollensammlung zugewiesen → Rollensammlung landet
> im JWT Token → Anwendung prüft Token und erlaubt oder verbietet
> Aktionen.

---
 
## App Router
 
Bei modernen SAP-Anwendungen, die aus mehreren **Micro-Services** bestehen, gibt es den **App Router** als zentralen Einstiegspunkt. Er ist eine Node.js-Anwendung (verfügbar im öffentlichen NPM-Registry) und wird über eine Konfigurationsdatei namens `xs-app.json` gesteuert.
 
Der App Router übernimmt folgende Aufgaben:
 
- **Authentifizierung**: Leitet Anmeldeanfragen an den XSUAA-Service weiter
- **Routing**: Verteilt eingehende Anfragen an die richtigen Micro-Services im Hintergrund
- **Statische Inhalte**: Liefert Dokumente, Bilder und andere Dateien direkt aus
---
 
## Zusammenspiel aller Komponenten
 
Alle beschriebenen Komponenten greifen im Betrieb ineinander. Der vollständige Authentifizierungs- und Autorisierungsfluss sieht folgendermaßen aus:
 
```
Benutzer
  │
  ▼
App Router          ← Zentraler Einstiegspunkt der Anwendung
  │
  ▼
XSUAA               ← Prüft Berechtigung, stellt JWT-Token aus
  │
  ▼
Identity Provider   ← Bestätigt die Identität des Benutzers
(SAP ID Service     (über SAP Cloud Identity Services / IAS)
 oder Corporate IdP)
  │
  ▼
Anwendung / Micro-Service   ← Zugriff wird gewährt
```
 
Die **Rollenverwaltung** bleibt dabei stets im **BTP Cockpit**. Der Identity Provider kennt nur die Identität. XSUAA ist die Brücke, die beides zusammenführt und den sicheren Zugriff ermöglicht.
