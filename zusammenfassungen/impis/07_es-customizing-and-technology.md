---
id: impis-07-es-customizing
kurs: impis
nr: 7
titel: Enterprise System Customizing: Global Bike Case Study, Customizing-Schritte & FI/CO-Konzepte
quellen: 63_IMPES_ES_Customizing.pdf
seiten: 13
---

> **Kurz gesagt:** Skript **63** von Prof. Dr. Jens Lauterbach schlägt die Brücke von der Theorie der ERP-Einführung direkt in die praktische **SAP-S/4HANA-Konfiguration** anhand des **Global Bike Configuration Case**. Im Mittelpunkt stehen die **Projektphasen der Fallstudie** (*Phase 0 Discovery, Phase 1 Realization Finance [FI], Phase 2 Realization Procurement [MM]*), das **4-stufige Standardvorgehen beim Customizing** (*Enterprise Structure $\to$ Process Customizing $\to$ Master Data $\to$ Testing*), zentrale **SAP-Glossarbegriffe** (*Account Assignment, Accounting Document, Automatic Postings, Balance Sheet Account*) sowie ausgewählte prüfungsrelevante **FI/CO-Kernkonzepte** – insbesondere die **Organisationsstruktur-Hierarchie** (*Client $\to$ Operating Concern $\to$ Controlling Area $\to$ Credit Control Area / Chart of Accounts $\to$ Company Code $\to$ Business Area*), **Kontengruppen, Nummernkreise, Toleranzgruppen, Sachkontentypen, Kostenarten** und die **vier FI-Teilbereiche** (*FI-GL, FI-AP, FI-AR, FI-AA*).

## 🎯 Lernziele
- Den Aufbau des **Global Bike Configuration Case** mit seinen Phasen (*Phase 0 Discovery*, *Phase 1 Realization Finance [FI]*, *Phase 2 Realization MM [Procurement]*) wiedergeben (S. 3–4 / Folien 3–4).
- Die **vier wiederkehrenden Customizing-Schritte** (*Enterprise Structure, Process Customizing, Master Data, Testing Business Processes*) in der richtigen Reihenfolge erklären (S. 6 / Folie 6).
- Wichtige Informationsquellen (*SAP Help Portal*, Moodle-Glossar) sowie grundlegende Buchhaltungsbegriffe im SAP-System (*Kontierung, Buchhaltungsbeleg, Automatische Buchungen, Bestandskonto*) sicher definieren (S. 7 / Folie 7).
- Die vollständige **Global Bike Finance Org Structure** (*Client, Operating Concern, Controlling Area, Credit Control Area, Chart of Accounts, Company Code, Business Area*) zeichnen und die Bedeutung jeder Organisationseinheit erklären (S. 9 / Folie 9).
- Zentrale **Finance-Process-Customizing-Elemente** (*Payment Transactions, Account Groups, Number Ranges, Tolerance Groups*) und **Finance Master Data** (*G/L Accounts inkl. Reconciliation Accounts, Standard Cost Center Hierarchy, Primary vs. Secondary Cost Elements, Cost Center Groups, Open Posting Period*) fachlich abgrenzen (S. 10–11 / Folien 10–11).
- Die **vier FI-Teilmodule** (*FI-GL, FI-AP, FI-AR, FI-AA*) ihren jeweiligen Geschäftsprozessen und Werteflüssen (*value flows*) im Testing zuordnen (S. 12 / Folie 12).

## 📖 Kerninhalte

### 1. Global Bike Customizing Case Study: Überblick & Phasen (S. 3–4 / Folien 3–4)
Die praktische Umsetzung im Kurs basiert auf dem **Global Bike Configuration Case** für **SAP S/4HANA**. Der Fokus im Semester liegt auf den Phasen **0, I (FI)** und **II (MM)** *(Phase III SD/Fulfillment und Phase IV bauen im Curriculum optional darauf auf)*:

| Case-Study-Phase | Inhalt / Aktivitäten |
|---|---|
| **Phase 0 – Discovery** | • Problemanalyse und Lösungsvorschlag (*Problem Analysis and Solution Proposal*)<br>• Projektplanung und Präsentation (*Project Planning and Presentation*) |
| **Phase 1 – Realization Finance (FI)** | • Konfiguration / Customizing des **Finanzmoduls (FI/CO)** entlang der 4 Customizing-Schritte (I.1–I.4) |
| **Phase 2 – Realization MM (Procurement)** | • Konfiguration / Customizing des **Material-Management-Moduls (MM)** für den Beschaffungsprozess entlang der 4 Customizing-Schritte (II.1–II.4) |

