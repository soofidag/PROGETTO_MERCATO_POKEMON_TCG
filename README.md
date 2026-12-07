# Pokémon TCG Price Analysis
## Analisi del mercato italiano e inglese delle carte Pokémon su Cardmarket

## 1. Panoramica del progetto

Il progetto analizza il mercato secondario europeo delle carte collezionabili Pokémon (Pokémon TCG), con l'obiettivo di individuare i fattori che maggiormente influenzano il prezzo delle carte su Cardmarket, considerando quotazioni in euro e carte non gradate.

Dopo una fase preliminare di test sull'espansione Scarlatto e Violetto 151, l'analisi è stata estesa al catalogo raccolto tramite le API e i database di TCGdex.

Il dataset comprende 415 espansioni e oltre 62.200 record iniziali, ridotti a 58.308 record validi dopo il processo di data cleaning.

## 2. Obiettivi

- Raccogliere, strutturare e ripulire i dati relativi alle carte Pokémon e alle rispettive quotazioni di mercato.
- Analizzare le caratteristiche delle carte, tra cui rarità, espansione, tipologia, illustratore, HP e data di rilascio.
- Studiare la distribuzione dei prezzi e le relazioni tra le variabili attraverso l'analisi esplorativa dei dati (EDA).
- Applicare modelli di Machine Learning supervisionato per la previsione dei prezzi.
- Utilizzare tecniche di clustering per individuare gruppi e segmenti di mercato.
- Interpretare i risultati e individuare le variabili maggiormente rilevanti.

## 3. Struttura della repository

La repository è organizzata in cartelle numerate:

- `01_Documentazione/`: documentazione iniziale e materiali di riferimento.
- `02_Dataset_Originali/`: descrizione e collegamento ai dataset originali conservati su Google Drive.
- `03_Dataset_Puliti/`: descrizione e collegamento ai dataset elaborati conservati su Google Drive.
- `04_Codice_Python/`: notebook Google Colab utilizzati per raccolta dati, analisi esplorativa e Machine Learning.
- `05_Grafici_Risultati/`: grafici, tabelle e risultati delle analisi.
- `06_Relazione_Finale/`: relazione conclusiva del progetto.

I dataset sono conservati su Google Drive per evitare duplicazioni e mantenere una gestione centralizzata dei dati.

## 4. Metodologia e pipeline di lavoro

### 4.1 Raccolta dei dati

Notebook: `01_Raccolta_Dati_Pokemon_TCG.ipynb`

Interrogazione delle fonti TCGdex per raccogliere informazioni sulle carte, sulle espansioni e sui prezzi di mercato Cardmarket.

### 4.2 Data Cleaning e Preprocessing

Notebook: `02_Analisi_Esplorativa_Pokemon_TCG.ipynb`

- Gestione dei valori mancanti.
- Individuazione e gestione dei duplicati.
- Analisi della qualità dei dati.
- Preparazione del dataset per le analisi successive.

### 4.3 Exploratory Data Analysis e visualizzazione

Studio delle distribuzioni dei prezzi e delle relazioni con caratteristiche quali rarità, espansione, illustratore e lingua.

### 4.4 Machine Learning e Clustering

Notebook: `03_Machine_Learning_aggiornato.ipynb`

Applicazione di modelli di regressione per la previsione dei prezzi e di algoritmi di clustering per la segmentazione delle carte.

### 4.5 Valutazione dei risultati

Confronto delle prestazioni dei modelli, analisi degli errori e interpretazione delle variabili rilevanti.

## 5. Dataset

I dataset originali e quelli elaborati sono conservati su Google Drive.

- Dataset originali: https://drive.google.com/drive/folders/1LON9A5F0xXyU5fmuoHgNLMPB0Npx_jg9?usp=sharing
- Dataset puliti: https://drive.google.com/drive/folders/14dshGPmhBF7V2plmdL1WBFxIHu5LDZ-2?usp=sharing

I notebook accedono ai dati tramite Google Colab e il collegamento a Google Drive.

## 6. Tecnologie utilizzate

- Linguaggio: Python 3.
- Ambiente: Google Colab e Jupyter Notebook.
- Elaborazione dati: pandas, NumPy.
- Visualizzazione: Matplotlib, Seaborn.
- Machine Learning: scikit-learn.
- Fonti dati: TCGdex API e quotazioni Cardmarket.
- Versionamento e collaborazione: Git e GitHub.
- Presentazione: Canva.

Per installare le librerie Python, consultare il file `requirements.txt`.

## 7. Team e suddivisione dei compiti

Il progetto è stato realizzato da un gruppo di tre componenti.

### Sofia D'Ugo
Data Engineering, rifinitura visualizzazioni e gestione repository.

- Raccolta e pulizia dei dati.
- Controllo della qualità dei dataset.
- Revisione e rifinitura dei grafici.
- Organizzazione della repository GitHub e documentazione.

### Desiré Forzani
Exploratory Data Analysis e Data Visualization.

- Analisi statistica ed esplorativa del dataset.
- Progettazione e realizzazione dei grafici principali.

### Beatrice Cucchi
Machine Learning e Clustering.

- Sviluppo dei modelli predittivi.
- Applicazione degli algoritmi di clustering.
- Valutazione e interpretazione dei risultati.

### Attività condivise

Tutti i componenti hanno collaborato alla progettazione e realizzazione della presentazione finale su Canva.

## 8. Stato del progetto

La repository viene aggiornata progressivamente con il codice, i risultati e la documentazione finale.# PROGETTO_MERCATO_POKEMON_TCG

