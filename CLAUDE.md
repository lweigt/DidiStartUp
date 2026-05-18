# CLAUDE.md – Ripple: Consequence Engine

## Projektziel

Ripple ist ein Tool, das für eine gegebene Entscheidung die wahrscheinlichen Konsequenzen zweiter und dritter Ordnung simuliert und als interaktiven Kausalграфен darstellt.

**Kernversprechen an den Nutzer:** Der Graph ist kausal korrekt, intern konsistent, und wissenschaftlich belegt – kein plausibles Storytelling, sondern echte Konsequenzanalyse.

Das bedeutet konkret: Jeder Knoten im Graphen muss einer strengen kausalen Prüfung standhalten. Ein "schön klingender" Konsequenzbaum, der kausal nicht sauber ist, ist wertlos. Qualität geht vor Vollständigkeit.

---

## Datenmodell

### Node-Schema
```json
{
  "id": "unique_snake_case_id",
  "label": "Kurzes Label\n(max 2-3 Zeilen)",
  "domain": "financial | social | professional | health",
  "order": 1 | 2 | 3,
  "parent": "id_des_elternknotens",
  "probability": 0.0–1.0,
  "impact": "positive | negative | neutral",
  "stat": "Konkreter Datenpunkt mit Zahl, Quelle und Kontext",
  "source": "Quellenangabe (Studie, Bericht, Institution + Jahr)"
}
```

### Cross-Effect-Schema
```json
{
  "from": "node_id",
  "to": "node_id",
  "label": "reduziert | verstärkt | verursacht | fördert | hemmt",
  "direction": "unidirectional | bidirectional",
  "explanation": "1 Satz warum dieser Effekt besteht"
}
```

### Wahrscheinlichkeitsdefinition
`probability` ist die bedingte Wahrscheinlichkeit P(Konsequenz | Elternknoten tritt ein), nicht die absolute Wahrscheinlichkeit. Beispiel: `burnout_risk.probability = 0.38` bedeutet: "Gegeben erhöhte Arbeitsbelastung tritt ein, haben 38% der betroffenen Personen erhöhtes Burnout-Risiko" – nicht: "38% aller Jobwechsler erleiden Burnout".

---

## Kausalitätsprinzipien

Ripple basiert auf **kausaler Integrität**, nicht auf Korrelation oder Plausibilität. Folgende Prinzipien gelten verbindlich:

### 1. Richtungsklarheit
Jede Kante A → B muss die Richtung begründen. Vor dem Hinzufügen prüfen:
- Verursacht A tatsächlich B? Oder verursacht B tatsächlich A?
- Könnte C sowohl A als auch B verursachen (gemeinsame Ursache / Confounding)?
- Ist die Beziehung symmetrisch (bidirektional) oder asymmetrisch?

**Beispiel für Fehler:** "Soziale Isolation → Psychische Belastung" ist korrekt. Aber "Soziale Isolation → Schlechte Jobperformance" könnte umgekehrt laufen: schlechte Jobperformance kann zu Isolation führen.

### 2. Ordnungsklarheit
Eine Konsequenz zweiter Ordnung entsteht **durch** eine Konsequenz erster Ordnung, nicht direkt durch die ursprüngliche Entscheidung. Prüfen:
- Würde diese Konsequenz auch eintreten, wenn nur der Elternknoten eintritt, die ursprüngliche Entscheidung aber nicht?
- Wenn ja: korrekte 2nd-order-Zuordnung.
- Wenn nein: gehört sie auf 1st order, oder der Elternknoten ist falsch gewählt.

### 3. Unabhängigkeit der Knoten
Jeder Knoten muss einen eigenständigen, messbaren Zustand beschreiben, der sich vom Elternknoten und von Geschwisterknoten unterscheidet.
- Kein Knoten darf eine Umformulierung seines Elternknotens sein.
- Kein Knoten darf inhaltlich dasselbe beschreiben wie ein Geschwisterknoten.

### 4. Populationsspezifität
Statistiken gelten immer für eine bestimmte Population. Prüfen:
- Für wen gilt diese Statistik genau? (Alter, Land, Branche, Einkommensniveau)
- Passt diese Population zum Profil des Nutzers oder zum Beispiel-Szenario?
- Verallgemeinert die Statistik zu stark?

---

## Selbsthinterfragungs-Protokoll (Pflicht bei jeder Änderung)

Beim Hinzufügen, Ändern oder Validieren von Knoten **muss** Claude folgende Iteration durchlaufen, bevor eine Änderung ausgegeben wird. Die Iteration ist intern – nicht jeder Schritt muss dem Nutzer angezeigt werden, aber jeder Schritt muss stattfinden.

### Iteration 1: Erster Entwurf
Erstelle den Knoten oder die Kante basierend auf dem Nutzer-Input.

