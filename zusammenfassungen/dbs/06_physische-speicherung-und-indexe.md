---
id: dbs-06-physische-speicherung
kurs: dbs
nr: 6
titel: Physische Speicherung: Speichermedien, RAID, Puffer, Dateiorganisation & B*-Bäume
quellen: DBS-4_PhysischeSpeicherung.pdf
seiten: 44
---

> **Kurz gesagt:** Wie speichert ein DBMS Tabellen physisch auf Festplatten und SSDs, wie schützt RAID vor Plattenausfällen, wie arbeitet der Datenbankpuffer im RAM – und warum findet ein **B\*-Baum-Index** einen Datensatz in Millisekunden statt im teuren Full-Table-Scan? Dieses Kapitel von Prof. Dr. Matthias Kolonko (44 Folien) behandelt das **interne Schema (physisches Datenmodell)** in drei Blöcken: **Speichermedien & RAID**, **Dateiorganisationsformen** und **Zugriffsorganisation (Hashing, Indizes, B-/B\*-Bäume)**.

## 🎯 Lernziele
- Das **physische Datenmodell / interne Schema** (Zuständigkeit DBA, DAL/SDL) sowie das Zieldreieck aus **Performance**, **Speicherplatz** und **Datensicherheit** einordnen (S. 2, 4).
- **Primär-, Sekundär- und Archivspeicher** sowie **HDD-Zugriffszeiten** (`Suchzeit + Latenzzeit`) vs. **SSD** und **Vollsicherung vs. inkrementelle Sicherung** abgrenzen (S. 5–10).
- Alle prüfungsrelevanten **RAID-Level (`0`, `1`, `0+1`, `1+0`, `4`, `5`, `6`)** hinsichtlich Technik (Striping, Mirroring, Parität), Speicherkapazität, Parallelisierung und **Ausfallrisiko (`RAID 0+1` vs. `RAID 1+0`!)** vergleichen (S. 11–21).
- Die Funktionsweise des **Datenbankpuffers** inkl. Ein-/Auslagerung und **Ersetzungsstrategien (`LRU`, `FIFO`, `LIFO`, `LFU`)** erklären (S. 22–24).
- Die **4 Dateiorganisationsformen** (*Pointer/Heap*, *Sequentiell*, *Cluster*, *Hash*) mit Vor- und Nachteilen unterscheiden (S. 25–29).
- **Direkten vs. indirekten Zugriff**, **statisches Hashing**, **Index-Eigenschaften** (*unique/non-unique*, *ein-/mehrstufig*, *dense/non-dense*), **Baumdurchläufe (`Preorder`, `Inorder`, `Postorder`)**, den Unterschied **B-Baum vs. B\*-Baum** und die **Präfix-Regel bei mehrstufigen Indizes** sicher anwenden (S. 30–43).

---

## 📖 Kerninhalte

### 1. Rekapitulation: Physisches Datenmodell & Zieldreieck (S. 2–4)
- **Internes Schema (Zuständig: DBA, Sprache: DAL / SDL – *Storage Description Language*):**
  - Beschreibung der Speicherstrukturen, Performance-Optimierung (z. B. durch Indizes), Organisation und Verteilung auf Speichermedien, Schnittstelle zum Betriebssystem.
- **Ziele ↔ Werkzeuge ↔ Strategien (S. 4):**
  - **Ziele:** *Performance*, *Speicherplatz*, *Datensicherheit*.
  - **Werkzeuge:** *Hauptspeicher/Platte* (Größe, Geschwindigkeit, Kosten), *RAID* (Verteilung/Spiegelung/Parität), *Datei/Seite/Block/Adresse*, *Index/Hashing/Bäume*.
  - **Strategien:** *Speichermedien*, *Datensicherung*, *Datenorganisation*, *Datenzugriff*.

---

### 2. Speichermedien, Datensicherung & Datenbank-Dateistruktur (S. 5–10)

| Speicherebene | Geschwindigkeit | Flüchtigkeit / Persistenz | Beispiele & Einsatz |
|---|---|---|---|
| **Primärspeicher** | Sehr schnell | **Flüchtig** (Daten bei Stromverlust weg) | Hauptspeicher / RAM (Datenbankpuffer) |
| **Sekundärspeicher** | Langsam | **Persistent** („Alltagsmedium“) | HDD (mechanisch, magnetisch), SSD (NAND-Flash) |
| **Archivspeicher** | Sehr langsam | **Lange persistent** | Band, CD, externe Festplatten (Systemausfall-Backup) |

