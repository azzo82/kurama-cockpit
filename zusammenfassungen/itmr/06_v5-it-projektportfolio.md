---
id: itmr-06-v5-portfolio
kurs: itmr
nr: 6
titel: V5 IT-Projektportfolio: Portfoliomanagement, Markowitz & Risikodiversifikation
quellen: ITMR_V5_Portfolio.pdf
seiten: 25
---

> **Kurz gesagt:** Ein Unternehmen hat fast immer mehr IT-Projektideen als verfügbares Budget – und einzelne Projekte stehen nicht isoliert im luftleeren Raum, sondern beeinflussen sich gegenseitig. Diese fünfte Vorlesung von Prof. Dr. Björn Häckel erklärt zuerst die **organisatorischen Grundlagen des IT-Projektportfoliomanagements** (Abgrenzung zu Projekt- und Programmmanagement, 3-stufiger Filterprozess, strategischer Fit) und überträgt anschließend die **Portfoliotheorie nach Harry Markowitz (1954)** auf IT-Investitionen: Über **Kovarianz**, **Korrelationskoeffizient ($k_{ij}$)** und den **Risikodiversifikationseffekt** lässt sich zeigen, warum ein isoliert schlechteres Projekt durch negative Korrelation das **Gesamtrisiko des Portfolios senken** und damit zur besseren Wahl werden kann.

## 🎯 Lernziele
- Begründen, warum Unternehmen Projekte nicht isoliert, sondern im **integrierten Projektportfolio** bewerten und steuern müssen (S. 2, 4–6, 25).
- **Projektmanagement**, **Programmmanagement** und **Portfoliomanagement** präzise nach Fokus, Perspektive, Zeitpunkt und Verantwortung abgrenzen (S. 7–9).
- Den **dreistufigen Filter- und Priorisierungsprozess** sowie die zentralen Bewertungsfaktoren für ein **strategiekonformes Projektportfolio** beschreiben (S. 10–11).
- Die **Analogie zwischen Wertpapierportfolio und IT-Projektportfolio** erläutern sowie die **Grenzen der Übertragbarkeit** auf Realinvestitionen (Nicht-Teilbarkeit, Schätzprobleme) benennen (S. 13, 20–21).
- **Korrelationskoeffizient $k_{ij}$**, **Kovarianz $\text{Cov}(Z_i, Z_j)$**, die **erwartete Portfoliorendite $\mu_P$** sowie die **Portfoliovarianz $\sigma_P^2$** (sowohl für teilbare Wertpapieranteile $x_1, x_2$ als auch für die Hinzunahme ganzer IT-Projekte zu einem bestehenden Investitionsprogramm) fehlerfrei berechnen (S. 14–19, 22–24).
- Den **Risikodiversifikationseffekt** erklären, **effiziente Portfolios** im $(\sigma,\mu)$-Diagramm identifizieren und die Bestimmung des **optimalen Portfolios** über den Berührungspunkt mit den **Indifferenzkurven** des Entscheiders herleiten (S. 18–19, 25).

## 📖 Kerninhalte

### 1. Warum IT-Projektportfoliomanagement? Herausforderungen & Nutzen (S. 4–6)
- **Ausgangsproblem (S. 4):** Unternehmen haben typischerweise deutlich **mehr Projektideen als verfügbares Budget** (*„… welche Projektideen sollen umgesetzt werden?“*).
- **Sieben typische Missstände in der Unternehmenspraxis (S. 5):**
  1. Entscheidungen auf Führungsebene müssen bewusst getroffen werden – oft fehlt jedoch eine objektive **Entscheidungsgrundlage**.
  2. Zu viele Projekte werden pauschal als **„Must-do“-Projekte** deklariert, sodass Rankings wirkungslos werden.
  3. Statt strategischer Ausrichtung setzen oft einflussreiche **Projektchampions** (Politik/Lobbying) ihre Projekte durch.
  4. Projekte werden initiiert, **wenn gerade Ressourcen frei sind** – statt dann, wenn das Geschäft sie tatsächlich benötigt.
  5. **Regulatorische Anforderungen** dominieren als Entscheidungskriterium, auch wenn dies strategisch nicht immer sinnvoll ist.
  6. Überzogene Projekte (Budget/Zeitplan) werden nicht abgebrochen, weil eine **solide Abbruch-Entscheidungsbasis** fehlt.
  7. **Langjährige Projekte** übernehmen schleichend reguläre **funktionale Linienaufgaben** und werden unverzichtbar – das widerspricht dem eigentlichen Projektzweck (Einmaligkeit & Befristung!).
