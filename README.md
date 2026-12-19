# Tesi Magistrale - Modelli congiunti di apprendimento e accumulo di evidenza

**Relatrice:** Margherita Calderan  
**Correlatore:** Livio Finos

## Obiettivo
Studio e applicazione (in approccio frequentista e bayesiano) di modelli che uniscono un modello percettivo/di apprendimento della volatilità e un modello di accumulo di evidenza (EAM) su tempi di reazione e scelte.

## Nota metodologica
Applicazione della funzione di link all'intero predittore lineare invece che alla sola intercetta:
- Esempio soglia: `a_t = exp(α + β·x_t)` invece di `exp(α) + β·x_t`

## Struttura repository
- `/notes`: appunti incontri e riassunti letteratura
- `/code`: script R e Stan


