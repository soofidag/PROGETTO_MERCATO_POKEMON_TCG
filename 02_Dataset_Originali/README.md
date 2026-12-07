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

I dataset sono archiviati nella cartella Google Drive del progetto e vengono utilizzati dai notebook Google Colab.

Per eseguire i notebook è necessario disporre dei dataset originali e puliti. Chi non ha accesso alla cartella Drive condivisa può utilizzare i file presenti nel repository oppure ricreare i dataset eseguendo il primo notebook (`01_Raccolta_Dati_Pokemon_TCG.ipynb`).

La raccolta dei dati avviene tramite le API di TCGdex e richiede circa 2 ore per completare il recupero di tutte le espansioni e delle relative carte.

Una volta generati, i dataset vengono salvati nel proprio Google Drive e possono essere utilizzati per eseguire i notebook successivi.

È importante mantenere la struttura delle cartelle prevista dal progetto oppure aggiornare nel codice i percorsi di accesso ai file.
