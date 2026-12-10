---
id: impis-06-es-implementation-planning
kurs: impis
nr: 6
titel: ERP-Implementierungsansätze, Conversion-Strategien & SAP Activate Methodik
quellen: 61-IMPES_ES_Implementations.pdf, 62-IMPES_ES_Implementations.pdf
seiten: 31
---

> **Kurz gesagt:** Nach den theoretischen Grundlagen der ES-Transformation (Skript 60) zeigen die Skripte **61** und **62** von Prof. Dr. Jens Lauterbach, wie ERP-Einführungen in der Praxis konkret strukturiert und live geschaltet werden. Im Fokus stehen wissenschaftliche **Phasenmodelle** (**Ehie & Madsen 2005**; **Integrated Project Phase Model** nach **Parr & Shanks 2000** inkl. Fallbeispiel *Oilco*), die **vier Go-Live-/Conversion-Strategien** (*Big Bang, Phased, Parallel, Pilot* nach **Al-Mudimigh et al. 2001** samt Hybrid-Praxisbeispiel *SAP Banking*) sowie ein umfassender Deep Dive in **SAP Activate** – SAPs agile Einführungsmethodik für **SAP S/4HANA** mit ihren **3 Szenarien**, **3 Kernkomponenten**, **4 Säulen**, **6 Phasen**, **11 Workstreams**, dem **Fit-to-Standard-Workshop-Prozess**, **Best Practices** (*Signavio Process Navigator*) und **Guided Configuration (SSC UI) vs. IMG**.

## 🎯 Lernziele
- Das **5-Phasen-Modell** nach **Ehie & Madsen (2005)** inklusive seiner drei übergreifenden Rahmenfunktionen (*Strategic Enterprise Architecture, Change Management, Business Development*) erklären (61, S. 3 / Folie 3).
- Das **Integrated Project Phase Model (PPM)** nach **Parr & Shanks (2000)** strukturieren und am **Fallbeispiel Oilco** erläutern, warum verschiedene kritische Erfolgsfaktoren (CSFs) je nach Projektphase unterschiedlich stark ins Gewicht fallen (61, S. 4–5 / Folien 5–6).
- Die **vier Conversion Approaches** (*Big Bang, Phased, Parallel, Pilot*) nach **Al-Mudimigh et al. (2001)** grafisch, risikoseitig und wirtschaftlich vergleichen sowie hybride Umstellungsstrategien (*SAP Banking*) analysieren (61, S. 6–8 / Folien 7–9).
- **SAP Activate** als Nachfolger von *SAP ASAP* und *SAP Launch* einordnen und die **drei Implementation Scenarios** (*New Implementation, System Conversion, Landscape Transformation*) abgrenzen (62, S. 3–4 / Folien 3–4).
- Die **drei Key Components** (*SAP Best Practices, Methodology, Guided Configuration*), die **vier Methodology Pillars** (*Phases, Workstreams, Deliverables & Tasks, Artifacts*) sowie die **sechs SAP-Activate-Phasen** (*Discover $\to$ Prepare $\to$ Explore $\to$ Realize $\to$ Deploy $\to$ Run*) sicher beherrschen (62, S. 5–10 / Folien 6–11).
- Den **Design and Configuration Workstream** und den **6-stufigen Fit-to-Standard-Workshop** (Rollen, Ablauf, *Backlog*) detailliert darstellen sowie **Guided Configuration (SSC UI)** vom klassischen **SAP Implementation Guide (IMG)** unterscheiden (62, S. 11–18 / Folien 12–19).

## 📖 Kerninhalte

### 1. Phasenmodelle für ERP-Implementierungen (Skript 61, S. 3–5 / Folien 3–6)

#### a) 5-Stufen-Modell nach Ehie & Madsen (2005) (61, Folie 3)
ERP-Implementierungen laufen in fünf sequenziellen Stufen ab, eingebettet in eine strategische Klammer und flankiert von zwei dauerhaften Querschnittsprozessen:

```
                 ┌───────────────────────────────────────────┐
                 │     Strategic Enterprise Architecture     │
                 └─────────────────────┬─────────────────────┘
     ┌──────────┐                      ▼                      ┌──────────┐
     │          │   ┌─────────────────────────────────────┐   │          │
     │  Change  │   │  Stage 1: Project Preparation       │   │ Business │
     │  Manage- │   ├─────────────────────────────────────┤   │ Develop- │
     │   ment   │   │  Stage 2: Business Blueprint        │   │   ment   │
     │          │   ├─────────────────────────────────────┤   │          │
     │  (links, │   │  Stage 3: Realization               │   │ (rechts, │
     │  durch-  │   ├─────────────────────────────────────┤   │  durch-  │
     │  gehend) │   │  Stage 4: Final Preparation         │   │  gehend) │
     │          │   ├─────────────────────────────────────┤   │          │
     │          │   │  Stage 5: Go-Live and Support       │   │          │
     └────┬─────┘   └─────────────────────────────────────┘   └────┬─────┘
          ▼                                                        ▼
```

- **Strategic EA + Business Development + Change Management (Klammer):** Strategische Richtung bewerten (*Evaluate strategic direction*) sowie HR und Business Process Management koordinieren.
- **Stage 1 – Project Preparation:** Projekt organisieren, Scope und visionsbasierte Leistungskennzahlen (*vision-based performance*) definieren, Projektplan erstellen.
- **Stage 2 – Business Blueprint:** Aktuelle Geschäftsprozesse analysieren und ERP-System auswählen; Beherrschen des ERP-Systems und Mapping/Design der neuen Soll-Prozesse (*new process design mapping*).
- **Stage 3 – Realization:** Technische Entwicklung (inkl. **Customizing**) und **Conference Room Pilot (CRP)** (erster geschlossener Probelauf der konfigurierten Prozesse).
- **Stage 4 – Final Preparation:** Tuning und Testing, Finalisieren von Prozessoptionen, Benutzerprofilen und Menüs, **Ausbildung und Training der kritischen Masse (*Key Users*)**.
- **Stage 5 – Go-Live and Support:** Produktivsetzung des ERP-Moduls; kontinuierliche Verbesserungen und Erweiterungen des ERP-Systems.

#### b) Integrated Project Phase Model (PPM) nach Parr & Shanks (2000) & Fallbeispiel *Oilco* (61, Folien 5–6)
Parr & Shanks (2000) verknüpfen klassische Phasenmodelle direkt mit **kritischen Erfolgsfaktoren (CSFs)**. Das Modell gliedert sich in **3 Hauptphasen**, wobei die mittlere *Project*-Phase in **5 Sub-Phasen** zerfällt:

```
┌──────────────┐      ┌──────────────────────────────┐      ┌───────────────┐
│ 1. Planning  │ ───► │          2. Project          │ ───► │ 3. Enhancement│
└──────────────┘      └──────────────┬───────────────┘      └───────────────┘
                                     │
         ┌───────────────────────────┴───────────────────────────┐
         ▼                                                       ▲
    [ Set-up ] ─► [ Re-engineer ] ─► [ Design ] ─► [ Configuration & Testing ] ─► [ Installation ]
```

**Phasenabhängige Bedeutung der 9 CSFs im Praxisbeispiel „Oilco“ (Folie 6):**
*(Legende: `•••` = sehr hoch / entscheidend, `••` = mittel/wichtig, `•` = unterstützend, `–` = kein Schwerpunkt)*

| Critical Success Factor | Planning | Set-up | Re-engineering | Design | Config. & Testing | Installation |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Management support** | `•••` | `•••` | `•` | `•` | `•` | `•••` |
| **Champion** | `•••` | `•` | – | `•` | – | `•` |
| **Balanced team** | – | `•••` | `••` | `••` | – | `••` |
| **Commitment to change** | `•••` | `•` | – | `•` | – | `••` |
| **Vanilla ERP** *(Standardnähe)* | `•••` | – | – | `••` | `••` | – |
| **Empowered decision makers** | – | `•` | – | `•` | – | – |
| **Best people full-time** | – | `•` | `•` | `••` | `••` | `••` |
| **Deliverable dates** | – | `•` | – | – | – | `•` |
| **Definition of scope and goals** | `•` | `••` | `••` | `•` | – | `•` |