- **Fünf zentrale Nutzenpotenziale des Projektportfoliomanagements (S. 6):**

  | Ziel / Nutzen | Konkreter Wirkmechanismus |
  |---|---|
  | **Weniger Redundanz & schlechte Investitionen vermeiden** | Identifizierung und Beseitigung von Doppelarbeit/Redundanz $\Rightarrow$ Vermeidung von Fehlinvestitionen. |
  | **Bessere Budgetplanung und -nutzung** | Systematische Planung und Steuerung des Budgets $\Rightarrow$ optimierte Budgetnutzung. |
  | **Bessere Abstimmung zwischen Business und IT** | Höhere Transparenz über Aktivitäten der IT-Abteilung $\Rightarrow$ Business und IT sprechen „dieselbe Sprache“. |
  | **Kostenersparnisse** | Einführung eines effektiven Controllings $\Rightarrow$ beträchtliche Kostenersparnisse möglich. |
  | **Strategischer Fit** | IT-Aktivitäten und IT-Systeme passen zur Unternehmensstrategie $\Rightarrow$ steigender strategischer Wertbeitrag der IT. |

---

### 2. Projekt-, Programm- und Portfoliomanagement im Vergleich (S. 7–9)
- **Hierarchie nach Ahlemann (2006) (S. 7):**
  ```
     [ Portfolio ]                    ▲ Verdichtung (Management-Sicht)
       ├── Programm A                 │
       │     ├── Projekt A            │
       │     └── Projekt B            │
       ├── Projekt C (direkt)         │
       └── Programm C                 │
             ├── Projekt D            │
             └── Projekt E            ▼ Detailgrad (operative Sicht)
  ```
- **Wesen eines Projektportfolios (S. 9):**
  - Ein **Projektportfolio** ist eine **Sammlung vergleichbarer Projekte** (z. B. IT-Projekte, F&E-Projekte, Auftragsabwicklungs-Projekte), die Abhängigkeiten oder Synergien aufweisen können und gemeinsam koordiniert werden. Mehrere Teilportfolios bilden zusammen das **Gesamtportfolio** (*Complete portfolio*).
  - Während das Management einzelner Projekte oder Programme mit dem Projektabschluss endet, ist das **Portfoliomanagement eine kontinuierliche, sich zyklisch wiederholende Aufgabe**.
- **Direkte Gegenüberstellung (S. 8 – absoluter Klausurklassiker!):**

  | Kriterium | Projektmanagement | Programmmanagement | Portfoliomanagement |
  |---|---|---|---|
  | **Fokus (Leitsatz)** | **„To do the project right“** | **„To fund the right projects“** | **„To do the right projects“** |
  | **Perspektive** | Individuelle Projektlebenszyklen; **operative** Entscheidungen; Sicherstellung der Projektzielerreichung | Multiprojektperspektive (kontinuierlich); Finanzplanung; Ressourcenbereitstellung für die Projekte gewährleisten | Multiprojektperspektive (zu bestimmten Zeitpunkten); **strategische** Entscheidungen; strategische Ausrichtung zur Profitmaximierung |
  | **Zeitpunkt / Zyklus** | Kontinuierlicher Prozess | 1-mal jährliche Planung, kontinuierliche Steuerung | **2–4-mal jährlich** |
  | **Verantwortung** | Projektmanager | Programmmanager | Portfoliomanager |

---

### 3. Auswahlprozess & Bewertungsfaktoren für ein strategiekonformes Portfolio (S. 10–11)
- **Dreistufiger Priorisierungs- und Filterprozess (S. 10):**
  1. **Eingang:** Projektportfolio, -ideen und -anträge.
  2. **Erster Filter:** *Auswahl passender Projekte* (grundsätzlicher Fit).
  3. **Zweiter Filter:** *Bewertung der Rahmenbedingungen* (Ressourcen, Machbarkeit, Restriktionen).
  4. **Dritter Filter:** *Priorisierung und Auswahl* (Wirtschaftlichkeit, Risiko, Ranking).
  5. **Ergebnis:** **Strategiekonformes Projektportfolio** – im *Projektüberblick* (Matrix aus **Strategischer Relevanz** auf der y-Achse und **Erwarteter Rendite** auf der x-Achse) liegen die ausgewählten Projekte im Quadranten **High / High** (oben rechts).
