# Riammissione a 6 mesi nei pazienti con scompenso cardiaco

Progetto per il corso *Statistical Learning for Health Data* (Prof. Manuela Ferrario).

L'obiettivo è prevedere quali pazienti ricoverati per scompenso cardiaco verranno riammessi in ospedale entro 6 mesi dalla dimissione, e capire quali caratteristiche cliniche e di laboratorio sono associate alla riammissione.

## Dati

Il dataset è retrospettivo: 2.008 pazienti ricoverati in un ospedale del Sichuan (Cina) tra il 2016 e il 2019. Fonte: [Heart Failure Zigong, PhysioNet](https://www.physionet.org/content/heart-failure-zigong/1.3/).

I dati non sono inclusi in questo repository. Per ottenerli, segui le indicazioni sulla pagina PhysioNet del dataset. Dai notebook sono stati rimossi gli output e gli indici riferiti a singoli pazienti.

| Passaggio | Pazienti |
|---|---:|
| Dataset iniziale | 2.008 |
| Esclusi i deceduti in ospedale | 1.994 |
| Esclusi anche i deceduti entro 6 mesi (analisi principale) | 1.946 |

## Notebook, in ordine di lettura

| File | Contenuto |
|---|---|
| [`01_exploratory_analysis.ipynb`](01_exploratory_analysis.ipynb) | Prime analisi esplorative: classi NYHA e Killip, pressione sistolica, tipo di scompenso |
| [`02_data_preparation.ipynb`](02_data_preparation.ipynb) | Selezione delle variabili, valori mancanti, farmaci, pulizia degli errori e outlier. Produce il dataset finale |
| [`03_correlation_analysis.ipynb`](03_correlation_analysis.ipynb) | Correlazioni tra variabili continue, per individuare quelle ridondanti |
| [`04_readmission_models.ipynb`](04_readmission_models.ipynb) | Confronto tra modelli, tuning, importanza delle variabili e valutazione finale |

Nel testo dei notebook, `script1` indica `01_exploratory_analysis.ipynb`.

## Metodo

1. **Preparazione dei dati:** esclusione delle variabili con troppi valori mancanti, poco variabili o ridondanti, imputazione con la mediana e correzione dei valori implausibili.
2. **Definizione dell'outcome:** confronto tra tre strategie, cioè riammissione o decesso (A), solo sopravvissuti (B) e rischi competitivi a tre classi (C). La strategia B è l'analisi principale.
3. **Confronto tra modelli:** regressione logistica, Random Forest, Gradient Boosting e SVM, con cross-validation stratificata a 5 fold.
4. **Tuning:** ottimizzazione dell'F2-score, che dà più peso al recall perché non individuare un paziente a rischio è l'errore più costoso.
5. **Interpretazione:** valori SHAP, coefficienti della regressione logistica e mRMR.

## Risultati

Il modello scelto è una regressione logistica con penalità L1 (C = 0,1), valutata con tutte le 41 variabili e in una versione ridotta a 12.

| Metrica | CV, 41 variabili | CV, 12 variabili | Test, 41 variabili | Test, 12 variabili |
|---|---:|---:|---:|---:|
| AUC | 0,659 | 0,654 | 0,683 | 0,674 |
| Recall (riammessi) | 0,638 | 0,621 | 0,684 | 0,658 |
| F1 pesato | 0,620 | 0,619 | 0,663 | 0,632 |
| Balanced accuracy | 0,619 | 0,616 | 0,663 | 0,633 |

*CV: cross-validation a 5 fold. Test: 390 pazienti (20%). Il tuning è stato fatto sull'intera coorte, quindi i valori sul test possono essere ottimistici.*

La capacità predittiva è moderata. Tra le variabili più stabili:

- **associate a un rischio maggiore:** scompenso biventricolare, classe NYHA più alta, degenza più lunga, malattia renale cronica moderata-grave, diabete;
- **associate a un rischio minore:** misura ecocardiografica del ventricolo sinistro registrata, pressione sistolica più alta.

Sono associazioni, non effetti causali.

## Come eseguire i notebook

```bash
pip install jupyter pandas numpy scipy matplotlib seaborn scikit-learn mlxtend shap mrmr_selection optuna
jupyter notebook
```

1. Metti `dat.csv` (dati clinici) e `dat_md.csv` (farmaci) nella cartella principale del repository.
2. Esegui `02_data_preparation.ipynb`: salva `data_final.csv` e `X_no_drugs.csv`.
3. Rinomina `X_no_drugs.csv` in `data_no_drugs.csv`, il nome che `03` e `04` si aspettano.
4. Esegui `03_correlation_analysis.ipynb` e `04_readmission_models.ipynb`.

Il file `.gitignore` esclude i CSV, così i dati non vengono caricati per sbaglio.