- **Kernaussage für die Klausur:** CSFs sind **nicht statisch**! *Management Support* ist das Rückgrat über alle Phasen (Spitzen zu Beginn und bei der *Installation*). Die strategische Weichenstellung für **Vanilla ERP** (möglichst wenig Customizing) fällt bereits im *Planning* (`•••`) und muss in *Design* und *Configuration & Testing* (`••`) verteidigt werden. *Best people full-time* sind vor allem in der heißen Umsetzungsphase (*Design $\to$ Installation*) unverzichtbar.

---

### 2. Conversion Approaches – Go-Live-Strategien (Skript 61, S. 6–8 / Folien 7–9)

Wie schaltet man ein neues Enterprise System gegenüber dem alten *Legacy System* produktiv? **Al-Mudimigh et al. (2001)** unterscheiden **vier Grundstrategien**:

| Strategie | Funktionsweise | Vorteile | Nachteile / Risiken |
|---|---|---|---|
| **1. Big Bang („Sudden“)** | Vollständige, schlagartige Umstellung vom Legacy System auf das neue System zu **einem Stichtag** (*Go-Live*). | **Schnellster Ansatz** (*Quickest*); keine temporären Schnittstellen zwischen Alt- und Neusystem nötig. | **Sehr risikoreich** (*very risky*): Bei Fehlern ist der gesamte Betrieb sofort betroffen. |
| **2. Phased** *(Phasenweise)* | Schrittweise Einführung nach **Funktionalität/Prozessen** (z. B. erst *Process A* live, später *Process B* live, sobald A sich bewährt hat). | **Geringeres Risiko** (*Fewer risks*); Organisation lernt schrittweise. | **Hohe Komplexität** (*easily adds complexity*) durch Übergangsschnittstellen zwischen Legacy- und Neusystem; längere Laufzeit. |
| **3. Parallel** | Altes (*Legacy*) und neues System laufen über eine Übergangszeit **gleichzeitig parallel** im Produktivbetrieb. | **Geringes Risiko** (*Less risk*): Ergebnisse lassen sich vergleichen, altes System dient als Sicherheitsnetz. | **Teuer und kompliziert** (*costly and complicated*): Doppelte Datenerfassung, doppelter Betrieb/Support. |
| **4. Pilot** | Das neue System wird zunächst nur in **einer Teilorganisation** (z. B. *Dept A only*, während *Depts B & C* auf Legacy bleiben) getestet; nach Bewährung folgt der *Full Go-Live* für alle Abteilungen. | Gilt als Ansatz mit dem **geringsten Risiko** und zugleich **am wirtschaftlichsten** (*least risks & most economical*). | Benötigt eine repräsentative Pilot-Einheit; Verzögerung bis zum unternehmensweiten Nutzen. |

#### Praxisbeispiel einer Hybrid-Strategie: *SAP Banking for Service Center* (61, Folie 9)
In realen Großprojekten werden Strategien oft kombiniert – hier **Parallel Approach für die Migration** + **Big Bang für das Business**:
1. Das *Legacy Credit System* läuft weiter produktiv, während das neue *SAP CML Credit System* bereits parallel in der Produktivumgebung aktiv ist.
2. **Constantly migrate new business:** Laufendes Neugeschäft wird kontinuierlich ins neue System mitmigriert.
3. **Stop Production (Legacy):** Zu einem festgelegten Zeitpunkt wird das Altsystem für neue Eingaben gestoppt, gefolgt von finaler **Migration und manueller Datenbereinigung (*manual data cleansing*)**.
4. **Business Go-Live (Big Bang):** Alle produktiven Anwender wechseln geschlossen an einem Stichtag auf das SAP-CML-System (Restbereinigungen laufen kontrolliert kurz nach Go-Live aus).

---

