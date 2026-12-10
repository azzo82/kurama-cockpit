---
id: impis-08-sap-s4hana-momentum
kurs: impis
nr: 8
titel: Praxisvortrag (Capgemini): SAP S/4HANA Architektur, Migrationsstrategien, RISE/GROWTH, Tool Chain & AI-Native Vision
quellen: Uni Augsburg SAP S4HANA Momentum 2026 Final.pdf
seiten: 65
---

> **Kurz gesagt:** Der Praxisvortrag von **Andreas Blache (Capgemini, 30.11.2026)** ordnet die aktuelle **SAP-S/4HANA- und KI-Transformationswelle („S/4HANA Momentum“)** aus Beratungssicht ein. Er spannt den Bogen von der **SAP-Historie (1973 bis S/4HANA 2025/2027)** über die **Intelligent-Enterprise- & Clean-Core-Architektur** (inkl. **SAP BTP**, **ABAP Application Layer**, **CDS Views & AMDP**), aktuelle **DSAG-Marktdaten 2026** (Wartungsdeadlines 2027/2030/2033), die drei Migrationspfade (**Brownfield, Rightfield/SDT, Greenfield**) sowie **RISE with SAP (Private Cloud)** vs. **GROW(TH) with SAP (Public Cloud)** bis hin zu einem konkreten **Transformations-Praxisbeispiel („EX-Company“)**, der **SAP Integrated Tool Chain** (*LeanIX, Signavio, Cloud ALM, Syniti, Tricentis, WalkMe, BTP*) und SAPs neuer **AI-Native North Star Architecture** (*Joule, Agentic AI, System of Context*).

## 🎯 Lernziele
- Die historische **Evolution von SAP ERP** (1973 FI $\to$ R/2 $\to$ R/3 $\to$ NetWeaver $\to$ ECC 6.0 $\to$ HANA $\to$ S/4HANA 2015–2027) sowie den aktuellen Release-Zyklus (*Cloud vs. On-Premise 2023/2025/2027*) skizzieren (S. 8–12, 34).
- Die **Intelligent Enterprise Vision**, die **Clean-Core-Strategie** (*Protect the Core & Side-by-Side Extensions auf SAP BTP*), die **System Domain Target Architecture** und die technische **3-Schichten-Architektur von S/4HANA** (*Fiori/UI5 $\to$ OData $\to$ ABAP Layer mit CDS/AMDP $\to$ HANA DB*) erklären (S. 13–20, 29).
- Das aktuelle **S/4HANA Momentum** anhand weltweiter Zahlen (*> 50.000 ECC-Kunden, „Elephants“*) und des **DSAG-Investitionsreports 2026** (Deadlines 2027/2030/2033, On-Premise vs. Cloud, KI-Reifegrad) einordnen (S. 22–27, 44).
- **Brownfield**, **Rightfield (S/4 SDT – Selective Data Transformation)** und **Greenfield** präzise abgrenzen (S. 30).
- Die Geschäfts- und Betriebsmodelle **SAP On-Premise**, **RISE with SAP (Private Cloud Edition)** und **GROW(TH) with SAP (Public Cloud Edition)** gegenüberstellen (S. 31–33).
- Den Umbau einer realen Systemlandschaft am Beispiel **„EX-Company“** (*AS-IS $\to$ EoL-ToDos $\to$ Target Landscape*) nachvollziehen (S. 36–38).
- Die **SAP Integrated Tool Chain** für Clean-Core-Transformationen sowie die Entwicklung von klassischen Reports hin zu **GenAI („ask Joule“)**, **Agentic AI** (*AI Sourcing Agent*) und der **SAP AI-Native North Star Architecture** beschreiben (S. 39–49).

## 📖 Kerninhalte

