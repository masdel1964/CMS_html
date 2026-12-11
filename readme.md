# Monitoraggio pubblico delle macchine

Questa directory contiene la pagina pubblica che mostra gli stati correnti delle macchine, con stabilimento, reparto e colore dello stato. La pagina utilizza file locali e non richiede Laravel per visualizzare i dati.

## File

- `stato_macchine.html`: pagina del monitor, con schermo intero e paginazione automatica.
- `stato_macchine.css`: stili della pagina.
- `logo_cms.png`: logo visualizzato nella pagina.
- `logo_default.png`: logo predefinito conservato nella directory, non utilizzato dalla pagina.
- `stato_macchine.json`: dati pubblici generati dallo script dello scanner; non modificarli manualmente.
- `stato_macchine_config.json`: configurazione dell'intervallo di lettura del JSON e del file del logo.

## Visualizzazione

Se Apache è configurato con l'alias `/monitor/` verso `/var/www/html/`, aprire `http://lrvl.cmsspa.it/monitor/stato_macchine.html`. Il browser deve poter raggiungere il server; la pagina e i file JSON devono essere serviti tramite HTTP.

## Frequenza di lettura

In `stato_macchine_config.json`, `refresh_seconds` indica l'intervallo in secondi, da 1 a 86400. Per esempio:

```json
{
  "refresh_seconds": 10,
  "logo_file": "logo_cms.png"
}
```

Il parametro `logo_file` indica il nome del file immagine nella stessa directory; per cambiarlo, copiare qui il nuovo logo e indicarne il nome. La pagina rilegge la configurazione a ogni ciclo. Se il valore non è valido o il file non è disponibile, mantiene l'ultimo intervallo valido; quello iniziale è 10 secondi. Questo intervallo non aggiorna il JSON: determina solo ogni quanto il browser lo rilegge.

## Aggiornamento dei dati

Lo script `/home/master/scan-machine/scripts/stato_macchine_json.py` legge in sola lettura dal database scanner gli intervalli di `SCN_work_unit_state` con `ended_at IS NULL`. Recupera i nomi e i colori da `SCN_state` e scrive `stato_macchine.json` in modo atomico. La data mostrata nella pagina indica quando è stato generato il file, non necessariamente l'ultima osservazione di ogni macchina.

Per eseguirlo manualmente:

```bash
/home/master/scan-machine/.venv/bin/python /home/master/scan-machine/scripts/stato_macchine_json.py
```

Lo script usa la configurazione del database nel file `.env` del progetto scanner. Il servizio `scan-machine-json.service`, installato e avviato con `/home/master/scan-machine/start`, aggiorna il file periodicamente. Il parametro `JSON_INTERVAL_SECONDS` in `/home/master/scan-machine/parameters.conf` imposta l’intervallo in secondi; riavviare il servizio dopo una modifica. La pagina non avvia lo script. Se la lettura del database o la scrittura fallisce, resta disponibile l'ultimo JSON generato correttamente. L'utente che esegue lo script deve poter scrivere nella directory `/var/www/html`.