- **Archivspeicher & Backup-Strategien (S. 6):**
  - **Vollständige Sicherung:** Enthält alle Daten zum Sicherungszeitpunkt (kann lange dauern).
  - **Inkrementelle Sicherung:** Enthält nur Änderungen seit letzter Sicherung (schneller, aber Wiederherstellung aufwendiger; benötigt Vollsicherung als Ausgangspunkt).
  - **Praxisstrategie:** Regelmäßige Vollsicherung (z. B. 1×/Woche) + tägliche inkrementelle Sicherungen. **Wichtig:** *In Datenbanken sind **Log-Dateien** unbedingt mitzusichern!*
- **Aufbau & Zugriffszeiten HDD vs. SSD (S. 7–9):**
  - **Dateisystem-Formate:** `FAT32`, `NTFS`, `EXT3/4`, …
  - **HDD-Aufbau:** Magnetscheiben mit **Spur**, **Seite**, **Block** und beweglichem **Schreib-/Lesekopf** (Bewegung vor/zurück + Rotation).
  - **HDD-Kenngrößen:**
    1. **Suchzeit (*seek time*):** `12–14 ms` (Positionierung des Kopfs auf die korrekte Spur).
    2. **Latenzzeit (*latency rotation time*):** `6 ms` bei `5400 rpm`, `4 ms` bei `7200 rpm` (Warten, bis der Block unter dem Kopf rotiert).
    3. **Transferrate:** `2–500 MB/s` (Datenmenge pro Sekunde beim Lesen).
    - **Merksatz:** Die **Zugriffszeit = Suchzeit + Latenzzeit** bestimmt die Performance einer HDD!
  - **SSD (Flash-Speicher):** Keine mechanische Bewegung → **Zugriffszeit Ø `0,1 ms`** (Direktzugriff!). **Nachteil:** NAND-Speicherzellen verschleißen/gehen bei sehr vielen Schreiboperationen schneller kaputt.
- **Hierarchie in Datenbanken (S. 10):**
  `Datenbank` → logische Zusammenfassung von **Datenbereichen (`Tablespace`)** → besteht aus `1..n` **Dateien** → bestehen aus eindeutig adressierbaren **Blöcken** (direkter Zugriff).

---

### 3. RAID – Redundant Array of Independent Disks (S. 11–21)
- **Ziele:** Verringerung der Zugriffszeit (**Performance**), Erhöhung der **Datensicherheit / Verfügbarkeit**, Speicherbedarf.
- **Drei Grundtechniken (S. 13):**
  1. **Verteilung (*Striping*):** Daten blockweise auf mehrere Laufwerke verteilen → Parallelisierung.
  2. **Spiegelung (*Mirroring*):** Daten parallel auf mehreren Platten redundant ablegen → Ausfallsicherheit.
  3. **Paritätsinformationen:** Prüfsummen über mehrere Datenblöcke → fehlender Block lässt sich aus Prüfsumme + restlichen Blöcken rekonstruieren.
- **⚠️ Wichtig (S. 14):** **RAID ist KEIN Ersatz für Archivierung / Backup** (hilft nicht bei Mehrfach-Plattenausfall, Brand im Rechenzentrum oder versehentlichem `DROP TABLE`!).