### 1. Historie, SAP ERP Suite & S/4HANA Release-Strategie (S. 8–12, 34)
- **Bedeutung von SAP im Weltmarkt (S. 10):** > 50 Jahre Innovation, > 400.000 Kunden in 193 Ländern; **> 75 % des weltweiten Umsatzes** berühren ein SAP-System.
- **Evolution von SAP ERP (S. 8):**
  - `1973`: Erstes FI-Accounting-System (R/1).
  - `1979`: **SAP R/2** (Mainframe) + Module MM und PP.
  - `1992`: **SAP R/3** – erste **Client-Server-Architektur**; Ausbau um HR, PS u. a.; **ABAP** wird primäre Entwicklungssprache.
  - `2004`: **SAP NetWeaver AS (ABAP + Java)** $\to$ ERP wird internetfähig.
  - `2005`: **SAP ECC 6.0** mit Branchenlösungen (IS Utility, Oil) und WebDynpro (statt BSP).
  - `2010`: Launch der In-Memory-Datenbank **SAP HANA DB** (`2012` BW on HANA, `2013` Business Suite on HANA, `2014` Simple Finance).
  - `2015`: Launch von **SAP S/4HANA** – vereint alle klassischen Module in vereinfachter Datenstruktur plus neue Innovationen.
- **Klassische Modulbereiche vs. moderne S/4HANA Lines of Business (LoBs) (S. 9–10, 17):**
  - Klassisch: *Finanz- & Rechnungswesen* (FI, CO, TR, PS), *Logistik* (SD, MM, WM, PLM, PP, QM, PM), *Personalwirtschaft* (HR), *Anwendungsübergreifend* (WF, IS).
  - Aktuelles S/4HANA: **9 Lines of Business (LoBs)** (*Asset Management, Finance, Human Resources, Manufacturing, R&D/Engineering, Sales, Service, Sourcing & Procuring, Supply Chain*) mit **> 13 End-to-End (E2E) Prozessen**.
- **Release-Zyklus & Lifecycle Management (S. 11–12, 34):**
  - **SAP S/4HANA Cloud (Public):** Vierteljährliche/kontinuierliche *Innovation Releases* auf jeweils neuestem Stack.
  - **SAP S/4HANA On-Premise / Private Cloud:** Seit dem Meilenstein **S/4HANA 2023** (*Completeness on Compatibility Scope*, weniger disruptive Updates) gilt ein **2-Jahres-Release-Rhythmus** (3 halbjährliche Feature Packs + 5 Jahre Mainstream Maintenance mit halbjährlichen Service Packs):
    - **S/4HANA 2025:** Ausgeliefert **Oktober 2025** (danach FPS01, FPS02, SP03, SP04 auf stabilem Stack).
    - **S/4HANA 2027:** Geplant für **Oktober 2027**.
  - **Extended Maintenance** für ältere S/4HANA-Releases (1709, 1809, 1909): In RISE enthalten, für On-Premise-Kunden +4 % Wartungsaufschlag.

---

### 2. SAP S/4HANA Zielarchitektur, Clean Core & Technik-Stack (S. 13–20, 29)

#### a) Vision of the Intelligent Enterprise & Clean-Core-Prinzip (S. 13–15, 29 – Top-Klausurthema!)
- **Die 3 Säulen des Intelligent Enterprise (S. 13):**
  1. **Intelligent Suite:** *Digital Core* (S/4HANA) verbunden mit SaaS-Suiten (*Network & Spend Management* [Ariba/Concur/Fieldglass], *People Engagement* [SuccessFactors], *Manufacturing & Supply Chain*, *Customer Experience* [C/4HANA]).
  2. **Intelligent Technologies:** AI, Machine Learning, Analytics, IoT.
  3. **Digital Platform:** *Data Management* + *Cloud Platform* (**SAP BTP**) + *Infrastructure Management* auf Hyperscalern (**AWS, Google Cloud, Microsoft Azure**).
