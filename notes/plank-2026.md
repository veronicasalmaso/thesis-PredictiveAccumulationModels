# Plank et al. (2026) / autism3

**Predicting emotional valence in autism: a preregistered study in the Bayesian Brain framework, Molecular Autism (2026)** - _Irene Sophia Plank, Alexandra Pior, 
Anna Yurova, Julia Nowak, Zhuanghua Shi and Christine M. Falter-Wagner_

**Dati:** https://osf.io/krp4s/overview e https://github.com/IreneSophia/EMBA_PAL

**Popolazione:** 44 partecipanti, divisi in 22 nel gruppo ASD e 22 nel gruppo di controllo, appaiati per età, genere e mano dominante. 
I dati sulla pupilla invece comprendono 18 partecipanti per gruppo a causa diproblemi tecnici. I criteri di inclusione sono (1) conoscenza del tedesco sufficiente a capire le istruzioni della task, (2) QI > 70, (3) visione normale o corretta alla normalità, (4) idoneità alla risonanza magnetica, (5) assenza di diagnosi neurologiche, (6) assenza di suicidalità acuta segnalata, (7) età compresa tra i 16 e i 45 anni. (8*) I soggetti con ASD non hanno diagnosi di ADHD.

**Task:**  336 trial totali, per un totale di circa 12 minuti (stessa sequenza per tutti i soggetti), preceduti da 8 trial di prova.
- Singolo trial: croce di fissazione + tono acustico (cue predittivo, 300ms) -> volto (150ms) con espressione positiva o negativa con 3 livelli di difficoltà (facile, medio, difficile) -> risposta con due tast (1500ms-1800ms)
- Volabilità: fase prevolatile stabile (72 trial), fase volatile (inversione ogni 36 trial), fas post-volatile stabile (72 trial, associazione invertita rispetto all'inizio)

**Modello:** Hierarchical Gaussian Filter (HGF) a tre livelli annidati di credenze (stimolo, associazione cue-outcome, ambiente). Incluse due varianti: l'HGF originale (oHGF, https://doi.org/10.1007/s10803-022-05718-5) e quello migliorato (eHGF. https://doi.org/10.5334/cpsy.116)
- L'analisi dei tempi di reazione si è basata sule prove corrette. Esclusi i tempi di reazione estremi definiti con il metodo interquartile. Modello di risposta: $$\log RT = \beta_0 + \beta_1 \cdot \text{stimulus surprise} + \beta_2 \cdot \text{stimulus uncertainty} + \beta_3 \cdot \text{cue-outcome uncertainty} + \beta_4 \cdot \text{phasic volatility} + \zeta$$
- L'HGF combina un modello percettivo, che descrive come il partecipante percepisce le informazioni e forma le credenze sugli stati nascosti, e un modello di risposta, che descrive come queste percezioni vengoo tradotte in risposte comportamentali. I modelli vengono perfezionati attraverso un processo di ottimoizazione iterativo per determinare i valori dei parametri più probabili dati gli input sensoriali e le risposte osservate.

**Risultati:** Nessuna differenza significativa tra adulti autistici e non autistici, sebbene i partecipanti autistici abbiano mostrato una tendenza non credibile (sotto soglia del 95%) verso una maggiore elaborazione della volatilità fasica. 