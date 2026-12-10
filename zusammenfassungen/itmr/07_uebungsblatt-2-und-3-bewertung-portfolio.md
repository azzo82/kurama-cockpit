---
id: itmr-07-uebungsblatt-2-3
kurs: itmr
nr: 7
titel: Übungsblätter 2 & 3 (inkl. Musterlösung): Entscheidungsbäume, (μ,σ)-Regel & Portfoliotheorie
quellen: Übungsblatt_2_Studierende.pdf, Übungsblatt_3_Studierende.pdf
seiten: 8
---

> **Kurz gesagt:** Die offiziellen klausurnahen **Übungsblätter 2 und 3** von Prof. Dr. Björn Häckel zu den strategischen Modulen **Bewertung von IT-Projekten (V4)** und **IT-Projektportfolio (V5)** – hier komplett mit allen Zwischenschritten, exakten Rechenwegen, Plausibilitätschecks und Musterlösungen aufbereitet! Trainiert werden: zweistufige **Zustands- und Entscheidungsbäume** inkl. Sensitivitäts-/Break-even-Rechnungen (ÜB 2), **Entscheidung unter Risiko** mit $\mu$, $\sigma^2$, $\sigma$, **Pareto-Kriterium** und **$(\mu,\sigma)$-Präferenzfunktion** (ÜB 3, A1), **Markowitz-Wertpapierportfolios** inkl. Effizienzlinie (ÜB 3, A2) sowie die **Aufnahme eines IT-Projekts in ein bestehendes Portfolio** mit gesuchter kritischer Korrelation $k_{2PF}$ (ÜB 3, A3).

## 🎯 Lernziele
- Fehlende bedingte Wahrscheinlichkeiten und Pfadwahrscheinlichkeiten in einem **Zustandsbaum** rückwärts und vorwärts ergänzen (ÜB 2, A1a).
- Den **erwarteten Kapitalwert $E(C_0)$**, die **Verlustwahrscheinlichkeit $P(C_0 < 0)$** sowie **kritische Cash-Flow- und Wahrscheinlichkeitsschwellen** (*Break-even*) sicher berechnen (ÜB 2, A1b–d & A2a–c).
- Konkurrierende IT-Leistungspakete anhand von **Erwartungswert $\mu$**, **Varianz $\sigma^2$**, **Standardabweichung $\sigma$**, **Pareto-Kriterium** und der **$(\mu,\sigma)$-Bewertungsfunktion $\Phi(\mu,\sigma) = \mu - \frac{\alpha}{2}\sigma^2$** bewerten (ÜB 3, A1).
- Ein **Zwei-Wertpapier-Portfolio nach Markowitz** für verschiedene Gewichte $(x_1, x_2)$ durchrechnen, im **$(\sigma_P,\mu_P)$-Diagramm** darstellen und die **effizienten Portfolios** kennzeichnen (ÜB 3, A2).
- Die **Portfolio-Erweiterungsentscheidung** für reale IT-Projekte (CIO-Fallstudie LOSCH) inklusive Auflösung nach dem kritischen Korrelationskoeffizienten $k_{2PF}$ vollständig lösen (ÜB 3, A3).

## 📖 Kerninhalte

### Kompakte Formelsammlung für Übungsblatt 2 & 3

| Themenblock | Zentrale Formeln & Regeln |
|---|---|
| **Zustandsbaum & Kapitalwert (ÜB 2)** | Pfadwahrscheinlichkeit: $P(s_i \cap s_j) = P(s_i) \cdot P(s_j \mid s_i)$, Summe aller Endpfade $= 1$.<br>Pfad-Kapitalwert: $C_0 = -I_0 + \frac{Z_1}{1+i} + \frac{Z_2}{(1+i)^2}$.<br>Erwartungswert: $E(C_0) = \sum_k C_{0,k} \cdot P_k$. Vorteilhaft bei $E(C_0) > 0$. |
| **$(\mu, \sigma)$-Analyse & Pareto (ÜB 3, A1)** | $\mu = \sum_j x_j p_j$, $\quad \sigma^2 = \sum_j (x_j - \mu)^2 p_j$, $\quad \sigma = \sqrt{\sigma^2}$.<br>Präferenzfunktional: $\Phi(\mu, \sigma) = \mu - \frac{\alpha}{2}\sigma^2$ ($\alpha > 0$: risikoavers, $\alpha = 0$: risikoneutral, $\alpha < 0$: risikofreudig). |
| **Markowitz-Wertpapierportfolio (ÜB 3, A2)** | $x_1 + x_2 = 1$, $\quad \mu_P = x_1\mu_1 + x_2\mu_2$,<br>$\sigma_P^2 = x_1^2\sigma_1^2 + x_2^2\sigma_2^2 + 2 x_1 x_2 \sigma_1 \sigma_2 k_{12}$, $\quad \sigma_P = \sqrt{\sigma_P^2}$.<br>Minimum-Varianz-Portfolio (MVP): $x_1^* = \frac{\sigma_2^2 - \sigma_1\sigma_2 k_{12}}{\sigma_1^2 + \sigma_2^2 - 2\sigma_1\sigma_2 k_{12}}$. |
| **IT-Projekt zu bestehendem Portfolio (ÜB 3, A3)** | Keine Teilung ($x_1 = x_2 = 1$): $\mu_{PF,\text{neu}} = \mu_{PF} + \mu_i$,<br>$\sigma_{PF,\text{neu}}^2 = \sigma_{PF}^2 + \sigma_i^2 + 2 \cdot k_{i,PF} \cdot \sigma_{PF} \cdot \sigma_i$. |

---

## 🧮 Beispiele & Rechenwege (Vollständige Musterlösungen)

### Übungsblatt 2 – Aufgabe 1: Entscheidungsbaum (S. 2)

