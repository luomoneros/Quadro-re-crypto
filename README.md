# Quadro RW cripto

Web app personale che legge la cronologia transazioni di **Binance** e **Coinbase** (CSV o ZIP) e ricava i dati del **quadro RW** per le cripto-attività: anno d'imposta 2025, modello Redditi PF 2026.

È un'unica pagina HTML: non ha un server e non richiede installazione. I CSV vengono letti solo nel browser e non vengono inviati a nessuno.

## Cosa calcola

- Rigo RW per ogni exchange: colonne 1, 3 (codice 21), 5, 6, 7 (valore iniziale), 8 (valore finale), 10 (giorni), 14, 33 e 34 (imposta 2 per mille).
- Rigo RW8: somma dell'imposta di tutti i righi, codice tributo F24 1727.
- Totale Binance + Coinbase.
- Prospetto per moneta: quantità, date, prezzi con la fonte, giorni e imposta.
- PDF per il commercialista e prospetto CSV.

## Uso

1. Apri `index.html` nel browser, oppure la versione pubblicata su GitHub Pages.
2. Scegli **Binance** o **Coinbase** e carica il CSV.
3. Correggi quantità e prezzi segnati "manca".
4. Ripeti con l'altro exchange per avere il totale.
5. Usa **Crea PDF per il commercialista**.

Nella cartella `esempi/` ci sono due CSV inventati per provare l'app.

### Come scaricare i CSV

- **Binance:** dal sito, Cronologia transazioni, Esporta (Generate all statements), tutti i conti e tutte le monete, dalla prima operazione fino ad almeno il 31/12/2025.
- **Coinbase:** dal computer, nome in alto a destra, Reports, Generate Report accanto a Transaction History, formato CSV, tutto il periodo.

## Pubblicare con GitHub Pages

1. Crea un repository e carica il contenuto di questa cartella.
2. In Settings, Pages, scegli "Deploy from a branch", branch `main`, cartella `/ (root)`.
3. Dopo un paio di minuti l'app è disponibile su `https://<utente>.github.io/<repository>/`.

Su un account gratuito GitHub Pages funziona solo con i repository pubblici. Il codice è visibile a tutti, ma i tuoi dati no: restano nel tuo browser. Non caricare mai nel repository i tuoi CSV reali: il `.gitignore` li esclude, tranne quelli nella cartella `esempi/`.

## Prezzi

- **Prezzi integrati:** listini CoinMarketCap e Binance a inizio e fine 2025 per circa 300 monete, e prezzi di singoli giorni recuperati a mano. Sono convertiti in euro al cambio BCE.
- **Dal CSV:** prezzi ricavati dagli scambi del file, compreso il valore in euro indicato da Coinbase.
- **Automatici:** per i prezzi mancanti, un archivio pubblico (currency-api, via jsDelivr).
- **Manuali:** inseriti da te nell'app, salvati solo in questo browser.

## Limiti

- Non calcola le plusvalenze (quadro RT).
- Usa un rigo per exchange, con i giorni pesati sul valore finale: è un criterio prudente.
- Le regole delle colonne vengono da guide di settore, non dalle istruzioni ufficiali.
- Non è una consulenza fiscale: fai verificare il risultato da un CAF o da un commercialista.

## Dipendenze esterne

Caricate solo quando servono: Google Fonts (Archivo), JSZip da cdnjs per i file ZIP, currency-api da jsDelivr per i prezzi.
