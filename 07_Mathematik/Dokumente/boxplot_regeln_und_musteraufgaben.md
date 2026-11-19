# Boxplots: Konstruktionsregeln & Musteraufgaben

Ein Boxplot (Kastengrafik) fasst eine Datenreihe anhand der **Fünf-Punkte-Zusammenfassung** zusammen und macht Lage, Streuung, Schiefe sowie Ausreißer auf einen Blick sichtbar.

---

## 1. Konstruktionsregeln (1,5-IQR-Regel nach Tukey)

```mermaid
flowchart TD
    A["Schritt 1: Daten aufsteigend sortieren"] --> B["Schritt 2: Median (Q2), Q1 und Q3 bestimmen"]
    B --> C["Schritt 3: Interquartilsabstand berechnen (IQR = Q3 - Q1)"]
    C --> D["Schritt 4: Zaungrenzen bestimmen (Gu = Q1 - 1,5 * IQR und Go = Q3 + 1,5 * IQR)"]
    D --> E{"Liegen Messwerte außerhalb von Gu oder Go?"}
    E -- "Ja" --> F["Diese Werte einzeln als Ausreißer (*) einzeichnen"]
    E -- "Nein" --> G["Whisker enden direkt bei Minimum und Maximum"]
    F --> H["Whisker enden beim kleinsten bzw. größten Wert INNERHALB von Gu und Go"]
```

### Schritt-für-Schritt-Anleitung

1. **Daten sortieren:** Alle $n$ Messwerte der Größe nach ordnen ($x_1 \le x_2 \le \dots \le x_n$).
2. **Die Box (mittlere $50\,\%$ der Daten) bestimmen:**
   * **Median ($Q_2$):** Der Wert genau in der Mitte der sortierten Liste. Bei einer ungeraden Anzahl $n$ ist es der mittlere Wert; bei einer geraden Anzahl $n$ ist es der Mittelwert der beiden mittleren Werte.
   * **Unteres Quartil ($Q_1$):** Der Median der unteren Datenhälfte ($25\,\%$-Grenze).
   * **Oberes Quartil ($Q_3$):** Der Median der oberen Datenhälfte ($75\,\%$-Grenze).
3. **Interquartilsabstand ($IQR$) berechnen:**
   $$IQR = Q_3 - Q_1$$
   Der $IQR$ gibt die Breite der Box an und umfasst die mittleren $50\,\%$ aller Werte.
4. **Ausreißer-Grenzen (Zäune) prüfen:**
   * **Untere Grenze:** $G_u = Q_1 - 1{,}5 \cdot IQR$
   * **Obere Grenze:** $G_o = Q_3 + 1{,}5 \cdot IQR$
   * Alle Messwerte mit $x < G_u$ oder $x > G_o$ gelten als **Ausreißer** und werden einzeln als Punkt oder Sternchen markiert.
5. **Whisker (Antennen) einzeichnen:**
   * **Wichtig:** Die Whisker enden **nicht** bei den berechneten Grenzen $G_u$ und $G_o$, sondern beim **kleinsten bzw. größten tatsächlichen Datenwert**, der noch *innerhalb* dieser Grenzen liegt ($G_u \le x \le G_o$).

---

## 2. Musteraufgabe 1: Einzelner Boxplot & Ausreißer-Prüfung

### Aufgabenstellung

Elf Schülerinnen und Schüler haben gezählt, wie viele Push-Nachrichten sie gestern auf ihrem Smartphone erhalten haben ($n = 11$):

$$14,\; 20,\; 8,\; 16,\; 35,\; 12,\; 22,\; 14,\; 18,\; 15,\; 20$$

1. Bestimme Minimum, unteres Quartil ($Q_1$), Median ($Q_2$), oberes Quartil ($Q_3$) und Maximum.
2. Berechne den Interquartilsabstand ($IQR$) und prüfe rechnerisch, ob Ausreißer vorliegen.
3. Zeichne den zugehörigen Boxplot auf einer Zahlengeraden von $5$ bis $40$.

---

### Musterlösung zu Aufgabe 1

**1. Daten aufsteigend sortieren ($n = 11$):**