**Gegeben:** Anfangsinvestition $I_0 = 900\text{ GE}$ in $t=0$, Kalkulationszinssatz $i = 5\,\%$ ($1+i = 1{,}05$; $(1+i)^2 = 1{,}1025$). Im Baum sind gegeben: $p_1 = 0{,}3$, $P(s_1 \cap s_4) = 0{,}18$, $P(s_2 \cap s_5) = 0{,}56$.

#### a) Fehlende Wahrscheinlichkeiten des Zustandsbaums ergänzen
1. **Stufe $t=1$ (Summe der Äste am Knoten $s_0$ ist $1$):**
   $$p_2 = 1 - p_1 = 1 - 0{,}3 = \mathbf{0{,}7}$$
2. **Oberer Teilbaum ab $s_1$ ($p_1 = 0{,}3$):**
   - Über die Multiplikationsregel $P(s_1 \cap s_4) = p_1 \cdot p_4$:
     $$p_4 = \frac{P(s_1 \cap s_4)}{p_1} = \frac{0{,}18}{0{,}3} = \mathbf{0{,}6}$$
   - Komplement am Knoten $s_1$:
     $$p_3 = 1 - p_4 = 1 - 0{,}6 = \mathbf{0{,}4}$$
   - Fehlende Pfadwahrscheinlichkeit:
     $$P(s_1 \cap s_3) = p_1 \cdot p_3 = 0{,}3 \cdot 0{,}4 = \mathbf{0{,}12}$$
3. **Unterer Teilbaum ab $s_2$ ($p_2 = 0{,}7$):**
   - Über $P(s_2 \cap s_5) = p_2 \cdot p_5$:
     $$p_5 = \frac{P(s_2 \cap s_5)}{p_2} = \frac{0{,}56}{0{,}7} = \mathbf{0{,}8}$$
   - Komplement am Knoten $s_2$:
     $$p_6 = 1 - p_5 = 1 - 0{,}8 = \mathbf{0{,}2}$$
   - Fehlende Pfadwahrscheinlichkeit:
     $$P(s_2 \cap s_6) = p_2 \cdot p_6 = 0{,}7 \cdot 0{,}2 = \mathbf{0{,}14}$$
4. **Kontrollsumme der Endpfade:** $0{,}12 + 0{,}18 + 0{,}56 + 0{,}14 = \mathbf{1{,}00}$ ✅

**Ergänzte Tabellen:**
- **Einzahlungen in $t=1$:** $441{,}00\text{ GE}$ ($p_1 = \mathbf{0{,}3}$), $567{,}00\text{ GE}$ ($p_2 = \mathbf{0{,}7}$).
- **Einzahlungen in $t=2$ (bedingt & Pfadwahrscheinlichkeit):**

| Einzahlung $t=1$ | $441{,}00\text{ GE}$ | $441{,}00\text{ GE}$ | $567{,}00\text{ GE}$ | $567{,}00\text{ GE}$ |
|---|---:|---:|---:|---:|
| **Einzahlung $t=2$** | $396{,}90\text{ GE}$ | $727{,}65\text{ GE}$ | $330{,}75\text{ GE}$ | $793{,}80\text{ GE}$ |
| **Bedingte Wahrscheinlichkeit ($p_3 \dots p_6$)** | **$0{,}4$** | **$0{,}6$** | **$0{,}8$** | **$0{,}2$** |
| **Pfadwahrscheinlichkeit $P(s_i \cap s_j)$** | **$0{,}12$** | **$0{,}18$** | **$0{,}56$** | **$0{,}14$** |

#### b) Erwarteter Kapitalwert $E(C_0)$ & Investitionsentscheidung ($i = 5\,\%$)
Alle Einzahlungen gehen bei der Abzinsung mit $1{,}05$ bzw. $1{,}05^2 = 1{,}1025$ exakt auf ganze Zahlen auf:

| Pfad | $\frac{Z_1}{1{,}05}$ | $\frac{Z_2}{1{,}05^2}$ | Kapitalwert $C_0 = -900 + \frac{Z_1}{1{,}05} + \frac{Z_2}{1{,}1025}$ | Pfadwahrsch. $P$ | Beitrag $C_0 \cdot P$ |
|---|---:|---:|---:|---:|---:|
| **$s_1 \to s_3$** | $\frac{441{,}00}{1{,}05} = 420$ | $\frac{396{,}90}{1{,}1025} = 360$ | $-900 + 420 + 360 = \mathbf{-120\text{ GE}}$ | $0{,}12$ | $-14{,}40\text{ GE}$ |
| **$s_1 \to s_4$** | $420$ | $\frac{727{,}65}{1{,}1025} = 660$ | $-900 + 420 + 660 = \mathbf{+180\text{ GE}}$ | $0{,}18$ | $+32{,}40\text{ GE}$ |
| **$s_2 \to s_5$** | $\frac{567{,}00}{1{,}05} = 540$ | $\frac{330{,}75}{1{,}1025} = 300$ | $-900 + 540 + 300 = \mathbf{-60\text{ GE}}$ | $0{,}56$ | $-33{,}60\text{ GE}$ |
| **$s_2 \to s_6$** | $540$ | $\frac{793{,}80}{1{,}1025} = 720$ | $-900 + 540 + 720 = \mathbf{+360\text{ GE}}$ | $0{,}14$ | $+50{,}40\text{ GE}$ |
| **Summe** | | | | **$1{,}00$** | **$E(C_0) = +34{,}80\text{ GE}$** |

$$E(C_0) = (-120)\cdot 0{,}12 + 180\cdot 0{,}18 + (-60)\cdot 0{,}56 + 360\cdot 0{,}14 = \mathbf{+34{,}80\text{ GE}}$$

- **Entscheidung:** Da $E(C_0) = +34{,}80\text{ GE} > 0$, ist die Investition (auf Basis des Erwartungswerts / bei risikoneutralem Entscheider) **wirtschaftlich vorteilhaft und sollte durchgeführt werden**.