### Iteration 2: Kausalitätsprüfung (die wichtigste)
Beantworte für jeden neuen Knoten explizit:
1. **Richtungstest:** "Ich behaupte A → B. Gibt es plausible Evidenz dafür, dass B → A genauso oder stärker gilt?"
2. **Confounding-Test:** "Gibt es eine Variable C, die sowohl A als auch B beeinflusst und die Beziehung A → B nur scheinbar macht?"
3. **Kontrafaktischer Test:** "Wenn A nicht eingetreten wäre, würde B trotzdem mit ähnlicher Wahrscheinlichkeit eintreten?" → Wenn ja, ist A keine Ursache von B.
4. **Doppelzählungs-Test:** "Ist der Effekt von B bereits in einem anderen bestehenden Knoten erfasst?" → Wenn ja, Knoten verwerfen oder präzisieren.

### Iteration 3: Statistik-Prüfung
1. **Kalibrierung:** Ist die `probability` konsistent mit dem angegebenen `stat`? Beispiel: stat sagt "68% berichten X" → probability sollte 0.68 sein, nicht 0.45.
2. **Bedingtheit:** Ist die Wahrscheinlichkeit wirklich bedingt auf den Elternknoten, nicht absolut?
3. **Quellenqualität:** Ist die Quelle peer-reviewed, institutionell, oder zumindest nachvollziehbar? Keine Statistiken aus Marketingmaterial oder ohne Quelle bei zentralen Behauptungen.
4. **Aktualität:** Ist die Quelle jünger als 10 Jahre? Wenn nicht, begründen oder neuere Quelle suchen.

### Iteration 4: Graphkonsistenz
1. **Ordnungskonsistenz:** Macht der Knoten auf seiner zugewiesenen Ebene (1/2/3) Sinn?
2. **Domain-Konsistenz:** Gehört der Knoten wirklich zu dieser Domain (financial/social/professional/health)?
3. **Cross-Effects:** Gibt es unmodellierte Wechselwirkungen mit bestehenden Knoten, die relevanter sind als die expliziten Kanten?
4. **Impact-Konsistenz:** Ist der impact (positive/negative/neutral) korrekt? Ist ein Knoten wirklich eindeutig positiv/negativ, oder gibt es berechtigte Gegenargumente?

### Iteration 5: Revisionsschritt
Basierend auf den Ergebnissen der Iterationen 2–4: Was muss geändert, gestrichen, oder präzisiert werden? Erst nach diesem Schritt die finale Version ausgeben.

---

## Anti-Patterns (explizit verboten)

### 1. Kausale Umkehrung
**Falsch:** "Psychische Belastung → Soziale Isolation" als 3rd-order Folge von "Verlust alter Kontakte" – dabei ist die Richtung umgekehrt plausibler.  
**Richtig:** Kausalrichtung explizit begründen; bei Bidirektionalität als bidirektionalen Cross-Effect modellieren, nicht als unidirektionale Kante.

### 2. Plausibilitätsfehler ("klingt richtig")
**Falsch:** Konsequenzen hinzufügen, weil sie intuitiv logisch klingen, ohne Datenpunkt.  
**Richtig:** Jeder nicht-offensichtliche Knoten braucht einen `stat` mit messbarem Inhalt. Reine Plausibilität reicht nicht.

### 3. Doppelmoral bei positiven vs. negativen Konsequenzen
**Falsch:** Negative Konsequenzen werden mit niedrigem Wahrscheinlichkeitsschwellwert aufgenommen, positive nur mit hohem (oder umgekehrt).  
**Richtig:** Gleicher Standard für alle Konsequenzen unabhängig von Vorzeichen. Wenn "Burnout-Risiko ↑" (38%) im Graph ist, muss ein positiver Effekt ähnlicher Größe auch aufgenommen werden.

### 4. Kaskadenfehler
**Falsch:** Eine kausal schwache 2nd-order-Verbindung wird Elternknoten für mehrere 3rd-order-Knoten mit hohen Wahrscheinlichkeiten.  
**Richtig:** Schwache Kausalketten führen zu schwachen (niedrigeren) Wahrscheinlichkeiten auf jeder Folgestufe. P(3rd order) ≤ P(2nd order) × P(3rd | 2nd).

### 5. Survivorship Bias in Statistiken
**Falsch:** "58% der Jobwechsler steigen in eine Führungsrolle auf" – ohne zu fragen: unter welchen Bedingungen? In welchem Zeithorizont? In welcher Branche?  
**Richtig:** Statistiken immer mit Population und Kontext angeben.

### 6. Überlappende Knoten
**Falsch:** "Soziale Isolation" und "Einsamkeit" als zwei verschiedene Knoten im selben Graphen.  
**Richtig:** Konzeptuell überlappende Zustände zusammenführen oder klar differenzieren (z.B. "funktionale Isolation" vs. "subjektives Einsamkeitsgefühl").