- **Bewertungstrichter & Einflussfaktoren auf Projektanträge (S. 11):**
  Auf dem Weg von der Projektidee (über *Durchführung* und laufende *Abbruchoption*) bis zum Zielbeitrag werden Projekte anhand von sechs Faktoren bewertet:
  1. **Rahmenbedingungen und Ressourcen**
  2. **Projektkontext** (z. B. Dauer, Kosten, Ertrag)
  3. **Abhängigkeiten** (zwischen Projekten und zu bestehenden Systemen)
  4. **Risiken**
  5. **Beitrag zu den Unternehmenszielen**
  6. **Beitrag zur IT-Strategie**

---

### 4. Portfoliotheorie nach Markowitz (1954) & Übertragung auf IT-Projekte (S. 12–21)

#### a) Entscheidungsproblem & Analogie (S. 12–13, 20)
- Ein **risikoaverser Entscheider** richtet sich nach dem **$(\mu, \sigma)$-Prinzip** (erwartete Rendite $\mu = E[R]$ bzw. erwarteter Cash-Flow-Barwert vs. Risiko $\sigma$).
- **Analogie zwischen Kapitalmarkt und Unternehmen (S. 13 & 20):**

  | Wertpapierportfolio (Finanzinvestition) | IT-Projektportfolio (Realinvestition) |
  |---|---|
  | Erwartete **Rendite** ($\mu$) | Erwarteter **Cash-Flow-Barwert** ($\mu_{C_0}$) |
  | **Risiko** ($\sigma$, Standardabweichung) | **Projektrisiko** ($\sigma$) |
  | Bestimmung **effizienter Wertpapierportfolios** | Bestimmung **effizienter Projektportfolios / Investitionsprogramme** |

#### b) Erwartete Portfoliorendite, Korrelation und Kovarianz (S. 14–17)
- Mischt man zwei Wertpapiere mit den Anteilen $x_1$ und $x_2$ (wobei $x_1 + x_2 = 1$, also $x_2 = 1 - x_1$), so ist die **erwartete Rendite** des Portfolios einfach der gewichtete Durchschnitt:
  $$\boxed{\mu_P = x_1 \cdot \mu_1 + x_2 \cdot \mu_2}$$
- **Zentrale Erkenntnis (S. 14):** Das **Risiko** des gemischten Portfolios ergibt sich **nicht** durch einfache gewichtete Addition der Einzelrisiken! Grund sind mögliche **lineare Abhängigkeiten** zwischen den Wertpapieren/Projekten.
- **Kovarianz $\text{Cov}(Z_i, Z_j)$ und Korrelationskoeffizient $k_{ij}$ (S. 15):**
  $$\text{Cov}(Z_i, Z_j) = E\big[(Z_i - E[Z_i]) \cdot (Z_j - E[Z_j])\big] = k(Z_i, Z_j) \cdot \sigma(Z_i) \cdot \sigma(Z_j)$$
  $$\boxed{k_{ij} = k(Z_i, Z_j) = \frac{\text{Cov}(Z_i, Z_j)}{\sigma(Z_i) \cdot \sigma(Z_j)} = \frac{E\big[(Z_i - E[Z_i]) \cdot (Z_j - E[Z_j])\big]}{\sigma(Z_i) \cdot \sigma(Z_j)}} \qquad \text{mit } -1 \le k_{ij} \le +1$$
  - Die **Kovarianz** misst die *Richtung* des Zusammenhangs (maßstabsabhängig); der normierte **Korrelationskoeffizient $k_{ij}$** misst **Stärke und Richtung** des linearen Zusammenhangs:
    - $k_{ij} = +1$: vollständig **positiv** korreliert (beide entwickeln sich exakt gleichläufig).
    - $0 < k_{ij} < 1$: **positiv** korreliert *(Vorlesungsbeispiel S. 16: Luftfahrtkonzerne Boeing & Airbus/EADS)*.
    - $k_{ij} = 0$: **unkorreliert** (kein linearer Zusammenhang).
    - $-1 < k_{ij} < 0$: **negativ** korreliert *(Vorlesungsbeispiel S. 17: Finanzdienstleister Goldman Sachs & Commerzbank ab 2009)*.
    - $k_{ij} = -1$: vollständig **negativ** korreliert (exakt gegenläufig – stärkster Risikoreduktionseffekt!).

