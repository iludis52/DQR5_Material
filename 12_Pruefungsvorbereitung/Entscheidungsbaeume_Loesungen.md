# Lösungen: Entscheidungsbäume, Gini-Index, Bagging & Boosting

**Prüfungsvorbereitung — Gepr. Berufsspezialist/in für KI und ML (IHK)**

---

## Teil A — Gini-Index

### A1 — Reinheit der Wurzel

Verteilung: 6× `ja`, 4× `nein`.

$$G = 1 - \left(\tfrac{6}{10}\right)^2 - \left(\tfrac{4}{10}\right)^2 = 1 - 0{,}36 - 0{,}16 = \mathbf{0{,}48}$$

### A2 — Welcher Split ist besser?

**Split nach Einkommen:**

- *hoch* (5 Kunden): 4 ja / 1 nein → $G = 1 - 0{,}8^2 - 0{,}2^2 = 0{,}32$
- *niedrig* (5 Kunden): 2 ja / 3 nein → $G = 1 - 0{,}4^2 - 0{,}6^2 = 0{,}48$
- Gewichtet: $\tfrac{5}{10}\cdot 0{,}32 + \tfrac{5}{10}\cdot 0{,}48 = \mathbf{0{,}40}$

**Split nach Sicherheit:**

- *ja* (4 Kunden): 4 ja / 0 nein → $G = 1 - 1^2 - 0^2 = 0$
- *nein* (6 Kunden): 2 ja / 4 nein → $G = 1 - \left(\tfrac{2}{6}\right)^2 - \left(\tfrac{4}{6}\right)^2 = 1 - 0{,}111 - 0{,}444 = 0{,}444$
- Gewichtet: $\tfrac{4}{10}\cdot 0 + \tfrac{6}{10}\cdot 0{,}444 = \mathbf{0{,}267}$

**Entscheidung:** Der Baum wählt **Sicherheit**, weil der gewichtete Gini kleiner ist (0,267 < 0,40) – die Kinderknoten sind reiner.

### A3 — Gini-Gewinn

$$\Delta G = G_{\text{Wurzel}} - G_{\text{Sicherheit}} = 0{,}48 - 0{,}267 = \mathbf{0{,}213}$$

Ein Kind-Knoten mit Gini = 0 ist **vollständig rein**: Alle Kunden mit vorhandener Sicherheit haben zurückgezahlt. Dieser Ast ist damit fertig – ein weiterer Split ist nicht nötig.

---

## Teil C — Bagging & Boosting

### C1 — Konzept-Gegenüberstellung

| Aussage                          | Zuordnung |
|----------------------------------|-----------|
| 1. unabhängig, parallel          | Bagging   |
| 2. fokussiert Vorgänger-Fehler   | Boosting  |
| 3. sequenziell                   | Boosting  |
| 4. senkt Varianz                 | Bagging   |
| 5. senkt Bias                    | Boosting  |
| 6. gleiches Stimmgewicht         | Bagging   |

### C2 — Bagging: Mehrheitsvotum

**a)** 3× `ja`, 2× `nein` → Mehrheit **`ja`**.

**b)** Das Ensemble sagt weiterhin **`ja`** vorher – das entspricht der wahren Klasse. Obwohl Baum 2 danebenlag, wird er von der Mehrheit der übrigen Bäume überstimmt. **Kernaussage:** Ein einzelner Fehler kippt das Ergebnis nicht; das Mitteln vieler Bäume senkt die Varianz und macht die Vorhersage robuster als ein einzelner Baum.

### C3 — Boosting: gewichteter Fehler

**a)** $\varepsilon = 3 \cdot 0{,}1 = \mathbf{0{,}3}$

**b)** Die Gewichte der 3 falsch klassifizierten Kunden **steigen**. Dadurch muss sich der nächste Klassifikator stärker um genau diese schwierigen Fälle bemühen. Dieses schrittweise „Nachbessern" an den Fehlern reduziert den Bias des Gesamtmodells – es ist der Kernmechanismus von Boosting.

### C4 — Synthese

a) **Split** (die Aufteilung / das Merkmal mit der größten Reinheitssteigerung)

b) **Overfitting**

c) **Varianz**

d) **Bias**

**Roter Faden:** Gini baut den einzelnen Baum → ein tiefer Baum überanpasst (hohe Varianz) → Bagging zähmt die Varianz, Boosting den Bias. Das ist genau der Bias-Variance-Tradeoff aus Prüfungsaufgabe 1.5/1.6.