### 3. Praxis-Methodik: SAP Activate für SAP S/4HANA (Skript 62, S. 3–18 / Folien 3–19)

#### a) Einordnung, Zielsetzung & Implementation Scenarios (62, Folien 3–4)
- **Was ist SAP Activate?** SAPs aktuelle, agile Einführungsmethodik für **SAP S/4HANA** – und der offizielle **Nachfolger von SAP ASAP** (klassisch On-Premise) sowie **SAP Launch** (Cloud). Einsetzbar für **alle On-Premise- und Cloud-Varianten**.
- **Zwei Leitfragen von SAP Activate:**
  1. *How can I efficiently and effectively introduce SAP S/4HANA?*
  2. *How can I leverage best practices for introduction?*
- **Die 3 Implementation Scenarios (Übergangspfade zu S/4HANA, Folie 4):**

| Szenario | Zielgruppe / Ausgangslage | Kernmerkmale | Zielumgebung |
|---|---|---|---|
| **1. New Implementation** *(„Greenfield“)* | Unternehmen ohne ERP, mit Non-SAP-ERP oder SAP-Kunden, die komplett neu beginnen wollen. | Technisch komplette Neuinstallation (**neue SID** = System ID); **Datenmigration** aus Altsystemen (*Legacy Systems*). | Cloud oder On-Premise |
| **2. System Conversion** *(„Brownfield“)* | Bestandskunden mit bestehendem SAP-ERP-System (ältere Version). | Technisches Upgrade/Konvertierung des bestehenden Systems (**SID und Customizing bleiben erhalten**). Zwingend: **Inkompatibilitätsprüfung** (wegfallende Funktionen, Add-ons, kundenspezifische Erweiterungen). | On-Premise *(bzw. Private Cloud)* |
| **3. Landscape Transformation** | Unternehmen mit **mehreren** verteilten SAP-ERP-Systemen oder selektivem Umbau (z. B. FI/CO, MM/SD zusammenführen). | Konsolidierung mehrerer SAP-ERP-Systeme in **ein** SAP-S/4HANA-System. *Hintergrund:* S/4HANA-Vorteile entfalten sich erst bei einer **gemeinsamen Datenbank (*shared database*)**. Technisch Kombination aus Neuinstallation oder System Conversion + anschließender Migration. | On-Premise *(oder Cloud)* |

#### b) Die 3 Key Components von SAP Activate (62, Folie 6)
Leitmotiv: *„Create Business Value earlier with shorter and less consulting-intensive implementation.“*

1. **SAP Best Practices:** **Fit-to-Standard-Ansatz**, vorkonfigurierte *SAP Best Practices*, beschleunigte S/4HANA-Einführung (*Accelerated adoption*).
2. **Methodology:** Agile Einführungsmethodik (*Agile implementation methodology*), präskriptive und umfassende Aufgabenpakete (*Prescriptive and comprehensive implementation tasks*), *How-to-do documents / accelerators*.
3. **Guided Configuration:** Werkzeuge für geführte Konfiguration und Cloud-Customizing, insbesondere das **Self-Service Configuration User Interface (SSC UI)**.

#### c) Die 4 Säulen (Pillars) der SAP Activate Methodology (62, Folien 7–11)
1. **Phases:** Die zeitlich-logische Abfolge von Team-Setup über Design und Konfiguration bis zu Go-Live und Betrieb.
2. **Workstreams:** Thematische Arbeitsstränge (Gruppierungsattribut für *Activities, Roles, Deliverables und Artifacts*), die gesteuert werden müssen.
3. **Deliverables and Tasks:**
   - **Deliverable:** Messbares Ergebnis der Teamarbeit (materiell oder immateriell), das Projektfortschritt belegt (ggf. mit Stakeholder-Freigabe; einem oder mehreren Workstreams zugeordnet).
   - **Task:** Konkrete Arbeit des Projektteams zur Erstellung eines oder mehrerer Deliverables.
   - **Project Plan:** Strukturierte Sammlung von Tasks inkl. Abhängigkeiten (*dependencies*) zur Planung und Steuerung.