#### c) Portfoliovarianz & Risikodiversifikationseffekt (S. 18)
- Die **Varianz $\sigma_P^2$** eines aus zwei Wertpapieren (Anteile $x_1, x_2$) gemischten Portfolios lautet:
  $$\boxed{\sigma_P^2 = x_1^2 \cdot \sigma_1^2 + x_2^2 \cdot \sigma_2^2 + 2 \cdot x_1 \cdot x_2 \cdot \sigma_1 \cdot \sigma_2 \cdot k_{12}}$$
  *(Die Standardabweichung ist anschließend $\sigma_P = \sqrt{\sigma_P^2}$.)*
- **Sonderfall ohne Teilbarkeit (Hinzunahme eines ganzen Projekts $P_i$ zu einem bestehenden Investitionsprogramm $IP(\text{alt})$, S. 23):**
  Hier werden beide Cash-Flows vollständig addiert (entspricht $x_1 = 1, x_2 = 1$):
  $$\mu_{C_0}^{IP(\text{neu})} = \mu_{C_0}^{IP(\text{alt})} + \mu_{C_0}^{P_i}$$
  $$\boxed{\sigma_{IP(\text{neu})}^2 = \sigma_{IP(\text{alt})}^2 + \sigma_{P_i}^2 + 2 \cdot k_{IP(\text{alt}), i} \cdot \sigma_{IP(\text{alt})} \cdot \sigma_{P_i}}$$
- **Risikodiversifikationseffekt (S. 18):**
  - Für jede Korrelation **$k_{12} < 1$** ist das Gesamtrisiko $\sigma_P$ **strikt geringer** als die einfache gewichtete Summe (Konvexkombination) der Einzelrisiken $x_1 \sigma_1 + x_2 \sigma_2$.
  - Nur bei **$k_{12} = +1$** entsteht **kein** Diversifikationseffekt: $\sigma_P^2 = (x_1 \sigma_1 + x_2 \sigma_2)^2 \Rightarrow \sigma_P = x_1 \sigma_1 + x_2 \sigma_2$ (Gerade im $(\sigma,\mu)$-Diagramm).
  - Am **stärksten** ist der Diversifikationseffekt bei **$k_{12} = -1$**: Hier gilt $\sigma_P = |x_1 \sigma_1 - x_2 \sigma_2|$, sodass sich das Risiko durch geeignete Mischung sogar auf **$\sigma_P = 0$** (völlig risikolos!) reduzieren lässt.

#### d) Effiziente Portfolios & Optimalbestimmung (S. 19, 25)
- Im $(\sigma, \mu)$-Diagramm bilden alle möglichen Mischungen $(x_1, x_2)$ bei $k_{12} < 1$ eine **nach links gewölbte Kurve** (Hyperbelast).
- **Effizienzdefinition (Pareto-Effizienz, S. 19):** Ein Portfolio ist **effizient**, wenn es kein anderes zulässiges Portfolio gibt, das entweder:
  - bei gleichem $\sigma$ ein höheres $\mu$, **oder**
  - bei gleichem $\mu$ ein niedrigeres $\sigma$, **oder**
  - gleichzeitig ein höheres $\mu$ und ein niedrigeres $\sigma$ aufweist.
- **Geometrische Regel:** Alle Portfolios auf dem **oberen, steigenden Abschnitt der Kurve** (ab dem *Minimum-Varianz-Portfolio*, dem ganz links liegenden Scheitelpunkt, nach rechts oben) sind **effizient**. Alle Punkte auf dem fallenden unteren Ast sind ineffizient (dominiert).
- **Bestimmung des individuellen Optimalportfolios (S. 25):** Die optimale Zusammensetzung findet man am **Tangential-/Schnittpunkt der Effizienzlinie mit der höchstmöglichen Indifferenzkurve** des Entscheiders (höchster Präferenzwert $\Phi(\mu, \sigma)$).