- **Architektur-Paradigmenwechsel: „Clean Core“ (S. 14, 29):**
  - Leitmotiv: **„From One Single Platform to One Integrated Architecture“** – den digitalen Kern schlank, standardisiert und upgrade-fähig halten (**Clean Digital Core**).
  - **Zwei gegensätzliche Migrationspfade (S. 29):**
    - ✅ **Multi-Pillar SAP S/4HANA Architecture („Protect the Core“):** Kern standardisiert lassen; Differenzierung, Innovation und kundenspezifische Erweiterungen (**Side-by-Side Extensions**) „an den Rand“ (*to the edge*) auf die **SAP BTP (PaaS)** auslagern $\to$ geringe Wartungskosten, direkte Cloud-Fähigkeit, hohe Agilität.
    - ❌ **„Rebuild complexity in the Core“ (Anti-Pattern):** Altes Customizing wird direkt in den S/4HANA-Kern übernommen $\to$ (1) hohe Wartungskosten & lange Projektlaufzeit, (2) **kein direkter Pfad zu SAP S/4HANA Cloud** (teure spätere Sanierung nötig!).
- **Konsolidierung der alten Business Suite in S/4HANA & Cloud (S. 15):**
  - `SAP BW` $\to$ `BW/4HANA` (EDW) oder S/4HANA Operational Reporting / `SAC` (SAP Analytics Cloud).
  - `SAP SCM` $\to$ `IBP` (Cloud) oder S/4HANA Embedded (`PP/DS`, `aATP`).
  - `SAP SRM` $\to$ `SAP Ariba` (Cloud) oder S/4HANA `MM-PUR`.
  - `SAP CRM` $\to$ `SAP C/4HANA` (Cloud) oder S/4HANA `OM & Service`.
  - `SAP PI` $\to$ `PO` (On-Premise) oder `SAP CPI / Integration Suite` (BTP Cloud).

#### b) System Domain Target Architecture & SAP BTP (S. 16, 18–19)
Eine moderne S/4HANA-Landschaft gliedert sich in **6 Architektur-Domänen**:
- **Front End Domain:** Fiori, SAPGUI, UI5/HTML5, SAP Build Work Zone, Joule Work.
- **Core Domain:** EDW (*BW/4HANA*), SAP Hub-Systems (*HCM, MDG, GTS, eWM, TM*), **S/4HANA Core** (*LoB Core*, *Embedded Analytics/eWM/TM/MDG*, *aATP*, *StRM*, *AIF*, *In-App/Classic Extensions*), **BTP/Custom Development** (*Side-by-Side Extensions*, *Capgemini MPSA*) und **SaaS Services** (*SuccessFactors, Ariba, Concur, Fieldglass, IBP, SAC*).
- **Integration Domain:** SAP PI/PO (Ablösung), **BTP SAP CPI / Integration Suite**, SAP Cloud Connector (CC), **SAP Datasphere**, API Management.
- **Cross Domain:** SAP Solution Manager (SolMan), **SAP Cloud ALM (CALM)**, SAP Tool Chain.
- Flankiert links von der **Analytics Domain** und rechts von der **Security Domain**.

#### c) Technische Kernarchitektur: ABAP Application Layer, OData, CDS & AMDP (S. 20)
```
┌──────────────────────────────────────────────────────────────────────┐
│  Fiori Shell (Frontend):       [ UI5 ]                    [ Search ] │
└───────────────────────────────────┬───────────────────────────┬──────┘
                               OData│(RESTful)               INA│
                                    ▼                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│  S/4HANA ABAP Application Layer (Business Logic & Transaction Mgmt): │
│       [ Transaction Logic ]   [ Analytics ]   [ Enterprise Search ]  │
│                   │                 └─────────┬─────────┘            │
│                   │                           ▼                      │
│                   │                    [  CDS Views  ]               │
└───────────────────┼───────────────────────────┼──────────────────────┘
                    ▼                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│  SAP HANA Database (> 120.000 Tabellen in S/4HANA 2025) + AMDP       │
└──────────────────────────────────────────────────────────────────────┘
```
- **Wichtiges Detail:** S/4HANA-Kernanwendungen basieren **weiterhin auf ABAP**!
- Externe Apps und SAPUI5 greifen über **OData** (SAP-Standard für RESTful Services; Enterprise Search über *INA*) zu.
- Performance-Sprung durch vereinfachtes Datenmodell + **CDS (Core Data Services)** und **AMDP (ABAP Managed Database Procedures)** – letztere führen HANA-Prozeduren **direkt auf der Datenbank** aus (*Code-to-Data*).
- Trotz Datenmodell-Vereinfachung umfasst S/4HANA 2025 immer noch **mehr als 120.000 Datenbanktabellen**.