4. **Artifacts:** Alle Informationen (**Information Assets**), die das Projektteam konsumiert (Inputs) und produziert (Outputs/Results) – z. B. Papierdokumente, Scrum-Artefakte (*Information Radiators*), Solution-Manager-Objekte, ALM-/PM-/BPM-/DMS-Objekte, Word-/Excel-/PowerPoint-Dateien.

#### d) Die 6 Phasen von SAP Activate (62, Folie 8 – Top-Klausurthema!)

```
┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐
│ Discover │──►│ Prepare  │──►│ Explore  │──►│ Realize  │──►│  Deploy  │──►│   Run    │
└──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘   └──────────┘
  Vorteile       Initiale       Fit/Gap-       Integrierte    Produktiv-     Sicherer &
  kennen-        Planung &      Analyse;       Lösung bauen   system, Go-    effizienter
  lernen         Vorberei-      Backlog        & testen,      Live, Hyper-   Dauerbetrieb
  (Trial)        tung           aufbauen       Daten laden    care, Closure
```

1. **Discover:** Kunden machen sich mit den Vorteilen von SAP HANA und SAP S/4HANA vertraut (z. B. Trial-System, Business Case).
2. **Prepare:** Initiale Projektplanung, Team-Aufbau und Vorbereitung.
3. **Explore:** Durchführung der **Fit/Gap- bzw. Fit-to-Standard-Analyse**; identifizierte Lücken (*Gaps / Delta Requirements*) und Konfigurationswerte werden im **Backlog** gesammelt.
4. **Realize:** Aufbau und Test einer integrierten Geschäfts- und Systemumgebung (iterativ in Sprints), Laden/Migrieren der Daten, Adoption-Aktivitäten und Betriebsplanung.
5. **Deploy:** Einrichtung des Produktivsystems, Bestätigung der Organisationsbereitschaft (*Customer organization readiness*), Umstellung des Geschäftsbetriebs (**Go-Live**), **Early Life Support / Hypercare** & Projektabschluss (*Project closure*).
6. **Run:** Etablierung eines sicheren und effizienten laufenden Betriebs (*safe and efficient operations*).

#### e) Die 11 Workstreams & Deep Dive: *Design and Configuration* (62, Folien 11–15)
- **Alle 11 Workstreams in SAP Activate (Folie 11):**
  1. *Project Management*
  2. *Customer Team Enablement*
  3. *Solution Adoption*
  4. ***Design and Configuration*** *(Fokus in der Vorlesung!)*
  5. *Extensibility* (Systemerweiterungen)
  6. *Data Management* (verlustfreie Datenübernahme aus Legacy-Systemen)
  7. *Integration* (Einbindung in die IT-Landschaft)
  8. *Testing*
  9. *Analytics*
  10. *Technical Architecture and Infrastructure*
  11. *Operations and Support*
- **Aufbau des Design-and-Configuration-Workstreams (Folien 12–14):**
  Gliedert sich in **3 ineinandergreifende Teilprozesse** mit **5 Key Roles** (*Project Lead, Business Process Expert(s), Configuration Expert(s), Integration Implementation Expert(s), SAP Service Center*):
  1. **Scoping Process (*Set Scope* – Discover/Prepare):** *Discovery Assessment*.
  2. **Optimization Process (*Determine & Plan Solution Definition* – Prepare/Explore):**
     - Inputs: *Business Driven Configuration Assessment*, *Integration & API List*, *Customer Self-Enablement*, *Fit-to-Standard Workshop Preparation*.
     - Kern: **Fit-to-Standard Workshops** (*Show and Tell*, *Process Flows & Standard Scripts*, *Business Driven Configuration Questions*, *Customer Feedback*).
     - Outputs (**Solution Definition**): *Key Business Decisions*, *Confirmation of Scope*, *Process Models*, *Roadmap Items*, **Build Backlog**, **Delta Requirements** $\to$ gefolgt von *Customer Execution of Standard Scenarios*, *Planning & Design Workshops* (*Integration, Extensibility, Output Management*) und *Release Planning*.
  3. **Solution Configuration Process (*Configure Realization* – Realize):** Iterative Umsetzung des Backlogs in **1–2-Wochen-Sprints** (*Sprints and Confirmation with Business and IT*) $\to$ *Use the Solution (Realized Planned Value)*.