#### e) Einschränkungen bei der Übertragung auf IT-Projekte / Sachinvestitionen (S. 21)
1. **Keine beliebige Teilbarkeit:** Im Gegensatz zu Aktien kann man ein ERP- oder CRM-Projekt nicht „zu 38 %“ durchführen (binäre Ja/Nein-Entscheidung).
2. **Vielzahl weiterer Faktoren:** Strategischer Fit, Ressourcenengpässe, technologische/fachliche Projektabhängigkeiten, Regulatorik und Synergien müssen zusätzlich beachtet werden.
3. **Schwierige Schätzung von Varianzen und Kovarianzen:** Für Sachinvestitionen fehlen liquide Marktpreise und lange historische Zeitreihen; $\sigma_i^2$ und $k_{ij}$ sind weitaus schwerer abzuschätzen als bei Wertpapieren.
4. **Fazit (S. 21):** Trotz dieser Grenzen liefert die Portfoliotheorie entscheidende Impulse und ist für ein **integriertes Ertrags- und Risikomanagement unverzichtbar**.

---

## 🧮 Beispiele & Rechenwege

### 1. Beispiel A: Mischung zweier Wertpapiere nach Markowitz (S. 12, 14, 19)
**Gegeben:**
- Wertpapier 1: $\mu_1 = 0{,}07$, $\sigma_1 = 0{,}09$
- Wertpapier 2: $\mu_2 = 0{,}12$, $\sigma_2 = 0{,}08$
- Korrelationskoeffizient: $k_{12} = 0{,}5$

**Isolierte Entscheidung (ohne Mischung, S. 14):**
Wertpapier 2 dominiert Wertpapier 1 strikt ($\mu_2 = 0{,}12 > 0{,}07$ und $\sigma_2 = 0{,}08 < 0{,}09$). Bei einer Entweder-oder-Wahl wählt ein risikoaverser Entscheider immer Wertpapier 2.

**Gemischte Portfolios mit $x_2 = 1 - x_1$ (S. 19):**
- Exemplarische Berechnung für $x_1 = 0{,}1$, $x_2 = 0{,}9$:
  $$\mu_P = 0{,}1 \cdot 0{,}07 + 0{,}9 \cdot 0{,}12 = 0{,}007 + 0{,}108 = \mathbf{0{,}115}$$
  $$\sigma_P^2 = 0{,}1^2 \cdot 0{,}09^2 + 0{,}9^2 \cdot 0{,}08^2 + 2 \cdot 0{,}1 \cdot 0{,}9 \cdot 0{,}09 \cdot 0{,}08 \cdot 0{,}5$$
  $$\sigma_P^2 = 0{,}000081 + 0{,}005184 + 0{,}000648 = 0{,}005913 \implies \sigma_P = \sqrt{0{,}005913} \approx \mathbf{0{,}0769}$$

| $x_1$ | $x_2$ | $\mu_P = x_1\mu_1 + x_2\mu_2$ | $\sigma_P^2$ | $\sigma_P = \sqrt{\sigma_P^2}$ | Effizient? |
|---:|---:|---:|---:|---:|:---:|
| $0{,}0$ | $1{,}0$ | $0{,}120$ | $0{,}006400$ | $0{,}0800$ | ✅ Ja (max. $\mu$) |
| $0{,}1$ | $0{,}9$ | $0{,}115$ | $0{,}005913$ | $0{,}0769$ | ✅ Ja |
| $0{,}2$ | $0{,}8$ | $0{,}110$ | $0{,}005572$ | $0{,}0746$ | ✅ Ja |
| $0{,}3$ | $0{,}7$ | $0{,}105$ | $0{,}005377$ | $0{,}0733$ | ✅ Ja |
| $0{,}384^*$ | $0{,}616^*$ | $0{,}1008$ | $0{,}005326$ | **$0{,}0730$** | ✅ **MVP (min. $\sigma$)** |
| $0{,}4$ | $0{,}6$ | $0{,}100$ | $0{,}005328$ | $0{,}0730$ | ❌ Nein *(knapp unter MVP)* |
| $0{,}5$ | $0{,}5$ | $0{,}095$ | $0{,}005425$ | $0{,}0737$ | ❌ Nein |
| $0{,}8$ | $0{,}2$ | $0{,}080$ | $0{,}006592$ | $0{,}0812$ | ❌ Nein |
| $0{,}9$ | $0{,}1$ | $0{,}075$ | $0{,}007273$ | $0{,}0853$ | ❌ Nein |
| $1{,}0$ | $0{,}0$ | $0{,}070$ | $0{,}008100$ | $0{,}0900$ | ❌ Nein |

