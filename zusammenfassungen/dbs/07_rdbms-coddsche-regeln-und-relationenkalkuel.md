---
id: dbs-07-rdbms-codd-kalkuel
kurs: dbs
nr: 7
titel: Grundlagen relationaler DBMS: SQL-Historie, 12 Coddsche Regeln & Relationenkalkül
quellen: DBS-5_RDBMS.pdf
seiten: 50
---

> **Kurz gesagt:** Was macht ein echtes relationales Datenbankmanagementsystem (**RDBMS**) aus – und warum waren frühere Systeme wie dBASE oder MS Access nur „Pseudo-RDBMS“? Dieses Kapitel von Prof. Dr. Matthias Kolonko (50 Folien) fasst die **Entwicklung von SQL (`SQL-87` bis `SQL-99`)**, alle **13 Coddschen Regeln (Basisregel 0 + Regeln 1–12)** mit konkreten SQL- & Data-Dictionary-Beispielen sowie die **Sprachen für das Relationenmodell** (**Relationenalgebra** vs. **Relationenkalkül** – insbesondere **Tupelkalkül** mit Quantoren `∃`, `∀` und *sicheren Anfragen*) zusammen.

## 🎯 Lernziele
- Die historische **Entwicklung des Relationenmodells** (E. F. Codd 1970, *System R / SEQUEL*, *INGRES / QUEL*) und der **SQL-Standards (`SQL-87`, `SQL-89`, `SQL-92`, `SQL-99`)** einordnen (S. 2–6).
- Alle **Coddschen Regeln (`0` bis `12`)** benennen, erklären und an konkreten SQL- bzw. Data-Dictionary-Beispielen illustrieren (S. 7–38).
- **Aktualisierbare vs. nicht aktualisierbare Sichten (Views)** (Regel 6) sowie **physische, logische, Integritäts- und Verteilungsunabhängigkeit** (Regeln 8–11) sauber abgrenzen (S. 27–36).
- **Relationale Vollständigkeit** definieren und **Relationenalgebra** (*prozedural*) vs. **Relationenkalkül** (*deklarativ*) gegenüberstellen (S. 39–42).
- Ausdrücke im **relationalen Tupelkalkül** (`{ t | P(t) }`) inkl. **JOIN-Prädikat**, **Existenzquantor (`∃`)**, **Allquantor (`∀`)** und **sicherer vs. unsicherer Anfragen** lesen und formulieren (S. 43–49).

---

## 📖 Kerninhalte

### 1. Entwicklung des Relationenmodells & der SQL-Standards (S. 2–6)
- **Meilensteine:**
  - **1970:** E. F. Codd definiert das Relationenmodell (*Communications of the ACM*).
  - **Ab 1975 (Prototypen):** **System R** (IBM Research → `SEQUEL`, *Structured English Query Language*) und **INGRES** (Berkeley University → `QUEL`).
  - **Ab 1981:** Erste kommerzielle Produkte (*ORACLE, SQL/DS, DB2, SYBASE, INGRES*); daneben **Pseudo-RDBMS** (*dBASE, MS Access*).
