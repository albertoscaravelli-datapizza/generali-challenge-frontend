# Generali — materiali della challenge Frontend

Backend mock FastAPI, PDF e istruzioni per la challenge del pilota riservato ai dipendenti Generali. Tu realizzi il frontend in **React e TypeScript**; il backend è fornito. L'impegno previsto è circa **4 ore**.

Leggi la [traccia della challenge](Test_tecnico_Frontend_Developer.md) per requisiti, uso dell'AI e consegna. È la bozza inviata il 6 novembre 2026: approvazione cliente, accessi, strumenti AI, destinatari e scadenza sono ancora da completare. I materiali tecnici, le scelte e le verifiche vanno raccolti nel repository di consegna, insieme al documento Uso dell'AI o allo storico previsto dalla traccia.

## Collocazione e distribuzione

Questo pacchetto completo è mantenuto nel framework in `materials/frontend/`.
Esegui i comandi qui sotto da questa cartella, oppure dalla radice del pacchetto
ZIP estratto. Non occorre clonare un secondo repository.

Il team può preparare lo ZIP dalla radice del framework con:

```bash
python3 scripts/package_frontend_materials.py --output /tmp/generali-frontend-materials.zip
```

Ai partecipanti si fornisce solo questo pacchetto, che contiene backend, PDF e
istruzioni; le rubriche di valutazione e il portale restano nel framework.
Gli accessi e gli altri segnaposto della traccia restano da compilare dal team.

## Avvio del backend

Con Docker e Docker Compose, da `materials/frontend/` nel framework oppure
dalla radice dello ZIP estratto:

```bash
docker compose up --build
```

- API: [http://localhost:8000/api](http://localhost:8000/api)
- Swagger: [http://localhost:8000/docs](http://localhost:8000/docs)
- PDF ammessi: `backend/data/pdfs/bitcoin.pdf`, `unix.pdf`, `attention_is_all_you_need.pdf`.

Usa un'istanza locale per partecipante e mantieni lo stesso hostname (`localhost`) per frontend e backend. La porta 8000 deve essere libera. Per arrestare il backend:

```bash
docker compose down
```

In alternativa, con Python 3.12:

```bash
cd backend
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[test]'
python -m uvicorn src.app:app --reload --host 127.0.0.1 --port 8000
```

Puoi creare il frontend in una sottocartella o in un repository separato. Documenta come impostare l'URL del backend e come avviare entrambe le parti. Per la consegna è richiesto il Dockerfile del frontend; Docker Compose per il frontend è opzionale.

## Login e cookie

`POST /api/auth/login` riceve `{"user_id":"test-user"}` e imposta il cookie HttpOnly `user_id`. Lo user ID deve contenere da 1 a 100 caratteri alfanumerici, trattini o underscore; input invalidi restituiscono 422. Non sono previste password né registrazione.

Le altre API richiedono il cookie. Nelle richieste dal frontend includi le credenziali, ad esempio `credentials: "include"` con `fetch`; il cookie HttpOnly è gestito dal browser. Per mostrare un PDF protetto considera anche il modo in cui il viewer invia il cookie. Se usi un proxy di sviluppo, documentane la configurazione. Non alternare `localhost` e `127.0.0.1` tra frontend e backend.

## API

| Endpoint | Comportamento |
| --- | --- |
| `POST /api/documents/` | Multipart, campo ripetibile `files`. Accetta esclusivamente i contenuti dei tre PDF forniti, riconosciuti con SHA-256; restituisce `documents` con ID e metadati. |
| `GET /api/documents/?limit=20&offset=0` | Lista paginata dei documenti. `limit` tra 1 e 100, `offset` non negativo. |
| `GET /api/documents/{id}` | Metadati di un documento. |
| `GET /api/documents/{id}/file` | PDF da usare per anteprima o download. |
| `POST /api/chat/` | Body `{"query":"Riassumi il documento"}`; risposta `application/x-ndjson`. Query non vuota, massimo 10.000 caratteri. |
| `GET /api/chat/?limit=20&offset=0` | Storico dell'utente indicato dal cookie. Ogni elemento è un singolo scambio domanda/risposta. |
| `GET /api/chat/{id}` | Dettaglio dello scambio, con `query`, `response` e citazioni se presenti. |

Il campo opzionale `history` della richiesta chat è accettato dal modello di input, ma il generatore mock non lo utilizza. Per gli input e gli errori HTTP consulta anche Swagger. Gli eventi dello stream sono descritti sotto.

## Stream NDJSON e citazioni

Ogni riga terminata da newline contiene un oggetto JSON. I blocchi letti dalla rete possono contenere righe parziali o più righe; non coincidono necessariamente con gli eventi.

```json
{"type":"content","delta":"Testo progressivo"}
{"type":"citations","references":[{"document_id":"...","filename":"bitcoin.pdf","page_number":1,"text_quote":"...","bounding_regions":[{"page_number":1,"rects_in":[[1.0,2.0,3.0,0.5]]}]}]}
```

- `content`: aggiungi `delta` alla risposta. Il contenuto comprende Markdown e HTML: la traccia richiede un rendering protetto da XSS.
- `citations`: associa `references` alla risposta della richiesta corretta. Senza documenti caricati questo evento non viene emesso. Una lista di riferimenti può anche essere vuota.
- `error`: un errore del generatore può arrivare come `{"type":"error","message":"..."}` all'interno di una risposta HTTP 200. È distinto da un errore HTTP o di trasporto.
- Non esiste un evento `done`: la fine regolare è la chiusura dello stream. Lo scambio viene salvato nello storico alla fine della generazione; una risposta interrotta non garantisce un record completo nello storico.

Ogni riferimento riporta documento, pagina, citazione testuale e `bounding_regions`. Le pagine sono numerate a partire da 1. Ogni rettangolo `rects_in` è `[x, y, larghezza, altezza]` **in pollici**, con origine in alto a sinistra, e possono esserci più regioni/rettangoli. Non si tratta di coordinate normalizzate tra 0 e 1. Per un overlay considera scala e dimensioni della pagina visualizzata. La traccia ammette anche una rappresentazione comprensibile con coordinate testuali.

## Limiti del mock

- Testi e citazioni sono predefiniti e scelti casualmente: non misurano la pertinenza semantica della domanda o la qualità di un modello AI.
- I documenti sono condivisi nell'istanza; lo storico è filtrato per `user_id`. Il login verifica solo la presenza e il formato di un identificativo, senza autenticazione reale. Ogni partecipante usa la propria istanza locale.
- Documenti e storico sono in memoria e si perdono al riavvio. Non è prevista la cancellazione dei documenti; riavvia il backend per ripartire da uno stato vuoto.
- Lo storico contiene scambi singoli, non conversazioni multi-turno gestite dal backend.
- Un PDF fornito e rinominato viene riconosciuto per contenuto e restituito con il nome canonico. `page_count` contiene il numero di pagine del PDF fornito.

Queste caratteristiche del backend fanno parte del materiale fornito: documentale nel tuo README quando influenzano il comportamento del frontend.

## Verifiche backend

Dopo l'installazione locale con l'extra `test`, dalla cartella `backend`:

```bash
python -m pytest -q
```

La suite verifica login e validazione, protezione delle route, upload, paginazione, recupero PDF anche dopo una rinomina, metadati, streaming con bounding regions e salvataggio nello storico. Sono verifiche API: non sostituiscono le prove del frontend su cookie, rendering, interruzioni e gestione dello stato.

I numeri di pagina dei tre PDF sono metadati del dataset fisso in `backend/src/utils.py`; chi mantiene i materiali deve aggiornarli se sostituisce i PDF.
