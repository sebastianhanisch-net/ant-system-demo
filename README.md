# 🐜 Ant System – Stigmergie statt Population-Operatoren

**[→ Demo live ausprobieren](https://sebastianhanisch-ant-system-demo.streamlit.app/)**

Neuntes Stück der **Populations-Metaheuristiken-Linie** der "Konzepte"-Reihe im Portfolio von [Sebastian Hanisch](https://sebastianhanisch.net) –
Operations Research und Machine Learning. Vierter und letzter unabhängiger Kontrast zu [genetic-algorithm-demo](https://sebastianhanisch-genetic-algorithm-demo.streamlit.app/):
Ant System (Dorigo, 1992) bewegt eine Population über **indirekte Kommunikation** - Pheromonspuren auf den Kanten
des Graphen (Stigmergie) - statt Mutation/Kovarianz-Adaption/Differenzvektor/Geschwindigkeit. Vehikel ist dieselbe
diskrete Lieferroute wie genetic-algorithm-demo/nsga2-demo/nsga3-demo/moead-demo - das klassische TSP-Setting, für
das ACO ursprünglich erfunden wurde. Hat einen Fix-Nachfolger Max-Min Ant System (Stützle & Hoos, 1996)
als separates Stück ([max-min-ant-system-demo](https://sebastianhanisch-max-min-ant-system-demo.streamlit.app/)).

## Warum dieses Problem

GA, NSGA-II, MOEA/D arbeiten alle mit einer expliziten Population, die per Crossover/Mutation weiterentwickelt wird -
jedes Individuum "kennt" implizit die anderen über die gemeinsame Selektion. Ant System geht für Routenprobleme einen
biologisch inspirierten anderen Weg: Ameisen kommunizieren **nicht direkt**. Jede Ameise baut eine komplette Tour,
bevorzugt dabei kurze UND stark pheromonmarkierte Straßenabschnitte, und hinterlässt danach selbst mehr Pheromon auf
kürzeren Touren. Die ganze Koordination läuft über die gemeinsam veränderte Umgebung - genau das nennt man
Stigmergie.

## Modell

Dieselbe diskrete Lieferroute wie genetic-algorithm-demo/nsga2-demo/nsga3-demo/moead-demo: ein Depot in der Mitte und
*n* Kundenstopps in einem 100×100-km-Gebiet. **`aco_scenario.generate_perm` reproduziert die Vehikel-Erzeugung
wortgleich** (nur die xy-Koordinaten - kein CO2-Faktor wie bei den GA-Geschwistern, Ant System ist hier bewusst
einzielig) - bei Standard-Vehikel-Seed 35 bzw. der geteilten kleinen Vergleichsinstanz (n=8, Seed 19) bitidentisch zu
den Vorgänger-Demos.

## Methodik

Klassisches "Ant-Cycle"-Ant-System (`aco_algorithm.py`, kein Kern der Vorgänger-Demos kopiert - andere Mechanik):
Übergangswahrscheinlichkeit $p_{ij} \propto \tau_{ij}^\alpha \eta_{ij}^\beta$ ($\eta$ = 1/Distanz), jede Ameise baut
eine vollständige Tour, danach Verdunstung + Ablage: $\tau_{ij} \leftarrow (1-\rho)\tau_{ij} + \sum_k \Delta\tau_{ij}^k$
mit $\Delta\tau_{ij}^k = Q/L_k$. Pheromon startet bei $\tau_0=1$ (einfache Initialisierung, siehe Grenzen).

**Kreuzprobe gegen `acopy`** (verbreitetes ACO-Referenzpaket - Quelltext bestätigt: identische Verdunstungs-/
Ablage-Formel $\tau \leftarrow (1-\rho)\tau + \sum Q/L$): beide Implementierungen liegen auf einer kleinen,
brute-force-lösbaren Testinstanz (7 Knoten) höchstens 5 % über dem Optimum. Zusätzlich Handrechnungen
für Übergangswahrscheinlichkeit und Pheromon-Update an konstruierten Beispielen.

## Befunde (gemessen, keine Behauptungen)

| Frage | Befund | Test |
|---|---|---|
| Wie nah kommt Ant System ans echte Optimum? | Auf der kleinen Vergleichsinstanz (8 Stopps, Brute-Force-lösbar) trifft Ant System im Median über 20 Läufe (fast) exakt das Optimum. | `test_comparison_experiment_headline_claims` |
| Wie stark hängt die Tourqualität von der Verdunstungsrate ρ ab? | Auf der Route mit 30 Stopps, 10 Ameisen, 30 Generationen und Pheromon-Start τ0=1 (Median über 20 Läufe) schneidet eine zu kleine Verdunstungsrate (ρ=0,05) klar schlechter ab als der Standardwert (ρ=0,5); bis ρ=0,95 zeigt sich dort kein klarer Nachteil. Der Abstand bei kleinem ρ kommt vor allem vom Startwert: mit dem Start τ0 = m / L_NN (Ameisenzahl durch Länge einer Nächster-Nachbar-Tour) schrumpft er auf wenige Prozent. | `test_rho_experiment_headline_claims`, `test_small_rho_penalty_mostly_comes_from_the_start_value` |
| Wie stark hängt die Tourqualität von der Ameisenzahl ab? | Bei knappem Budget von 8 Generationen bleibt mit 4 Ameisen ein Abstand zum Optimum; ab 10 Ameisen löst der Sweep (5 Läufe je Wert) die kleine Vergleichsinstanz exakt. | `test_ants_sweep_headline_claims` |
| Stimmen Übergangswahrscheinlichkeit und Pheromon-Update mit den Formeln oben überein? | Per Handrechnung geprüft; eigene Implementierung und `acopy` liegen auf der kleinen Testinstanz höchstens 5 % über dem Optimum. | `test_run_aco_and_acopy_reach_a_comparably_good_tour` |

## Ehrliche Grenzen

- **Keine einstellbaren Pheromon-Grenzen** - ein früh gefundener, mittelmäßiger Pfad kann sich so stark verstärken,
  dass die Kolonie kaum noch andere Wege probiert (Stagnation). Die Demo misst das nicht und hat keinen Mechanismus
  dagegen. Dagegen setzt der Fix-Nachfolger Max-Min Ant System (τ_min/τ_max-Schranken) an - separates, bereits
  gebautes Stück.
- **Der erwartete Nachteil einer zu großen Verdunstungsrate zeigt sich hier nur schwach** - im Experiment mit
  30 Stopps bis ρ=0,95 kein klarer Qualitätsverlust gegenüber dem Standardwert, ehrlich so berichtet statt eine
  symmetrische U-Form zu behaupten. Im Sweep auf der 8-Stopp-Instanz (5 Läufe je Wert) ist ρ=0,95 dagegen der
  schlechteste Wert.
- **Einfache Pheromon-Initialisierung** ($\tau_0=1$ konstant) statt der literaturüblichen NN-Tour-basierten
  Initialisierung ($\tau_0 = m/L_{NN}$ für das Ant System mit $m$ Ameisen, Dorigo und Stützle;
  $1/(n \cdot L_{NN})$ ist die Wahl des Ant Colony System).
- **Keine Beschleunigungstechniken** (Kandidatenlisten etc.) - Rechenaufwand wächst mit
  $O(\text{Ameisen} \times \text{Stopps}^2)$ je Generation.
- **Letzter unabhängiger Kontrast-Ast dieser Linie** - kein Nachfolger außer dem MMAS-Fix.

## Tests

63 Tests (`pytest tests/ -v`): Übergangswahrscheinlichkeit/Pheromon-Update per Handrechnung geprüft, Brute-Force-
Vergleich auf sehr kleinen Instanzen (eigene Implementierung UND `acopy` im Vergleich), Szenario-Erzeugung
bitidentisch zu genetic-algorithm-demo/nsga2-demo geprüft, AppTest-Rauchtests (jedes Preset, Generation-Slider inkl.
Abspielen, Permalink-Grenzen, beide Experimente + Sweep auf Abruf) und `test_claims.py` (jede Zahl aus diesem
README, mit CI-robusten Bändern für Einzellauf-Kennzahlen - siehe `feedback_ci_platform_robust_tests.md`, von
Anfang an angewendet).

## Dateistruktur

| Datei | Inhalt |
|---|---|
| `app.py` | Streamlit-Einstiegspunkt |
| `aco_constants.py` | Regler-Grenzen, Vehikel-Konstanten, Presets |
| `aco_presets.py` | Permalink/Presets-Mechanik |
| `aco_scenario.py` | Vehikel-Erzeuger (Lieferroute), wortgleich zu genetic-algorithm-demo/nsga2-demo |
| `aco_algorithm.py` | Ant-System-Kern (Übergangswahrscheinlichkeit, Tourkonstruktion, Pheromon-Update) |
| `aco_evaluation.py` | Kennzahlen, Brute-Force-Referenz, Kopfexperiment, Verdunstungsrate-Experiment, Sweep |
| `aco_visualization.py` | Plotly-Abbildungen (Karte mit pheromonstärke-gewichteten Kanten, Vergleiche) |

## Bewusst nicht umgesetzt

- Max-Min Ant System (τ_min/τ_max-Schranken gegen Stagnation) - Fix-Nachfolger, eigenes Stück (max-min-ant-system-demo).
- NN-Tour-basierte Pheromon-Initialisierung.
- Kandidatenlisten oder andere Beschleunigungstechniken für größere Instanzen.
- Ein PDF-Export - wie bei den anderen Konzepte-Demos dieses Portfolios nicht Teil der Linie.

## Lokal ausführen

```bash
python -m venv venv
venv\Scripts\activate
pip install -r requirements-dev.txt
streamlit run app.py
```

Gebaut mit Streamlit, Plotly und numpy.

---

Diese Demo ist Teil des Portfolios von [Sebastian Hanisch](https://sebastianhanisch.net) – Operations Research und Machine Learning ([Über mich](https://sebastianhanisch.net/ueber-mich.html)). Mehr zur Reihe: [Populations-Metaheuristiken: GA bis Memetic](https://sebastianhanisch.net/konzepte-populations-metaheuristiken.html).