| RAID-Level | Technik | Lesen / Schreiben | Nutzkapazität | Ausfallsicherheit & Besonderheit |
|---|---|---|---|---|
| **RAID 0** | **Striping** (Verteilung) | Lesen & Schreiben parallelisiert | **Summe aller Platten** | **Keine** Ausfallsicherheit! Kenngrößen: *Stripingbreite* (Anzahl Platten), *Stripinggranularität* (Blockgröße). |
| **RAID 1** | **Mirroring** (Spiegelung) | Lesen parallelisiert; **Schreiben synchron (nicht parallel!)** | **Kapazität 1 Platte** | Hohe Sicherheit; defekte Platte im Betrieb tauschbar (**Hot Swapping**). |
| **RAID 0+1** | Erst Striping (`x` Platten), dann `y`-fach gespiegelt (`x·y` Platten) | Parallelisiert + sicher | **`x`-fache Plattengröße** | ⚠️ **Ausfallrisiko DOPPELT so hoch wie bei RAID 1+0!** Fällt 1 Platte aus, ist der ganze obere Stripe defekt → fällt danach *irgendeine* untere Platte aus = Totalausfall! |
| **RAID 1+0** | Erst `x`-fach spiegeln, dann über `y` Spiegel-Gruppen stripen (`x·y` Platten) | Parallelisiert + sicher | **`y`-fache Plattengröße** | **Deutlich sicherer als RAID 0+1:** Fällt 1 Platte aus, droht Totalausfall nur, wenn *exakt* deren Partnerplatte im selben Spiegel ausfällt! |
| **RAID 4** | Block-Striping + **1 dedizierte Paritätsplatte** | Lesen parallel | `(n - 1)` Platten | Alle Paritätsinfos liegen auf *einer* Platte → Flaschenhals; fällt Paritätsplatte aus, sind Daten gefährdet. |
| **RAID 5** | Block-Striping + **verteilte Parität** über alle Platten | Lesen über alle Platten parallel | `(n - 1)` Platten | **Kombination aus Speed & Sicherheit:** Zu jedem Block liegt die Parität auf einer anderen Platte (1 Platte darf ausfallen). |
| **RAID 6** | Wie RAID 5, aber **2 Paritätsblöcke** pro Datenblock | Lesen parallel | `(n - 2)` Platten | **Höhere Widerstandsfähigkeit** (bis zu 2 Platten dürfen gleichzeitig ausfallen). |

---

### 4. Datenbankpuffer & Ersetzungsstrategien (S. 22–24)
- **Prinzip:** Das DBMS lädt häufig benötigte Blöcke von der langsamen Platte in den schnellen **Datenbankpuffer (Hauptspeicher/RAM)**.
- **Ablauf einer Datenänderung (S. 24):**
  1. **Einlagerung** des Blocks von der Platte in den Puffer.
  2. **Auslesen & Ändern** durch Benutzer (`B → B'`), Änderung wird zunächst im Puffer gehalten.
  3. **Auslagerung:** Ist der Puffer voll und wird ein neuer Block `E` benötigt, wird ein Block verdrängt; veränderte Blöcke (`B'`) müssen auf die Platte zurückgeschrieben werden!
- **4 Ersetzungsstrategien (Verdrängungsstrategien, S. 24):**
  - **LRU** (*Least/Last Recently Used*): Der am längsten nicht mehr genutzte Block wird verdrängt.
  - **FIFO** (*First In, First Out*): Der zuerst eingelagerte Block wird verdrängt.
  - **LIFO** (*Last In, First Out*): Der zuletzt eingelagerte Block wird verdrängt.
  - **LFU** (*Least Frequently Used*): Der am seltensten genutzte Block wird verdrängt.

---

### 5. Dateiorganisationsformen (S. 25–29)
| Organisationsform | Prinzip | Vorteile | Nachteile |
|---|---|---|---|
| **Pointer-Organisation (*Heap*)** | Datensätze liegen in Blöcken; Nachbarschaftsbeziehungen explizit über **Pointer** verknüpft (z. B. Mutter ↔ Kind). | Flexibel beim Einfügen, direkte Verweise. | Unsortiert; aufwendiges Verfolgen von Zeigerketten. |
| **Sequentielle Organisation** | Datensätze eines Satztyps physisch nach **einem Sortierkriterium** (z. B. PK) geordnet. | **Optimal** für sequentielles Lesen nach Sortierkriterium. | Max. **1** Sortierkriterium (sonst Redundanz); **Änderungen/Einfügen erzeugen hohen Reorganisationsaufwand** (Verkettung spart Reorg, verlangsamt aber Lesen!). |
| **Cluster-Organisation** | **Logisch zusammenhängende** Datensätze verschiedener Satztypen (z. B. `Abteilung 10` + ihre `Mitarbeiter`) werden **physikalisch zusammenhängend** gespeichert. | **Sehr schneller Zugriff** auf logisch zusammengehörige Daten (z. B. Joins!). | Clusterung nur bzgl. **eines** Kriteriums möglich; **schlechter Zugriff** auf *alle* Daten eines einzelnen Satztyps. |
| **Hash-Organisation (*Streuspeicherung*)** | Ablage in festen Behältern (**Buckets** `[0..n]`); Bucket-Adresse wird über **Hashfunktion `h: W → B`** berechnet (z. B. `h(W) = W mod 3`). | Direkter Zugriff ohne Durchsuchen. | Da `|W| > |B|` ist `h` **nicht injektiv** → **Synonyme / Kollisionen** (`h(W1) = h(W2)` landen im selben Bucket). Gefahr schlechter Verteilung bei falscher Funktion! |