> **Aha-Effekt:** Obwohl Wertpapier 1 isoliert **schlechter** ist als Wertpapier 2, senkt eine Beimischung von z. B. $20\,\%$ Wertpapier 1 das Portfoliorisiko von $0{,}0800$ auf **$0{,}0746$**! Das *Minimum-Varianz-Portfolio (MVP)* liegt bei $x_1^* = \frac{\sigma_2^2 - \sigma_1\sigma_2 k_{12}}{\sigma_1^2 + \sigma_2^2 - 2\sigma_1\sigma_2 k_{12}} \approx 0{,}3836$ ($\sigma_{\min} \approx 0{,}0730$). Alle Mischungen mit $0 \le x_1 \le 0{,}3836$ liegen auf dem steigenden, **effizienten Ast**.

---

### 2. Beispiel B: Hinzunahme eines Projekts zu einem bestehenden Investitionsprogramm (S. 22–24)
**Gegeben (alle Werte in Mio. €):**

| Element | Erwarteter Cash-Flow-Barwert $\mu$ | Standardabweichung $\sigma$ | Korrelation zum $IP(\text{alt})$: $k_{IP(\text{alt}), i}$ |
|---|---:|---:|---:|
| **Bestehendes Investitionsprogramm $IP(\text{alt})$** | $20{,}0$ | $10{,}0$ | – |
| **Projekt 1 ($P_1$)** | $0{,}7$ | $0{,}9$ | **$-0{,}3$** *(negativ!)* |
| **Projekt 2 ($P_2$)** | $1{,}2$ | $0{,}8$ | **$+0{,}7$** *(stark positiv!)* |

**Schritt 1 – Isolierte Betrachtung (ohne bestehendes Portfolio):**
- Projekt 2 dominiert Projekt 1 ($\mu_{P2} = 1{,}2 > 0{,}7$ und $\sigma_{P2} = 0{,}8 < 0{,}9$) $\Rightarrow$ isoliert würde **Projekt 2** gewählt.

**Schritt 2 – Integrierte Portfoliobetrachtung (Aufnahme in $IP(\text{alt})$):**
- **Aufnahme von Projekt 1 ins Portfolio:**
  $$\mu_{C_0}^{IP(\text{neu})} = 20{,}0 + 0{,}7 = \mathbf{20{,}7\text{ Mio. €}}$$
  $$\sigma_{IP(\text{neu})}^2 = 10^2 + 0{,}9^2 + 2 \cdot (-0{,}3) \cdot 10 \cdot 0{,}9 = 100 + 0{,}81 - 5{,}40 = \mathbf{95{,}41}$$
  $$\sigma_{IP(\text{neu})} = \sqrt{95{,}41} \approx \mathbf{9{,}77\text{ Mio. €}} \quad (\text{Risiko SINKT unter } 10{,}0\text{ Mio. €!})$$
- **Aufnahme von Projekt 2 ins Portfolio:**
  $$\mu_{C_0}^{IP(\text{neu})} = 20{,}0 + 1{,}2 = \mathbf{21{,}2\text{ Mio. €}}$$
  $$\sigma_{IP(\text{neu})}^2 = 10^2 + 0{,}8^2 + 2 \cdot (+0{,}7) \cdot 10 \cdot 0{,}8 = 100 + 0{,}64 + 11{,}20 = \mathbf{111{,}84}$$
  $$\sigma_{IP(\text{neu})} = \sqrt{111{,}84} \approx \mathbf{10{,}58\text{ Mio. €}} \quad (\text{Risiko STEIGT deutlich!})$$

**Ergebnis & Interpretation (S. 23–24):**
- Durch die **negative Korrelation ($k = -0{,}3$)** wirkt Projekt 1 wie eine *Versicherung* für das bestehende Portfolio: Der erwartete Cash-Flow steigt um $+0{,}7\text{ Mio. €}$, **während das Gesamtrisiko sogar von $10{,}00$ auf $9{,}77\text{ Mio. €}$ sinkt**!
- Im $(\sigma,\mu)$-Diagramm dominiert $IP + P_1$ das alte Portfolio strikt (links oberhalb von $IP(\text{alt})$). Zwischen $IP + P_1$ und $IP + P_2$ herrscht nun **keine Dominanz mehr**: Abhängig vom individuellen Risikoaversionsparameter $\alpha$ (Präferenzfunktional $\Phi(\mu,\sigma)$) kann nun **Projekt 1 statt Projekt 2** die bessere Wahl sein!

