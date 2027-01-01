# Tipps für die SE-Prüfung (Prof. Metzner – WiSe 26/27)

*Quelle: `Tips_Prüfungsvorbereitung.pdf` (Moodle SWE-WI3, Abschnitt „Vorbereitung auf die Prüfung“)*

## 1. PERT-Diagramm
- **Richtung:** Immer **von oben nach unten** modellieren.
- **Seitenumbrüche:** In der Prüfung mit **Kreissymbol + Nummerierung** kennzeichnen (Kreis mit Nummer sowie abgehendem/eingehendem Pfeil).
- **Kritischer Pfad:** Mit anderer Farbe (**NICHT rot!**) markieren oder z. B. durch gestrichelte Linie.
- **Legende:** Falls eine Legende gegeben ist, muss diese **strikt eingehalten** werden.

## 2. Anwendungsfalldiagramm (Use-Case-Diagramm)
- **`<<include>>` (2 Fälle):**
  1. Aufruf von Unterprogrammen/Funktionen (z. B. *Game starten* ruft *Zähler initialisieren* und *HighScore laden* auf → unterschiedliche Aufgaben).
  2. Aufteilung gemeinsamer Verhaltensteile auf zwei oder mehr Use-Cases.
- **`<<extend>>` (Signalwörter in der Aufgabenstellung):** *optional, Option, auswählbar, erweitert, Erweiterung, Ausnahme*.
- **Spezialisierter Anwendungsfall (Generalisierung):** Detaillierung / Entweder-Oder (z. B. *Buch bezahlen* → entweder *bar bezahlen* oder *Kreditkarte bezahlen*).

## 3. Klassendiagramm
- **Methoden:** Stehen bei dem Objekt, das die Aktion ausführt (z. B. PacMan „bewegt“ sich → Methode in Klasse `PacMan`).
- **Attribute:** Stehen bei dem Objekt, dem die Eigenschaft gehört (z. B. PacMan ist „unsichtbar“ → Attribut in `PacMan`).
  - **Ausnahme (globale Attribute):** Soll ein Attribut global verwaltet werden (z. B. „Leben“ von PacMan in der Spielsteuerung), wird es in die globalere Steuerungsklasse ausgelagert.
- **Klausur-Übungstipp:** Vorgegebene Klassendiagramme in Sätzen verbal beschreiben üben (z. B. *„Ein Partygastgeber gibt genau eine Party; er hat 0 bis viele Gäste“*).

## 4. Aktivitätsdiagramm (AD)
- **Verzweigungen & Schleifen:** Bedingungen/Optionen immer in **eckigen Klammern** angeben (z. B. `[ja]`, `[nein]`).
- **Schleifenart im Kommentar:** Bei **allen** Schleifenarten muss die Schleifenart im Kommentar genannt werden (z. B. Notiz `while (Bedingung == true)` mit **gestrichelter Linie** an die Raute anbinden), weil sie sonst nicht eindeutig unterscheidbar sind.
- **Texte:** Niemals frei ins Diagramm schreiben, sondern immer in ein **Kommentarfeld (Notiz-Symbol)** mit gestrichelter Verbindungslinie!
- **Richtung & Seitenumbruch:** Von **oben nach unten** modellieren; Seitenumbruch per nummeriertem Kreis mit ein-/ausgehendem Kontrollflusspfeil.
- **Wohlgeformtheit (extrem wichtig!):**
  - Genau **EIN Start-** und **EIN Endesymbol** (nicht mehrere Endesymbole!).
  - **Keine `GoTo`s**, so wenig `break`/`continue` wie möglich.
  - **Verzweigung (`if/else`):** Raute am Anfang + **Merge-Raute** am Ende.
  - **Kopfgesteuerte Schleife (`while`):** Merge → Raute *(Schleifenart + Bedingung)* → Schleifenkörper.
  - **Endgesteuerte Schleife (`do-while`):** Merge → Schleifenkörper → Raute *(Schleifenart + Bedingung)*.

## 5. Zustandsdiagramm
- Wird immer genau für **EIN Objekt** entworfen!
- **Zustandsnamen:** Immer in **passiver Vergangenheitsform** (z. B. nicht *„anzeigen“*, sondern ***„angezeigt“***).
- **Transitionen (Pfeile):** Tragen **Methodenaufrufe mit Klammern** (z. B. `Methode()`).
