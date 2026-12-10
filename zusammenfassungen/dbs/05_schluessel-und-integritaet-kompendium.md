# 🦊 DBS Master-Kompendium: SQL-Grundlagen, Schlüsselhierarchie & Integrität

> **DBS Vorlesung & Praktikum** | Prof. Dr. Markus Kolonko | Technische Hochschule Augsburg (THA, SPO 2025)  
> **Projekt:** Gruppe 05 Praxissemester-Datenbank  
> **Zweck:** 100% Klausursicherheit – Intuitive Alltags-Modelle kombiniert mit exakten Kolonko-Klausurdefinitionen.

---

## 1. Mentales Modell: SQL wie Excel verstehen (Ohne Fachchinesisch)

Wenn du relationale Datenbanken zum ersten Mal siehst, klingt alles furchtbar kompliziert: *Relationen, Attribute, Tupel, Schemata*.  
Vergiss für einen Moment das Fachchinesisch und denk an ein Programm, das du kennst: **Microsoft Excel**.

Eine SQL-Datenbank ist im Grunde nichts anderes als eine **Excel-Arbeitsmappe** mit strengen Regeln:

| Fachbegriff Datenbank | Excel-Gegenstück | Erklärung & Beispiel |
| :--- | :--- | :--- |
| **Relation (Tabelle)** | Ein einzelnes Tabellenblatt | Z. B. ein Blatt namens `student` oder `firma`. |
| **Attribut (Spalte)** | Spaltenüberschrift (A, B, C...) | Z. B. `id`, `name`, `stadt`. Jede Spalte hat einen festen Datentyp. |
| **Tupel (Zeile / Datensatz)** | Eine nummerierte Zeile (1, 2, 3...) | Eine konkrete Datenzeile, z. B. `(1, 'Ahmad', 'Augsburg')`. |
| **Primärschlüssel (PK)** | Die einzigartige Ausweisnummer | Garantiert, dass jede Zeile unverwechselbar ist (keine Duplikate). |
| **Fremdschlüssel (FK)** | Ein Querverweis / Verlinkung | Ein Pfeil/Zeigefinger auf eine Zeile in einem anderen Tabellenblatt. |

---

## 2. Die 4 Grundbefehle kinderleicht erklärt (DDL & DML)

### A. DDL vs. DML – Der Unterschied zwischen Schrank und Kleidung
* **DDL (Data Definition Language):** Das ist der Schreiner/Architekt. Mit Befehlen wie `CREATE TABLE`, `ALTER TABLE` und `DROP TABLE` baust du die leeren Schränke und Regale auf.
* **DML (Data Manipulation Language):** Das ist der Einzugshelfer. Mit `INSERT`, `UPDATE`, `DELETE` und `SELECT` packst du Kleidung in den Schrank, änderst sie, schaust sie an oder wirfst sie weg.

### Die 4 Befehle im Live-Beispiel:

#### 1. `CREATE TABLE` – Leeres Tabellenblatt in Excel anlegen
```sql
CREATE TABLE student (
    id    INTEGER       NOT NULL,
    name  VARCHAR(100)  NOT NULL,
    stadt VARCHAR(100)  NOT NULL,
    CONSTRAINT pk_student PRIMARY KEY (id)
);
```
*Bedeutung:* Du nimmst ein neues Excel-Blatt, schreibst oben `id`, `name`, `stadt` hin und bestimmst: `id` darf niemals leer sein und muss einmalig sein!

#### 2. `INSERT INTO` – Neue Zeilen mit Werten füllen
```sql
INSERT INTO student (id, name, stadt)
VALUES (1, 'Ahmad', 'Augsburg'),
       (2, 'Ali', 'Muenchen');
```
*Bedeutung:* Du trägst in Zeile 1 Ahmad aus Augsburg ein und in Zeile 2 Ali aus München.

