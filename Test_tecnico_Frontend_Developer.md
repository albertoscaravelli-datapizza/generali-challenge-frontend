> Bozza della challenge per il pilota Generali, allegata alla mail di Alberto Scaravelli del 6 novembre 2026 e ancora da approvare con il cliente. I segnaposto organizzativi devono essere completati prima della distribuzione. La trasposizione in Markdown conserva il testo della bozza.

# Challenge Tech – Frontend

Generali  |  Challenge Tech per dipendenti Generali

Questa challenge è riservata ai dipendenti Generali che partecipano al pilota. Le istruzioni seguenti spiegano cosa fare, cosa consegnare e come consegnare.

Sviluppa il frontend di una web app di chat integrandolo con il backend fornito. La prova osserva la qualità dell’interfaccia, la gestione dei dati e dello streaming e la capacità di rendere verificabili le risposte del chatbot.

L’utente carica documenti PDF, pone domande e consulta le fonti collegate alle risposte. Il chatbot è simulato dal backend: il tuo compito è costruire l’esperienza utente e integrare correttamente le API.

## Cosa devi fare

- **Login e documenti.** Integra il login simulato tramite user_id e cookie, gestendo gli errori di validazione dello user_id (vuoto, troppo lungo, caratteri non ammessi). Permetti l’upload dei PDF forniti e mostra l’elenco dei documenti. Rendi visibili caricamento, esito ed errori di validazione.

- **Chat e streaming.** Consenti l’invio delle domande e mostra la risposta progressivamente consumando lo stream NDJSON. Gestisci loading, fine dello stream, errori e interruzioni; mantieni coerenti stato, richieste e messaggi.

- **Contenuti e fact checking.** Supporta Markdown e HTML con protezioni contro XSS. Associa a ogni risposta le citazioni ricevute, mostrando nome del documento, pagina e testo di riferimento. Rappresenta le bounding regions sul PDF, su un’anteprima o in una forma alternativa comprensibile, incluse coordinate testuali.

- **Storico delle chat.** Mostra le conversazioni precedenti e consenti di riaprirle. Mantieni coerenti la chat selezionata, i messaggi e le fonti, anche quando arrivano risposte a richieste precedenti.

Il backend è già pronto: integra le sue API e segui il contratto descritto nel README e in Swagger. Puoi sviluppare il frontend in una sottocartella della tua copia del repository o in un repository separato, documentando come avviare entrambe le parti.

## Tempi e strumenti

- **Tempi.** Prevedi circa 4 ore di lavoro effettivo. La scadenza di consegna è indicata nella sezione «Come consegnare».

- **Strumenti AI.** Usa gli strumenti AI aziendali che ti sono stati forniti [ELENCO STRUMENTI AI AZIENDALI FORNITI]. Documenta quali hai utilizzato e per cosa.

## Materiali e preparazione

Il repository dei materiali contiene un backend mock FastAPI, Docker Compose, i PDF da usare nella prova e il README. Le API gestiscono login simulato, upload, chat in streaming, citazioni e storico.

**Repository dei materiali.** [LINK REPOSITORY MATERIALI FRONTEND]

**Modalità di accesso.** [ISTRUZIONI DI ACCESSO AI MATERIALI]

Clona il repository e avvia il backend seguendo il README con Docker Compose. Consulta gli schemi e prova le API nella Swagger UI all’indirizzo http://localhost:8000/docs. Usa i PDF forniti nel percorso indicato dal README; il backend rifiuta file diversi. Prepara il frontend in React e TypeScript, scegliendo liberamente build tool e librerie UI.

## Come usare e documentare l’AI

Usa gli strumenti AI aziendali forniti, nel rispetto delle regole aziendali applicabili. Il documento Uso dell’AI deve rendere comprensibili il loro contributo e le tue verifiche.

- **Strumenti e attività.** Indica strumenti e modelli, quando disponibili, e per quali attività li hai utilizzati.

- **Contributi e decisioni.** Riporta i passaggi significativi: cosa hai chiesto e ottenuto, quali suggerimenti hai accettato, modificato o scartato e perché.

- **Verifiche e limiti.** Spiega come hai controllato i risultati e corretto gli errori. Collega gli esempi al codice, ai test o agli output.

- **Conversazioni.** Se non scrivi il documento, consegna lo storico completo di chat e prompt. Altrimenti indica dove trovarli o riassumi i passaggi utili.

Se non hai usato AI, dichiaralo e motiva brevemente la scelta. Rimuovi credenziali e dati riservati da codice, documenti e chat; usa configurazioni di esempio per i segreti.

## Cosa consegnare

Alla scadenza ci aspettiamo i deliverable elencati qui sotto. Raccoglili in un unico repository GitHub privato, con una struttura leggibile e istruzioni sufficienti a riprodurre la soluzione. Non servono altri allegati oltre al repository e all’email di consegna.

1. **Repository GitHub.** Raccogli tutto il materiale tecnico in un repository privato e dai accesso in lettura a [UTENTE/I GITHUB DA ABILITARE]. Il repository deve contenere:

   - **Codice sorgente.** codice della soluzione, file necessari all’esecuzione e commit o tag definitivo.

   - **Avvio con Docker.** Dockerfile per avviare il frontend. Docker Compose per il frontend è opzionale; documenta comunque come collegarlo al backend fornito.

   - **README.** Indica comandi di installazione e avvio, configurazione dell’URL del backend, gestione dei cookie e istruzioni per riprodurre i flussi principali. Documenta scelte di stato, streaming e visualizzazione dei PDF. Includi decisioni architetturali, limiti e parti non completate.

   - **Evidenze tecniche.** Istruzioni per provare login, upload, streaming, storico e fact-checking, con le verifiche effettuate e i limiti noti.

2. **Uso dell’AI (obbligatorio).** Consegna almeno uno tra: il documento Uso dell’AI, in PDF, DOCX o Markdown, con i contenuti descritti nella sezione «Come usare e documentare l’AI»; oppure lo storico delle chat e dei prompt usati con gli strumenti AI (esportazione, link accessibile ai revisori o estratti). Inseriscilo nel repository.

## Come consegnare

**Impegno stimato:** circa 4 ore di lavoro

**Scadenza:** [DATA E ORA DI CONSEGNA — FUSO ORARIO]

**Visibilità del repository:** [VISIBILITÀ RICHIESTA]

**Utenti da abilitare:** [UTENTI GITHUB DA ABILITARE]

**Destinatario email:** [EMAIL DI CONSEGNA]

**Destinatari in copia:** [EMAIL IN CC, SE PREVISTE]

**Prepara il repository.** Carica codice, Dockerfile, eventuale Compose e tutti i materiali richiesti. Verifica le istruzioni partendo da una copia pulita del progetto.

**Concedi gli accessi.** Imposta la visibilità indicata e abilita gli utenti GitHub riportati sopra. Verifica che anche eventuali link alle chat siano accessibili ai revisori.

**Identifica la consegna.** Indica il commit o tag definitivo, per rendere riconoscibile la versione da consegnare.

**Invia l’email.** Usa i destinatari indicati e l’oggetto “Generali Challenge Frontend Engineer - [NOME COGNOME O ID PARTECIPANTE]”. Inserisci link al repository, commit o tag, percorso del documento Uso dell’AI o link allo storico delle chat e limitazioni utili per l’avvio.

Prima di inviare, controlla che tutti i link funzionino, i materiali siano presenti e le istruzioni consentano di riprodurre la soluzione.
