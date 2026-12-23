# ML cube Platform — Scaletta della documentazione

## Homepage

Due percorsi di ingresso rimandano alle stesse guide, con collegamenti diretti alle sezioni pertinenti.

- **Understand & Explore** — Interpretare i risultati, esplorare le dashboard e valutare l’impatto sul business.
- **Build & Configure** — Creare un progetto, collegare i dati, configurare il monitoraggio e integrare l’SDK.

Offrire a entrambi i percorsi un accesso diretto a **Explore a Demo Project** per provare la piattaforma prima di collegare i propri dati.

## Navigazione proposta

### Getting Started

- Platform Overview
- Key Concepts
- Demo Projects
  - Choose a Demo Project
  - Create & Explore a Demo Project
- First Model Monitoring Project
- First RAG Evaluation

### Deployment Options

- Deployment Overview
- SaaS – ML cube Cloud
- Edge – [Siemens Industrial Edge](md-docs/edge/siemens_industrial_edge.md)
- On-Premises

### Platform Setup

- Companies & Projects
- Tasks & Models
- Data Schema
- Data Ingestion
- Integrations

### Model Monitoring

- Monitoring Overview
- Data & Prediction Drift
- Performance Evaluation
- Novelty Detection
- Segments
- Detection Events & Rules

### Root Cause Analysis

- Drift Explainability
- Dynamic Clustering

### Model Improvement

- Active Learning
- Data Labeling
- Retraining

### GenAI & LLM Evaluation

- RAG Evaluation
- Online Evaluation
- Multi-Turn Analysis
- LLM Security
- Topic Modeling

### Business Monitoring

- Business Metrics
- KPI Configuration
- Business Performance Analysis

### Data Exploration & Analytics

- Data Explorer
- Sample Exploration
- Dashboards

### Administration & Governance

- Users, Roles & Permissions
- LLM Usage & Limits
- Provider Credentials
- Data & Report Exports

### Guides & Use Cases

- How-to Guides
- End-to-end Examples
- Example Notebooks

### Developer Reference

- Python SDK
- REST API

### Resources

- Glossary
- Troubleshooting & FAQ
- Release Notes

## Struttura delle pagine

### Demo Projects, guide e notebook

Usare gli stessi progetti demo come filo conduttore tra concetti, operazioni singole e flussi completi.

- **Demo Projects** — Per ogni demo indicare lo scenario, la domanda a cui risponde, i moduli da esplorare e i link alle guide e agli eventuali notebook associati.
- **Key Concepts** — Affiancare a ogni concetto un esempio osservabile in una demo. Per il drift, mostrare quali distribuzioni confrontare e come interpretare la differenza.
- **How-to Guides** — Partire da una demo e guidare l’utente in una singola operazione, indicando il risultato atteso. Ad esempio, aprire un Detection Event e individuare il segmento interessato.
- **End-to-end Examples** — Seguire un caso dall’obiettivo iniziale alla decisione finale. Collegare i passaggi nella Web App alle sezioni del notebook pertinente, quando disponibile. Precisare se il notebook usa la demo o ricrea lo scenario da zero.
- **Example Notebooks** — Raccogliere i notebook forniti da ML cube con link alla fonte, prerequisiti, istruzioni di esecuzione e rimandi ai percorsi collegati.

### Deployment Overview

Confrontare le tre modalità in una tabella per infrastruttura, localizzazione dei dati, connettività, installazione, manutenzione, aggiornamenti, funzionalità disponibili e responsabilità di ML cube e del cliente.

### Singola modalità di deployment

1. Overview
2. Architecture
3. Requirements
4. Installation & Setup
5. Configuration
6. Updates & Maintenance
7. Supported Features & Limitations
8. Troubleshooting

### Singola funzionalità

1. Overview & Use Cases
2. Prerequisites
3. Using the Web App
4. Understanding Results & Examples
5. Technical Details & Limitations
6. SDK & API
7. Related Features

Quando la disponibilità varia tra ambienti, indicare in apertura le modalità supportate con i badge **ML cube Cloud**, **Siemens Industrial Edge** e **On-Premises**.

## Scaletta dettagliata dei contenuti

I titoli seguono l’ordine della navigazione proposta. I punti sotto ogni voce descrivono i contenuti da sviluppare nella pagina. Gli esempi di flusso vanno associati alle demo e ai notebook pertinenti del catalogo ML cube.