---

### 3. Das „S/4HANA Momentum“ & DSAG-Marktzahlen 2026 (S. 22–27, 44)
- **Globale Ausgangslage (S. 22):**
  - Über **50.000 SAP-ECC-Bestandskunden** weltweit (> 40.000 S/4HANA-Lizenzen verkauft, > 25.000+ live, aber **> 50 % der Live-Systeme veraltet**).
  - Über **20.000 Kunden** müssen die Migration erst noch bewältigen – gerade die riesigen, hochkomplexen geschäftskritischen Kernsysteme (**„Elephants“**) starten jetzt erst in ihre Transformation!
  - **Treiber:** Alter ECC-Kern bietet kaum Flexibilität für neue Geschäftsmodelle und leidet unter 30+ Jahren Customizing & hohen Wartungskosten; hinzu kommen die harten **Wartungsenden: 2027 (Mainstream) / 2030 (Extended Maintenance) / 2033 (Transition Option)**.
- **DSAG-Investitionsreport 2026 (DACH-Raum, S. 23, 26–27):**
  - **ECC-Umstellungspläne (n=68):** **37 %** bis Ende 2027, **49 %** bis Ende 2030 (*Extended Maintenance*), 4 % bis Ende 2033 (*Private Edition Transition Option*), 1 % Drittanbieter-Wartung, 8 % unklar.
  - **Verbreitung 2024 vs. 2026 (Mehrfachnennungen):** *SAP ERP / Business Suite* fällt von **68 % auf 54 %**; *S/4HANA On-Premises* steigt von **44 % auf 56 %** (überholt ECC!); *S/4HANA Private Cloud* wächst von **11 % auf 17 %**; *S/4HANA Public Cloud* stagniert niedrig bei **5 %** (2024: 6 %).
  - **Investitionen 2026:** Investitionen in ECC brechen stark ein (nur noch 10 % hoch/mittel), während S/4HANA (On-Premises und Cloud) die Budgets dominiert.

---

### 4. Migrationsstrategien & Betriebsmodelle: RISE vs. GROWTH (S. 30–33)

#### a) Brownfield vs. Rightfield (S/4 SDT) vs. Greenfield (S. 30 – Top-Klausurvergleich!)

| Kriterium | **Brownfield** *(System Conversion)* | **Rightfield / S/4 SDT** *(Selective Data Transformation)* | **Greenfield** *(New Implementation)* |
|---|---|---|---|
| **Treiber** | **Technical driven** | **Retain best + use chance to improve** | **Business driven** |
| **Grundprinzip** | Bestehendes ERP möglichst nahtlos konvertieren; **maximale Kontinuität**, minimale Anpassung (*Reused Data & Design*). | Hybrider Ansatz: Bewährte Best Practices übernehmen und gezielt Innovationen einführen; moderate IT- & Business-Anpassung. | Komplett neu aufbauen (**„from scratch“**), optimierte Prozesse & Daten (*New Data & Design*). |
| **Konkrete Merkmale** | • Nur zwingende („ONLY MUST“) S/4-Anpassungen<br>• **Keine** Datenoptimierung (Volumen/Qualität)<br>• **Keine** Architekturänderungen | • **Pick and Choose** für:<br>&nbsp;&nbsp;– Daten & Prozessflüsse<br>&nbsp;&nbsp;– Repository<br>&nbsp;&nbsp;– Prozesse | • **NEUE** Prozesse<br>• **NEUES** Daten-Setup<br>• **NEUE** Custom Solutions<br>• Hoher Change-Aufwand für IT & Business |