#### 3. `SELECT * FROM` – Das Blatt auf dem Bildschirm anzeigen
```sql
SELECT * FROM student;
```
*Bedeutung:* Der Stern `*` bedeutet „ALLE SPALTEN“. SQL zeigt dir die Tabelle mit allen Zeilen an.

#### 4. `DELETE FROM` – Zeilen löschen oder Tabelle leeren
```sql
DELETE FROM student WHERE id = 1; -- Löscht nur Ahmad (Zeile 1)
DELETE FROM student;              -- Leert das gesamte Blatt (alle Zeilen weg!)
```
*Wichtig:* Nach `DELETE FROM student;` ist die Tabelle zwar leer (`count(*) = 0`), aber das leere Blatt existiert weiterhin! (Nur `DROP TABLE` würde das Blatt selbst vernichten).

---

## 3. Warum Schlüssel? Das Personalausweis- und Zeigefinger-Prinzip

### Der Primärschlüssel als Personalausweis
Stell dir vor, an der TH Augsburg studieren drei verschiedene Studenten namens „Ahmad“. Wenn die Prüfungsverwaltung im System eingibt:
```sql
UPDATE student SET note = 1.0 WHERE name = 'Ahmad';
```
...dann hätten plötzlich alle drei Ahmads eine 1.0 – oder bei einem `DELETE` wären alle drei exmatrikuliert!  
Deshalb braucht **jede Zeile zwingend einen eindeutigen Ausweis**: die Matrikelnummer (`id`).  
* **PRIMARY KEY:** Niemand darf ohne Ausweis sein (`NOT NULL`) und keine zwei Zeilen dürfen dieselbe Nummer haben (`UNIQUE`).

### Der Fremdschlüssel als Zeigefinger
Ahmad macht ein Praktikum bei KUKA in Augsburg. In der Tabelle `praktikumsplatz` steht:
`(student: 1, firmenname: 'KUKA AG', anfang: '2026-03-01', ende: '2026-08-31')`
* Die Spalte `firmenname` ist ein **Fremdschlüssel**. Sie zeigt wie ein Zeigefinger hinüber auf die Tabelle `firma`.
* Die Spalte `student` ist ein **Fremdschlüssel**, der hinüberzeigt auf die Tabelle `student`.
* **Vorteil:** Man kann kein Praktikum für eine Geister-Firma oder einen Fantasie-Studenten eintragen! Die Datenbank blockiert solche Fehler sofort.

---

## 4. Die exakten Klausur-Definitionen nach Prof. Dr. Markus Kolonko

In der Klausur reichen die Alltagsbegriffe nicht aus. Hier verlangt Prof. Kolonko die formale mathematisch-relationale Definition:

### 1. Superschlüssel (Superkey)
* **Formale Definition:** Eine Attributmenge $SK \subseteq R$, die jedes Tupel einer Relation eindeutig identifiziert.  
  Formel: $\forall t_1, t_2 \in R: t_1[SK] = t_2[SK] \Rightarrow t_1 = t_2$.
* **Klartext:** „Hauptsache eindeutig – egal wie viel unnötiger Ballast dranhängt.“
* **Gruppe 05 Beispiel:** In `firma` ist `{firmenname, ort, strasse}` ein Superschlüssel. Er identifiziert jede Firma eindeutig, enthält aber überflüssige Spalten.

### 2. Schlüsselkandidat (Candidate Key)
* **Formale Definition:** Ein **minimaler Superschlüssel**. Er erfüllt zwei Bedingungen:
  1. *Eindeutigkeit:* Identifiziert jedes Tupel eindeutig.
  2. *Irreduzibilität (Minimalität):* Kein echtes Teilattribut darf weggelassen werden können, ohne die Eindeutigkeit zu zerstören.
