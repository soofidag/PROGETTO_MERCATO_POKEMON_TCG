# 04_Codice_Python

Questa cartella contiene i notebook Python sviluppati tramite Google Colab per la raccolta, la preparazione e l'analisi dei dati relativi al mercato delle carte Pokémon TCG.

I notebook seguono le diverse fasi del progetto e utilizzano i dataset salvati nelle cartelle dedicate di Google Drive.
## Apertura dei notebook in Google Colab

I notebook possono essere aperti direttamente in Google Colab tramite i seguenti collegamenti:

- [01_Raccolta_Dati_Pokemon_TCG.ipynb](https://colab.research.google.com/github/soofidag/PROGETTO_MERCATO_POKEMON_TCG/blob/main/04_Codice_Python/01_Raccolta_Dati_Pokemon_TCG.ipynb)
- [02_Analisi_Esplorativa_Pokemon_TCG.ipynb](https://colab.research.google.com/github/soofidag/PROGETTO_MERCATO_POKEMON_TCG/blob/main/04_Codice_Python/02_Analisi_Esplorativa_Pokemon_TCG.ipynb)
- [03_Machine_Learning_Pokemon_TCG.ipynb](https://colab.research.google.com/github/soofidag/PROGETTO_MERCATO_POKEMON_TCG/blob/main/04_Codice_Python/03_Machine_Learning_Pokemon_TCG.ipynb)

Per modificare ed eseguire un notebook, è possibile crearne una copia nel proprio Google Drive tramite Google Colab.

Per eseguire correttamente le analisi è necessario collegare il proprio Google Drive e configurare i percorsi dei dataset. Chi non dispone dei dataset può generarli eseguendo il primo notebook, che raccoglie i dati tramite le API di TCGdex in circa 2 ore.
## Notebook

### 01_Raccolta_Dati_Pokemon_TCG.ipynb

Si occupa della raccolta e della preparazione iniziale dei dati tramite le API di TCGdex.

Le principali attività sono:
- Recupero dell'elenco delle espansioni e delle relative carte, in italiano e inglese.
- Costruzione del dataset originale.
- Controllo della qualità dei dati e individuazione dei duplicati.
- Pulizia e normalizzazione di rarità, categorie, varianti e altre caratteristiche delle carte.
- Esportazione del dataset pulito e confronto tra dati originali e puliti.

Output principale: `pokemon_cards_completo.csv` e `pokemon_cards_pulito.csv`.

### 02_Analisi_Esplorativa_Pokemon_TCG.ipynb

Analizza il dataset pulito per individuare le principali caratteristiche e le differenze nei prezzi delle carte.

Le analisi comprendono:
- Panoramica del dataset e statistiche descrittive.
- Distribuzione dei prezzi e confronto tra carte italiane e inglesi.
- Analisi dei prezzi in relazione a rarità, varianti ed espansioni.
- Individuazione dei Pokémon e degli illustratori associati ai prezzi più elevati.
- Analisi dell'andamento dei prezzi in base all'anno di uscita.
- Analisi delle correlazioni tra le variabili numeriche.

I risultati vengono rappresentati attraverso grafici e tabelle, salvati nella cartella `05_Grafici_Risultati`.

Il notebook esporta inoltre alcuni file di supporto utilizzati nelle analisi successive.

### 03_Machine_Learning_Pokemon_TCG.ipynb

Applica tecniche di Machine Learning per analizzare i prezzi e individuare gruppi di carte con caratteristiche simili.

Il notebook comprende due attività principali.

**1. Modelli di regressione**

- Preparazione delle variabili numeriche e categoriche.
- Suddivisione dei dati in training set e test set.
- Applicazione della Regressione Lineare e della Random Forest.
- Confronto delle prestazioni attraverso metriche ed errori di previsione.
- Analisi dell'importanza delle variabili utilizzate dai modelli.

**2. Clustering con K-Means**

- Raggruppamento delle carte in base all'anno di uscita e al livello di rarità.
- Valutazione del numero di cluster attraverso i metodi Elbow e Silhouette.
- Visualizzazione e descrizione dei gruppi individuati.
- Analisi successiva dei prezzi per cluster, senza utilizzare il prezzo nella costruzione dei gruppi.
- Approfondimento sui Pokémon con i prezzi più elevati.
- Individuazione delle caratteristiche che distinguono maggiormente i cluster.

Le analisi vengono svolte separatamente per le carte italiane e inglesi.

## Ordine di esecuzione

I notebook devono essere eseguiti nell'ordine indicato:

1. Raccolta e pulizia dei dati.
2. Analisi esplorativa.
3. Applicazione dei modelli di Machine Learning.

Le fasi successive utilizzano i dataset prodotti nelle fasi precedenti.

## Ambiente di esecuzione

I notebook sono progettati per Google Colab e utilizzano Google Drive per leggere e salvare i file del progetto.

È necessario:
- Disporre dell'accesso alla cartella Google Drive condivisa del progetto.
- Autorizzare il collegamento a Google Drive all'avvio dei notebook.
- Mantenere la struttura delle cartelle prevista dal progetto.

Per installare le librerie necessarie fare riferimento al file `requirements.txt` presente nella cartella principale della repository.