#### b) SAP On-Premise vs. RISE with SAP vs. GROW(TH) with SAP (S. 31–33)

| Modell | Zielgruppe | S/4HANA-Edition | Vertrags- & Betriebsstruktur |
|---|---|---|---|
| **SAP On-Premise** | Bestandskunden | SAP S/4HANA On-Premise | **Traditionell / fragmentiert:** Getrennte Verträge, Governance & SLAs für Software+Support (SAP), Infrastruktur (Hyperscaler/RZ), Technical Managed Services, AMS und Beratung. |
| **RISE with SAP** | **Bestandskunden** (*Existing SAP ERP Customers*) | **SAP S/4HANA Private Cloud Edition (PCE)** *(auch On-Prem-Übergang)* | **Simple Commercial Construct:** SAP bündelt *Software + Support*, *Infrastructure Management* (AWS/Azure/GCP) und *Technical Managed Services* in **einem zentralen Vertrag & SLA** (*Quick Time to Value*). Beratung/Implementierung & AMS bleiben bei Partnern (z. B. Capgemini). |
| **GROW(TH) with SAP** | **Neukunden** (*New SAP ERP Customers*) | **SAP S/4HANA Public Cloud Edition** | Vollständig standardisierte **Multi-Tenant-Public-Cloud** (mehrere Kunden/Clients 100, 200, 300) inkl. BTP (Cloud Foundry), **SAP AI (Joule)**, SAC, SAP Datasphere, SuccessFactors & weiterer SaaS-Dienste. |

---

### 5. Praxisbeispiel „EX-Company“ & S/4HANA-Trends 2025/2026+ (S. 36–49)

#### a) Reale Landschaftstransformation „EX-Company“ (S. 36–38)
- **AS-IS (Ist-Zustand):** Riesige On-Premise-Landschaft (*Portal, Fiori, PI, CRM, BW, BO, ERP 6.0 [P01], S/4HANA 2023 [P02], GTS, SRM, SCM, 3x SolMan, ADS, GRC, HCM*) + kleine Cloud-Welt (*BTP, SuccessFactors, SAC, CPI*).
- **End-of-Life (EoL) Bereinigung:** Abbau/Ablösung veralteter Systeme (*Portal, CRM, BW/BO, SRM, SCM*, Reduktion der *SolMan*-Instanzen).
- **Target Landscape (Soll-Zustand):** Schlankere On-Premise/RISE-Welt mit **SAP S/4HANA 2025 (P01 & P02)**, *BW/4HANA*, geplantem *S/4 EWM*, schrittweiser Übergang (*interim*) von PI/PO auf **SAP Integration Suite** und von SolMan auf **SAP Cloud ALM (CALM)** sowie stark ausgebaute Cloud-Welt (*BTP, SuccessFactors, SAC, **SAP Datasphere**, **SAP Build Work Zone**, **SAP AI**, SAP IDM*).