#### c) Wahrscheinlichkeit für einen negativen Kapitalwert
Einen negativen Kapitalwert ($C_0 < 0$) generieren die beiden Pfade $s_1 \to s_3$ ($C_0 = -120\text{ GE}$) und $s_2 \to s_5$ ($C_0 = -60\text{ GE}$):
$$P(C_0 < 0) = P(s_1 \cap s_3) + P(s_2 \cap s_5) = 0{,}12 + 0{,}56 = \mathbf{0{,}68 = 68\,\%}$$
*(Bemerkenswert: Trotz positivem $E(C_0)$ macht die Anlage in $68\,\%$ der Fälle einen Verlust!)*

#### d) Maximal zulässige Verringerung der Einzahlung $793{,}80\text{ GE}$ in $t=2$
Gesucht ist der maximale Rückgang $\Delta Z_2$ im Pfad $s_2 \to s_6$ (Pfadwahrscheinlichkeit $0{,}14$), sodass $E(C_0)_{\text{neu}} \ge 0$ bleibt:
$$E(C_0)_{\text{neu}} = 34{,}80 - 0{,}14 \cdot \frac{\Delta Z_2}{1{,}05^2} \ge 0$$
$$0{,}14 \cdot \frac{\Delta Z_2}{1{,}1025} \le 34{,}80 \iff \Delta Z_2 \le \frac{34{,}80 \cdot 1{,}1025}{0{,}14} = \frac{38{,}367}{0{,}14} = \mathbf{274{,}05\text{ GE}}$$
- **Antwort:** Die Einzahlung in $t=2$ darf um maximal **$274{,}05\text{ GE}$** niedriger ausfallen (also mindestens **$793{,}80 - 274{,}05 = 519{,}75\text{ GE}$** betragen), damit der erwartete Kapitalwert nicht negativ wird.

---

### Übungsblatt 2 – Aufgabe 2: Entscheidungsbaum und Erwartungswert – IT4You (S. 3)

**Gegeben:** StartUp *IT4You*, Entwicklungskosten in $t=0$: $I_0 = 3\text{ Mrd. €}$, Kalkulationszinssatz $i = 10\,\%$ ($1+i = 1{,}1$; $(1+i)^2 = 1{,}21$).

#### a) Skizze des Zustandsbaums
```
                                    [ t = 0: I_0 = -3 Mrd. € ]
                                                │
                       ┌────────────────────────┴────────────────────────┐
              p_1 = 0,45                                        p_2 = 0,55
         (planmäßiger Start)                               (nicht abgeschlossen)
                       ▼                                                 ▼
         [ t = 1: +2,3 Mrd. € ]                            [ t = 1: -1,5 Mrd. € ]
              ┌────────┴────────┐                               ┌────────┴────────┐
     p_3 = 0,75            p_4 = 0,25                  p_5 = 0,70            p_6 = 0,30
    (Vorsprung)         (kein Standard)              (First Mover)        (Konkurrenz schneller)
          ▼                     ▼                          ▼                     ▼
  [ t=2: +6,0 Mrd. € ]  [ t=2: -1,8 Mrd. € ]       [ t=2: +7,0 Mrd. € ]  [ t=2: +1,5 Mrd. € ]
    P = 0,3375            P = 0,1125                 P = 0,3850            P = 0,1650
```

#### b) Erwarteter Kapitalwert $E(C_0)$ & Entscheidung ($i = 10\,\%$)

| Pfad | $Z_1$ (Mrd. €) | $Z_2$ (Mrd. €) | Pfad-Kapitalwert $C_0 = -3 + \frac{Z_1}{1{,}1} + \frac{Z_2}{1{,}21}$ | Pfadwahrsch. $P$ | Beitrag $C_0 \cdot P$ |
|---|---:|---:|---:|---:|---:|
| **1 (Plan $\to$ Vorsprung)** | $+2{,}3$ | $+6{,}0$ | $-3 + 2{,}0909 + 4{,}9587 = \mathbf{+4{,}0496}$ | $0{,}45 \cdot 0{,}75 = 0{,}3375$ | $+1{,}3667$ |
| **2 (Plan $\to$ kein Std.)** | $+2{,}3$ | $-1{,}8$ | $-3 + 2{,}0909 - 1{,}4876 = \mathbf{-2{,}3967}$ | $0{,}45 \cdot 0{,}25 = 0{,}1125$ | $-0{,}2696$ |
| **3 (Verzug $\to$ First M.)** | $-1{,}5$ | $+7{,}0$ | $-3 - 1{,}3636 + 5{,}7851 = \mathbf{+1{,}4215}$ | $0{,}55 \cdot 0{,}70 = 0{,}3850$ | $+0{,}5473$ |
| **4 (Verzug $\to$ Konk.)** | $-1{,}5$ | $+1{,}5$ | $-3 - 1{,}3636 + 1{,}2397 = \mathbf{-3{,}1240}$ | $0{,}55 \cdot 0{,}30 = 0{,}1650$ | $-0{,}5155$ |
| **Summe** | | | | **$1{,}0000$** | **$E(C_0) = +1{,}1289$** |

$$E(C_0) = \frac{136{,}6}{121} \approx \mathbf{+1{,}1289\text{ Mrd. €}} \approx \mathbf{+1{,}13\text{ Mrd. €}}$$

- **Entscheidung:** Da $E(C_0) \approx +1{,}13\text{ Mrd. €} > 0$, sollte das Entwicklungsprojekt (nach dem Erwartungswertkriterium) **durchgeführt werden**.

#### c) Mindestwahrscheinlichkeit für den Cashflow von $7\text{ Mrd. €}$ in Periode 2
Sei $p_5$ die **bedingte Wahrscheinlichkeit**, dass im Verzögerungsast ($p_2 = 0{,}55$) der Cashflow von $7\text{ Mrd. €}$ eintritt (dann tritt der Gegenfall $+1{,}5\text{ Mrd. €}$ mit $1 - p_5$ ein). Der Beitrag des oberen Astes bleibt konstant bei $1{,}3667 - 0{,}2696 = +1{,}0971\text{ Mrd. €}$:

