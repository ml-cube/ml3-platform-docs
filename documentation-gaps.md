# Documentazione utente da aggiornare

## Da `pre` a `dev`

### RAG Evaluation nel monitoraggio online

- Creare una sezione sulle metriche LLM-as-a-Judge per le tre coppie di input utente, contesto recuperato e risposta del modello.
- Spiegare i requisiti del provider, la selezione delle metriche, le soglie e come interpretare i punteggi.
- Distinguere le metriche monitorabili da quelle disponibili solo nei report. Descrivere il riuso dei risultati, il consumo di token e cosa accade se il budget è insufficiente.

**Pagine** · [Monitoring](md-docs/user_guide/monitoring/index.md) · [RAG Evaluation](md-docs/user_guide/modules/rag_evaluation.md) · [LLM Usage](md-docs/user_guide/llm_usage.md) · [Integrations](md-docs/user_guide/integrations/index.md)

### Novelty testuale e frasi simili

- Aggiungere in Gallery View e Sample Detail le istruzioni per attivare **Show sentence novelty**, interpretare i colori e leggere il punteggio passando il mouse sulla frase.
- Spiegare come fare clic su una frase per vedere i testi simili e gli ID dei campioni, poi usare **Open in Data Explorer** per esplorare i riferimenti senza i filtri standard.
- Mostrare con screenshot il dettaglio espanso e la vista dei riferimenti. Spiegare quando il punteggio o i riferimenti sono assenti.

**Pagine** · [Explore Data](md-docs/user_guide/data_explorer/explore_data.md) · [Monitoring](md-docs/user_guide/monitoring/index.md)

### Estrazione senza monitoraggio

- Spiegare come usare `extract_only` in `setup_monitoring_config` per esplorare metriche, metriche di valutazione e dimensioni generiche senza attivare il monitoraggio.
- Indicare dove trovare i valori nel Data Explorer e come consultare la configurazione con `get_extraction_config`. Precisare che la configurazione di estrazione è definitiva dopo il setup.

**Pagine** · [Monitoring](md-docs/user_guide/monitoring/index.md) · [Data Explorer](md-docs/user_guide/data_explorer/index.md) · [Task](md-docs/user_guide/task.md)

### Estrazione delle metriche Multi-Turn

- Precisare che selezionare una metrica Multi-Turn avvia l’estrazione dell’intera famiglia. Il monitoraggio riguarda solo le metriche scelte per questo scopo.
- Spiegare che la valutazione su richiesta di una sessione considera tutte le metriche Multi-Turn.

**Pagine** · [Multi-Turn Analysis](md-docs/user_guide/modules/multi_turn.md) · [Monitoring](md-docs/user_guide/monitoring/index.md)

### Filtri iniziali del Data Explorer

- Precisare che all’apertura viene selezionato l’indice dell’ultimo batch disponibile e che il filtro temporale resta libero.

**Pagine** · [Explore Data](md-docs/user_guide/data_explorer/explore_data.md)

## Da `main` a `pre`

### Report LLM Usage e consumi delle entità eliminate

- Spiegare come i token già consumati dai task eliminati riducono il budget assegnabile del progetto nella finestra corrente.
- Illustrare i gruppi in grigio per task e progetti eliminati nei report aggregati.
- Avvertire che gli export escludono questi consumi e possono quindi avere totali inferiori a quelli mostrati nei report.

**Pagine** · [LLM Usage](md-docs/user_guide/llm_usage.md) · [Exports](md-docs/user_guide/modules/exports.md)

### Heatmap della novelty tabellare

- Mostrare come attivare **Show novelty contribution** nella Gallery View e leggere l’intensità del colore e la negative log-likelihood (NLL) di ciascuna cella.
- Distinguere il contributo della singola feature dal punteggio complessivo e dall’indicatore di allerta del campione.
- Spiegare come ordinare le colonne per schema, valore di novelty per un campione, media o varianza per più campioni.

**Pagine** · [Explore Data](md-docs/user_guide/data_explorer/explore_data.md) · [Monitoring](md-docs/user_guide/monitoring/index.md)

### Ricerca e navigazione dei report

- Aggiungere istruzioni per cercare i report per nome, stato e intervallo temporale dei campioni, azzerare i filtri, ordinare le colonne e scorrere le pagine.

**Pagine** · [RAG Evaluation](md-docs/user_guide/modules/rag_evaluation.md) · [Topic Modeling](md-docs/user_guide/modules/topic_modeling.md) · [LLM Security](md-docs/user_guide/modules/llm_security.md)

### Eliminazione di progetti e task

- Descrivere come avviare l’eliminazione e quando riprovare se ci sono job o operazioni in corso.
- Spiegare lo stato **Deleting**, il blocco dell’accesso, l’aggiornamento automatico della lista e gli effetti sui consumi LLM.

**Pagine** · [Project](md-docs/user_guide/project.md) · [Task](md-docs/user_guide/task.md) · [LLM Usage](md-docs/user_guide/llm_usage.md)