$$8,\; 12,\; \mathbf{14},\; 14,\; 15,\; \mathbf{16},\; 18,\; 20,\; \mathbf{20},\; 22,\; 35$$

* **Minimum:** $8$
* **Unteres Quartil ($Q_1$):** Median der unteren 5 Werte $(8, 12, \mathbf{14}, 14, 15) \Rightarrow Q_1 = 14$
* **Median ($Q_2$):** 6. Wert der Gesamtliste $\Rightarrow Q_2 = 16$
* **Oberes Quartil ($Q_3$):** Median der oberen 5 Werte $(18, 20, \mathbf{20}, 22, 35) \Rightarrow Q_3 = 20$
* **Maximum:** $35$

**2. Interquartilsabstand und Ausreißer-Prüfung:**

* $IQR = Q_3 - Q_1 = 20 - 14 = 6$
* Maximaler Whisker-Abstand: $1{,}5 \cdot IQR = 1{,}5 \cdot 6 = 9$
* **Untere Grenze:** $G_u = 14 - 9 = 5$  
  Da der kleinste Wert $8$ größer oder gleich $5$ ist ($8 \ge 5$), gibt es keinen unteren Ausreißer. Der untere Whisker endet beim Minimum **$8$**.
* **Obere Grenze:** $G_o = 20 + 9 = 29$  
  Der Wert **$35$** liegt oberhalb der Grenze ($35 > 29$) und ist somit ein **Ausreißer**. Der nächstkleinere Wert innerhalb der Grenze ist **$22$** ($22 \le 29$) – dort endet der obere Whisker.

**3. Grafische Darstellung (Boxplot):**

<svg viewBox="0 0 700 185" width="100%" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <rect x="2" y="2" width="696" height="181" rx="8" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5" />
  <text x="24" y="28" font-size="14" font-weight="bold" fill="#0f172a">Push-Nachrichten pro Tag (n = 11)</text>
  <!-- Hilfslinie obere Zaungrenze Go = 29 -->
  <line x1="482" y1="45" x2="482" y2="128" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,4" />
  <text x="482" y="42" font-size="11" fill="#dc2626" text-anchor="middle">Zaun Go = 29</text>
  <!-- Whisker links (8 bis 14) -->
  <line x1="104" y1="85" x2="212" y2="85" stroke="#1e293b" stroke-width="2" />
  <line x1="104" y1="71" x2="104" y2="99" stroke="#1e293b" stroke-width="2" />
  <!-- Box (Q1=14 bis Q3=20) -->
  <rect x="212" y="61" width="108" height="48" fill="#dbeafe" stroke="#2563eb" stroke-width="2" />
  <!-- Median (16) -->
  <line x1="248" y1="61" x2="248" y2="109" stroke="#1d4ed8" stroke-width="3" />
  <!-- Whisker rechts (20 bis 22) -->
  <line x1="320" y1="85" x2="356" y2="85" stroke="#1e293b" stroke-width="2" />
  <line x1="356" y1="71" x2="356" y2="99" stroke="#1e293b" stroke-width="2" />
  <!-- Ausreißer (35) -->
  <circle cx="590" cy="85" r="5" fill="#ef4444" stroke="#991b1b" stroke-width="1.5" />
  <!-- Kennwert-Beschriftungen -->
  <text x="104" y="55" font-size="11" fill="#334155" text-anchor="middle">Min: 8</text>
  <text x="212" y="55" font-size="11" fill="#1e40af" text-anchor="middle">Q1: 14</text>
  <text x="248" y="123" font-size="11" font-weight="bold" fill="#1d4ed8" text-anchor="middle">Med: 16</text>
  <text x="320" y="55" font-size="11" fill="#1e40af" text-anchor="middle">Q3: 20</text>
  <text x="356" y="123" font-size="11" fill="#334155" text-anchor="middle">22</text>
  <text x="590" y="73" font-size="11" font-weight="bold" fill="#dc2626" text-anchor="middle">Ausreißer: 35</text>
  <!-- Zahlengerade (5 bis 40, Schrittweite 5 => 90px) -->
  <line x1="50" y1="142" x2="680" y2="142" stroke="#475569" stroke-width="1.5" />
  <g font-size="12" fill="#334155" text-anchor="middle">
    <line x1="50" y1="137" x2="50" y2="147" stroke="#475569" /><text x="50" y="164">5</text>
    <line x1="140" y1="137" x2="140" y2="147" stroke="#475569" /><text x="140" y="164">10</text>
    <line x1="230" y1="137" x2="230" y2="147" stroke="#475569" /><text x="230" y="164">15</text>
    <line x1="320" y1="137" x2="320" y2="147" stroke="#475569" /><text x="320" y="164">20</text>
    <line x1="410" y1="137" x2="410" y2="147" stroke="#475569" /><text x="410" y="164">25</text>
    <line x1="500" y1="137" x2="500" y2="147" stroke="#475569" /><text x="500" y="164">30</text>
    <line x1="590" y1="137" x2="590" y2="147" stroke="#475569" /><text x="590" y="164">35</text>
    <line x1="680" y1="137" x2="680" y2="147" stroke="#475569" /><text x="680" y="164">40</text>
  </g>