---

## ⚠️ Klausurfallen & typische Fehler
1. **Gewichtungsfaktoren $x_1, x_2$ bei Realprojekten vs. Wertpapieren verwechseln:**
   - Bei einem **Wertpapierportfolio** teilst du ein Budget auf ($x_1 + x_2 = 1$): $\sigma_P^2 = x_1^2\sigma_1^2 + x_2^2\sigma_2^2 + 2 x_1 x_2 \sigma_1 \sigma_2 k_{12}$.
   - Bei der **Hinzunahme eines IT-Projekts** zu einem bestehenden Portfolio werden beide *vollständig* addiert ($x_1 = x_2 = 1$): $\sigma_{IP(\text{neu})}^2 = \sigma_{IP}^2 + \sigma_P^2 + 2 \sigma_{IP} \sigma_P k_{IP,P}$!
2. **Wurzelziehen vergessen (Varianz $\sigma_P^2$ vs. Standardabweichung $\sigma_P$):** Die Markowitz-Formel liefert zunächst die **Varianz $\sigma_P^2$**! Für das $(\sigma,\mu)$-Diagramm musst du zwingend die Wurzel $\sigma_P = \sqrt{\sigma_P^2}$ ziehen – für das Präferenzfunktional $\Phi(\mu,\sigma) = \mu - \frac{\alpha}{2}\sigma^2$ brauchst du dagegen direkt **$\sigma_P^2$**!
3. **Faktor $2$ oder Vorzeichen von $k_{12}$ im Mischterm vergessen:** Im Kovarianzterm $+ 2 x_1 x_2 \sigma_1 \sigma_2 k_{12}$ führt ein negatives $k_{12} < 0$ zu einem **Abzug** von der Varianz. Genau das erzeugt die starke Risikoreduktion.
4. **Leitsätze von Projekt-, Programm- und Portfoliomanagement vertauschen:**
   - Projekt = *do the project right* (wie?)
   - Programm = *fund the right projects* (Finanzierung & Ressourcen!)
   - Portfolio = *do the right projects* (welche strategisch?)
5. **Kovarianz vs. Korrelation verwechseln:** Wenn in der Aufgabe die **Kovarianz** $\text{Cov}(Z_1, Z_2)$ gegeben ist, darf sie **nicht nochmal** mit $\sigma_1 \cdot \sigma_2$ multipliziert werden, denn $\text{Cov}(Z_1, Z_2) = k_{12} \cdot \sigma_1 \cdot \sigma_2$!

## 🧠 Merkhilfen
- **Die drei „Right“-Sätze (S. 8):** *Das **PrO**jekt macht es **O**perativ richtig („do the project right“), das Pro**G**ramm gibt das **G**eld/Ressourcen („fund the right projects“), und das Port**F**olio wählt die **F**irmenstrategie-Projekte („do the right projects“).*
- **Binomische Formel für die Portfoliovarianz:** *Denk an $(a + b)^2 = a^2 + b^2 + 2ab$! Bei $k_{12} = +1$ steht dort exakt $(x_1\sigma_1 + x_2\sigma_2)^2$, bei $k_{12} = -1$ exakt $(x_1\sigma_1 - x_2\sigma_2)^2$. Der Korrelationskoeffizient $k_{12}$ ist einfach der Regler im $2ab$-Term!*
- **Effizienter Ast:** *Auf der Markowitz-Kurve ist immer nur die **obere, steigende Hälfte** (vom ganz linken Bauchpunkt/MVP nach rechts oben) effizient – unten drunter verschenkst du Rendite bei gleichem Risiko.*