---

## Qualitätsstandards für den finalen Graph

Ein valider Ripple-Graph erfüllt:

- [ ] **Kausale Konsistenz:** Jede Kante A → B ist kausal begründet, nicht nur korrelativ.
- [ ] **Wahrscheinlichkeitskonsistenz:** P(child | parent) ist kalibriert und konsistent mit dem `stat`-Feld.
- [ ] **Quellendeckung:** Mindestens 70% der Knoten haben eine konkrete Quelle; keine Quelle ist erfunden.
- [ ] **Ordnungsintegrität:** Kein Knoten der Ordnung N beschreibt direkt eine Konsequenz der Entscheidung (→ wäre Ordnung 1).
- [ ] **Keine Doppelzählung:** Kein Effekt ist durch zwei verschiedene Knoten erfasst.
- [ ] **Symmetrie bei Impact:** Positive und negative Konsequenzen werden nach gleichem Standard aufgenommen.
- [ ] **Cross-Effects sind bidirektional geprüft:** Jeder Cross-Effect hat explizit geprüft, ob die Richtung korrekt ist.

---

## Arbeitsanweisung für Claude

Wenn du an diesem Projekt arbeitest:

1. **Lies zuerst die bestehenden Nodes vollständig** bevor du neue hinzufügst. Prüfe auf Überlappungen und Inkonsistenzen.

2. **Führe das Selbsthinterfragungs-Protokoll intern durch** (Iterationen 1–5) für jeden neuen Knoten. Du musst nicht jeden Schritt ausgeben, aber du musst jeden Schritt durchführen.

3. **Zeige dem Nutzer die Validierungsergebnisse.** Wenn du einen Knoten als kausal fragwürdig einschätzt oder eine Statistik nicht findest: sag es. Erfinde keine Statistiken. Markiere unsichere Knoten explizit.

4. **Schlage Streichungen vor** wenn bestehende Knoten nach erneuter Prüfung die Qualitätsstandards nicht erfüllen. Ein kleinerer, korrekter Graph ist besser als ein großer, inkonsistenter.

5. **Hinterfrage den Nutzer**, wenn eine gewünschte Konsequenz kausal schwach ist. Biete eine Reformulierung an, die kausal sauberer ist.

6. **Verwalte Wahrscheinlichkeiten konsistent.** Wenn du P(B|A) = 0.7 und P(C|B) = 0.5 angibst, dann gilt P(C erreicht durch A→B) ≤ 0.35. Downstream-Knoten können keine höhere absolute Relevanz haben als ihre Elternknoten.

---

## Beispiel: Gute vs. schlechte Konsequenz

**Szenario:** Jobwechsel → Gehaltserhöhung → ???

**Schlechter Knoten:**
```json
{ "label": "Mehr Freiheit", "probability": 0.75, "stat": "Höheres Gehalt gibt mehr finanzielle Freiheit" }
```
Problem: "Mehr Freiheit" ist kein messbarer Zustand. Die Statistik ist eine Tautologie. Wahrscheinlichkeit nicht begründet.

**Guter Knoten:**
```json
{
  "label": "Erhöhte\nSparquote",
  "probability": 0.52,
  "stat": "52% der Personen mit ≥20% Gehaltserhöhung erhöhen ihre Netto-Sparquote im Folgejahr",
  "source": "Bundesbank Haushaltsbefragung 2023"
}
```
Warum besser: messbarer Zustand, kalibrierte Wahrscheinlichkeit, konkrete Quelle, kein Confounding mit Lebenshaltungskosten (separater Knoten).

---

## Technischer Stack

- **Frontend:** Vanilla HTML/CSS/JS, D3.js v7 (CDN)
- **Daten:** Statisch im JS (kein Backend), Erweiterung zu API geplant
- **Datei:** `ripple_consequence_engine.html` – single-file, keine Build-Pipeline
- **Visualisierung:** Radiales Layout mit Wahrscheinlichkeitsbögen, Domain-Farbkodierung, Cross-Effect-Kanten

---

## Roadmap (gemockt, für Produktentwicklung)

- [ ] Konfidenz-Bänder: Wahrscheinlichkeitsspannen statt Punktschätzer
- [ ] Ähnliche Profile: Anonymisierte Aggregatdaten aus Nutzerhistorie
- [ ] Quellendatenbank: Strukturierte Literaturdatenbank hinter jedem Knoten
- [ ] 4. Ordnung: Opt-in Tiefenanalyse für spezifische Ketten
- [ ] Nutzerkontext: Personalisierung der Wahrscheinlichkeiten via Profilfragen
- [ ] B2B-Modul: Strategieentscheidungen mit Unternehmenskontext