$$E(C_0) = 1{,}0971 + 0{,}55 \cdot \big( p_5 \cdot 1{,}4215 + (1 - p_5) \cdot (-3{,}1240) \big) > 0$$
$$1{,}0971 + 0{,}55 \cdot \big( -3{,}1240 + 4{,}5455 \cdot p_5 \big) > 0$$
$$1{,}0971 - 1{,}7182 + 2{,}5000 \cdot p_5 > 0 \iff 2{,}50 \cdot p_5 > 0{,}6211$$
$$p_5 > \frac{0{,}6211}{2{,}50} \approx \mathbf{0{,}2484 = 24{,}84\,\%}$$

- **Antwort:** Die bedingte Wahrscheinlichkeit $p_5$ (gegeben, dass die Entwicklung in $t=1$ noch nicht abgeschlossen ist) muss **mindestens über $24{,}84\,\%$** liegen, damit ein positiver erwarteter Kapitalwert realisiert wird.
- *(Zusatzangabe Pfadwahrscheinlichkeit ab $t=0$: Dies entspricht einer unbedingten Pfadwahrscheinlichkeit von $P(s_2 \cap s_5) = 0{,}55 \cdot 0{,}2484 \approx \mathbf{13{,}66\,\%}$.)*

---

### Übungsblatt 3 – Aufgabe 1: Entscheidung unter Unsicherheit – Mobile-App (S. 2)

**Gegeben:** Drei sich ausschließende Leistungspakete und drei Szenarien mit den Wahrscheinlichkeiten:
- Bester Fall: $p_1 = 0{,}30$
- Mittelmäßiger Fall: $p_2 = 0{,}40$
- Schlechtester Fall: $p_3 = 1 - 0{,}30 - 0{,}40 = \mathbf{0{,}30}$

#### a) & b) Erwartungswert $\mu$, Varianz $\sigma^2$, Standardabweichung $\sigma$ & Pareto-Prüfung

| Leistungspaket | Bester ($0{,}3$) | Mittel ($0{,}4$) | Schlecht ($0{,}3$) | Erwartungswert $\mu_i$ (Mio. €) | Varianz $\sigma_i^2 = \sum (x_{ij}-\mu_i)^2 p_j$ | Standardabw. $\sigma_i$ (Mio. €) |
|---|---:|---:|---:|---:|---:|---:|
| **LP 1 (Digitaler Schlüssel)** | $39{,}90$ | $6{,}02$ | $-7{,}90$ | **$12{,}008$** 🏆 | **$366{,}6301$** | **$19{,}15$** |
| **LP 2 (Komforteinstellung)** | $29{,}71$ | $11{,}19$ | $-14{,}70$ | **$8{,}979$** | **$299{,}0962$** | **$17{,}29$** |
| **LP 3 (Ladesteuerung)** | $32{,}20$ | $8{,}44$ | $-21{,}83$ | **$6{,}487$** | **$440{,}4289$** | **$20{,}99$** |

**Rechenwege im Detail:**
- **Erwartungswerte:**
  - $\mu_1 = 39{,}9 \cdot 0{,}3 + 6{,}02 \cdot 0{,}4 + (-7{,}9) \cdot 0{,}3 = 11{,}97 + 2{,}408 - 2{,}37 = \mathbf{12{,}008\text{ Mio. €}}$
  - $\mu_2 = 29{,}71 \cdot 0{,}3 + 11{,}19 \cdot 0{,}4 + (-14{,}7) \cdot 0{,}3 = 8{,}913 + 4{,}476 - 4{,}41 = \mathbf{8{,}979\text{ Mio. €}}$
  - $\mu_3 = 32{,}2 \cdot 0{,}3 + 8{,}44 \cdot 0{,}4 + (-21{,}83) \cdot 0{,}3 = 9{,}66 + 3{,}376 - 6{,}549 = \mathbf{6{,}487\text{ Mio. €}}$
- **Varianzen & Standardabweichungen:**
  - $\sigma_1^2 = (39{,}9 - 12{,}008)^2 \cdot 0{,}3 + (6{,}02 - 12{,}008)^2 \cdot 0{,}4 + (-7{,}9 - 12{,}008)^2 \cdot 0{,}3 = 233{,}3891 + 14{,}3425 + 118{,}8985 = \mathbf{366{,}6301} \Rightarrow \sigma_1 = \mathbf{19{,}15}$
  - $\sigma_2^2 = (29{,}71 - 8{,}979)^2 \cdot 0{,}3 + (11{,}19 - 8{,}979)^2 \cdot 0{,}4 + (-14{,}7 - 8{,}979)^2 \cdot 0{,}3 = 128{,}9323 + 1{,}9554 + 168{,}2085 = \mathbf{299{,}0962} \Rightarrow \sigma_2 = \mathbf{17{,}29}$
  - $\sigma_3^2 = (32{,}2 - 6{,}487)^2 \cdot 0{,}3 + (8{,}44 - 6{,}487)^2 \cdot 0{,}4 + (-21{,}83 - 6{,}487)^2 \cdot 0{,}3 = 198{,}3475 + 1{,}5257 + 240{,}5557 = \mathbf{440{,}4289} \Rightarrow \sigma_3 = \mathbf{20{,}99}$

- **Antwort zu a) (reiner Erwartungswert):** Entscheidung für **Leistungspaket 1** ($\mu_1 = 12{,}008\text{ Mio. €}$ am höchsten).
- **Antwort zu b) (Pareto-Kriterium, risikoavers):** **Leistungspaket 3 kann ausgeschlossen werden!** Es wird sowohl von **LP 1** ($\mu_1 = 12{,}008 > \mu_3 = 6{,}487$ bei geringerem Risiko $\sigma_1 = 19{,}15 < \sigma_3 = 20{,}99$) als auch von **LP 2** ($\mu_2 = 8{,}979 > \mu_3 = 6{,}487$ bei geringerem Risiko $\sigma_2 = 17{,}29 < \sigma_3 = 20{,}99$) strikt dominiert. **LP 1 und LP 2 sind Pareto-effizient** (höheres $\mu$ bei LP 1 gegen geringeres Risiko $\sigma$ bei LP 2).