### Homepage

#### Understand & Explore
- Scegliere una domanda da cui partire, ad esempio «Quali clienti risentono del calo di qualità del modello?».
- Aprire una dashboard demo, interpretare un indicatore e passare dal dato aggregato ai campioni che meritano un approfondimento.

#### Build & Configure
- Scegliere il deployment e verificare accessi, dati e strumenti necessari.
- Scegliere il primo percorso tra monitoraggio di un modello e valutazione RAG, con accesso alla guida Web App e al notebook pertinente.

#### Explore a Demo Project
- Presentare uno scenario per ciascun obiettivo, indicando il risultato osservabile e i dati già pronti.
- Collegare la scelta della demo al primo esercizio guidato e al relativo percorso completo.

### Getting Started

#### Platform Overview
- Presentare i problemi affrontati dalla piattaforma e le decisioni che supporta per ciascun ruolo.
- Seguire un esempio dal caricamento dei dati alla rilevazione di un problema, fino alla valutazione dell’intervento.
- Mostrare dove trovare progetti, moduli, risultati e impostazioni nella Web App.

#### Key Concepts
- Rappresentare le relazioni tra company, progetto, task e modello con un esempio demo.
- Distinguere campione, batch, dati storici, riferimento e produzione lungo una linea temporale.
- Collegare target, metrica, segmento, soglia e Detection Event in un caso concreto.

#### Demo Projects
- Presentare il catalogo per caso d’uso, tipo di dato e modulo esplorabile.
- Spiegare cosa contiene un progetto demo, quali operazioni sono disponibili e come viene trattato nelle quote di abbonamento.

##### Choose a Demo Project
- Confrontare le demo per obiettivo, dati inclusi, prerequisiti e risultato da osservare.
- Associare a ogni demo una guida breve, un percorso completo e gli eventuali notebook.

##### Create & Explore a Demo Project
- Mostrare dove selezionare **Demo Project**, scegliere il modello di progetto e avviare la creazione.
- Aprire il task suggerito, individuare un risultato già disponibile e interpretarlo con una domanda guidata.

#### First Model Monitoring Project
- Scegliere un task, collegare i dati e identificare il modello e il riferimento.
- Configurare una metrica, caricare un batch di produzione e verificare il primo risultato.
- Confrontare le distribuzioni e indicare come proseguire con o senza un Detection Event.

#### First RAG Evaluation
- Preparare domanda, contesto e risposta. Verificare provider, credenziali e budget.
- Selezionare i campioni, avviare il report e controllarne lo stato.
- Interpretare un punteggio su un esempio e risalire al testo che lo spiega.

### Deployment Options

#### Deployment Overview
- Confrontare Cloud, Edge e On-Premises per collocazione dei dati, connettività, requisiti e moduli supportati.
- Ripartire installazione, gestione degli accessi, manutenzione e aggiornamenti tra cliente e ML cube.
- Guidare la scelta con scenari e rimandi ai requisiti di ciascuna modalità.

#### SaaS – ML cube Cloud
- Descrivere il servizio gestito, i flussi dei dati e i requisiti di accesso e rete.
- Guidare il primo accesso alla company e verificare la connessione dalla Web App e dall’SDK.
- Indicare responsabilità operative, comunicazioni sugli aggiornamenti e verifiche in caso di accesso fallito.

#### Edge – Siemens Industrial Edge
- Illustrare componenti, flussi dei dati e prerequisiti dell’ambiente Siemens.
- Guidare installazione, configurazione e verifica del primo invio di dati sul dispositivo.
- Documentare compatibilità, vincoli di connettività, aggiornamenti e raccolta delle informazioni diagnostiche.

#### On-Premises
- Descrivere architettura, risorse, rete, storage e dipendenze esterne richieste.
- Separare le attività del team infrastrutturale da quelle degli utenti della piattaforma. Includere una verifica di fine installazione.
- Definire responsabilità per aggiornamenti, backup, ripristino e diagnosi dei problemi.

### Platform Setup

#### Companies & Projects
- Spiegare come scegliere la company, verificare permessi e quote e creare un progetto reale o demo.
- Descrivere come organizzare task e integrazioni tra progetti.
- Illustrare l’eliminazione di un progetto, i blocchi dovuti a operazioni attive e gli effetti sui consumi LLM.