</svg>

---

## 3. Musteraufgabe 2: Vergleich zweier Boxplots (Gerades $n$)

### Aufgabenstellung

Ein IT-Team misst die Ladezeit einer Schul-App (in Millisekunden) bei jeweils $n = 10$ Testläufen **vor** und **nach** einem Server-Update:

* **Vor dem Update ($A$):** $140,\; 110,\; 180,\; 125,\; 260,\; 130,\; 155,\; 115,\; 165,\; 135$
* **Nach dem Update ($B$):** $95,\; 120,\; 85,\; 110,\; 100,\; 130,\; 90,\; 105,\; 115,\; 105$

1. Bestimme für beide Messreihen die Fünf-Punkte-Zusammenfassung, berechne den $IQR$ und prüfe auf Ausreißer. *(Hinweis: Da $n = 10$ gerade ist, ergibt sich der Median aus dem Mittelwert des 5. und 6. Wertes.)*
2. Zeichne beide Boxplots übereinander über einer gemeinsamen Zahlengeraden (von $80$ bis $270$).
3. **Auswertung:** Formuliere in zwei bis drei Sätzen, welche Verbesserungen das Server-Update gebracht hat. Gehe dabei auf den Median, die Streuung ($IQR$) und Ausreißer ein.
4. **Transferfrage (Data Science):** Warum beschreibt der Median die typische Ladezeit in Messreihe $A$ deutlich besser als das arithmetische Mittel ($\bar{x}_A = 151{,}5\text{ ms}$)?

---

### Musterlösung zu Aufgabe 2

**1. Kennwerte und Ausreißer-Prüfung:**

* **Messreihe $A$ (Vor dem Update, $n = 10$):**
  $$110,\; 115,\; \mathbf{125},\; 130,\; \underline{135,\; 140},\; 155,\; \mathbf{165},\; 180,\; 260$$
  * **Minimum:** $110$
  * **Unteres Quartil ($Q_1$):** Median der unteren 5 Werte $(110, 115, \mathbf{125}, 130, 135) \Rightarrow Q_1 = 125$
  * **Median ($Q_2$):** Mittelwert aus 5. und 6. Wert $\Rightarrow Q_2 = \frac{135 + 140}{2} = 137{,}5$
  * **Oberes Quartil ($Q_3$):** Median der oberen 5 Werte $(140, 155, \mathbf{165}, 180, 260) \Rightarrow Q_3 = 165$
  * **Maximum:** $260$
  * **Interquartilsabstand:** $IQR_A = 165 - 125 = 40$
  * **Ausreißer-Check:** $1{,}5 \cdot IQR_A = 60$
    * $G_u = 125 - 60 = 65$ (Minimum $110 \ge 65 \Rightarrow$ kein unterer Ausreißer; Whisker bei **$110$**).
    * $G_o = 165 + 60 = 225$ (Maximum $260 > 225 \Rightarrow$ **$260$ ist ein Ausreißer**; oberer Whisker endet bei **$180$**).