- **Die 6 Schritte des Fit-to-Standard-Workshops (Folie 15 – kreisförmig um das zentrale *Backlog*):**
  1. **Review Best Practices process flow** *(Configuration Expert)*
  2. **Demonstrate concepts and scope items** *(Configuration Expert)*
  3. **Discuss how the processes fit with the customer's requirements** *(Configuration Expert + Business Process Expert)*
  4. **Identify Delta Requirements** *(Configuration Expert + Business Process Expert)*
  5. **Identify required configuration** *(Configuration Expert + Business Process Expert)*
  6. **Enable customer execution of standard scenarios** *(Business Process Expert)*
  - Alle Ergebnisse (Delta Requirements & benötigte Konfigurationen) fließen zentral in das **Backlog**!

#### f) SAP Best Practices, Guided Configuration & IMG (62, Folien 16–19)
- **SAP Best Practices (Folien 16–17):**
  - **Grundprinzip:** Kein Start auf einem „leeren System“, sondern Customizing auf Basis einer **vorkonfigurierten Model Company** mit sofort verfügbaren Prozessen und Cloud-Referenzinstallation.
  - **6 Best-Practice-Bereiche:** *User Experience* (z. B. Fiori Overview Pages, App-Handbücher), *Analytics* (vorkonfigurierte Reports/Dashboards), *Business Processes* (Modulprozesse & Diagramme), *Migration* (SAP & Non-SAP), *Integration* (z. B. SAP Ariba Procurement), *Country-specific solutions* (z. B. FI US GAAP).
  - **Praxis-Tool:** **SAP Signavio Process Navigator** (`me.sap.com/processnavigator`) mit 47 Lösungsszenarien und 4.242 vorkonfigurierten Lösungsprozessen.
- **Guided Configuration (Cloud) vs. SAP Implementation Guide / IMG (On-Premise) (Folien 18–19):**
  - **Guided Configuration (S/4HANA Cloud):** Geführte Konfiguration über die Fiori-App **„Manage Your Solution“** (*Configure Your Solution*, *View Solution Scope*, *Test Your Processes*, *Migrate Your Data*, *Manage Your Test Processes*) und **SSC UI** (Self-Service Configuration User Interface) – schlank, länderspezifisch und Upgrade-sicher.
  - **SAP Implementation Guide (IMG / Einführungsleitfaden, On-Premise):** Klassische, extrem tiefgehende Baumstruktur (Transaktion `SPRO` / *SAP Customizing Einführungsleitfaden*) mit Knoten wie *Business Functions aktivieren, Unternehmensstruktur, Finanzwesen, Controlling, Logistik, Vertrieb, Materialwirtschaft, GRC* sowie *BC-Sets* und *Änderungsprotokoll*.

---

## ⚠️ Klausurfallen & typische Fehler
- **Phased vs. Pilot verwechseln (Al-Mudimigh et al. 2001):** *Phased* rollt schrittweise nach **Prozessen/Modulen** aus (erst Prozess A, dann Prozess B); *Pilot* rollt zunächst für eine **organisatorische Teilmenge** (z. B. nur Abteilung A) aus und danach für alle Abteilungen (*All Depts*)! *Pilot* gilt als am risikoärmsten und wirtschaftlichsten.
- **SAP-Activate-Phasen mit Ehie & Madsen vermischen:** Ehie & Madsen (2005) hat **5 Stages** (*Project Preparation, Business Blueprint, Realization, Final Preparation, Go-Live & Support* – angelehnt an altes SAP ASAP). **SAP Activate** hat **6 Phasen** (*Discover, Prepare, Explore, Realize, Deploy, Run*) und ersetzt den klassischen „Business Blueprint“ durch agile **Fit-to-Standard-Workshops** in *Explore*!
- **Fit-to-Standard vs. klassisches Blueprinting:** Bei SAP Activate startet man **nicht** bei null auf einem leeren Blatt Papier, sondern zeigt dem Kunden zuerst das laufende **SAP-Best-Practice-Standardsystem** (*Model Company*) und erfasst nur echte Abweichungen als **Delta Requirements** im **Backlog**.
- **System Conversion vs. New Implementation:** Nur bei *System Conversion* bleiben **SID und Customizing erhalten** (dafür zwingender Inkompatibilitäts-Check!). Bei *New Implementation* entsteht eine **neue SID** und Daten müssen aus dem Legacy-System migriert werden.

