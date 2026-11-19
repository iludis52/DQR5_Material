# Wiederholung: Entscheidungsbäume, Gini-Index, Bagging & Boosting

**Prüfungsvorbereitung — Gepr. Berufsspezialist/in für KI und ML (IHK)**

---

## Teil A — Gini-Index

### Szenario

Eine Bank will vorhersagen, ob ein Kredit **zurückgezahlt** wird (`ja`) oder **ausfällt** (`nein`). Grundlage ist ein Trainingsdatensatz mit 10 Altkunden:

| ID | Einkommen | Sicherheit vorhanden | Rückzahlung |
|----|-----------|----------------------|-------------|
| 1  | hoch      | ja                   | ja          |
| 2  | hoch      | ja                   | ja          |
| 3  | hoch      | ja                   | ja          |
| 4  | niedrig   | ja                   | ja          |
| 5  | hoch      | nein                 | ja          |
| 6  | hoch      | nein                 | nein        |
| 7  | niedrig   | nein                 | ja          |
| 8  | niedrig   | nein                 | nein        |
| 9  | niedrig   | nein                 | nein        |
| 10 | niedrig   | nein                 | nein        |

**Gini-Index eines Knotens:**

$$G = 1 - \sum_i p_i^2$$

wobei $p_i$ der Anteil der Klasse $i$ im Knoten ist.

---

### Aufgabe A1 — Reinheit der Wurzel

Berechnen Sie den Gini-Index des Wurzelknotens (alle 10 Kunden).

### Aufgabe A2 — Welcher Split ist besser?

Der Baum kann als erstes Merkmal entweder **Einkommen** oder **Sicherheit** verwenden. Berechnen Sie für **beide** Merkmale den *gewichteten* Gini-Index nach dem Split und entscheiden Sie, welches Merkmal der Baum wählt.

### Aufgabe A3 — Gini-Gewinn

Berechnen Sie für das in A2 gewählte Merkmal den **Gini-Gewinn** (Reduktion gegenüber der Wurzel). Was bedeutet ein Kind-Knoten mit Gini = 0 anschaulich?

---

## Teil C — Bagging & Boosting

### Aufgabe C1 — Konzept-Gegenüberstellung

Ordnen Sie die folgenden Aussagen jeweils **Bagging** oder **Boosting** zu:

1. Die Bäume werden unabhängig und parallel trainiert.
2. Jeder neue Baum konzentriert sich auf die Fehler des vorherigen.
3. Die Bäume werden nacheinander (sequenziell) trainiert.
4. Zielt vor allem darauf, die **Varianz** zu senken.
5. Zielt vor allem darauf, den **Bias** zu senken.
6. Alle Bäume haben beim Endergebnis gleiches Stimmgewicht.

### Aufgabe C2 — Bagging: Mehrheitsvotum

Ein Bagging-Ensemble aus **5 Bäumen** bewertet einen neuen Kreditantrag. Die Einzelvorhersagen (Rückzahlung ja/nein):

| Baum       | 1  | 2    | 3  | 4  | 5    |
|------------|----|------|----|----|------|
| Vorhersage | ja | nein | ja | ja | nein |

a) Welche Klasse sagt das Ensemble per Mehrheitsvotum vorher?

b) Angenommen, **Baum 2** (Vorhersage `nein`) lag falsch – die wahre Klasse ist also `ja`. Wie lautet die Ensemble-Vorhersage, und stimmt sie mit der Wahrheit überein? Was zeigt das über die Robustheit von Bagging?

### Aufgabe C3 — Boosting: gewichteter Fehler

In der **ersten** Boosting-Runde (AdaBoost) haben alle 10 Kunden aus Teil A das gleiche Gewicht $w = 0{,}1$. Der erste schwache Klassifikator klassifiziert **3 Kunden falsch**.

a) Berechnen Sie den gewichteten Fehler $\varepsilon = \sum_{\text{falsch}} w_i$.

b) Was passiert in der nächsten Runde mit den Gewichten der 3 falsch klassifizierten Kunden – steigen oder sinken sie? Warum ist das der Kernmechanismus von Boosting?

### Aufgabe C4 — Synthese

Bringen Sie die Konzepte in einen Zusammenhang, indem Sie die folgenden Aussagen vervollständigen:

a) Der **Gini-Index** dient dazu, beim Aufbau eines einzelnen Entscheidungsbaums den besten \_\_\_\_\_\_\_\_ auszuwählen.

b) Ein einzelner, tiefer Entscheidungsbaum neigt zu **\_\_\_\_\_\_\_\_** (hohe Varianz), weil er sich zu stark an die Trainingsdaten anpasst.

c) **Bagging** begegnet diesem Problem, indem es viele Bäume mittelt und so die \_\_\_\_\_\_\_\_ senkt.

d) **Boosting** setzt am anderen Ende an: Es kombiniert viele schwache Bäume und senkt vor allem den \_\_\_\_\_\_\_\_.