---

### 2. Die 4 Customizing-Schritte & Terminologie-Quellen (S. 6–7 / Folien 6–7)

#### a) Das 4-Stufen-Standardvorgehen pro SAP-Modul (Folie 6)
In jeder Realisierungsphase (FI, MM, SD) erfolgt das Customizing zwingend in exakt dieser aufeinander aufbauenden Reihenfolge:

```
┌───────────────────────────┐   ┌────────────────────┐   ┌──────────────┐   ┌───────────────────────────┐
│ 1. Organizational /       │──►│ 2. Process         │──►│ 3. Master    │──►│ 4. Testing Business       │
│    Enterprise Structure   │   │    Customizing     │   │    Data      │   │    Processes              │
└───────────────────────────┘   └────────────────────┘   └──────────────┘   └───────────────────────────┘
  Organisationsgerüst             Prozessregeln,           Stammdaten         End-to-End-Testbuchungen
  definieren & zuordnen           Kontengruppen,           (Konten, KSt,      zur Verifikation aller
  (z. B. Buchungskreis)           Nummernkreise            Kreditoren...)     Werteflüsse ($$)
```

#### b) Quellen & zentrale SAP-Glossarbegriffe (Folie 7)
- **Offizielle Quellen zum Begriffsverständnis:**
  - **SAP Help Portal** (`https://help.sap.com/`): Zentrale SAP-S/4HANA-Dokumentation (*Feature Scope Description, Getting Started Guide, Product Assistance, SAP Notes*).
  - **Zweisprachiges Case-Study-Glossar (Moodle):** Verbindet englische SAP-Begriffe mit deutschen Fachdefinitionen und Aufgabenbezügen.
- **Zentrale Grundbegriffe aus dem Glossar (Folie 7):**
  - **Account Assignment (Kontierung):** Feststellung bzw. Zuweisung der Konten zur Verbuchung eines Geschäftsvorfalls.
  - **Accounting Document (Buchhaltungsbeleg):** Dokumentiert wertmäßige Veränderungen innerhalb eines Buchungskreises (*Company Code*) aufgrund von Geschäftsvorfällen. Besteht aus mehreren Positionen (*line items / postings*), die Einzelbewegungen kontobezogen ausweisen. Beim Buchen werden die **Verkehrszahlen (*transaction figures*)** der bebuchten Konten fortgeschrieben; der Beleg repräsentiert den Originalbeleg (z. B. eine Rechnung) im SAP-System.
  - **Automatic Postings (Automatische Buchungen):** Vom System automatisch erzeugte Buchungen (z. B. bei Sonderhauptbuchvorgängen wie Anzahlungen $\to$ Umsatzsteuer oder Besitzwechseln $\to$ Wechselsteuer). Erfordert hinterlegte Konten, **Buchungsschlüssel (*posting keys*)** und **Kontofindungsregeln (*account determination rules*)** – im Standard bereits vorkonfiguriert, aber bei eigenem Kontenplan anpassbar.
  - **Balance Sheet Account (Bestandskonto):** Sachkonto, auf dem Zugänge (*debit*) und Abgänge (*credit*) eines Bestands aus Geschäftsvorfällen geführt werden.

---

### 3. Ausgewählte Customizing-Konzepte im Modul Finance (FI/CO) (S. 9–12 / Folien 9–12)