## 🧠 Merkhilfen
- **Die 6 SAP-Activate-Phasen (`D-P-E-R-D-R`):** *„**D**er **P**rojektleiter **E**xploriert, **R**ealisiert, **D**eployt und **R**ennt (Run)!“* $\to$ **D**iscover – **P**repare – **E**xplore – **R**ealize – **D**eploy – **R**un.
- **Die 4 Conversion Approaches (`B-P-P-P`):** **B**ig Bang (schnell & riskant), **P**hased (Prozess für Prozess), **P**arallel (beide gleichzeitig = teuer), **P**ilot (erst eine Abteilung = am sichersten & wirtschaftlichsten).
- **Die 3 SAP-Activate-Komponenten (`B-M-G`):** **B**est Practices + **M**ethodology + **G**uided Configuration.
- **Die 4 Activate-Methodology-Säulen (`P-W-D-A`):** **P**hases, **W**orkstreams, **D**eliverables & Tasks, **A**rtifacts.

## 📌 Begriffe auf einen Blick
| Begriff | Bedeutung |
|---|---|
| Conference Room Pilot (CRP) | Geschlossener Probelauf des konfigurierten ERP-Systems in Stage 3 (*Realization* nach Ehie & Madsen) zur Validierung der Soll-Prozesse. |
| Vanilla ERP | Implementierungsstrategie mit maximaler Nähe zum ERP-Standard (minimales Customizing; zentraler CSF im *Oilco*-Fall nach Parr & Shanks). |
| Conversion Approach | Go-Live-Umstellungsstrategie vom Legacy- auf das neue System (*Big Bang, Phased, Parallel, Pilot* oder Hybrid). |
| SAP Activate | SAPs aktuelle, agile Einführungsmethodik für S/4HANA (Nachfolger von SAP ASAP & SAP Launch) auf Basis von Best Practices, Methodology und Guided Configuration. |
| New Implementation / System Conversion / Landscape Transformation | Die 3 Übergangsszenarien zu S/4HANA: Neuinstallation (neue SID), Konvertierung (SID/Customizing bleiben) oder Konsolidierung mehrerer ERP-Systeme auf eine gemeinsame Datenbank. |
| Fit-to-Standard-Workshop | 6-stufiger Workshop in der *Explore*-Phase, der Kundenprozesse mit SAP Best Practices abgleicht und *Delta Requirements* sowie Konfigurationen ins *Backlog* überführt. |
| Guided Configuration / SSC UI | Geführtes Cloud-Konfigurationswerkzeug (*Manage Your Solution* / Self-Service Configuration UI) als moderne Alternative zum On-Premise-IMG. |
| SAP Implementation Guide (IMG) | Hierarchischer Einführungsleitfaden für das klassische Customizing in SAP On-Premise-Systemen. |

## ✅ Selbsttest
**F1:** Erläutern Sie das Integrated Project Phase Model (PPM) nach Parr & Shanks (2000) und begründen Sie anhand des Fallbeispiels „Oilco“, warum kritische Erfolgsfaktoren phasenspezifisch gesteuert werden müssen.
**A:** Das PPM besteht aus den drei Hauptphasen *Planning*, *Project* (unterteilt in die fünf Sub-Phasen *Set-up, Re-engineering, Design, Configuration & Testing, Installation*) und *Enhancement*. Das Fallbeispiel *Oilco* zeigt, dass CSFs nicht in jeder Phase gleich kritisch sind: *Management Support*, *Champion*, *Commitment to Change* und *Vanilla ERP* sind besonders in der *Planning*-Phase entscheidend (`•••`), während *Balanced Team* im *Set-up* (`•••`) und *Best People Full-Time* vor allem in *Design, Configuration & Testing* sowie *Installation* (`••`) den Ausschlag geben. Zur *Installation* steigt *Management Support* erneut auf höchste Priorität (`•••`).