- **SQL-Standardisierung (ISO / ANSI – `ISO/IEC 9075`, S. 3–5):**
  | Standard | Jahr | Zentrale Neuerungen & Merkmale |
  |---|---|---|
  | **SQL-87** | 1987 | Erste Version (Basisstrukturen): DDL (`CREATE TABLE`, `CREATE INDEX`, `NULL`, `UNIQUE` – **noch kein `ALTER`/`DROP`!**), DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`); **noch kein Data Dictionary**. |
  | **SQL-89** | 1989 | **Datenintegrität:** Referentielle Integrität, `DEFAULT`-Werte, `CHECK`-Constraints, Primärschlüssel, *Embedded SQL* (Prekompiler). |
  | **SQL-92 (`SQL2`)** | 1992 | 3 *Conformance Levels* (`Entry SQL = SQL-89`, `Intermediate SQL`, `Full SQL`); Features: Namen in `"..."`, Datentyp & Funktionen für Datum, nationale Sprachen, bedingte Ausdrücke, **Join-Erweiterungen**, dynamisches Embedded SQL, Schema-Manipulation. |
  | **SQL-99 (`SQL3`)** | 1999 | **Rekursive Abfragen**, Normierung von **Triggern**, **OO-Erweiterungen** (benutzerdefinierte Datentypen, Typkonstruktoren, Ober-/Untertypen, Aggregationen, Tupelidentifier). |
- **7 Haupteigenschaften eines RDBMS (S. 6):** (1) 3-Ebenen-Architektur (ANSI/SPARC), (2) einheitliche Sprache SQL, (3) Einbettung in Programmiersprachen, (4) Werkzeuge für Erstellung/Bearbeitung, (5) Mehrbenutzerbetrieb, (6) Datenschutz- & Datensicherungsmechanismen, (7) Transaktionen (**ACID**).

---

### 2. Die 12 (+ Basisregel 0) Coddschen Regeln für ein RDBMS (S. 7–38)

| Nr. | Regelname | Kernaussage | Vorlesungsbeispiel / Detail |
|---|---|---|---|
| **0** | **Basisregel** | Ein RDBMS muss eine relationale DB **ausschließlich und vollständig** mit relationalen Mitteln verwalten. | **`multiple record at a time`**-Forderung für Eintragen, Ändern, Löschen (z. B. Budget *aller* Abteilungen erhöhen; alle Abteilungen ohne MA löschen). |
| **1** | **Informations(-struktur-)regel** | **Alle Informationen** auf logischer Ebene werden einheitlich als **Werte in Tabellen** dargestellt. | Tabelle `DEPT(DEPTNO, DNAME, LOC)` mit ihren Werten. |
| **2** | **Garantierte Zugriffsregel** | Auf **jeden einzelnen Wert** kann logisch eindeutig über die Kombination **`(Tabellenname, Spaltenname, Primärschlüsselwert)`** zugegriffen werden. | `SELECT loc` *(Spalte = Projektion)* `FROM dept` *(Tabelle)* `WHERE deptno = 20` *(PK = Selektion)* → `'Dallas'`. |
| **3** | **Systematische Behandlung von NULL-Werten** | Fehlende Informationen werden durch **`NULL`** dargestellt – eindeutig unterscheidbar von Leerstring oder `0`, für **alle Datentypen**. | Mitarbeiter ohne Entlassungsdatum/Vorgesetzten/Provision. **Abfrage nur mit `IS [NOT] NULL`** (kein Leerzeichen!). |
| **4** | **Relationaler Onlinekatalog (Data Dictionary)** | Die **Datenbankbeschreibung (Metadaten)** ist selbst eine relationale DB und mit derselben Sprache (SQL) abfragbar. | View `DICTIONARY` sowie Benutzer-Sichten: `user_tables`, `user_tab_columns`, `user_constraints`, `user_indexes`; auch Überwachungs-/Verwaltungsdaten. |
| **5** | **Umfassende Datensprache** | Mindestens eine Sprache muss **alle 6 Bereiche** abdecken: (1) DDL, (2) Views, (3) DML, (4) Integritätsbedingungen, (5) Autorisierung/Rechte, (6) Transaktionssicherung. | `CREATE/ALTER/DROP TABLE`, `CREATE VIEW`, `INSERT/SELECT/UPDATE/DELETE`, `PK/FK/UNIQUE/CHECK` + `TRIGGER`, `GRANT/REVOKE`, `COMMIT/ROLLBACK` (*Achtung: DDL beinhaltet implizites `COMMIT`!*). |
| **6** | **Aktualisierbare Sichten (Views)** | Benutzersichten, die **theoretisch änderbar** sind, müssen auch im System änderbar sein. | **Änderbar:** `SELECT * FROM person WHERE persnr IN (...)` *(1 Basistabelle)*. **Nicht änderbar:** `JOIN` über `person` & `projektmitarbeiter` *(1:n-Beziehung → mehrdeutig!)*. |
| **7** | **High-level mengenbasierte Operationen** | Innerhalb einer Transaktion können **mehrere Datensätze gleichzeitig** per `INSERT`, `UPDATE`, `DELETE` bearbeitet werden. | Entspricht der Basisregel (`multiple record at a time`). |
| **8** | **Physische Datenunabhängigkeit** | Anwendungen & SQL-Statements bleiben von Änderungen an **Speicherung oder Zugriffspfaden** unberührt. | Autom. Indizes auf PK/UK, manuelle Indizes auf FK, Dump + Drop + Import ändern physische Ablage – **SQL-Statements der Anwender laufen unverändert weiter!** |
| **9** | **Logische Datenunabhängigkeit** | Anwendungen bleiben von bestimmten **Änderungen der Basistabellen** unberührt. | Erweitern einer Tabelle um eine neue Spalte; Löschen einer nicht verwendeten Tabelle oder nicht verwendeten Spalte. |
| **10** | **Integritätsunabhängigkeit** | Integritätsbedingungen werden in der DB-Sprache definiert und **im Data Dictionary gespeichert** – unabhängig von den Anwendungen! | `[NOT] NULL` (`user_tab_columns`), PK (`user_constraints`, `user_indexes`, `user_ind_columns`), Referentielle Integrität (`user_constraints`). |
| **11** | **Verteilungsunabhängigkeit** | Anwendungen & Terminalzugriffe werden logisch **nicht davon beeinflusst**, ob und wie Daten auf verschiedene Knoten verteilt liegen. | Verteilte Datenbank verhält sich für den Nutzer logisch wie eine zentrale DB. |
| **12** | **Nichtgefährdungsregel** | Besitzt ein RDBMS eine *Low-Level Language* (`single record at a time`), dürfen damit **niemals die Integritätsregeln umgangen** werden! | Negativbeispiel: In *Informix* konnte man über *CISAM-Routinen* direkt zugreifen und definierte Constraints verletzen. |

---

### 3. Sprachen für das Relationenmodell & Relationale Vollständigkeit (S. 39–42)
- **Zwei grundlegende Sprachfamilien:**
  1. **Relationenalgebra** – **prozedural** (*Wie?*): Ein Ausdruck impliziert direkt einen **Abarbeitungsplan**.
     - **8 Konstrukte (S. 41):** *Selektion (`σ`)*, *Projektion (`π`)*, *Vereinigung (`∪`)*, *Durchschnitt (`∩`)*, *Differenz (`−`)*, *Division (`÷`)*, *Kartesisches Produkt (`×`)*, *Verbund (`⋈`)*.
  2. **Relationenkalkül** – **deklarativ** (*Was?*): Spezifiziert nur, **welche Kriterien** die Ergebnistupel erfüllen müssen (basiert auf Prädikatenkalkül 1. Stufe mit Quantoren).
     - Zwei gleich mächtige Ausprägungen: **Relationales Tupelkalkül** und **Relationales Domänenkalkül**.
- **Gemeinsame Eigenschaften:** Relationenalgebra, Tupel- und Domänenkalkül sind **gleich mächtig** und **abgeschlossen** (Ergebnis jeder Anfrage ist wieder eine Relation!).
- **Definition – Relationale Vollständigkeit (S. 39):**
  > *Eine Sprache heißt **relational vollständig**, wenn sie mindestens die Mächtigkeit der Relationenalgebra (bzw. des Relationenkalküls) hat.*

---

### 4. Relationales Tupelkalkül & Domänenkalkül (S. 43–49)
- **Grundform des Tupelkalküls:** `{ t | P(t) }` (`t`: Tupelvariable, `P(t)`: Prädikat/Bedingung).
- **Atomare Bausteine & Formeln (S. 48):**
  - **Atome:** `t ∈ R` (Tupel `t` aus Relation `R`), `t.A ⊙ s.B` (`⊙ ∈ {=, ≠, <, ≤, >, ≥}`), `t.A ⊙ c` (`c`: Konstante).
  - **Formelaufbau:** Alle Atome sind Formeln; Negation `¬P`; Verknüpfungen `P1 ∧ P2`, `P1 ∨ P2`, `P1 ⇒ P2`; Quantoren `∃t ∈ R(P(t))`, `∀t ∈ R(P(t))`.
- **Die 4 Vorlesungsbeispiele zum Tupelkalkül (S. 43–46):**
  1. **Einfache Selektion (S. 43):**
     `{ e | e ∈ emp ∧ e.job = 'Salesman' }` → Alle Mitarbeiter mit Job `'Salesman'`.
  2. **JOIN-Prädikat + Projektion (S. 44):**
     `{ [e.ename, d.dname] | e ∈ emp ∧ d ∈ dept ∧ e.deptno = d.deptno }` → Verbund von `emp` und `dept` mit Ausgabe von Name & Abteilungsname.
  3. **Existenzquantifizierung `∃` („es gibt mindestens ein …“, S. 45):**
     `{ d | d ∈ dept ∧ ∃ e ∈ emp (e.deptno = d.deptno) }` → Alle Abteilungen (`dept`), die **mindestens einen** Mitarbeiter haben.
  4. **Allquantifizierung `∀` („für alle …“, S. 46):**
     `{ e | e ∈ emp ∧ ∀ w ∈ work_on (w.empno = e.empno) }` → Alle Mitarbeiter, die an **allen** Projekten beteiligt sind.
- **Sichere vs. unsichere Anfragen (S. 47):**
  - Ein Ausdruck heißt **sicher**, wenn sein Ergebnis eine endliche Teilmenge der **Domäne** (Menge aller in der DB vorkommenden Attributwerte + Konstanten der Anfrage) ist.
  - **Unsicheres Beispiel:** `{ e | ¬(e ∈ emp) }` → würde *unendlich viele* Nicht-Mitarbeiter-Tupel liefern!
- **Relationales Domänenkalkül (S. 49):** Funktioniert völlig analog zum Tupelkalkül, nutzt aber **Domänenvariablen** (einzelne Attributwerte) statt ganzer Tupelvariablen.

---

## ⚠️ Klausurfallen & typische Fehler
- **DDL & `ROLLBACK` (S. 26):** DDL-Befehle wie `DROP TABLE projekt;` können **nicht zurückgerollt** werden – sie beinhalten implizit ein `COMMIT`!
- **Regel 2 (Garantierte Zugriffsregel) vollständig nennen:** Es gehören **alle drei** Angaben dazu: `Tabellenname` + `Spaltenname` (Projektion) + `Primärschlüsselwert` (Selektion)!
- **Relationenalgebra vs. Relationenkalkül nicht verwechseln:** Algebra = **prozedural** (impliziert Abarbeitungsplan); Kalkül = **deklarativ** (beschreibt nur das gewünschte Ergebniskriterium). Beide sind **gleich mächtig**!
- **Unsicheres Tupelkalkül erkennen:** Eine freie Negation ohne Eingrenzung auf eine Relation wie `{ e | ¬(e ∈ emp) }` ist **unsicher** (unendliche Ergebnismenge).
- **SQL-87 vs. SQL-89:** In `SQL-87` gab es noch **kein `ALTER`/`DROP`**, keine PK/FK/CHECK-Constraints und kein Data Dictionary – Integrität (PK, FK, CHECK, DEFAULT) kam erst mit **`SQL-89`**!

## 🧠 Merkhilfen
- **Die 4 „Unabhängigkeits“-Regeln nach Codd (Regeln 8–11):** **P – L – I – V** → **8 Physisch**, **9 Logisch**, **10 Integrität**, **11 Verteilung** (und **12** schützt sie alle: **Nichtgefährdung**!).
- **Algebra vs. Kalkül:** **A**lgebra = **A**blaufplan (*prozedural*); **K**alkül = **K**riterien (*deklarativ*).
- **Quantoren:** `∃` (umgedrehtes **E**) = **E**s gibt mindestens ein…; `∀` (umgedrehtes **A**) = für **A**lle….

## 📌 Begriffe auf einen Blick
| Begriff | Bedeutung |
|---|---|
| RDBMS | Relationales Datenbankmanagementsystem, das Codds Anforderungen (Regeln 0–12) erfüllt. |
| Data Dictionary (Regel 4) | Relationaler Onlinekatalog der DB-Metadaten (`user_tables`, `user_constraints`, …), mit SQL abfragbar. |
| Physische Datenunabhängigkeit (Regel 8) | Änderungen an Speicherung/Indizes/Zugriffspfaden beeinflussen Anwendungs-SQL nicht. |
| Logische Datenunabhängigkeit (Regel 9) | Bestimmte Änderungen an Basistabellen (z. B. neue Spalte) beeinflussen Anwendungen nicht. |
| Nichtgefährdungsregel (Regel 12) | Eine Low-Level-Schnittstelle darf niemals die Integritätsregeln der DB umgehen. |
| Relationale Vollständigkeit | Sprache ist mindestens so mächtig wie die Relationenalgebra bzw. das Relationenkalkül. |
| Sichere Anfrage (Tupelkalkül) | Ergebnis ist eine endliche Teilmenge der Domäne (Gegenbeispiel: `{ e | ¬(e ∈ emp) }`). |

## ✅ Selbsttest
**F1:** Was fordert Codds Basisregel (Regel 0), und wie hängt sie mit Regel 7 zusammen?
**A:** Die Basisregel fordert, dass ein RDBMS eine relationale Datenbank ausschließlich und vollständig mit relationalen Mitteln verwalten kann – insbesondere gilt für Eintragen, Ändern und Löschen das Prinzip `multiple record at a time` (mengenorientiert). Regel 7 konkretisiert genau dies: Innerhalb einer Transaktion müssen mehrere Datensätze gleichzeitig über `INSERT`, `UPDATE`, `DELETE` bearbeitet werden können.

**F2:** Mit welchen drei Angaben ist nach Codds Regel 2 (Garantierte Zugriffsregel) jeder einzelne Wert eindeutig ansprechbar, und wie entspricht das SQL?
**A:** Durch `Tabellenname` (`FROM`), `Spaltenname` (`SELECT` → Projektion) und `Primärschlüsselwert` (`WHERE pk = ...` → Selektion).

**F3:** Nennen Sie Codds Regeln 8, 9, 10 und 11 (die vier Unabhängigkeitsregeln) und jeweils ein konkretes Beispiel.
**A:** **Regel 8 (Physische Datenunabhängigkeit):** Anlegen eines Index oder Dump/Import ändert die SQL-Abfragen nicht. **Regel 9 (Logische Datenunabhängigkeit):** Hinzufügen einer Spalte oder Löschen einer ungenutzten Spalte/Tabelle stört Anwendungen nicht. **Regel 10 (Integritätsunabhängigkeit):** `NOT NULL`, PK und FK werden im Data Dictionary gespeichert, nicht nur im Anwendungscode. **Regel 11 (Verteilungsunabhängigkeit):** Logischer Zugriff bleibt unabhängig davon, auf welchen Knoten Daten verteilt sind.

**F4:** Warum ist eine View über einen 1:n-`JOIN` nach Regel 6 in der Regel nicht aktualisierbar?
**A:** Weil bei einem 1:n-Join (z. B. `person JOIN projektmitarbeiter`) nicht eindeutig bestimmbar ist, welche Basistabelle bzw. wie viele Datensätze bei einem `INSERT`/`UPDATE`/`DELETE` auf der View geändert werden müssten – sie ist also schon theoretisch nicht eindeutig änderbar.

**F5:** Worin unterscheiden sich Relationenalgebra und Relationenkalkül, und wann heißt eine Sprache „relational vollständig“?
**A:** Die Relationenalgebra ist **prozedural** (ein Ausdruck impliziert einen Abarbeitungsplan), das Relationenkalkül ist **deklarativ** (spezifiziert nur die Kriterien der Ergebnistupel). Beide sind abgeschlossen und gleich mächtig. Eine Sprache heißt **relational vollständig**, wenn sie mindestens diese Mächtigkeit besitzt.

**F6:** Warum ist der Tupelkalkül-Ausdruck `{ e | ¬(e ∈ emp) }` eine unsichere Anfrage?
**A:** Weil er alle Tupel fordert, die *nicht* in `emp` enthalten sind – die Ergebnismenge ist damit nicht auf die endliche Domäne der Datenbank beschränkt, sondern unendlich groß.