* **Klartext:** Der schlankeste denkbare Ausweis ohne ein Gramm Fett.
* **Gruppe 05 Beispiel:** In der Tabelle `mitarbeiter` gibt es zwei Schlüsselkandidaten:
  - Kandidat 1: `{tel, name, firmenname}` (da dieselbe Person an einem Standort eindeutig ist)
  - Kandidat 2: `{mail}` (da jede geschäftliche E-Mail-Adresse weltweit eindeutig ist)

### 3. Primärschlüssel (Primary Key, PK)
* **Formale Definition:** Der vom Datenbankdesigner **ausgewählte** Schlüsselkandidat, der als primärer Identifikator der Entitäten festgelegt wird.
* **Wirkung in SQL:** Erzwingt automatisch die Entitätsintegrität: Alle Schlüsselattribute werden intern auf `NOT NULL` und `UNIQUE` gesetzt.
* **Gruppe 05 Beispiel:** In `firma` ist `PRIMARY KEY (firmenname)`. In `praktikant` ist `PRIMARY KEY (student, ws, jahr)`.

### 4. Alternativschlüssel / Sekundärschlüssel
* **Formale Definition:** Jeder Schlüsselkandidat einer Relation, der **nicht** als Primärschlüssel ausgewählt wurde.
* **Wirkung in SQL:** Wird durch ein `UNIQUE`-Constraint (oft mit `NOT NULL`) geschützt.
* **Gruppe 05 Beispiel:** In `mitarbeiter` wurde `{tel, name, firmenname}` zum PK gemacht. Der Alternativschlüssel `mail` wird abgesichert durch:
  `CONSTRAINT mitarbeiter_u1_mail UNIQUE (mail)`.

### 5. Zusammengesetzter Schlüssel (Composite Key)
* **Formale Definition:** Ein Primär- oder Fremdschlüssel, der aus **zwei oder mehr Attributen** besteht, weil kein einzelnes Attribut für die Eindeutigkeit ausreicht.
* **Gruppe 05 Beispiel:** In `praktikant` lautet der PK `(student, ws, jahr)`.  
  *Warum reicht `student` nicht allein?* Weil ein Student mehrere Praxissemester machen kann (z. B. Wiederholung oder 2. Praktikum in einem anderen Semester/Jahr)! Nur die Kombination aus Student, Semesterart (WS/SS) und Jahr ist eindeutig.

### 6. Fremdschlüssel (Foreign Key, FK)
* **Formale Definition:** Ein Attribut (oder eine Attributkombination) in Relation $R_1$, das Werte aus dem Primärschlüssel einer Zielrelation $R_2$ (oder derselben Relation) annimmt.
* **Zweck:** Erzwingt die referentielle Integrität (Verknüpfung von Kind zu Eltern).
* **Gruppe 05 Beispiel:** In `praktikumsplatz`:
  `CONSTRAINT praktikumsplatz_fk1_firmenname FOREIGN KEY (firmenname) REFERENCES firma(firmenname)`.

### 7. Natürlicher Schlüssel vs. Surrogatschlüssel (Künstliche ID)
* **Natürlicher Schlüssel:** Besteht aus realen Geschäftsdaten (z. B. IBAN, Matrikelnummer, ISBN, Firmenname). Sprechend und logisch, aber anfällig für Schreibweisen- und Umfirmierungsänderungen.
* **Surrogatschlüssel:** Eine reine technische Kunst-ID (z. B. fortlaufender Zähler `SERIAL`, `UUID`). Hat null geschäftliche Bedeutung, ist dafür unveränderlich, extrem schnell und schützt vor Kaskaden-Änderungen.

---

## 5. Die 2 fundamentalen Integritätsregeln nach E. F. Codd & Kolonko

Jedes echte relationale Datenbanksystem garantiert zwei eiserne Integritätsregeln:

### 1. Entitätsintegrität (Entity Integrity)
> **„Niemand ohne Ausweis!“**  
> Kein Attribut eines Primärschlüssels darf jemals den Wert `NULL` enthalten. Jedes Tupel muss in der Realität greifbar und eindeutig unterscheidbar sein.