#### c) Bewertung mit $\Phi(\mu, \sigma) = \mu - \frac{\alpha}{2}\sigma^2$ für $\alpha_1 = 0$ und $\alpha_2 = 0{,}05$

| Leistungspaket | **$\alpha_1 = 0$** (risikoneutral: $\Phi = \mu$) | **$\alpha_2 = 0{,}05$** (risikoavers: $\Phi = \mu - 0{,}025 \cdot \sigma^2$) |
|---|---:|---:|
| **LP 1** | **$12{,}008\text{ Mio. €}$** 🏆 | $12{,}008 - 0{,}025 \cdot 366{,}6301 = 12{,}008 - 9{,}1658 = \mathbf{2{,}8422\text{ Mio. €}}$ 🏆 |
| **LP 2** | $8{,}979\text{ Mio. €}$ | $8{,}979 - 0{,}025 \cdot 299{,}0962 = 8{,}979 - 7{,}4774 = \mathbf{1{,}5016\text{ Mio. €}}$ |
| **LP 3** | $6{,}487\text{ Mio. €}$ | $6{,}487 - 0{,}025 \cdot 440{,}4289 = 6{,}487 - 11{,}0107 = \mathbf{-4{,}5237\text{ Mio. €}}$ |

- **Entscheidung:** Sowohl bei $\alpha_1 = 0$ als auch bei $\alpha_2 = 0{,}05$ fällt die Wahl auf **Leistungspaket 1** (höchster Präferenzwert). *(Hinweis: Erst bei deutlich stärkerer Risikoaversion $\alpha > 0{,}0897$ würde LP 2 an LP 1 vorbeiziehen.)*
- **Bezeichnung und Bedeutung von $\alpha$:** $\alpha$ wird als **Risikoaversionsparameter** (bzw. *absolutes Risikoaversionsmaß* nach Arrow-Pratt) bezeichnet. Er drückt die **Risikoeinstellung** bzw. das Ausmaß der Risikoscheu des Entscheiders aus:
  - $\alpha > 0$: **risikoavers** (höhere Varianz mindert den Nutzen – je größer $\alpha$, desto stärker die Abneigung gegen Risiko),
  - $\alpha = 0$: **risikoneutral** (Risiko hat keinen Einfluss, nur $\mu$ zählt),
  - $\alpha < 0$: **risikofreudig** (Risiko wird positiv gewichtet).

---

### Übungsblatt 3 – Aufgabe 2: Portfoliotheorie am Kapitalmarkt (S. 3–4)

**Gegeben:** Bonus $500\text{ €}$, zwei Wertpapiere mit Korrelationskoeffizient $k_{12} = 0{,}2$:
- Wertpapier 1: $\mu_1 = 0{,}26$, $\sigma_1 = 0{,}18$
- Wertpapier 2: $\mu_2 = 0{,}16$, $\sigma_2 = 0{,}20$

#### a) Isolierte Entscheidung für ein Wertpapier (risikoavers)
Ein risikoaverser Entscheider wählt **Wertpapier 1**, da es Wertpapier 2 nach dem $(\mu, \sigma)$- bzw. Pareto-Kriterium **strikt dominiert**: Es bietet eine **höhere erwartete Rendite** ($\mu_1 = 0{,}26 > \mu_2 = 0{,}16$) bei gleichzeitig **geringerem Risiko** ($\sigma_1 = 0{,}18 < \sigma_2 = 0{,}20$).

#### b) Ergänzung der Portfoliotabelle ($k_{12} = 0{,}2$)
Verwendete Formeln: $\mu_P = 0{,}26 x_1 + 0{,}16 x_2$ mit $x_2 = 1 - x_1$ und $\sigma_P = \sqrt{x_1^2 \cdot 0{,}18^2 + x_2^2 \cdot 0{,}2^2 + 2 x_1 x_2 \cdot 0{,}18 \cdot 0{,}2 \cdot 0{,}2}$.

- **Kombination 1 ($x_1 = 0{,}25$, $x_2 = 0{,}75$):**
  $$\mu_P = 0{,}25 \cdot 0{,}26 + 0{,}75 \cdot 0{,}16 = 0{,}065 + 0{,}12 = \mathbf{0{,}185}$$
  $$\sigma_P^2 = 0{,}25^2 \cdot 0{,}0324 + 0{,}75^2 \cdot 0{,}04 + 2 \cdot 0{,}25 \cdot 0{,}75 \cdot 0{,}0072 = 0{,}002025 + 0{,}0225 + 0{,}0027 = 0{,}027225 \implies \sigma_P = \mathbf{0{,}1650}$$
- **Kombination 2 ($\mu_P = 0{,}26$, $\sigma_P = 0{,}18$):** Entspricht exakt Wertpapier 1 $\Rightarrow \mathbf{x_1 = 1}$, $\mathbf{x_2 = 0}$.
- **Kombination 3 ($\mu_P = 0{,}21$):**
  $$0{,}26 x_1 + 0{,}16(1 - x_1) = 0{,}21 \iff 0{,}10 x_1 = 0{,}05 \implies \mathbf{x_1 = 0{,}5}, \quad \mathbf{x_2 = 0{,}5}$$
  $$\sigma_P^2 = 0{,}25 \cdot 0{,}0324 + 0{,}25 \cdot 0{,}04 + 2 \cdot 0{,}25 \cdot 0{,}0072 = 0{,}0081 + 0{,}01 + 0{,}0036 = 0{,}0217 \implies \sigma_P = \sqrt{0{,}0217} \approx \mathbf{0{,}1473}$$
