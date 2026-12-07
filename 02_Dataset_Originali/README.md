# 02_Dataset_Originali

Questa cartella è dedicata ai dataset originali raccolti durante la fase di acquisizione dei dati.

## Contenuto

I dati comprendono:

- Dataset completo delle carte Pokémon raccolte.
- Elenco delle espansioni analizzate.
- Log delle espansioni elaborate.
- Log degli eventuali errori di raccolta.
- Report iniziali sulla qualità dei dati.

## Archiviazione

I file originali, data la dimensione, sono conservati su Google Drive e non vengono caricati direttamente su GitHub.

**Link alla cartella Google Drive:**

https://drive.google.com/drive/folders/1LON9A5F0xXyU5fmuoHgNLMPB0Npx_jg9?usp=sharing

## Accesso ai dati

I dataset originali e puliti sono archiviati nel Google Drive condiviso del progetto e non sono inclusi nella repository GitHub.

Per eseguire i notebook è quindi necessario disporre dei dataset. Chi non ha accesso alla cartella Google Drive condivisa può generarli autonomamente eseguendo il primo notebook (`01_Raccolta_Dati_Pokemon_TCG.ipynb`).

Il notebook raccoglie i dati tramite le API di TCGdex e ricostruisce i dataset originali e puliti. Il processo completo richiede circa 2 ore.

I file generati vengono salvati nel proprio Google Drive e possono essere utilizzati per eseguire i notebook successivi.

È necessario mantenere la struttura delle cartelle prevista dal progetto oppure aggiornare nel codice i relativi percorsi di accesso ai file.