---

### 6. Zugriffsorganisation, Indizes & B-/B\*-Bäume (S. 30–43)

#### a) Zugriffswünsche vs. Zugriffsarten (S. 31–33)
- **Zugriffswünsche:** *Lesen* (Menge: alles/Teilmenge/Datensatz; Sortierung; Verknüpfung) & *Ändern* (Einfügen, Ändern, Löschen).
- **Direktzugriff:**
  - **Sequentieller Zugriff (S. 32):** Speicherung in Entstehungsreihenfolge, neue Sätze ans Ende → Suche erfordert meist das Lesen aller Datensätze (*Full Table Scan*).
  - **Statisches Hashing (S. 33):** Nur möglich bei Hash-Dateiorganisation! `h(Suchwert)` liefert direkt den Bucket, innerhalb des Buckets z. B. sequentielle Suche. **Praxisregel:** *Tendenziell gute Streuung, wenn die **Anzahl der Buckets eine Primzahl** ist!*
- **Indirekter Zugriff:** **Verzeichnisse (Indizes)** und **Baum-Strukturen**.

#### b) Verzeichnis / Index – Klassifikation (S. 34–37)
- **Definition:** Ein Index ist ein Verzeichnis vom Typ **`(Wert, Adresse)`** (Suchbegriff → Verweis(e) auf Satz- bzw. Datenblock-Adressen).
- **3 Klassifikationsdimensionen:**
  1. **Eindeutigkeit (S. 35):**
     - **eindeutig (*unique*):** Jeder Indexeintrag gehört zu **genau 1** Datensatz (z. B. `Empno`).
     - **nicht eindeutig (*non-unique*):** Ein Eintrag kann auf **1 oder mehrere** Datensätze verweisen (z. B. `Name = 'Smith'`).
  2. **Stufen (S. 36):**
     - **einstufig:** Index verweist direkt auf den Datensatz.
     - **mehrstufig:** Kette von Indizes (z. B. `Job → Name → Datensatz`).
  3. **Dichte (S. 37):**
     - **dichter (*dense*) Index:** Pro Datensatz ein eigener Indexeintrag.
     - **nicht dichter (*non-dense*) Index:** Ein Indexeintrag gilt für eine ganze Menge von Datensätzen (Block, Seite).

#### c) Bäume & Traversierungsordnungen (S. 38)
- **Begriffe:** *Wurzel*, *innerer Knoten*, *Blatt*, *Vorgänger/Nachfolger*, *Höhe*, *Grad* (Anzahl Nachfolger; Binärbaum: Grad = 2), *degeneriert* vs. *vollständig ausgeglichen / balanciert*.
- **Suche:** Maximal **`Höhe + 1` Zugriffe**!
- **Die 3 Traversierungsordnungen (am Vorlesungsbaum S. 38):**
  - **Preorder (`W – L – R`):** `A - B - D - E - C - F - G - H - I`
  - **Inorder (`L – W – R`):** `D - B - E - A - C - G - F - I - H`
  - **Postorder (`L – R – W`):** `D - E - B - G - I - H - F - C - A`

#### d) B-Baum vs. B\*-Baum (S. 39–42)
- **Gemeinsame Eigenschaften (Ordnung / Parameter `n`, S. 40):**
  1. **Alle Blätter liegen auf demselben Niveau** (immer perfekt balanciert!).
  2. Die **Wurzel** ist entweder ein Blatt oder hat **mindestens 2 Nachfolger**.
  3. Jeder Knoten (außer Wurzel & Blätter) hat **mindestens `n + 1` Nachfolger**.
  4. Jeder Knoten hat **höchstens `2n + 1` Nachfolger**.
  5. Schlüssel im Knoten sind **aufsteigend sortiert**; jedes Blatt enthält `l` Paare mit **`n <= l <= 2n`**.