- **Kombination 4 ($\mu_P = 0{,}16$):** Entspricht exakt Wertpapier 2 $\Rightarrow \mathbf{x_1 = 0}$, $\mathbf{x_2 = 1}$, $\mathbf{\sigma_P = 0{,}20}$.
- **Kombination 5 ($x_1 = 0{,}75$, $\sigma_P = 0{,}1531$):**
  $$\mathbf{x_2 = 1 - 0{,}75 = 0{,}25}, \qquad \mu_P = 0{,}75 \cdot 0{,}26 + 0{,}25 \cdot 0{,}16 = 0{,}195 + 0{,}04 = \mathbf{0{,}235}$$

**Vollständige Ergebnistabelle:**

| Kombination | $x_1$ | $x_2$ | $\mu_P$ | $\sigma_P$ |
|---|---:|---:|---:|---:|
| **Kombination 1** | $0{,}25$ | $0{,}75$ | **$0{,}185$** | **$0{,}1650$** |
| **Kombination 2** | **$1{,}00$** | **$0{,}00$** | $0{,}260$ | $0{,}1800$ |
| **Kombination 3** | **$0{,}50$** | **$0{,}50$** | $0{,}210$ | **$0{,}1473$** |
| **Kombination 4** | **$0{,}00$** | **$1{,}00$** | $0{,}160$ | **$0{,}2000$** |
| **Kombination 5** | $0{,}75$ | **$0{,}25$** | **$0{,}235$** | $0{,}1531$ |

#### c) $\mu_P$-$\sigma_P$-Diagramm & Kennzeichnung der effizienten Portfolios
Trägt man die 5 Punkte ins $(\sigma_P, \mu_P)$-Diagramm ein und verbindet sie (von $x_1 = 0$ nach $x_1 = 1$), entsteht die typische nach links gewölbte Markowitz-Kurve:
```
  μ_P
 0,26 │                             ● K2 (0,1800 | 0,260)   ◄── EFFIZIENT (steigender Ast)
      │                        ★ K5 (0,1531 | 0,235)        ◄── EFFIZIENT
 0,22 │                     ◆ MVP (0,1465 | 0,2166)         ◄── Minimum-Varianz-Portfolio
 0,21 │                     ● K3 (0,1473 | 0,210)           (knapp unterhalb MVP)
      │                          ● K1 (0,1650 | 0,185)      ◄── ineffizient (fallender Ast)
 0,16 │                                  ● K4 (0,2000 | 0,160) ◄── ineffizient
      └────────────────────────────────────────────────────── σ_P
      0         0,05      0,10      0,15      0,20      0,25
```
- **Kennzeichnung der effizienten Portfolios:**
  - Auf der **kontinuierlichen Kurve** sind **alle Portfolios auf dem oberen, steigenden Abschnitt ab dem Minimum-Varianz-Portfolio (MVP) bis zu Kombination 2 ($x_1 = 1$)** effizient (also K5 und K2 sowie alle Mischungen mit $x_1 \in [0{,}5655;\ 1]$).
  - *Exakte MVP-Kontrolle:* $x_1^* = \frac{0{,}2^2 - 0{,}18 \cdot 0{,}2 \cdot 0{,}2}{0{,}18^2 + 0{,}2^2 - 2 \cdot 0{,}18 \cdot 0{,}2 \cdot 0{,}2} = \frac{0{,}0328}{0{,}0580} \approx 0{,}5655$ ($\sigma_{\text{MVP}} \approx 0{,}1465$, $\mu_{\text{MVP}} \approx 0{,}2166$).
  - *Hinweis zu Kombination 3:* Betrachtet man in der Klausur-Skizze **nur die 5 diskreten Tabellenpunkte**, erscheint K3 ($0{,}1473 \mid 0{,}210$) als linkester Punkt (nicht von den anderen 4 Punkten dominiert). Auf der kontinuierlichen Kurve liegt K3 aber ganz knapp **unterhalb** des MVP – markiere in der Zeichnung den **oberen Ast ab dem Scheitelpunkt bis K2** deutlich farbig als **effiziente Portfolios**!

---

### Übungsblatt 3 – Aufgabe 3: Portfoliotheorie in IT-Projekten – LOSCH (S. 5)

**Gegeben:**
- Bestehendes IT-Portfolio ($PF$): $\mu_{PF} = 400.000\text{ €}$, $\sigma_{PF} = 10.000\text{ €}$.
- Risikoaversionsparameter: $\alpha = 0{,}0001 \implies \frac{\alpha}{2} = 0{,}00005$.
- Präferenzfunktion: $\Phi(\mu, \sigma) = \mu - \frac{\alpha}{2}\sigma^2 = \mu - 0{,}00005 \cdot \sigma^2$.
- Budget reicht für **maximal ein zusätzliches Projekt** (oder keines):
  - **SarKo ($1$):** $\mu_1 = 75.000\text{ €}$, $\sigma_1 = 7.500\text{ €}$, $k_{1PF} = 0{,}1$
  - **PERLA ($2$):** $\mu_2 = 100.000\text{ €}$, $\sigma_2 = 20.000\text{ €}$, $k_{2PF} = ?$
  - **RoLA ($3$):** $\mu_3 = -20.000\text{ €}$, $\sigma_3 = 1.000\text{ €}$, $k_{3PF} = 0$

**Schritt 1 – Bewertung aller bekannten Portfolio-Alternativen:**
*(Formel für Hinzunahme eines Projekts: $\mu_{\text{neu}} = \mu_{PF} + \mu_i$ und $\sigma_{\text{neu}}^2 = \sigma_{PF}^2 + \sigma_i^2 + 2 k_{iPF} \sigma_{PF} \sigma_i$.)*