#### Tasks & Models
- Scegliere il tipo di task in base al problema, ai dati e alle metriche desiderate.
- Registrare il modello e associare schema, dati di riferimento e configurazione di monitoraggio.
- Spiegare quando riprovare l’eliminazione di un task, lo stato **Deleting**, il blocco dell’accesso e l’aggiornamento automatico della lista.

#### Data Schema
- Mappare colonne, tipi, ruoli e identificativi partendo da un esempio di record.
- Distinguere i campi obbligatori e facoltativi per task, inclusi predizioni, ground truth e contesto RAG.
- Mostrare come individuare e correggere errori di formato, tipi incompatibili e campi mancanti.

#### Data Ingestion
- Scegliere tra caricamento manuale, SDK e sorgente integrata in base alla frequenza di invio.
- Preparare e inviare dati storici, riferimento e produzione, chiarendo il ruolo di timestamp e batch index.
- Verificare l’elaborazione, controllare i campioni acquisiti e diagnosticare un caricamento incompleto.

#### Integrations
- Distinguere sorgenti dati, provider LLM e sistemi esterni di retraining.
- Collegare un’integrazione al progetto e verificarne l’uso in un task.
- Spiegare quali flussi dipendono dall’integrazione e dove gestirne credenziali e problemi di connessione.

### Model Monitoring

#### Monitoring Overview
- Scegliere cosa osservare in base alla disponibilità di input, predizioni e ground truth.
- Distinguere estrazione e monitoraggio. Mostrare come usare `extract_only` per esplorare metriche e dimensioni senza attivare il monitoraggio.
- Descrivere le scelte definitive al setup, la consultazione con `get_extraction_config` e la verifica dei valori nel Data Explorer.
- Leggere una finestra di monitoraggio e passare dal risultato alla relativa indagine.

#### Data & Prediction Drift
- Distinguere cambiamenti negli input e nelle predizioni con due esempi della stessa demo.
- Definire riferimento, finestra di confronto, metrica e criterio di rilevazione.
- Leggere le distribuzioni e verificare separatamente se è cambiata anche la qualità predittiva.

#### Performance Evaluation
- Associare le metriche al tipo di task e chiarire quali etichette sono necessarie.
- Descrivere l’allineamento tra predizioni e ground truth e l’effetto di etichette tardive o parziali.
- Interpretare verso della metrica, soglia e andamento nel tempo su una finestra di produzione.

#### Novelty Detection
- Spiegare come i dati di riferimento definiscono il comportamento atteso e come si interpreta il punteggio di un campione.
- Distinguere punteggio, classe e percentuale di anomalie nel batch, con le rispettive soglie.
- Collegare le spiegazioni per immagini, testo e dati tabellari agli esempi di Sample Exploration.

#### Segments
- Definire un sottoinsieme mediante regole sulle colonne e verificarne la numerosità.
- Confrontare una metrica sul segmento e sull’intera popolazione nella stessa finestra temporale.
- Mostrare come approfondire un’anomalia locale nel Data Explorer e riconoscere segmenti con pochi dati.

#### Detection Events & Rules
- Distinguere l’evento osservato dalla regola che ne governa la gestione.
- Configurare condizioni, severità e azioni disponibili con un esempio di superamento soglia.
- Leggere il dettaglio dell’evento, identificare periodo e segmento coinvolti e aprire l’analisi delle cause.

### Root Cause Analysis

#### Drift Explainability
- Partire da un Detection Event e ricostruire il confronto tra riferimento e produzione.
- Interpretare il contributo delle variabili e verificare le ipotesi sui campioni coinvolti.
- Distinguere le associazioni osservate dalle cause confermate e indicare le verifiche successive.

#### Dynamic Clustering
- Spiegare quando cercare gruppi emergenti nei dati e quando usare segmenti definiti a priori.
- Descrivere i dati richiesti e come leggere composizione e dimensione dei gruppi.
- Confrontare campioni rappresentativi e formulare un’ipotesi sul cambiamento osservato.

### Model Improvement

#### Active Learning
- Identificare quando conviene selezionare un sottoinsieme di campioni da etichettare.
- Illustrare i criteri di selezione disponibili e come valutare copertura e priorità dei campioni proposti.
- Collegare la selezione al lavoro di etichettatura e alla valutazione del modello aggiornato.