**F2:** Vergleichen Sie die vier Conversion Approaches nach Al-Mudimigh et al. (2001) hinsichtlich Risiko, Geschwindigkeit und Kosten und erklären Sie, wie diese im Praxisbeispiel „SAP Banking“ kombiniert wurden.
**A:** *Big Bang* schaltet alles zu einem Stichtag um (am schnellsten, aber sehr riskant). *Phased* führt Teilfunktionalitäten/Prozesse schrittweise ein (weniger Risiko, aber hohe Übergangskomplexität). *Parallel* betreibt Alt- und Neusystem zeitweise gleichzeitig (wenig Risiko, aber teuer und kompliziert). *Pilot* testet das System erst in einer Teilorganisation vor dem Full Go-Live (geringstes Risiko und wirtschaftlichster Ansatz). Im Praxisbeispiel *SAP Banking* wurden zwei Ansätze kombiniert: ein *Parallel Approach* für die technische Migration (kontinuierliche Übernahme von Neugeschäft ins SAP CML System bei laufendem Altsystem) und ein *Big Bang* für das Business (geschlossener Wechsel aller produktiven Nutzer zum Business Go-Live nach Produktionsstopp und Datenbereinigung).

**F3:** Nennen Sie die drei Implementation Scenarios und die sechs Phasen von SAP Activate und grenzen Sie die Szenarien voneinander ab.
**A:** Die drei Szenarien sind: (1) *New Implementation* (komplette Neuinstallation mit neuer SID und Datenmigration aus Legacy-Systemen, für Cloud oder On-Premise), (2) *System Conversion* (Konvertierung eines bestehenden SAP-ERP-Systems unter Beibehaltung von SID und Customizing inkl. Inkompatibilitätsprüfung) und (3) *Landscape Transformation* (Konsolidierung mehrerer SAP-ERP-Systeme in ein S/4HANA-System zur Nutzung einer gemeinsamen Datenbank). Die sechs Phasen sind *Discover $\to$ Prepare $\to$ Explore $\to$ Realize $\to$ Deploy $\to$ Run*.

**F4:** Worin besteht der Kern des Fit-to-Standard-Workshops in SAP Activate und welche 6 Schritte durchläuft er?
**A:** Statt auf einem leeren System Prozesse neu zu erfinden, demonstrieren *Configuration Experts* den *Business Process Experts* direkt vorkonfigurierte SAP Best Practices (*Model Company*), um Lücken (*Delta Requirements*) und nötige Konfigurationen in ein *Backlog* für die agilen Sprints der *Realize*-Phase aufzunehmen. Die 6 Schritte lauten: (1) Review Best Practices process flow, (2) Demonstrate concepts and scope items, (3) Discuss fit with customer's requirements, (4) Identify Delta Requirements, (5) Identify required configuration und (6) Enable customer execution of standard scenarios.

**F5:** Was unterscheidet *Guided Configuration (SSC UI)* vom klassischen *SAP Implementation Guide (IMG)*?
**A:** *Guided Configuration* (z. B. über die Fiori-App *Manage Your Solution* mit dem *Self-Service Configuration User Interface / SSC UI*) ist das geführte, standardisierte Konfigurationswerkzeug für SAP S/4HANA Cloud, das Konfiguration, Testing und Datenmigration benutzerfreundlich und upgrade-sicher bündelt. Der *SAP Implementation Guide (IMG / Einführungsleitfaden)* ist demgegenüber die klassische, tief verzweigte Customizing-Struktur für On-Premise-Systeme, die sehr weitreichende Parametrisierungen auf Modulebene erlaubt.