#### b) Die 3 großen SAP-ERP-Trends ab 2025/2026 (S. 39–49)
1. **Trend 1 – Optimierte Stack-Architektur S/4HANA 2025 (S. 40–41):** Annäherung von Private Cloud/On-Premise (`S4CORE/S4CEXT`, `S4FND`) und Public Cloud (`SAPSCORE`) durch **Stabilized Objects** (semantische Kompatibilität), automatische Deployments und langfristige Clean-Core-Roadmap (`2025 $\to$ 2027 $\to$ 2030`).
2. **Trend 2 – SAP Integrated Tool Chain (S. 42):** Durchgängig vernetzte Werkzeugkette für digitale Transformation & Clean-Core-Governance (Perspektive: *SAP Agent AI led Tool Chain*):
   - **SAP LeanIX:** Enterprise Architecture Management (EAM / Capabilities).
   - **SAP Signavio:** Business Process Management (BPM: *Process Analysis & Process Design*).
   - **SAP Cloud ALM (CALM) / SolMan 7.2:** Solution Integration & Application Lifecycle Management.
   - **Syniti** *(2025 von Capgemini übernommen)*: Data Transformation (*Data Analysis & Data Mapping*).
   - **Tricentis:** Quality Assurance & *Test Automation*.
   - **WalkMe / SAP Enable Now:** Process-centric User Enablement (*People*).
   - **OpenText:** Information Governance & Archiving.
   - **SAP BTP:** Clean Core (*App Development, App Integration, Business Data Cloud*).
3. **Trend 3 – GenAI, Agentic AI & SAP AI-Native North Star Architecture (S. 43–49):**
   - **Wandel von Analytics & Arbeiten im ERP (S. 43):** `ERP 6.0` (Reports, ABAP-Coding) $\to$ `S/4HANA 2023` (Embedded Analytics, Dashboards) $\to$ `S/4HANA 2025` (BTP, SAC, **GenAI „ask Joule“**, Power Search) $\to$ `S/4HANA 2027+` (GenAI / Agentic AI). Praxisbeispiel: *Document Extraction with GenAI* über den **SAP BTP Generative AI Hub** (automatisches Auslesen & Mappen von Lieferanten-Lieferscheinen).
   - **Realitätscheck DSAG-Report 2026 (S. 44, n=198):** **43 %** der Unternehmen setzen bereits KI-Use-Cases um – jedoch fast ausschließlich mit **Non-SAP-Lösungen** (**77 %** in Produktion vs. nur **3 %** mit SAP-Lösungen in Produktion!).
   - **Agentic AI Praxisbeispiel – AI Sourcing Agent (S. 47):** Autonomer KI-Agent im Einkauf mit spezialisierten Sub-Agents (*Supplier List Management, Supplier Quotations Intelligence, Central Contract Details*), der den gesamten End-to-End-Sourcing-Prozess unterstützt, während menschliche Einkäufer die Kontrolle behalten.
   - **SAP AI-Native North Star Architecture Vision (Oktober 2026, S. 48–49):**
     - Leitspruch: **„From systems of record to a system of context“** $\to$ *The Autonomous Enterprise*.
     - **4 Architektur-Schichten:**
       1. **Experience Layer:** *Joule – Intent to outcome* (*Ask, Plan, Execute, Learn*).
       2. **Process Layer:** *Agentic business processes*.
       3. **Foundation Layer:** *Business data, knowledge graph, AI*.
       4. **Platform Layer:** *Run and govern enterprise agents*.
     - Fundament: **SAP Business Data Cloud** + **Clean Core**, mit **S/4HANA** im operativen Kern der Unternehmensfunktionen (*Finance, Supply Chain, Manufacturing, HR, Procurement, Sales & Service, R&D, Sustainability*).

---

## ⚠️ Klausurfallen & typische Fehler
- **RISE with SAP vs. GROW(TH) with SAP verwechseln:** **RISE** richtet sich an **Bestandskunden** auf Basis der **Private Cloud Edition (PCE)**; **GROW(TH)** richtet sich an **Neukunden** auf Basis der **Public Cloud Edition** (Multi-Tenant)!
- **„S/4HANA läuft ohne ABAP“ (Mythos!):** Falsch! Der **S/4HANA Core Application Layer** basiert nach wie vor auf **ABAP** – ergänzt um moderne Technologien wie **OData**, **CDS Views** und **AMDP** (Code-Ausführung direkt auf HANA).
- **Clean Core falsch verstehen:** *Clean Core* heißt **nicht**, dass Unternehmen keine eigenen Differenzierungen bauen dürfen – sie verlagern diese nur als **Side-by-Side Extensions** auf die **SAP BTP**, statt den S/4HANA-Standardkern zu modifizieren!
- **Brownfield vs. Rightfield (SDT):** Bei *Brownfield* erfolgt **keine** Daten- oder Prozessoptimierung (nur zwingende S/4-Pflichtanpassungen); erst bei *Rightfield / S/4 SDT* wählt man gezielt (*Pick and Choose*), welche Daten, Prozesse und Repositories übernommen und welche modernisiert werden.