### 2. Referentielle Integrität (Referential Integrity)
> **„Kein Kind ohne echte Eltern!“**  
> Ein Fremdschlüsselwert in einer Kindtabelle muss entweder exakt einem existierenden Primärschlüsselwert in der Elterntabelle entsprechen ODER komplett `NULL` sein.  
> Es darf niemals hängende Zeiger (Dangling Pointers / Waisen-Datensätze) geben!

---

## 6. Löschweiterleitungen (ON DELETE): Was passiert mit den Kindern?

Wenn eine Zeile in der Elterntabelle gelöscht wird (z. B. eine Firma oder ein Praktikant), gibt es 3 Möglichkeiten:

1. **`ON DELETE CASCADE` (Kind stirbt automatisch mit):**  
   Löscht man einen Praktikanten, werden seine Berichte und Betreuerverknüpfungen automatisch aus der Datenbank mitgelöscht.
2. **`ON DELETE SET NULL` (Kind verliert Eltern-Verweis):**  
   Wird die Firma gelöscht, bleibt der Mitarbeiter erhalten, aber seine Firmen-Spalte wird auf `NULL` gesetzt.
3. **`ON DELETE RESTRICT` / `NO ACTION` (Standard – Streng verboten!):**  
   Der Löschversuch der Firma bricht sofort mit einem PostgreSQL-Fehler ab, solange noch ein Mitarbeiter oder Praktikumsplatz darauf verweist.

---

## 7. Warum die Reihenfolge bei DML-Skripten über Leben & Tod entscheidet

In deinem Praktikum hast du die Skripte `db_setup.sql`, `dml_setup.sql` und `dml_delete.sql` gesehen.  
Die Reihenfolge ist streng mathematisch durch die Fremdschlüssel vorgegeben:

### 🟢 AUFBAU (`db_setup.sql` & `dml_setup.sql`): Von ELTERN zu KINDERN
1. **`firma` & `professor`**: Haben keine Fremdschlüssel (Wurzeln des Baums). Müssen zuerst existieren!
2. **`mitarbeiter`**: Zeigt auf `firma`.
3. **`praktikant`**: Zeigt auf `professor`.
4. **`praktikumsplatz`**: Zeigt auf `firma` UND `praktikant`.
5. **`bericht` & `betreuer`**: Zeigen auf Vorstufen.

### 🔴 LEEREN (`dml_delete.sql`): Streng von KINDERN zu ELTERN
Würdest du zuerst `DELETE FROM firma;` ausführen, würde PostgreSQL sofort mit einem `violates foreign key constraint`-Fehler abbrechen, weil `mitarbeiter` und `praktikumsplatz` noch darauf zeigen!
Daher die umgekehrte Reihenfolge:
```sql
DELETE FROM betreuer;        -- 1. Blatt
DELETE FROM bericht;         -- 2. Blatt
DELETE FROM praktikumsplatz; -- 3. Zwischenstufe
DELETE FROM praktikant;      -- 4. Zwischenstufe
DELETE FROM mitarbeiter;     -- 5. Zwischenstufe
DELETE FROM professor;       -- 6. Wurzel
DELETE FROM firma;           -- 7. Wurzel (Zuletzt!)
```

---

## 🦊 Fazit & Klausur-Checkliste
1. Kannst du den Unterschied zwischen Superschlüssel, Schlüsselkandidat und Primärschlüssel aufsagen?
2. Weißt du, warum in `praktikant` der PK `(student, ws, jahr)` dreiteilig ist?
3. Kannst du Entitätsintegrität (`NOT NULL` im PK) und Referentielle Integrität (FK verweist auf existierenden PK) fehlerfrei definieren?
4. Weißt du, warum `dml_delete.sql` von den Kindern zu den Eltern löschen muss?

Wenn ja: **Du holst in diesem DBS-Kapitel 100% der Punkte!**
