# PAM — Predictive evidence Accumulation Models (CORE)

**Repository originale:** https://github.com/antovis86/PAM-PredictiveAccumulationModels

**Idea di fondo:** Creare i PAM, un framework che integra i processi predittivi negli EAM. Basato sull'approccio «observing the observer» (osservare l'osservatore), combina modelli di inferenza percettiva bayesiana, come l'HGF, con tre EAM (DDM, LRM e RDM) per modellare congiuntamente scelte e tempi di reazione sotto incertezza. Il PAM viene validato tramite  simulazioni di parameter recovery, dimostrando efficienza e accuratezza in diversi scenari.

**Acronimi:**
- EAM: Evidence Accumulation Model
- HGF: Hierarchical Gaussian Filter
- DDM: Diffusion Decision Model
- LNR: Lognormal Race Model
- RDM: Race Diffusion Model


---

## Struttura del paper 
1. Introduzione
2. Specificazioni del Modello
    2.1 Modello percettivo
        2.1.1 Hierarchical Gaussian Filter (HGF)
    2.2 Modelli decisionali
        2.2.1. Drift Diffusion Model (DDM)
        2.2.2. Lognormal Race Model (LNR)
        2.2.3. Racing Diffusion Model (RDM)
    2.3. Ottimizzazione e Stima dei Parametri
3. Validazione tramite simulazioni (Parameter Recovery)
    3.1. Rationale and Overview
    3.2. Simulation Set 1: Large-Scale Parameter Recovery
        3.2.1 Data Simulation
            3.2.1.1 Simulated HGF Beliefs 
            3.2.1.2. Simulated Behavioral Outcomes
        3.2.2 Model fitting
        3.2.3 Recovery Results
    3.3. Simulation Set 2: Group-Level Recovery, Model Selection, and Full-Model Parameter Dependencies
        3.3.1. Data Simulation
        3.3.2. Model fitting
        3.3.3. Recovery Results
            3.3.3.1. Group-Level Parameter Recovery Across Sample Sizes
            3.3.3.2. Intra-Family Model Recovery
            3.3.3.3. Posterior Parameter Correlations in Full Models
            3.3.3.4. Summary of Simulation Set 2
    3.4. Simulation Set 3: Task Design Optimization and Three-Level HGF Recovery
        3.4.1. Data Simulation
        3.4.2. Model fitting
        3.4.3. Recovery Results
    3.5. Simulation Set 4: Individual-Level Recovery and Between-Subject Variability
        3.5.1. Data Simulation
        3.5.2. Model fittin
        3.5.3. Recovery Results
            3.5.3.1. Within-Study Individual Parameter Recovery Across Between-Subject Variability Levels and Task Designs
            3.5.3.2. Comparison of first-level MAP and empirical Bayes (PEB) individual estimates
            3.5.3.3. Stability of group-level PEB estimates across between-subject variability levels

## Introduzione
- Gli EAM sono una classe di modelli cognitivi per risposte comportamentali nei compiti decisionali rapidi. 
- Un esempio sono i DDM, in cui una risposta dicotomica è generata attraverso un processo di accumulo di evidenza soggetto a rumore, che inizia da uno start e prosegue fino alla scelta. In sostanza si tratta di un solo processo che parte dal mezzo e si muove verso l'alto (scelta 1) o verso il basso (scelta 2).
- Altri esempi di EAM sono gli LNR, gli RDM e i Linear Ballistic Accumulator Model, che assumono accumulatori separati in competizione tra loro (racing accumulators) per ciascuna scelta possibile. Nei racing models, al contrario del DDM, ogni scelta ha la propria barra che si muove a seconda della propria evidenza indipendente, che parte quando compare lo stimolo. Questi modelli funzionano particolarmente bene anche nei casi non dicotomici, in quanto basta aggiungere solo una corsia.
- Vantaggi dei DDM: 
    1. tengono conto congiuntamente sia del tempo di risposta (RT) che della risposta scelta.
    2. sono definiti da vari tipi di parametri che possono essere collegati in modo significativo a processi cognitivi o neurali latenti, distinguendo gli EAM dai modelli di regressione lineare nei tempi di risposta, che valutano le variazioni di latenza come un unico esito scalare senza isolare gli specifici sottoprocessi coinvolti.
- Parametri chiave dei DDM:
    - il tasso di deriva (drift rate, $v$): pendenza media del processo di accumulo di evidenza. Misura la velocità e la qualità con cui il cervello elabora l'informazione per arrivare alla risposta; nella pratica riflette la difficoltà della task o le abilità cognitive della persona.
    - la separazione dei confini (boundary separation, $a$): distanza tra le due soglie; quanta evidenza serve prima di premere il tasto, cioè la tua strategia di cautela
    - lo starting point ($w$): il punto tra le due soglie da dove parte il processo di accumulo. Indica se è presente un bias a priori prima di analizzare lo stimolo (esempio: vedi la stellina e ti aspetti Mario anche se non l'hai ancora visto)
    - il tempo di non decisione ($T_{er}$): determina lo slittamento temporale nel processo di diffusione. Si tratta della codifica sensoriale e il tempo motorio per premere il tasto, cioè tutto il tempo che non serve a ragionare sulla scelta
