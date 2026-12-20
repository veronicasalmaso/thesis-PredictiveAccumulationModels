# Lawson et al. (2017) / autism1

**Adults with autism overestimate the volatility of the sensory environment, Nature Neuroscience (2017)** - _Rebecca P. Lawson, Christoph Mathys & Geraint Rees_ (DOI: https://doi.org/10.1038/nn.4615;)

**Popolazione:** 49 partecipanti. Reclutati 29 adulti ASD e 26 NT (neurotipici). Dopo le esclusioni (2 ASD che non hanno completato la prova; soggetti con errori complessivi > 20% o RT medio > 2 d.s. dalla media del gruppo). Campione finale:
- **24 ASD** (18 maschi, 6 femmine; età media 35.5 anni, range 20–61; 19 Asperger, 3 disturbo autistico, 1 autismo ad alto funzionamento, 1 autismo atipico; diagnosi DSM-IV o ICD-10; QI WAIS-III medio 117, range 80–142; ADOS-2 totale medio 9.9, range 4–19)
- **25 NT** (16 maschi, 9 femmine; età media 36 anni, range 19–62; QI medio 120, range 99–145), appaiati per età e QI.
- Tutti con visione normale o corretta alla normalità e consenso informato scritto.
- **Pupillometria:** sottoinsieme ridotto di **11 ASD e 14 NT** (calibrazione fallita con gli occhiali e guasto tecnico dell'eye tracker).
- **Campione di replica non clinico:** **57 volontari NT** (25 maschi, 32 femmine; età media 27.1 anni) divisi tramite *median split* sul questionario AQ (*high-AQ* n = 26, *low-AQ* n = 31).

**Task:** Apprendimento associativo probabilistico adattato da den Ouden et al. (2010), **456 trial** totali divisi in 8 miniblocchi con pause opzionali.
- Singolo trial: tono acustico puro basso (330 Hz) o alto (660 Hz) per 300 ms -> pausa 200 ms -> immagine in scala di grigi (volto o casa, dal set NimStim e 6 immagini di case) per 150 ms (per evitare saccadi), con 3 livelli di rumore gaussiano (nullo, medio var = 0.05, alto var = 0.1) -> risposta binaria con due tasti (finestra 1500–1800 ms; durata trial 1950–2250 ms).
- Volatilità: associazioni tono–immagine fortemente predittive (P = 0.84), debolmente predittive (P = 0.16) o neutre (P = 0.50), che cambiano in modo pseudocasuale in blocchi da 12, 36 o 72 trial (probabilità marginale a priori di volto/casa sempre al 50%). Per i *learning rate* vengono confrontati una fase stabile di 72 trial e una volatile di 72 trial con 3 inversioni.

**Modello:** Hierarchical Gaussian Filter (HGF) a 3 livelli annidati (Mathys et al., 2011, 2014), stimato con variational Bayes sui `log RT` di tutti i 456 trial:
- Modello generativo percettivo (il rumore visivo dello stimolo è inserito trial-by-trial come varianza fissa sull'input):
  $$x_1^{(t)} \sim \text{Bernoulli}\bigl(s(x_2^{(t)})\bigr)$$
  $$x_2^{(t)} \sim \mathcal{N}\bigl(x_2^{(t-1)}, \exp(x_3^{(t)} + \omega_2)\bigr)$$
  $$x_3^{(t)} \sim \mathcal{N}\bigl(x_3^{(t-1)}, \exp(\omega_3)\bigr)$$
- Modello di risposta lineare su `log RT` (con parametri liberi $\beta_0, \dots, \beta_4$ e rumore decisionale $\zeta$; i parametri percettivi liberi sono $\omega_2$ e $\omega_3$, per 8 parametri totali):
  $$\log RT^{(t)} \sim \mathcal{N}\bigl(\beta_0 + \beta_1 \cdot \text{surprise}^{(t)} + \beta_2 \cdot \text{unc1}^{(t)} + \beta_3 \cdot \text{unc2}^{(t)} + \beta_4 \cdot \text{volatility}^{(t)},\, \zeta\bigr)$$
  dove $\text{surprise}$ è la sorpresa di Shannon ($-\log_2$ della probabilità predetta), $\text{unc1} = \hat{\mu}_1^{(t)}(1 - \hat{\mu}_1^{(t)})$, $\text{unc2} = s(\mu_2^{(t)})(1 - s(\mu_2^{(t)}))\sigma_2^{(t)}$ e $\text{volatility} = s(\mu_2^{(t)})(1 - s(\mu_2^{(t)}))\exp(\mu_3^{(t)})$.
- **Confronto modelli (BMS random-effects):** l'HGF a 3 livelli supera nettamente Rescorla-Wagner (RW, tasso fisso), SK1 (tasso dinamico) e l'HGF a 2 livelli (senza aggiornamenti di volatilità).
- **Scelta di non modellare gli errori:** l'HGF non viene applicato alle scelte perché il tasso medio d'errore è molto basso (~3%) e alcuni partecipanti non commettono alcun errore; l'ANOVA comportamentale sui RT considera solo i trial corretti (escludendo risposte < 100 ms o > 1000 ms).

**Risultati:**
- **Comportamentali (*ground truth*):** i partecipanti ASD sono complessivamente più lenti ($F(1,47) = 4.83, P = 0.03$) e mostrano un effetto aspettativa (`UE - E`) attenuato sia nei tempi di reazione ($t(47) = 3.51, P = 0.001$) sia negli errori (i NT commettono più errori nei trial UE rispetto agli E, gli ASD no; interazione gruppo × aspettativa $F(2,94) = 6.34, P = 0.003$). Negli ASD, una minore sorpresa comportamentale (`UE - E RT`) correla con punteggi più alti nella scala comunicazione dell'ADOS-2 ($r = -0.421, P = 0.04$). Il risultato sui tempi è replicato nel campione non clinico con tratti autistici (AQ), ma senza interazione significativa sugli errori.
- **HGF (predizione diagnostica e *learning rate*):** la regressione logistica sugli 8 parametri predice lo stato diagnostico (ASD vs NT) con successo dell'81.6% (76% ASD, 88% NT; *leave-one-out cross-validation* 68%; $\chi^2 = 26.83, P = 0.001$). Predittori significativi: intercetta $\beta_0$ ($P = 0.007$), incertezza sull'esito $\beta_2$ ($P = 0.043$), volatilità fasica $\beta_4$ ($P = 0.006$: negativa nei NT, positiva negli ASD, che rallentano con volatilità elevata) e metavolatilità $\omega_3$ ($P = 0.024$: più alta negli ASD). Nel passaggio da fase stabile a volatile c'è interazione gruppo × tipo di $\alpha$ ($F(1,47) = 9.80, P = 0.003$): gli ASD aggiornano **meno** $\alpha_2$ (probabilità cue-outcome) e **di più** $\alpha_3$ (volatilità ambientale).
- **Pupillometria:** nel contrasto *ground truth* `UE - E` la pupilla si dilata significativamente solo nei NT; nell'analisi computazionale, però, solo gli ASD mostrano una forte relazione positiva tra dimensione pupillare ed errori di previsione pesati per la precisione di terzo livello ($\epsilon_3$), coerente con un'iper-reattività noradrenergica fasica. Nessuna differenza nella dimensione pupillare tonica ($t(23) = 0.36, P = 0.72$).

**Note:**
- in *Results* gli autori riconoscono che risposte più lente e più accurate negli ASD potrebbero riflettere soglie di risposta più alte, e suggeriscono di testare questa ipotesi con Drift Diffusion Model in studi futuri con tassi di errore più elevati.