1. **Bestehendes Portfolio allein (Status Quo, ohne neues Projekt):**
   - $\mu_{PF} = 400.000\text{ €}$, $\sigma_{PF}^2 = 10.000^2 = 100.000.000$
   - $\Phi(PF) = 400.000 - 0{,}00005 \cdot 100.000.000 = 400.000 - 5.000 = \mathbf{395.000\text{ €}}$

2. **Portfolio + SarKo:**
   - $\mu_{PF+1} = 400.000 + 75.000 = 475.000\text{ €}$
   - $\sigma_{PF+1}^2 = 10.000^2 + 7.500^2 + 2 \cdot 0{,}1 \cdot 10.000 \cdot 7.500 = 100.000.000 + 56.250.000 + 15.000.000 = 171.250.000$
   - $\Phi(PF+\text{SarKo}) = 475.000 - 0{,}00005 \cdot 171.250.000 = 475.000 - 8.562{,}50 = \mathbf{466.437{,}50\text{ €}}$

3. **Portfolio + RoLA:**
   - $\mu_{PF+3} = 400.000 + (-20.000) = 380.000\text{ €}$
   - $\sigma_{PF+3}^2 = 10.000^2 + 1.000^2 + 2 \cdot 0 \cdot 10.000 \cdot 1.000 = 101.000.000$
   - $\Phi(PF+\text{RoLA}) = 380.000 - 0{,}00005 \cdot 101.000.000 = 380.000 - 5.050 = \mathbf{374.950\text{ €}}$ *(schlechter als Status Quo!)*

**Schritt 2 – Präferenzwert von Portfolio + PERLA in Abhängigkeit von $k_{2PF}$:**
- $\mu_{PF+2} = 400.000 + 100.000 = 500.000\text{ €}$
- $\sigma_{PF+2}^2 = 10.000^2 + 20.000^2 + 2 \cdot k_{2PF} \cdot 10.000 \cdot 20.000 = 500.000.000 + 400.000.000 \cdot k_{2PF}$
- Einsetzen in $\Phi(\mu, \sigma)$:
  $$\Phi(PF+\text{PERLA}) = 500.000 - 0{,}00005 \cdot (500.000.000 + 400.000.000 \cdot k_{2PF})$$
  $$\Phi(PF+\text{PERLA}) = 500.000 - 25.000 - 20.000 \cdot k_{2PF} = \mathbf{475.000 - 20.000 \cdot k_{2PF}}$$

**Schritt 3 – Vergleich mit der besten Alternative (SarKo) & Auflösung nach $k_{2PF}$:**
Damit wir uns für **PERLA** entscheiden, muss der Präferenzwert größer sein als der der besten Konkurrenzalternative (**SarKo** mit $466.437{,}50\text{ €}$, was auch den Status Quo von $395.000\text{ €}$ klar übertrifft):
$$\Phi(PF+\text{PERLA}) > \Phi(PF+\text{SarKo})$$
$$475.000 - 20.000 \cdot k_{2PF} > 466.437{,}50$$
$$8.562{,}50 > 20.000 \cdot k_{2PF}$$
$$k_{2PF} < \frac{8.562{,}50}{20.000} = \mathbf{0{,}428125} \approx \mathbf{0{,}43}$$

- **Endergebnis:** Unter Beachtung des Definitionsbereichs von Korrelationskoeffizienten ($-1 \le k_{2PF} \le 1$) entscheidet sich der CIO genau dann für **PERLA**, wenn
  $$\boxed{-1 \le k_{2PF} < 0{,}428125 \quad (\text{gerundet } k_{2PF} < 0{,}43)}$$
  gilt. *(Bei $k_{2PF} = 0{,}428125$ besteht Indifferenz zwischen PERLA und SarKo; bei $k_{2PF} > 0{,}428125$ wird SarKo gewählt.)*

---

## ⚠️ Klausurfallen & typische Fehler
1. **Bedingte Wahrscheinlichkeit vs. Pfadwahrscheinlichkeit im Zustandsbaum (ÜB 2, A1 & A2):**
   - Am einzelnen Verzweigungsknoten addieren sich die **bedingten** Astwahrscheinlichkeiten zu $1$ ($p_3 + p_4 = 1$).
   - Für den Erwartungswert $E(C_0)$ brauchst du dagegen die **Pfadwahrscheinlichkeiten** $P(s_i \cap s_j) = p_i \cdot p_j$!
2. **Einheiten-Falle bei $\Phi = \mu - \frac{\alpha}{2}\sigma^2$ (ÜB 3, A1 vs. A3):**
   - In **ÜB 3, A1** sind alle Werte in **Mio. €** angegeben ($\alpha = 0{,}05$ passt zu Mio. €!).
   - In **ÜB 3, A3** sind alle Werte in **Euro (€)** angegeben ($\alpha = 0{,}0001$ passt zu €!). **Niemals** einfach auf T€ umrechnen, ohne $\alpha$ entsprechend anzupassen (bei Umrechnung in T€ müsste $\alpha$ mit $1000$ multipliziert werden, weil $\sigma^2$ sich um $10^6$ skaliert!).
3. **Verwechslung von $\sigma$ und $\sigma^2$ in $\Phi(\mu,\sigma)$:** In $\Phi(\mu,\sigma) = \mu - \frac{\alpha}{2}\sigma^2$ steht die **Varianz $\sigma^2$**! In ÜB 3, A3 also direkt $171.250.000$ einsetzen, nicht $\sqrt{171.250.000} = 13.086{,}25$!
4. **Status Quo (Nullalternative) vergessen (ÜB 3, A3):** Auch wenn RoLA hier direkt rausfällt, gehört der Check gegen das bestehende Portfolio ohne Zusatzprojekt ($\Phi(PF) = 395.000\text{ €}$) sauber dazu – sonst könnte man versehentlich ein Projekt auswählen, das schlechter ist als gar kein Projekt!
5. **Untergrenze $-1$ bei Korrelationskoeffizienten (ÜB 3, A3):** Immer das Intervall $-1 \le k_{2PF} < 0{,}428125$ angeben, da ein Korrelationskoeffizient niemals kleiner als $-1$ sein kann.