## 📌 Begriffe auf einen Blick
| Begriff | Bedeutung |
|---|---|
| Projektportfolio | Sammlung vergleichbarer Projekte mit möglichen Abhängigkeiten/Synergien, die gemeinsam und zyklisch koordiniert werden. |
| Strategischer Fit | Übereinstimmung der IT-Projekte und -Systeme mit der übergeordneten Unternehmensstrategie. |
| Korrelationskoeffizient ($k_{ij}$) | Normiertes Maß ($-1 \le k_{ij} \le 1$) für Stärke und Richtung des linearen Zusammenhangs zweier Zufallsvariablen. |
| Kovarianz ($\text{Cov}(Z_i, Z_j)$) | Unnormiertes Maß für die gemeinsame Streuung zweier Zufallsvariablen: $\text{Cov}(Z_i, Z_j) = k_{ij} \cdot \sigma_i \cdot \sigma_j$. |
| Risikodiversifikationseffekt | Verringerung des Gesamtrisikos eines Portfolios unter die gewichtete Summe der Einzelrisiken für jede Korrelation $k_{ij} < 1$. |
| Effizientes Portfolio | Portfolio auf dem steigenden Abschnitt der $(\sigma,\mu)$-Kurve, das von keinem anderen Portfolio Pareto-dominiert wird. |
| Minimum-Varianz-Portfolio (MVP) | Dasjenige Portfolio mit der absolut kleinstmöglichen Standardabweichung $\sigma_{\min}$ (Scheitelpunkt ganz links auf der Markowitz-Kurve). |

## ✅ Selbsttest
**F1:** Nennen Sie die drei englischen Leitsätze (Fokus) sowie den jeweiligen Planungs-/Steuerungszyklus von Projekt-, Programm- und Portfoliomanagement.
**A:** Projektmanagement: *„To do the project right“* (kontinuierlicher Prozess); Programmmanagement: *„To fund the right projects“* (1-mal jährliche Planung, kontinuierliche Steuerung); Portfoliomanagement: *„To do the right projects“* (2–4-mal jährlich).

**F2:** Welche fünf typischen Unternehmensherausforderungen bzw. Nutzenpotenziale adressiert das Projektportfoliomanagement?
**A:** 1. Weniger Redundanz und Vermeidung schlechter Investitionen, 2. bessere Budgetplanung und -nutzung, 3. bessere Abstimmung zwischen Business und IT (Transparenz, gleiche Sprache), 4. Kostenersparnisse durch effektives Controlling, 5. strategischer Fit (höherer strategischer Beitrag der IT).

**F3:** Warum kann es im Portfoliokontext rational sein, ein IT-Projekt aufzunehmen, das bei isolierter Betrachtung sowohl einen geringeren erwarteten Cash-Flow-Barwert als auch ein höheres Einzelrisiko besitzt als ein Alternativprojekt?
**A:** Wegen des **Risikodiversifikationseffekts**: Ist das isoliert schwächere Projekt negativ (oder deutlich schwächer) mit dem bestehenden Investitionsprogramm korreliert ($k_{IP,P} < 0$), fällt der Kovarianzterm $2 \cdot k_{IP,P} \cdot \sigma_{IP} \cdot \sigma_P$ negativ aus. Dadurch kann das Gesamtrisiko des Portfolios sogar sinken, sodass ein hinreichend risikoaverser Entscheider dieses Projekt nach dem $(\mu,\sigma)$-Prinzip bevorzugt.

**F4:** Wie ist ein effizientes Portfolio im Markowitz-Modell definiert, und wie bestimmt man daraus das individuell optimale Portfolio eines Entscheiders?
**A:** Ein Portfolio ist effizient, wenn kein anderes Portfolio bei gleichem Risiko $\sigma$ ein höheres $\mu$, bei gleichem $\mu$ ein geringeres $\sigma$ oder gleichzeitig höheres $\mu$ und geringeres $\sigma$ bietet (alle Portfolios auf dem steigenden oberen Ast der Kurve ab dem MVP). Das individuell optimale Portfolio ergibt sich am Berührungspunkt (Tangentialpunkt) dieser Effizienzlinie mit der höchstmöglichen Indifferenzkurve des Entscheiders.

**F5:** Nennen Sie drei wesentliche Einschränkungen bei der Übertragung der kapitalmarktorientierten Portfoliotheorie nach Markowitz auf reale IT-Projektportfolios.
**A:** 1. IT-Projekte/Sachinvestitionen sind im Gegensatz zu Wertpapieren im Allgemeinen **nicht beliebig teilbar**; 2. es müssen eine **Vielzahl weiterer Faktoren** (z. B. Strategie, Ressourcen, Abhängigkeiten, Regulatorik) berücksichtigt werden; 3. die **Abschätzung von Varianzen und Kovarianzen** ist bei Sachinvestitionen mangels historischer Marktdaten weitaus schwieriger als bei Wertpapieren.
