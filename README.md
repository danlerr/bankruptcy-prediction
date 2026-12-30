# Previsione della bancarotta aziendale

Progetto per il corso di *Data Analytics and Data Driven Decision* (Università dell'Aquila).

L'obiettivo è prevedere se un'azienda fallirà a partire dai suoi indicatori di bilancio. È un problema di classificazione binaria.

## Dataset

[Taiwanese Bankruptcy Prediction](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction) (UCI Machine Learning Repository), con dati del Taiwan Economic Journal dal 1999 al 2009.

- **Righe:** 6819, ognuna con i dati di bilancio di un'azienda in un certo anno
- **Colonne:** 95 indicatori finanziari e il target
- **Target (`Bankrupt?`):** 1 se l'azienda è fallita, 0 se non è fallita
- **Sbilanciamento:** le aziende fallite sono 220, il 3,2% del totale

## Contenuto del repository

| File | Contenuto |
|---|---|
| [`data/data.csv`](data/data.csv) | il dataset |
| [`docs/dataset_description.md`](docs/dataset_description.md) | descrizione del dataset |
| [`docs/project_work_guidelines.md`](docs/project_work_guidelines.md) | linee guida del progetto |
| [`main.ipynb`](main.ipynb), | notebook di lavoro: esplorazione dei dati e prove sui modelli |

## Struttura dell'analisi

1. Descrizione del dataset
2. Pulizia dei dati
3. Analisi esplorativa
4. Analisi principale: obiettivo e metodi
5. Sintesi dei risultati
6. Risultati dettagliati
7. Conclusioni

## Come eseguire i notebook

Versione consigliata: Python 3.12.

```bash
git clone https://github.com/danlerr/DataAnalytics_project.git
cd DataAnalytics_project
python -m pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn ipykernel
```