## 🧠 Merkhilfen
- **Zustandsbaum-Kontrollcheck:** *Am Ende müssen alle Pfadwahrscheinlichkeiten exakt $1{,}00$ ergeben. Stimmt die Summe nicht, hast du irgendwo bedingte und Pfadwahrscheinlichkeit verwechselt!*
- **Break-even im Baum (ÜB 2, A1d):** *Willst du einen Cashflow $Z_2$ verändern, wirkt er auf $E(C_0)$ genau um den Faktor $\frac{\text{Pfadwahrscheinlichkeit}}{(1+i)^2}$. Umgekehrt teilst du den Puffer $E(C_0)$ einfach durch diesen Faktor!*
- **Einheitencheck bei $\Phi = \mu - \frac{\alpha}{2}\sigma^2$:** *Rechne immer exakt in der Währungseinheit, in der die Tabelle gegeben ist – dann stimmt auch die Dimension von $\alpha$!*

## 📌 Begriffe auf einen Blick
| Begriff | Bedeutung |
|---|---|
| Pfadwahrscheinlichkeit | Verbundwahrscheinlichkeit $P(s_i \cap s_j) = P(s_i) \cdot P(s_j \mid s_i)$ eines kompletten Szenariopfads bis zum Endknoten. |
| Erwarteter Kapitalwert ($E(C_0)$) | Mit den Pfadwahrscheinlichkeiten gewichtete Summe aller Szenario-Kapitalwerte; Kriterium für Risikoneutralität ($E(C_0) > 0$). |
| Verlustwahrscheinlichkeit | Summe der Pfadwahrscheinlichkeiten aller disjunkten Szenarien mit negativem Kapitalwert ($C_0 < 0$). |
| Pareto-Dominanz (risikoavers) | Alternative A dominiert B, wenn $\mu_A \ge \mu_B$ und $\sigma_A \le \sigma_B$ (mit mindestens einer strikten Ungleichung). |
| Risikoaversionsparameter ($\alpha$) | Maß für die Stärke der Risikoscheu in $\Phi(\mu,\sigma) = \mu - \frac{\alpha}{2}\sigma^2$ ($\alpha > 0$: avers, $\alpha = 0$: neutral, $\alpha < 0$: freudig). |
| Kritische Korrelation ($k_{\text{krit}}$) | Schwellenwert des Korrelationskoeffizienten, bei dem zwei Portfolio-Erweiterungen denselben Präferenzwert $\Phi$ liefern. |

## ✅ Selbsttest
**F1:** In Übungsblatt 2, Aufgabe 1 hat die Investition einen positiven erwarteten Kapitalwert von $E(C_0) = +34{,}80\text{ GE}$. Warum könnte ein risikoaverser Entscheider sie dennoch ablehnen?
**A:** Weil die Verlustwahrscheinlichkeit bei $P(C_0 < 0) = 0{,}12 + 0{,}56 = 68\,\%$ liegt – in mehr als zwei Dritteln der Fälle entsteht also ein negativer Kapitalwert ($-120\text{ GE}$ oder $-60\text{ GE}$). Ein stark risikoaverser Entscheider gewichtet dieses Verlustrisiko höher als den moderat positiven Erwartungswert.

**F2:** In Übungsblatt 3, Aufgabe 1 hat Leistungspaket 3 im besten Fall einen höheren Kapitalwert ($32{,}2\text{ Mio. €}$) als Leistungspaket 2 ($29{,}71\text{ Mio. €}$). Warum wird Leistungspaket 3 dennoch nach dem Pareto-Kriterium ausgeschlossen?
**A:** Weil das Pareto-Kriterium im $(\mu, \sigma)$-Raum nicht einzelne Best-Case-Werte, sondern Erwartungswert $\mu$ und Risiko $\sigma$ vergleicht. Durch den starken Einbruch im schlechtesten Fall ($-21{,}83\text{ Mio. €}$) hat LP 3 sowohl einen geringeren Erwartungswert ($\mu_3 = 6{,}487 < \mu_2 = 8{,}979$) als auch eine höhere Standardabweichung ($\sigma_3 = 20{,}99 > \sigma_2 = 17{,}29$) und wird von LP 2 (und LP 1) strikt dominiert.

**F3:** Warum wird in Übungsblatt 3, Aufgabe 2 mit $x_1$ und $x_2$ ($x_1 + x_2 = 1$) gerechnet, während in Aufgabe 3 (LOSCH) keine Anteile $x_1, x_2$ in der Varianzformel auftauchen?
**A:** In Aufgabe 2 wird ein fixes Budget ($500\text{ €}$) anteilig auf zwei beliebig teilbare **Wertpapiere** aufgeteilt ($\mu_P = x_1\mu_1 + x_2\mu_2$). In Aufgabe 3 wird hingegen ein ganzes, unteilbares **IT-Projekt** zusätzlich zum bestehenden Portfolio umgesetzt, sodass sich die absoluten Euro-Cashflows addieren ($X_{PF,\text{neu}} = X_{PF} + X_i$, entspricht $x_1 = x_2 = 1$).

**F4:** Wie verändert sich die Entscheidung für PERLA in Übungsblatt 3, Aufgabe 3, wenn die Korrelation zum bestehenden Portfolio $k_{2PF} = +0{,}6$ beträgt?
**A:** Bei $k_{2PF} = +0{,}6$ liegt die Korrelation oberhalb der Schwelle $0{,}428125$: $\Phi(PF + \text{PERLA}) = 475.000 - 20.000 \cdot 0{,}6 = 463.000\text{ €} < \Phi(PF + \text{SarKo}) = 466.437{,}50\text{ €}$. Der CIO entscheidet sich dann für **SarKo** statt PERLA.