## 🧠 Merkhilfen
- **RISE vs. GROW(TH):** *Bestandskunden **RISE**n (aufsteigen) aus der alten ERP-Welt in die **Private Cloud**; Neukunden **GROW**en (wachsen) direkt in der **Public Cloud**.*
- **3 Migrationspfade (`B-R-G`):** **B**rownfield = technisch & 1:1 mitnehmen; **R**ightfield (SDT) = *Pick & Choose*; **G**reenfield = Business-driven & komplett neu.
- **SAP Integrated Tool Chain Merkkette:** *Architektur (**LeanIX**) $\to$ Prozesse (**Signavio**) $\to$ Projekt/ALM (**Cloud ALM**) + Daten (**Syniti**) + Test (**Tricentis**) $\to$ Menschen (**WalkMe**) $\to$ Clean Core (**BTP**).*
- **AI-Native North Star 4 Schichten (von oben nach unten, `E-P-F-P`):** **E**xperience (Joule) $\to$ **P**rocess (Agentic Processes) $\to$ **F**oundation (Data/Knowledge Graph/AI) $\to$ **P**latform (Govern Agents).

## 📌 Begriffe auf einen Blick
| Begriff | Bedeutung |
|---|---|
| Clean Core | Architekturprinzip, den S/4HANA-Kern standardnah und modifikationsfrei zu halten und Erweiterungen über SAP BTP (*Side-by-Side*) auszulagern. |
| SAP BTP (Business Technology Platform) | SAPs Cloud-PaaS (Nachfolger von SCP) für Erweiterungen, Integration (CPI), Daten (Datasphere), Analytics (SAC) und AI (Generative AI Hub). |
| OData / CDS Views / AMDP | Kerntechniken des S/4HANA ABAP Layers: RESTful-Schnittstelle (OData), semantische Datenmodelle (Core Data Services) und datenbanknahe Prozeduren (ABAP Managed Database Procedures). |
| Brownfield / Rightfield (SDT) / Greenfield | Die 3 S/4HANA-Migrationspfade: technische Konvertierung (Brownfield), selektive Übernahme & Modernisierung (SDT/Rightfield) oder kompletter Neuaufbau (Greenfield). |
| RISE with SAP | Gebündeltes Transformationsangebot für SAP-Bestandskunden auf Basis von S/4HANA Private Cloud Edition (ein zentraler SAP-Vertrag für Software, Infrastruktur & Technical Managed Services). |
| GROW(TH) with SAP | Standardisiertes Cloud-ERP-Angebot für SAP-Neukunden auf Basis der S/4HANA Public Cloud Edition (Multi-Tenant) inkl. BTP & Joule. |
| SAP Integrated Tool Chain | Vernetzte Transformations-Werkzeugkette aus LeanIX (EAM), Signavio (BPM), Cloud ALM, Syniti (Daten), Tricentis (Test), WalkMe (Enablement), OpenText und BTP. |
| SAP AI-Native North Star Architecture | Zukunftsarchitektur „From systems of record to a system of context“ mit 4 Schichten (*Experience/Joule, Process/Agentic, Foundation, Platform*). |