* **Messreihe $B$ (Nach dem Update, $n = 10$):**
  $$85,\; 90,\; \mathbf{95},\; 100,\; \underline{105,\; 105},\; 110,\; \mathbf{115},\; 120,\; 130$$
  * **Minimum:** $85$
  * **Unteres Quartil ($Q_1$):** Median der unteren 5 Werte $(85, 90, \mathbf{95}, 100, 105) \Rightarrow Q_1 = 95$
  * **Median ($Q_2$):** Mittelwert aus 5. und 6. Wert $\Rightarrow Q_2 = \frac{105 + 105}{2} = 105$
  * **Oberes Quartil ($Q_3$):** Median der oberen 5 Werte $(105, 110, \mathbf{115}, 120, 130) \Rightarrow Q_3 = 115$
  * **Maximum:** $130$
  * **Interquartilsabstand:** $IQR_B = 115 - 95 = 20$
  * **Ausreißer-Check:** $1{,}5 \cdot IQR_B = 30$
    * $G_u = 95 - 30 = 65$ ($85 \ge 65 \Rightarrow$ Whisker bei **$85$**).
    * $G_o = 115 + 30 = 145$ ($130 \le 145 \Rightarrow$ keine Ausreißer; Whisker bei **$130$**).

**2. Vergleichende Darstellung:**

<svg viewBox="0 0 700 265" width="100%" xmlns="http://www.w3.org/2000/svg" font-family="sans-serif">
  <rect x="2" y="2" width="696" height="261" rx="8" fill="#ffffff" stroke="#cbd5e1" stroke-width="1.5" />
  <text x="24" y="28" font-size="14" font-weight="bold" fill="#0f172a">App-Ladezeiten vor und nach dem Server-Update (in ms)</text>
  <!-- Reihe A: Vor Update (y-Mitte = 82) -->
  <text x="16" y="86" font-size="12" font-weight="bold" fill="#1e293b">Vor Update</text>
  <!-- Zaun Go = 225 (x = 525) -->
  <line x1="525" y1="48" x2="525" y2="115" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,4" />
  <text x="525" y="44" font-size="10" fill="#dc2626" text-anchor="middle">Go = 225</text>
  <!-- Whisker links (110 -> x=180 bis 125 -> x=225) -->
  <line x1="180" y1="82" x2="225" y2="82" stroke="#1e293b" stroke-width="2" />
  <line x1="180" y1="70" x2="180" y2="94" stroke="#1e293b" stroke-width="2" />
  <!-- Box A (125 -> x=225 bis 165 -> x=345) -->
  <rect x="225" y="62" width="120" height="40" fill="#fee2e2" stroke="#dc2626" stroke-width="2" />
  <!-- Median A (137,5 -> x=262.5) -->
  <line x1="262.5" y1="62" x2="262.5" y2="102" stroke="#991b1b" stroke-width="3" />
  <!-- Whisker rechts (165 -> x=345 bis 180 -> x=390) -->
  <line x1="345" y1="82" x2="390" y2="82" stroke="#1e293b" stroke-width="2" />
  <line x1="390" y1="70" x2="390" y2="94" stroke="#1e293b" stroke-width="2" />
  <!-- Ausreißer A (260 -> x=630) -->
  <circle cx="630" cy="82" r="5" fill="#ef4444" stroke="#991b1b" stroke-width="1.5" />
  <!-- Labels A -->
  <text x="180" y="57" font-size="10" fill="#334155" text-anchor="middle">110</text>
  <text x="225" y="57" font-size="10" fill="#991b1b" text-anchor="middle">125</text>
  <text x="262.5" y="115" font-size="10" font-weight="bold" fill="#991b1b" text-anchor="middle">137,5</text>
  <text x="345" y="57" font-size="10" fill="#991b1b" text-anchor="middle">165</text>
  <text x="390" y="57" font-size="10" fill="#334155" text-anchor="middle">180</text>
  <text x="630" y="70" font-size="10" font-weight="bold" fill="#dc2626" text-anchor="middle">260 (*)</text>
  <!-- Reihe B: Nach Update (y-Mitte = 165) -->
  <text x="16" y="169" font-size="12" font-weight="bold" fill="#1e293b">Nach Update</text>
  <!-- Whisker links (85 -> x=105 bis 95 -> x=135) -->
  <line x1="105" y1="165" x2="135" y2="165" stroke="#1e293b" stroke-width="2" />
  <line x1="105" y1="153" x2="105" y2="177" stroke="#1e293b" stroke-width="2" />
  <!-- Box B (95 -> x=135 bis 115 -> x=195) -->
  <rect x="135" y="145" width="60" height="40" fill="#dcfce7" stroke="#16a34a" stroke-width="2" />
  <!-- Median B (105 -> x=165) -->
  <line x1="165" y1="145" x2="165" y2="185" stroke="#15803d" stroke-width="3" />
  <!-- Whisker rechts (115 -> x=195 bis 130 -> x=240) -->
  <line x1="195" y1="165" x2="240" y2="165" stroke="#1e293b" stroke-width="2" />
  <line x1="240" y1="153" x2="240" y2="177" stroke="#1e293b" stroke-width="2" />
  <!-- Labels B -->
  <text x="105" y="140" font-size="10" fill="#334155" text-anchor="middle">85</text>
  <text x="135" y="140" font-size="10" fill="#15803d" text-anchor="middle">95</text>
  <text x="165" y="198" font-size="10" font-weight="bold" fill="#15803d" text-anchor="middle">105</text>
  <text x="195" y="140" font-size="10" fill="#15803d" text-anchor="middle">115</text>
  <text x="240" y="140" font-size="10" fill="#334155" text-anchor="middle">130</text>
  <!-- Gemeinsame Zahlengerade (80 -> x=90 bis 270 -> x=660; 3px pro Einheit) -->
  <line x1="90" y1="220" x2="660" y2="220" stroke="#475569" stroke-width="1.5" />
  <g font-size="11" fill="#334155" text-anchor="middle">
    <line x1="90" y1="215" x2="90" y2="225" stroke="#475569" /><text x="90" y="242">80</text>
    <line x1="150" y1="215" x2="150" y2="225" stroke="#475569" /><text x="150" y="242">100</text>
    <line x1="210" y1="215" x2="210" y2="225" stroke="#475569" /><text x="210" y="242">120</text>
    <line x1="270" y1="215" x2="270" y2="225" stroke="#475569" /><text x="270" y="242">140</text>
    <line x1="330" y1="215" x2="330" y2="225" stroke="#475569" /><text x="330" y="242">160</text>
    <line x1="390" y1="215" x2="390" y2="225" stroke="#475569" /><text x="390" y="242">180</text>
    <line x1="450" y1="215" x2="450" y2="225" stroke="#475569" /><text x="450" y="242">200</text>
    <line x1="510" y1="215" x2="510" y2="225" stroke="#475569" /><text x="510" y="242">220</text>
    <line x1="570" y1="215" x2="570" y2="225" stroke="#475569" /><text x="570" y="242">240</text>
    <line x1="630" y1="215" x2="630" y2="225" stroke="#475569" /><text x="630" y="242">260</text>
  </g>