#### a) Global Bike Finance Organizational Structure (Folie 9 – Top-Klausurthema!)
Im Global-Bike-Customizing wird die finanzwirtschaftliche Unternehmensstruktur über **7 Organisationsebenen** geschachtelt aufgebaut:

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    Client: Global Bike Group (Mandant)                  │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │          Operating Concern (global): GL00 (Ergebnisbereich)       │  │
│  │  ┌──────────────────────────────┐ ┌────────────────────────────┐  │  │
│  │  │ Controlling Area (CO):       │ │ Controlling Area (CO):     │  │  │
│  │  │ CA North Am. (NA##)          │ │ CA Europe (EU##)           │  │  │
│  │  └──────────────┬───────────────┘ └─────────────┬──────────────┘  │  │
│  │  ┌──────────────┴───────────────────────────────┴──────────────┐  │  │
│  │  │         Credit Control Area (global): GL##                  │  │  │
│  │  │  ┌───────────────────────────────────────────────────────┐  │  │  │
│  │  │  │        Chart of Accounts (global): GL## (Kontenplan)  │  │  │  │
│  │  │  │   ┌───────────────────────┐ ┌─────────────────────┐   │  │  │  │
│  │  │  │   │  Company Code (FI):   │ │  Company Code (FI): │   │  │  │  │
│  │  │  │   │  CC US##              │ │  CC DE##            │   │  │  │  │
│  │  │  │   └───────────┬───────────┘ └──────────┬──────────┘   │  │  │  │
│  │  │  │ ══════════════╪════════════════════════╪═════════════ │  │  │  │
│  │  │  │         Business Area Bikes (BI##) [querliegend!]     │  │  │  │
│  │  │  └───────────────────────────────────────────────────────┘  │  │  │
│  │  └─────────────────────────────────────────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
```

| Organisationseinheit (EN / DE) | Kürzel (Global Bike) | Fachliche Bedeutung im SAP-System |
|---|---|---|
| **Client** *(Mandant)* | `Global Bike Group` | Höchste hierarchische, kaufmännisch und technisch abgeschlossene Einheit im SAP-System (entspricht der Konzernebene). |
| **Operating Concern** *(Ergebnisbereich)* | `GL00` *(global)* | Oberste Auswertungsebene im Controlling für die Ergebnis- und Marktsegmentrechnung (CO-PA). |
| **Controlling Area** *(Kostenrechnungskreis)* | `NA##`, `EU##` | Zentrale Organisationseinheit im internen Rechnungswesen (CO) für Kostenrechnung; bei Global Bike nach Regionen (Nordamerika / Europa) getrennt. |
| **Credit Control Area** *(Kreditkontrollbereich)* | `GL##` *(global)* | Organisatorische Einheit zur globalen Vergabe und Überwachung von Kundenkreditlimits. |
| **Chart of Accounts** *(Kontenplan)* | `GL##` *(global)* | Geordnetes Verzeichnis aller Sachkonten (*G/L Accounts*); global definiert, damit alle Buchungskreise einheitliche Kontenstrukturen nutzen. |
| **Company Code** *(Buchungskreis)* | `CC US##`, `CC DE##` | Kleinste **selbstständig bilanzierende rechtliche Einheit** im externen Rechnungswesen (FI) – erstellt eigene Bilanz und GuV (z. B. US- und DE-Tochtergesellschaft). |
| **Business Area** *(Geschäftsbereich)* | `BI##` *(Bikes)* | **Buchungskreisübergreifender** Arbeits-/Produktbereich für interne Segmentbilanzen und -berichte (legt sich quer über `CC US##` und `CC DE##`). |

#### b) Finance Process Customizing (Folie 10)
Nach dem Aufbau der Organisationsstruktur werden die Buchungs- und Steuerungsregeln parametrisiert:
1. **Set up company code for payment transactions:** Einrichtung des Buchungskreises für automatisierte und manuelle Zahlungsprozesse.
2. **Account Groups (Kontengruppen):**
   - Gruppieren Sachkonten (oder Geschäftspartner) mit **ähnlichen Merkmalen** (*similar characteristics*, z. B. liquide Mittel, Anlagevermögen, Aufwandskonten).
   - Legen zulässige **Nummernkreise (*Define number ranges*)** pro Kontengruppe fest.
   - Steuern den **Feldstatus (*Define field status*)**, d. h. welche Eingabefelder beim Anlegen/Pflegen eines Kontos Muss-, Kann- oder ausgeblendete Felder sind.
3. **Number Ranges for Financial Accounting (FI):** Definieren eindeutige Belegnummern-Intervalle für Buchhaltungsbelege im externen Rechnungswesen (z. B. Rechnungen, Zahlungen).
4. **Number Ranges for Controlling (CO):** Definieren Belegnummern-Intervalle für interne Controlling-Buchungen (z. B. Umbuchungen, Verrechnungen).
5. **Tolerance Groups (Toleranzgruppen):** Definieren Obergrenzen für zulässige Buchungsbeträge pro Beleg/Position sowie maximale Zahlungs- und Skontodifferenzen pro Mitarbeitergruppe (internes Kontrollsystem).

#### c) Finance Master Data (Folie 11)
Auf Basis der Struktur und Prozessregeln werden die konkreten Stammdaten angelegt:
- **General Ledger Accounts (Sachkonten / G/L Accounts):**
  - **Balance Sheet Accounts (Bestandskonten / Bilanzkonten):** Erfassen Vermögens- und Kapitalbestände (Saldovortrag ins Folgejahr).
  - **Income Statement Accounts (Erfolgskonten / GuV-Konten):** Erfassen periodenbezogene Aufwendungen und Erträge (Abschluss über die GuV).
  - **Reconciliation Accounts (Abstimmkonten):** Spezielle Hauptbuchkonten, die **Nebenbücher (*Sub-ledgers*)** wie Kreditoren (FI-AP), Debitoren (FI-AR) oder Anlagen (FI-AA) automatisch in Echtzeit mit dem Hauptbuch (FI-GL) verbinden. Sie können **nicht direkt manuell bebucht** werden!
- **Standard (Cost Center) Hierarchy (Kostenstellen-Standardhierarchie):** Obligatorische Baumstruktur, die **alle** Kostenstellen eines Kostenrechnungskreises vollständig abbildet.
- **Cost Elements (Kostenarten):**
  - **Primary Cost Elements (Primäre Kostenarten):** Entstehen durch Verbrauch von Produktionsfaktoren von außerhalb des Unternehmens (z. B. Gehälter, Miete, Material); besitzen ein **direktes 1:1-Gegenstück als GuV-Aufwandskonto** in FI.
  - **Secondary Cost Elements (Sekundäre Kostenarten):** Dienen **ausschließlich der internen Leistungsverrechnung** innerhalb des Controllings (CO, z. B. Umlagen zwischen Kostenstellen); besitzen **kein direktes Gegenstück** als externes FI-Konto.
- **Cost Center Groups (Kostenstellengruppen):** Beliebige zusätzliche Gruppierungen von Kostenstellen für Auswertungen, Planung und Verrechnungen.
- **Open Posting Period (Buchungsperiode öffnen):** Organisatorische Freigabe des aktuellen Buchungszeitraums (Monat/Geschäftsjahr) – zwingende Voraussetzung, bevor Test- oder Echtbuchungen gebucht werden können!

#### d) Testing Business Processes – Die 4 Teilbereiche der Finanzbuchhaltung (Folie 12)
Im vierten Schritt wird überprüft, ob alle **Werteflüsse (*Recording of value flows ($$)*)** aus angrenzenden Geschäftsprozessen und Transaktionen korrekt verbucht werden:

| FI-Teilmodul | Prozessbezug / Inhalt | Typische Buchungen / Geschäftsvorfälle |
|---|---|---|
| **General Ledger Accounting (FI-GL)** *(Hauptbuchhaltung)* | Zentrales Hauptbuch (Bilanz & GuV); empfängt direkte Buchungen und automatische Nebenbuch-Abstimmungen. | Direkte Sachkontenbuchungen (*G/L postings*) für Miete (*rent*), Nebenkosten (*utilities*), Löhne/Gehälter (*wages*) etc. |
| **Accounts Payable Accounting (FI-AP)** *(Kreditorenbuchhaltung)* | Teil des **Beschaffungsprozesses (*Procurement Process*, MM)**. | Lieferantenrechnungen, Verbindlichkeiten, Zahlungsausgänge an Lieferanten. |
| **Accounts Receivable Accounting (FI-AR)** *(Debitorenbuchhaltung)* | Teil des **Auftragsabwicklungs-/Vertriebsprozesses (*Fulfillment Process*, SD)**. | Kundenrechnungen, Forderungen, Zahlungseingänge von Kunden. |
| **Asset Accounting (FI-AA)** *(Anlagenbuchhaltung)* | Nebenbuch für das Anlagevermögen über dessen gesamten Lebenszyklus. | **Zugang (*Acquisition*)**, **Abschreibung (*Depreciation*)**, **Abgang (*Retirement*)**. |

---

## ⚠️ Klausurfallen & typische Fehler
- **Reihenfolge der 4 Customizing-Schritte vertauschen:** Stammdaten (*Master Data*) lassen sich erst anlegen, wenn zuvor die **Enterprise Structure** (z. B. Buchungskreis, Kontenplan) definiert UND das **Process Customizing** (z. B. Kontengruppen mit Nummernkreisen) eingerichtet wurde! Testing kommt immer zuletzt.
- **Company Code vs. Controlling Area vs. Business Area verwechseln:** Der **Company Code (Buchungskreis)** ist die kleinste selbstständig bilanzierende **rechtliche** Einheit (externes FI). Die **Controlling Area (Kostenrechnungskreis)** dient dem internen Controlling (CO). Die **Business Area (Geschäftsbereich)** liegt **buchungskreisübergreifend** quer über mehrere Buchungskreise (interne Segmentberichterstattung).
- **Reconciliation Account direkt bebuchen wollen:** Ein *Abstimmkonto* (z. B. Verbindlichkeiten aus LuL) wird **niemals direkt** bebucht, sondern automatisch über das zugehörige Nebenbuch (z. B. Kreditor in FI-AP) mitgeführt, damit Hauptbuch und Nebenbuch immer exakt übereinstimmen!
- **Primary vs. Secondary Cost Elements:** *Primary Cost Elements* bilden externen Werteverzehr ab (Verbindung zu FI-GuV-Konten); *Secondary Cost Elements* existieren ausschließlich für interne CO-Verrechnungen.
- **Vergessene Buchungsperiode (*Open Posting Period*):** Selbst bei perfekt gepflegten Konten scheitert das Testing in SAP sofort mit einer Fehlermeldung, wenn die aktuelle Buchungsperiode nicht geöffnet wurde!

## 🧠 Merkhilfen
- **Die 4 Customizing-Schritte (`O-P-M-T`):** *„**O**hne **P**rozesse **M**acht **T**esten keinen Sinn!“* $\to$ **O**rganizational Structure $\to$ **P**rocess Customizing $\to$ **M**aster Data $\to$ **T**esting.
- **Global Bike FI-Hierarchie von außen nach innen:** *Mandant (**Client**) $\to$ Ergebnis (**Operating Concern**) $\to$ Kosten (**Controlling Area**) $\to$ Kredit & Kontenplan (**Credit Control / Chart of Accounts**) $\to$ Bilanzfirma (**Company Code**) + Querschnitt (**Business Area**).*
- **Kontengruppe = 3 Aufgaben (`G-N-F`):** **G**ruppieren ähnlicher Konten, **N**ummernkreise definieren, **F**eldstatus steuern.
- **FI-AP vs. FI-AR Eselsbrücke:** **P**ayable = **P**rocurement (wir **p**ayen/bezahlen Lieferanten); **R**eceivable = Fulfillment (wir **r**eceiven/erhalten Geld von Kunden).

## 📌 Begriffe auf einen Blick
| Begriff | Bedeutung |
|---|---|
| Client (Mandant) | Höchste organisatorische und datentechnische Ebene im SAP-System (Konzernebene). |
| Company Code (Buchungskreis) | Kleinste selbstständig bilanzierende rechtliche Einheit im externen Rechnungswesen (FI) mit eigener Bilanz und GuV. |
| Controlling Area (Kostenrechnungskreis) | Zentrale Organisationseinheit im internen Rechnungswesen (CO) für die Kosten- und Leistungsrechnung. |
| Chart of Accounts (Kontenplan) | Systematisches Verzeichnis aller Sachkonten (*G/L Accounts*), das einem oder mehreren Buchungskreisen zugeordnet wird. |
| Business Area (Geschäftsbereich) | Buchungskreisübergreifendes Segment für interne Ergebnis- und Bilanzberichte (z. B. Produktsparte *Bikes*). |
| Account Group (Kontengruppe) | Steuert Gruppierung ähnlicher Konten, deren Nummernkreise und den Feldstatus beim Anlegen/Pflegen. |
| Tolerance Group (Toleranzgruppe) | Legt maximale Buchungsbeträge und zulässige Zahlungs-/Skontodifferenzen pro Benutzergruppe fest. |
| Reconciliation Account (Abstimmkonto) | Sachkonto im Hauptbuch (FI-GL), das Nebenbuchbuchungen (FI-AP, FI-AR, FI-AA) automatisch in Echtzeit synchronisiert. |
| Primary vs. Secondary Cost Elements | Primäre Kostenarten = externer Werteverzehr mit FI-Bezug; Sekundäre Kostenarten = reine interne CO-Leistungsverrechnung. |
| Accounting Document (Buchhaltungsbeleg) | Wertmäßige Abbildung eines Geschäftsvorfalls im Buchungskreis mit Positionen (*line items*), die Kontenverkehrszahlen fortschreiben. |

## ✅ Selbsttest
**F1:** Nennen Sie die vier Standard-Schritte des SAP-Customizings in der korrekten Reihenfolge und erklären Sie kurz, was in jedem Schritt passiert.
**A:** (1) *Organizational / Enterprise Structure* (Definition und Zuordnung der Organisationseinheiten wie Buchungskreis, Kontenplan, Kostenrechnungskreis), (2) *Process Customizing* (Parametrisierung von Prozessregeln wie Zahlungsverkehr, Kontengruppen, Nummernkreisen und Toleranzgruppen), (3) *Master Data* (Anlage der Stammdaten wie Sachkonten, Kostenstellen-Standardhierarchie, Kostenarten sowie Öffnen der Buchungsperiode) und (4) *Testing Business Processes* (Durchführen von End-to-End-Testbuchungen zur Überprüfung der Werteflüsse in FI-GL, FI-AP, FI-AR, FI-AA).

**F2:** Skizzieren Sie die Finance-Organisationsstruktur der Global Bike Fallstudie und erläutern Sie die Unterschiede zwischen *Company Code*, *Controlling Area* und *Business Area*.
**A:** Die Hierarchie umfasst: *Client Global Bike Group* $\to$ *Operating Concern (global) GL00* $\to$ *Controlling Areas (NA## und EU##)* $\to$ *Credit Control Area (global) GL##* und *Chart of Accounts (global) GL##* $\to$ *Company Codes (CC US## und CC DE##)* sowie quer darüber die *Business Area Bikes (BI##)*. Der *Company Code* ist die kleinste selbstständig bilanzierende rechtliche Einheit (FI), die *Controlling Area* ist die Organisationseinheit für das interne Rechnungswesen (CO) und die *Business Area* dient der buchungskreisübergreifenden internen Segmentberichterstattung.

**F3:** Welche drei Funktionen erfüllt eine *Account Group (Kontengruppe)* im SAP Finance Customizing, und wofür dienen *Tolerance Groups*?
**A:** Eine *Account Group* (1) gruppiert Konten mit ähnlichen Eigenschaften, (2) legt die zulässigen Nummernkreise (*number ranges*) für diese Konten fest und (3) definiert den Feldstatus (*field status*, z. B. Muss-, Kann- oder ausgeblendete Felder). *Tolerance Groups* begrenzen zulässige Buchungsbeträge und Zahlungs-/Skontodifferenzen für Mitarbeiter bzw. Geschäftspartner zur Risikokontrolle.

**F4:** Worin unterscheiden sich *Balance Sheet Accounts*, *Income Statement Accounts* und *Reconciliation Accounts* sowie *Primary* und *Secondary Cost Elements*?
**A:** *Balance Sheet Accounts* (Bestandskonten) bilden Vermögen und Kapital ab, *Income Statement Accounts* (GuV-/Erfolgskonten) erfassen Aufwendungen und Erträge einer Periode und *Reconciliation Accounts* (Abstimmkonten) verbinden die Nebenbücher (Kreditoren, Debitoren, Anlagen) automatisch in Echtzeit mit dem Hauptbuch. Bei Kostenarten entstehen *Primary Cost Elements* durch externen Werteverzehr und entsprechen FI-GuV-Konten, während *Secondary Cost Elements* ausschließlich für die interne Leistungsverrechnung innerhalb des Controllings (CO) genutzt werden.

**F5:** Welche vier Teilbereiche der Finanzbuchhaltung werden beim *Testing Business Processes* im Global Bike Case geprüft und welchen Geschäftsprozessen sind sie zugeordnet?
**A:** (1) *General Ledger Accounting (FI-GL)* für direkte Sachkontenbuchungen wie Miete, Nebenkosten oder Löhne, (2) *Accounts Payable Accounting (FI-AP)* als Teil des Beschaffungsprozesses (*Procurement*), (3) *Accounts Receivable Accounting (FI-AR)* als Teil des Auftragsabwicklungs-/Vertriebsprozesses (*Fulfillment*) und (4) *Asset Accounting (FI-AA)* für den Lebenszyklus des Anlagevermögens (*Acquisition, Depreciation, Retirement*).
