# Plank et al. (2026) / autism3

**Predicting emotional valence in autism: a preregistered study in the Bayesian Brain framework, Molecular Autism (2026)** - _Irene Sophia Plank, Alexandra Pior, Anna Yurova, Julia Nowak, Zhuanghua Shi and Christine M. Falter-Wagner_

**Dati:** https://osf.io/krp4s e https://github.com/IreneSophia/EMBA_PAL (preregistrazione: https://osf.io/f23nq)

**Popolazione:** 44 partecipanti, divisi in 22 nel gruppo ASD e 22 nel gruppo di controllo, appaiati per età, genere e mano dominante. I dati sulla pupilla invece comprendono 18 partecipanti per gruppo a causa di problemi tecnici. I criteri di inclusione sono (1) conoscenza del tedesco sufficiente a capire le istruzioni del task, (2) QI > 70, (3) visione normale o corretta alla normalità, (4) idoneità alla risonanza magnetica, (5) assenza di diagnosi neurologiche, (6) assenza di suicidalità acuta segnalata, (7) consenso valido, (8) età compresa tra i 16 e i 45 anni. I soggetti con ASD hanno diagnosi formale di ASD e nessuna diagnosi di ADHD; il gruppo di controllo non ha diagnosi psichiatriche e non assume farmaci psicotropi.

**Task:** 336 trial totali, per un totale di circa 12 minuti (stessa sequenza per tutti i soggetti), preceduti da 8 trial di prova.
- Singolo trial: croce di fissazione + tono acustico (cue predittivo, 300 ms) -> volto (150 ms) con espressione positiva (felice) o negativa (impaurita) con 3 livelli di difficoltà (facile, medio, difficile) -> risposta con due tasti (finestra 1500–1800 ms)
- Volatilità: fase prevolatile stabile (72 trial), fase volatile (inversioni almeno ogni 36 trial + 3 blocchi neutri al 50%: 2×12 e 1×24 = 48 trial esclusi dalle analisi, per 288 trial non-neutri), fase post-volatile stabile (72 trial, associazione invertita rispetto all'inizio)

**Modello:** Hierarchical Gaussian Filter (HGF) a tre livelli annidati di credenze (stimolo, associazione cue-outcome, ambiente). Incluse due varianti: l'HGF originale (oHGF, https://doi.org/10.3389/fnhum.2011.00039 e https://doi.org/10.3389/fnhum.2014.00825) e quello migliorato (eHGF, https://doi.org/10.5334/cpsy.116), confrontate con un modello Rescorla-Wagner (RW). Modello vincente: oHGF (frequenza stimata 61.35%, exceedance probability 94.81%).
- L'analisi dei tempi di reazione si è basata solo sulle prove corrette, escludendo i tempi estremi con il metodo interquartile. Modello di risposta:
  $$\log RT = \beta_0 + \beta_1 \cdot \text{stimulus surprise} + \beta_2 \cdot \text{stimulus uncertainty} + \beta_3 \cdot \text{cue-outcome uncertainty} + \beta_4 \cdot \text{phasic volatility} + \zeta$$
- L'HGF combina un modello percettivo, che descrive come il partecipante percepisce le informazioni e forma le credenze sugli stati nascosti, e un modello di risposta, che descrive come queste percezioni vengono tradotte in risposte comportamentali. I modelli vengono perfezionati tramite un processo di ottimizzazione iterativo per determinare i parametri più probabili dati gli input sensoriali e le risposte osservate.

**Risultati:** Nessuna differenza credibile tra adulti autistici e non autistici nei modelli preregistrati, sebbene nei soggetti autistici emerga una tendenza non credibile (probabilità a posteriori 92.54%, sotto soglia del 95%; 97.17% nel modello esplorativo Bernoulli) verso una maggiore elaborazione della volatilità fasica.

- **Note:** (1) il *posterior predictive check* riproduce l'effetto aspettativa ma non l'effetto difficoltà (facile vs difficile); (2) il modello di risposta esclude gli errori nonostante le differenze di accuratezza (ASD 88.7% vs COMP 92.9%; facile 93.7% vs difficile 86%).