#### Data Labeling
- Preparare i campioni e definire le etichette ammesse per il tipo di task.
- Mostrare come assegnare e controllare le etichette, includendo un caso ambiguo.
- Spiegare come utilizzare i dati etichettati per valutazione e retraining.

#### Retraining
- Descrivere quando intervenire e quali dati e integrazioni preparare.
- Collegare una regola di rilevazione a un trigger di retraining e verificare l’esito dell’invio al sistema esterno.
- Confrontare modello iniziale e candidato sugli stessi dati e segmenti prima di decidere la sostituzione.

### GenAI & LLM Evaluation

#### RAG Evaluation
- Collegare le metriche alle tre relazioni tra domanda, contesto recuperato e risposta.
- Selezionare intervallo dei campioni e metriche, generare il report e interpretare un caso di bassa qualità.
- Distinguere le metriche riservate ai report da quelle utilizzabili online e spiegare il riuso dei valori già calcolati.
- Mostrare come ritrovare ed esportare un report completato.

#### Online Evaluation
- Verificare i requisiti del provider e selezionare dal catalogo le metriche LLM-as-a-Judge per il monitoraggio RAG.
- Spiegare soglia e verso di ciascuna metrica con un esempio di risultato critico.
- Seguire la valutazione di un batch, individuare i campioni interessati e confrontarli con un report su richiesta.
- Descrivere consumo di token, budget insufficiente e interpretazione dei valori mancanti.

#### Multi-Turn Analysis
- Ricostruire una sessione da identificativo e sequenza dei turni. Leggere risultati di sessione e singoli scambi.
- Spiegare che selezionare una metrica attiva l’estrazione dell’intera famiglia, mentre vengono monitorate solo quelle scelte per il monitoraggio.
- Mostrare come la valutazione su richiesta considera tutte le metriche e come confrontare due sessioni.

#### LLM Security
- Presentare gli obiettivi dell’analisi, i dati necessari e i criteri di selezione delle conversazioni.
- Avviare una valutazione, ritrovare il report e leggere gli esiti delle verifiche.
- Esaminare un caso segnalato e documentare quali risultati richiedono revisione umana.

#### Topic Modeling
- Selezionare i testi e il periodo da analizzare e generare il report.
- Interpretare temi, frequenze ed esempi rappresentativi, verificando i testi di origine.
- Ritrovare report di periodi diversi e confrontare i temi tenendo conto dei volumi.

### Business Monitoring

#### Business Metrics
- Partire da una domanda di business e identificare il risultato misurabile, ad esempio il costo dei falsi positivi.
- Distinguere il KPI operativo dalla metrica del modello e indicare dati, unità di misura e periodicità.

#### KPI Configuration
- Documentare le opzioni disponibili per definire un indicatore, i dati di origine e il periodo di calcolo.
- Validare il risultato con un esempio numerico e chiarire il trattamento dei valori mancanti.

#### Business Performance Analysis
- Confrontare andamento del KPI, volumi e qualità del modello sullo stesso periodo.
- Individuare i segmenti più interessati e quantificare l’impatto prima e dopo un intervento.
- Esplicitare le ipotesi da verificare prima di attribuire al modello la variazione del KPI.

### Data Exploration & Analytics

#### Data Explorer
- Scegliere tra Sample View e Gallery View in base al dato e alla domanda di analisi.
- Spiegare che all’apertura viene selezionato l’ultimo batch per indice, senza vincolare l’intervallo temporale.
- Combinare e azzerare filtri per data, batch, ID e segmento. Ordinare i risultati e trovare le metriche estratte.

#### Sample Exploration
- Aprire il dettaglio di un campione e confrontare metadati, input, predizione e ground truth. Mostrare le sovrapposizioni disponibili per le immagini.
- Per testo e RAG, attivare **Show sentence novelty** in galleria e nel dettaglio. Leggere il punteggio al passaggio del mouse e fare clic per vedere frasi simili e ID.
- Illustrare **Open in Data Explorer**, la vista dei riferimenti senza i filtri standard e i casi senza punteggio o frasi simili.
- Per i dati tabellari, attivare **Show novelty contribution**. Distinguere intensità del colore e NLL per cella dal punteggio e dall’allerta del campione.
- Ordinare le colonne per schema, valore su un campione, media o varianza su più campioni.