- **Der entscheidende Unterschied (S. 39–41):**
  - **B-Baum:** **Alle Knoten** (Wurzel, innere Knoten & Blätter) enthalten Paare **`(Schlüssel, Adresse)`**.
  - **B\*-Baum (in der Literatur oft auch B⁺-Baum genannt):** Wurzel und innere Knoten enthalten **nur Schlüssel** (Wegweiser → mehr Schlüssel passen in einen Block → geringere Baumhöhe!); **nur die Blätter** enthalten die Paare **`(Schlüssel, Adresse)`**.
  - **B\*-Baum mit verketteten Blättern (S. 41–42):** Die Blätter sind doppelt verkettet (`↔`) → extrem schnelle **Bereichsabfragen** (`BETWEEN`, `ORDER BY`), weil nach dem Auffinden des Startwerts im Blatt einfach sequentiell über die Blattkette weitergelesen wird!

#### e) Nutzung mehrstufiger / zusammengesetzter Indizes – Die Präfix-Regel (S. 43)
- **Grundregel:** *Indizes können **nur in der Reihenfolge der indizierten Attribute** (von links nach rechts) genutzt werden!*
- **Vorlesungsbeispiel:** Zusammengesetzter Index auf `(name, geburtsdatum)`:
  ```sql
  -- 1. Beide Attribute angesprochen -> Index OK ✓
  SELECT lieblingsfarbe FROM person WHERE name = 'Hans' AND geburtsdatum = to_date('1990-05-21', 'yyyy-mm-dd');

  -- 2. Erstes Attribut (Präfix) angesprochen -> Index OK ✓
  SELECT lieblingsfarbe FROM person WHERE name = 'Hans';

  -- 3. Nur zweites Attribut OHNE erstes -> Index NOK ✗ (Full Table Scan!)
  SELECT lieblingsfarbe FROM person WHERE geburtsdatum = to_date('1990-05-21', 'yyyy-mm-dd');
  ```

---

## ⚠️ Klausurfallen & typische Fehler
- **RAID 0+1 vs. RAID 1+0 verwechseln (S. 19):** Bei `RAID 0+1` (erst stripen, dann spiegeln) ist das Totalausfallrisiko nach einem Plattenausfall **doppelt so hoch** wie bei `RAID 1+0` (erst spiegeln, dann stripen)!
- **RAID = Backup? NEIN! (S. 14):** RAID schützt nur gegen Hardware-Plattenausfall (Verfügbarkeit), **niemals** gegen Brand, Malware oder logisches Löschen!
- **RAID 1 Schreiben:** Lesen ist parallelisierbar, **Schreiben erfolgt synchron auf alle Spiegelplatten → keine Parallelisierung!**
- **Index-Attributreihenfolge (S. 43):** Ein Index auf `(A, B)` hilft bei `WHERE A = ...` und `WHERE A = ... AND B = ...`, aber **NICHT** bei `WHERE B = ...` allein!
- **B-Baum vs. B\*-Baum (S. 39–40):** Im **B-Baum** stehen `(Schlüssel, Adresse)` in *allen* Knoten; im **B\*-Baum** stehen Adressen *nur in den Blättern* (und Schlüssel aus inneren Knoten wiederholen sich in den Blättern)!

## 🧠 Merkhilfen
- **Pre / In / Postorder:** Der Name sagt immer, **wann die Wurzel (`W`)** dran ist: **Pre** = *W-L-R* (Wurzel vorne), **In** = *L-W-R* (Wurzel in der Mitte), **Post** = *L-R-W* (Wurzel hinten).
- **Index-Telefonbuch-Analogie (Präfix-Regel):** Ein Telefonbuch ist nach `(Nachname, Vorname)` sortiert – du findest sofort alle `Müller` und `Müller, Hans`, aber nach `Vorname = 'Hans'` allein musst du das ganze Buch durchblättern!
- **Hashing-Primzahl:** Bucket-Anzahl = **Primzahl** → wenig Muster-Kollisionen bei `W mod B`!

