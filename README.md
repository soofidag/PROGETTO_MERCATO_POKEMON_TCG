# PROGETTO_MERCATO_POKEMON_TCG
# Pokémon TCG Price Analysis — Analisi del Mercato Italiano e Inglese (Cardmarket)

## 📌 Panoramica del Progetto

Questo progetto analizza il mercato secondario europeo delle carte collezionabili Pokémon (*Pokémon TCG*) per individuare i fattori che maggiormente influenzano il prezzo di vendita su **Cardmarket** (valuta in euro, carte non gradate).

Dopo una fase preliminare di test mirata all'espansione *Scarlatto e Violetto 151*, l'analisi è stata estesa all'intero catalogo raccolto tramite le API e i database di **TCGdex**, coprendo **415 espansioni** e oltre **62.200 carte** (ridotte a **58.308** record validi dopo il processo di data cleaning).

### Obiettivi Tecnici
* Raccogliere, strutturare e ripulire un dataset completo delle carte Pokémon e delle relative quotazioni europee.
* Analizzare le caratteristiche delle carte (rarità, espansione, tipologia, illustratore, HP, data di rilascio) e la distribuzione dei prezzi.
* Individuare pattern visivi e statistici tramite Exploratory Data Analysis (EDA).
* Applicare modelli di **Machine Learning supervisionato** (regressione/predizione dei prezzi) e tecniche di **clustering** per segmentare il mercato.

---

## 📁 Struttura della Repository

La repository è organizzata in cartelle numerate per separare chiaramente documentazione, dati grezzi, dataset elaborati, codice e output:

```text
PROGETTO_MERCATO_POKEMON_TCG/
├── 01_Documentazione/
│   └── README_Progetto.docx                # Documento iniziale di specifica del progetto
├── 02_Dataset_Originali/
│   ├── pokemon_cards_completo.csv          # Dataset grezzo completo (62.257 righe, 23 colonne)
│   ├── pokemon_expansions.csv              # Elenco delle 415 espansioni raccolte
│   ├── espansioni_completate.txt           # Log delle espansioni processate
│   ├── errori_raccolta.csv                 # Log degli errori riscontrati durante lo scraping/API
│   └── report_qualita_dataset_originale.csv
├── 03_Dataset_Puliti/
│   ├── pokemon_cards_pulito.csv            # Dataset pulito pronto per analisi e ML (58.308 righe, 28 colonne)
│   ├── riepilogo_espansioni.csv            # Statistiche aggregate per espansione
│   ├── righe_eliminate_pulizia.csv         # Tracciamento dei record scartati in fase di cleaning
│   ├── duplicati_da_esaminare.csv          # Verifica e gestione dei record duplicati
│   ├── report_qualita_dataset.csv
│   └── report_qualita_finale.csv
├── 04_Codice_Python/
│   ├── 01_Raccolta_Dati_Pokemon_TCG.ipynb          # Estrazione dati da TCGdex e costruzione dataset
│   ├── 02_Analisi_Esplorativa_Pokemon_TCG.ipynb    # Pulizia, EDA e generazione visualizzazioni
│   └── 03_Machine_Learning_aggiornato.ipynb        # Modelli supervisionati e clustering
├── 05_Grafici_Risultati/
│   └──                                             # Tabelle riassuntive e output dei risultati
└── README.md                                       # Documentazione principale della repository
```
## 🛠️ Metodologia e Pipeline di Lavoro

1. **Raccolta Dati (`01_Raccolta_Dati_Pokemon_TCG.ipynb`)**: Interrogazione delle fonti TCGdex per estrarre metadati delle carte, espansioni e prezzi medi/trend di mercato su Cardmarket.
2. **Data Cleaning & Preprocessing (`02_Analisi_Esplorativa_Pokemon_TCG.ipynb`)**: Gestione dei valori nulli, rimozione di duplicati e anomalie (con tracciamento completo in `03_Dataset_Puliti/`), feature engineering e preparazione del dataset finale.
3. **Exploratory Data Analysis & Visualizzazione**: Studio delle distribuzioni di prezzo, analisi per rarità, espansione e illustratore, con produzione di grafici rifiniti per la comunicazione dei risultati.
4. **Machine Learning & Clustering (`03_Machine_Learning_aggiornato.ipynb`)**: Addestramento e valutazione di modelli predittivi sul prezzo delle carte e segmentazione tramite clustering non supervisionato.

---

## 👥 Team e Suddivisione dei Compiti

Il progetto è stato realizzato da un team di 3 membri:

* **Sofia D’Ugo (Data Engineering, Rifinitura Visualizzazioni & Gestione Repository)**:
  * **Raccolta e Pulizia Dati**: Estrazione dei dati completi, data cleaning, controllo qualità e creazione dei dataset puliti (`02_Dataset_Originali` e `03_Dataset_Puliti`).
  * **Rifinitura Grafici**: Revisione e ottimizzazione estetica e comunicativa delle visualizzazioni prodotte dal Membro 2..
  * **Organizzazione Repository & Documentazione**: Strutturazione delle cartelle di progetto, gestione della repository GitHub e stesura del `README.md`.

* **Desiré Forzani (Exploratory Data Analysis & Data Visualization)**:
  * **Analisi Esplorativa (EDA)**: Sviluppo delle analisi statistiche ed esplorative sul dataset completo.
  * **Creazione Grafici**: Progettazione e generazione dei grafici principali dell'analisi.

* **Beatrice Cucchi (Machine Learning & Clustering)**:
  * **Modellazione Predittiva e Segmentazione**: Sviluppo della pipeline di Machine Learning supervisionato e degli algoritmi di clustering (`03_Machine_Learning_aggiornato.ipynb`), con analisi e interpretazione delle metriche dei modelli.

* **Attività Condivisa (Tutti e 3 i membri)**:
  * **Presentazione Finale**: Progettazione, impaginazione e realizzazione collaborativa della presentazione su Canva.

---

## 💻 Tecnologie e Fonti Utilizzate

* **Linguaggio & Ambiente**: Python 3, Jupyter Notebook / Google Colab
* **Librerie Python**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`
* **Fonti Dati**: TCGdex API & Database (quotazioni europee Cardmarket in EUR)
* **Design & Presentazione**: Canva
* **Versioning**: Git & GitHub