</svg>

**3. Auswertung des Vergleichs:**

* **Schnellere Ladezeit:** Der Median ist durch das Update von $137{,}5\text{ ms}$ auf $105\text{ ms}$ gesunken (die App lädt im Schnitt über $32\text{ ms}$ schneller). Selbst die langsamsten $25\,\%$ nach dem Update ($115\text{ ms}$ bis $130\text{ ms}$) sind fast durchgehend schneller als der Median vor dem Update.
* **Zuverlässigere Reaktionszeit:** Der Interquartilsabstand ($IQR$) hat sich von $40\text{ ms}$ auf $20\text{ ms}$ halbiert – die Ladezeiten schwanken deutlich weniger.
* **Keine Ausreißer:** Extremwerte wie die $260\text{ ms}$ vor dem Update treten nicht mehr auf.

**4. Antwort auf die Transferfrage:**
Der einzelne Ausreißer ($260\text{ ms}$) zieht das arithmetische Mittel in Messreihe $A$ künstlich auf $151{,}5\text{ ms}$ nach oben, obwohl $70\,\%$ aller Messwerte unterhalb von $155\text{ ms}$ liegen. Der Median ($137{,}5\text{ ms}$) und der $IQR$ sind **robust gegenüber Ausreißern** (genau darauf basiert im Machine Learning auch der *RobustScaler*).