## ✅ Selbsttest
**F1:** Erklären Sie das Clean-Core-Prinzip bei einer S/4HANA-Transformation und vergleichen Sie die beiden Migrationswege („Protect the Core“ vs. „Rebuild complexity in the Core“).
**A:** *Clean Core* bedeutet, den digitalen S/4HANA-Kern durch Standardisierung und Vereinfachung zu schützen und individuelle Innovationen/Anpassungen als *Side-by-Side Extensions* auf eine PaaS (SAP BTP) auszulagern (*Multi-Pillar Architecture*). Wer stattdessen altes Customizing direkt im Kern nachbaut (*Rebuild complexity in the Core*), riskiert höhere Wartungskosten, längere Projektlaufzeiten und verbaut sich den direkten Pfad in die SAP S/4HANA Cloud.

**F2:** Wie ist der technische S/4HANA Application Layer aufgebaut und welche Rolle spielen ABAP, OData, CDS Views und AMDP?
**A:** Die S/4HANA-Kernanwendungen sind weiterhin in **ABAP** geschrieben und verwalten die gesamte Geschäfts- und Transaktionslogik. Über **OData** werden RESTful Services für die Fiori-UI5-Oberfläche und externe Apps bereitgestellt. Zur Performance-Steigerung auf der SAP-HANA-Datenbank nutzt SAP vereinfachte Datenmodelle mit **CDS Views (Core Data Services)** sowie **AMDP (ABAP Managed Database Procedures)**, die rechenintensive Prozeduren direkt auf der HANA-Datenbank ausführen.

**F3:** Grenzen Sie *Brownfield*, *Rightfield (S/4 SDT)* und *Greenfield* als S/4HANA-Migrationsstrategien voneinander ab.
**A:** *Brownfield* ist technisch getrieben: Das bestehende ERP wird mit minimalen (nur zwingenden) Anpassungen, ohne Datenoptimierung und ohne Architekturwechsel konvertiert (maximale Kontinuität). *Greenfield* ist fachlich (*business driven*) getrieben und baut Prozesse, Daten und Custom-Lösungen komplett neu auf („from scratch“), was große Veränderungen für IT und Business bedeutet. *Rightfield / S/4 SDT (Selective Data Transformation)* verbindet beides per „Pick and Choose“ für Daten, Prozessflüsse, Repository und Prozesse.

**F4:** Worin unterscheiden sich *RISE with SAP* und *GROW(TH) with SAP* hinsichtlich Zielgruppe, Cloud-Edition und Vertragsstruktur?
**A:** *RISE with SAP* richtet sich an **Bestandskunden** auf Basis der **SAP S/4HANA Private Cloud Edition (PCE)** und bündelt Software+Support, Hyperscaler-Infrastruktur (AWS/Azure/GCP) und Technical Managed Services in einem einzigen vereinfachten Vertrag mit SAP (Beratung/AMS bleiben bei Partnern). *GROW(TH) with SAP* richtet sich an **Neukunden** und nutzt die hochstandardisierte Multi-Tenant-**SAP S/4HANA Public Cloud Edition** inklusive BTP, SAP AI (Joule) und SaaS-Erweiterungen.

**F5:** Nennen Sie mindestens fünf Werkzeuge der *SAP Integrated Tool Chain* mit ihrer jeweiligen Funktion und erläutern Sie das Leitmotiv der *SAP AI-Native North Star Architecture*.
**A:** Zur *SAP Integrated Tool Chain* gehören u. a. **SAP LeanIX** (Enterprise Architecture Management), **SAP Signavio** (Business Process Management), **SAP Cloud ALM** (ALM/Solution Integration), **Syniti** (Data Transformation), **Tricentis** (Test Automation), **WalkMe / SAP Enable Now** (User Enablement), **OpenText** (Archiving/Governance) und **SAP BTP** (Clean-Core-Entwicklung/Integration). Die *SAP AI-Native North Star Architecture* verfolgt den Wandel **„From systems of record to a system of context“** (Autonomous Enterprise) in vier Schichten: *Experience Layer (Joule)*, *Process Layer (Agentic Processes)*, *Foundation Layer (Business Data, Knowledge Graph, AI)* und *Platform Layer (Agent Governance)*.