## 📌 Begriffe auf einen Blick
| Begriff | Bedeutung |
|---|---|
| Zugriffszeit (HDD) | `Suchzeit (seek time)` + `Latenzzeit (rotation)` bis Beginn der Datenübertragung. |
| Tablespace | Logische Zusammenfassung von Datenbereichen einer DB, bestehend aus `1..n` Dateien/Blöcken. |
| Striping / Mirroring / Parität | Die 3 RAID-Grundtechniken: Blockverteilung / Plattenspiegelung / Prüfsummen zur Rekonstruktion. |
| Hot Swapping | Austausch defekter Festplatten im laufenden Betrieb (z. B. RAID 1/5). |
| Synonyme (Hashing) | Zwei verschiedene Werte `W1 ≠ W2` mit demselben Hashwert `h(W1) = h(W2)` (Kollision im selben Bucket). |
| Dense vs. Non-Dense Index | Dichter Index = 1 Eintrag pro Datensatz; nicht dichter Index = 1 Eintrag pro Datenblock/Seite. |
| B\*-Baum | Balancierter Suchbaum: innere Knoten nur Schlüssel, Blätter enthalten `(Schlüssel, Adresse)` und sind verkettet. |

## ✅ Selbsttest
**F1:** Welche drei Kenngrößen beschreiben den Zugriff auf eine HDD, wie berechnet sich die Zugriffszeit, und worin unterscheidet sich eine SSD?
**A:** Suchzeit (`12–14 ms`, Kopf auf Spur), Latenzzeit (`4–6 ms`, Rotation bis Block unter Kopf) und Transferrate (`2–500 MB/s`). Die Zugriffszeit ist `Suchzeit + Latenzzeit`. Eine SSD hat keine mechanischen Teile, erreicht Ø `0,1 ms` Direktzugriff, verschleißt aber bei vielen Schreiboperationen (NAND-Elemente) schneller.

**F2:** Warum ist das Risiko für einen Totalausfall bei `RAID 0+1` nach dem Ausfall einer Platte doppelt so hoch wie bei `RAID 1+0`?
**A:** Bei `RAID 0+1` (erst Striping, dann Spiegelung) macht der Ausfall einer Platte den gesamten oberen Stripe-Verbund unbrauchbar – fällt danach *irgendeine* der beiden unteren Platten aus, bricht das gesamte RAID zusammen (2 von 3 verbleibenden Platten). Bei `RAID 1+0` (erst Spiegelung, dann Striping) bricht das RAID nur zusammen, wenn *exakt* die Partnerplatte im selben Spiegel ausfällt (1 von 3 verbleibenden Platten).

**F3:** Warum ist RAID kein Ersatz für Backups, und was muss bei Datenbank-Backups zusätzlich gesichert werden?
**A:** RAID schützt nicht gegen Katastrophen wie Brand im Rechenzentrum, Mehrfach-Plattenausfall oder versehentliches Löschen von Daten. Bei Datenbanken müssen neben Vollsicherungen und inkrementellen Sicherungen unbedingt auch die **Log-Dateien** gesichert werden.

**F4:** Worin unterscheiden sich Cluster-Organisation und Hash-Organisation, und warum ist eine Hashfunktion nicht injektiv?
**A:** Cluster-Organisation speichert logisch zusammenhängende Datensätze verschiedener Satztypen (z. B. Abteilung + ihre Mitarbeiter) physisch zusammen. Hash-Organisation ordnet Sätze per Hashfunktion `h: W → B` festen Buckets zu. Da der Wertebereich `W` deutlich mächtiger ist als die feste Bucket-Anzahl `B` (`|W| > |B|`), können zwei verschiedene Werte im selben Bucket landen (Synonyme → nicht injektiv).

**F5:** Was ist der zentrale strukturelle Unterschied zwischen einem B-Baum und einem B\*-Baum?
**A:** Im **B-Baum** enthalten *alle* Knoten (Wurzel, innere Knoten und Blätter) Paare `(Schlüssel, Adresse)`. Im **B\*-Baum** enthalten Wurzel und innere Knoten nur reine Schlüssel als Wegweiser, während ausschließlich die (oft doppelt verketteten) Blätter die Paare `(Schlüssel, Adresse)` speichern.

**F6:** Gegeben ist ein mehrstufiger Index auf `(name, geburtsdatum)`. Welche der Abfragen `WHERE name = 'Hans'`, `WHERE name = 'Hans' AND geburtsdatum = ...` und `WHERE geburtsdatum = ...` kann den Index nutzen?
**A:** Die ersten beiden können den Index nutzen (`Index OK`), weil sie die Attribute in der indizierten Reihenfolge von links nach rechts ansprechen. Die dritte Abfrage (`WHERE geburtsdatum = ...` ohne `name`) kann den Index **nicht** nutzen (`Index NOK`).