#### Dashboards
- Partire da una domanda e scegliere un modello di dashboard o una composizione personalizzata.
- Configurare gruppi di dati, filtri, grafici e aggregazioni per confrontare popolazioni omogenee.
- Verificare il risultato sui campioni di origine e chiarire gli effetti delle modifiche ai gruppi condivisi.

### Administration & Governance

#### Users, Roles & Permissions
- Distinguere ruoli a livello di company e progetto con una matrice delle operazioni consentite.
- Descrivere assegnazione, modifica e revoca degli accessi e la verifica dei permessi effettivi.

#### LLM Usage & Limits
- Confrontare le viste company, progetto e task. Distinguere consumo live e report salvato.
- Assegnare limiti per la settimana UTC corrente e programmare quelli successivi. Mostrare il budget residuo dopo l’eliminazione di un task.
- Generare e filtrare un report per periodo, modulo e modello. Spiegare i dati parziali della settimana in corso.
- Interpretare i gruppi grigi di task e progetti eliminati e riconciliare il totale con gli export.

#### Provider Credentials
- Mappare i moduli ai provider richiesti e identificare chi può gestire le credenziali.
- Aggiungere una credenziale, scegliere quella predefinita e verificarne l’uso in un’analisi.
- Distinguere credenziali mancanti, errori di accesso e limiti di consumo. Spiegare gli effetti della rimozione.

#### Data & Report Exports
- Scegliere tra esportazione di dati e di singoli report, indicando formati e requisiti.
- Seguire lo stato della richiesta, scaricare i file e verificare contenuto e scadenza.
- Per i report LLM di progetto e company, spiegare la generazione di un export per task e l’esclusione dei consumi delle entità eliminate.

### Guides & Use Cases

#### How-to Guides
- Aprire una guida con obiettivo, demo di partenza e prerequisiti. Chiuderla con un risultato verificabile.
- Mostrare come passare da un Detection Event ai campioni del segmento coinvolto o come confrontare una frase con i riferimenti.
- Includere una guida condivisa per RAG Evaluation, LLM Security e Topic Modeling su ricerca per nome, date dei campioni e stato, ordinamento, paginazione e reset dei filtri.

#### End-to-end Examples
- Per il monitoraggio, seguire un caso dalla preparazione del riferimento all’indagine sul drift e alla verifica dell’intervento.
- Per RAG, seguire un caso dal report iniziale alla scelta delle metriche online e alla revisione delle risposte critiche.
- Per ogni passaggio, indicare il risultato atteso nella demo e la sezione del notebook che permette di riprodurlo, se disponibile.

#### Example Notebooks
- Indicizzare i notebook ufficiali per obiettivo, task, ambiente di esecuzione e demo collegata.
- Specificare dipendenze, credenziali, dati richiesti, eventuali consumi e risorse create.
- Distinguere i notebook che usano una demo da quelli che ricreano lo scenario. Collegare l’output alla vista corrispondente nella Web App.

### Developer Reference

#### Python SDK
- Documentare installazione, compatibilità, autenticazione e inizializzazione del client.
- Organizzare metodi, parametri, modelli, enumerazioni ed eccezioni per operazione.
- Collegare gli esempi di configurazione, caricamento e lettura dei risultati alle guide e ai notebook.

#### REST API
- Descrivere endpoint di base per ambiente, autenticazione e autorizzazioni richieste.
- Presentare le operazioni disponibili con parametri, esempi di richiesta e risposta e codici di errore.
- Documentare paginazione, limiti e verifica dello stato delle operazioni asincrone dove previsti.

### Resources

#### Glossary
- Definire i termini della Web App e dell’SDK con esempi brevi e rimandi alle guide.
- Evidenziare le differenze tra drift e novelty, estrazione e monitoraggio, soglia ed evento.

#### Troubleshooting & FAQ
- Organizzare le soluzioni per sintomo, dai dati mancanti ai report incompleti e alle operazioni bloccate.
- Per ogni problema, indicare controlli, correzione, verifica dell’esito e informazioni da fornire al supporto.

#### Release Notes
- Raggruppare le modifiche per versione, data, modulo e modalità di deployment interessata.
- Separare novità, cambiamenti di comportamento e azioni richieste, con collegamenti alle guide aggiornate.
