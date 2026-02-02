# LEZIONE 1
Fondamenti del Testing

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Capire il "perché" del testing
- Chiarire i ruoli dei diversi livelli di test
- Distinguere tra piramide dei test e testing trophy

---

## 1. Perché esiste il testing

Il testing è il modo con cui verifichiamo che il software:

- **Fa quello che deve fare** (comportamento corretto)
- **Continua a farlo nel tempo** (protezione dalle regressioni)
- **È progettato bene** (il testing influenza il design del codice)
- **È più facile da manutenere**

> 💡 Il testing non è solo "trovare bug", ma è uno strumento di progettazione e documentazione del codice.

---

## 2. Piramide dei test (modello classico)

```mermaid
flowchart TB
    subgraph pyramid [" "]
        direction TB
        E2E["🔺 E2E<br/>Lenti • Pochi<br/>━━"]
        INT["Integration<br/>Velocità media • Alcuni<br/>━━━━━━"]
        UNIT["Unit Test<br/>Veloci • Tanti<br/>━━━━━━━━━━━━"]
        STATIC["Static Analysis<br/>Velocissimi • Tantissimi<br/>━━━━━━━━━━━━━━━━━━"]
    end
    
    E2E --> INT --> UNIT --> STATIC

    style E2E fill:#ff6b6b,color:#fff,stroke:#ff6b6b
    style INT fill:#feca57,color:#333,stroke:#feca57
    style UNIT fill:#48dbfb,color:#333,stroke:#48dbfb
    style STATIC fill:#1dd1a1,color:#333,stroke:#1dd1a1
    style pyramid fill:none,stroke:none
```

La piramide classica suggerisce di avere:
- **Molti** unit test (base larga)
- **Alcuni** integration test
- **Pochi** E2E test (punta stretta)

---

## 3. Ruolo delle diverse tipologie di test

### Static test (Analisi statica)

| Aspetto | Descrizione |
|---------|-------------|
| **Cosa testa** | Il codice sorgente *senza eseguirlo*. Analizza la sintassi, i tipi, le convenzioni di stile e potenziali errori logici. |
| **Contesto d'uso** | Viene eseguito continuamente durante lo sviluppo, spesso integrato direttamente nell'editor. È la prima linea di difesa contro gli errori. |
| **Perché è velocissimo** | Non richiede l'esecuzione del codice: si limita a leggere e analizzare i file sorgente. |
| **Perché è affidabile** | Non dipende da ambienti esterni, database o servizi: analizza solo il codice scritto. |
| **In cosa consiste** | Controllo dei tipi (in linguaggi tipizzati), verifica delle regole di stile, individuazione di variabili non utilizzate, import mancanti, errori di sintassi. |

### Unit test (Test unitari)

| Aspetto | Descrizione |
|---------|-------------|
| **Cosa testa** | Una singola "unità" di codice (tipicamente una funzione, un metodo o una classe) *in completo isolamento* dalle altre parti del sistema. |
| **Contesto d'uso** | Ideale per testare logica di business, algoritmi, trasformazioni di dati, validazioni. Si usa quando vuoi essere sicuro che un pezzo di codice faccia esattamente quello che deve fare. |
| **Perché è veloce** | L'unità viene eseguita senza dipendenze esterne (database, API, file system). Eventuali dipendenze vengono sostituite con "mock" o "stub". |
| **Perché è granulare** | Testa un solo comportamento alla volta: se fallisce, sai esattamente *dove* si trova il problema. |
| **Perché è affidabile** | Non dipende da fattori esterni che potrebbero variare (rete lenta, database non disponibile). Il risultato è deterministico. |
| **In cosa consiste** | Chiamare una funzione con input noti e verificare che l'output sia quello atteso. Ad esempio: testare che una funzione di calcolo dello sconto restituisca il valore corretto. |

### Integration test (Test di integrazione)

| Aspetto | Descrizione |
|---------|-------------|
| **Cosa testa** | L'interazione tra *più componenti* del sistema che lavorano insieme. Verifica che i "pezzi" si incastrino correttamente. |
| **Contesto d'uso** | Quando vuoi verificare che un componente comunichi correttamente con un altro: ad esempio, che un servizio salvi effettivamente i dati nel database, o che un componente UI interagisca correttamente con la sua logica. |
| **Perché è più lento** | Coinvolge più parti del sistema e spesso richiede setup/teardown di risorse (database di test, servizi mock). |
| **Perché è più realistico** | Testa il sistema in condizioni più vicine a quelle reali, rilevando problemi che gli unit test non possono vedere (es. errori di serializzazione, problemi di configurazione). |
| **Perché offre un buon rapporto costo/beneficio** | Copre molti scenari reali con un numero ragionevole di test. Un singolo test di integrazione può verificare un intero flusso. |
| **In cosa consiste** | Testare un'API che riceve una richiesta, elabora i dati attraverso più servizi e restituisce una risposta. Oppure: renderizzare un componente e verificare che reagisca correttamente agli eventi. |

### E2E test (Test End-to-End)

| Aspetto | Descrizione |
|---------|-------------|
| **Cosa testa** | L'*intero sistema* dal punto di vista dell'utente finale, simulando un utilizzo reale dell'applicazione. |
| **Contesto d'uso** | Per verificare i flussi critici dell'applicazione: login, acquisto, registrazione. Usato per garantire che l'esperienza utente funzioni correttamente dall'inizio alla fine. |
| **Perché è lento** | Richiede l'avvio dell'intera applicazione (frontend, backend, database) e simula interazioni reali (click, digitazione, navigazione). |
| **Perché è costoso** | Richiede infrastruttura completa, è più fragile (può fallire per motivi non legati al codice: timeout, animazioni) e richiede più manutenzione. |
| **Perché è prezioso** | È l'unico tipo di test che verifica che tutto funzioni insieme come lo vedrebbe un utente reale. Cattura bug che nessun altro test può rilevare. |
| **In cosa consiste** | Aprire un browser automatizzato, navigare nell'applicazione, compilare form, cliccare pulsanti e verificare che il risultato finale sia quello atteso. |

---

## Casi d'uso: quale test scegliere?

Di seguito alcuni scenari reali che illustrano come scegliere la tipologia di test più appropriata.

---

### Caso 1: Validazione di un codice fiscale

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | Devi verificare che una funzione di validazione del codice fiscale italiano funzioni correttamente: deve accettare codici validi e rifiutare quelli con formato errato, lunghezza sbagliata o caratteri non ammessi. |
| **Contesto** | La funzione `isValidCodiceFiscale(cf)` è una funzione pura: riceve una stringa e restituisce `true` o `false`. Non ha dipendenze esterne. |
| **Test consigliato** | **Unit test** |
| **Perché** | La funzione è isolata, deterministica e testabile con input/output noti. Puoi scrivere decine di casi (codici validi, troppo corti, con caratteri speciali, ecc.) e verificare che il comportamento sia sempre corretto. È veloce da eseguire e ti dà feedback immediato. |

---

### Caso 2: Salvataggio di un ordine nel database

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | Quando un utente conferma un ordine, il sistema deve salvare l'ordine nel database, decrementare le quantità dei prodotti in magazzino e inviare una notifica. Devi verificare che questi tre passaggi avvengano correttamente e in modo coordinato. |
| **Contesto** | Il servizio `OrderService.confirmOrder(orderId)` chiama il repository del database, aggiorna l'inventario e invoca il servizio di notifiche. Sono coinvolti più componenti. |
| **Test consigliato** | **Integration test** |
| **Perché** | Devi verificare che i componenti funzionino *insieme*: che l'ordine venga effettivamente persistito, che l'inventario si aggiorni e che la notifica parta. Un unit test sulla singola funzione non rivelerebbe problemi di integrazione (es. query SQL errata, transazioni non gestite). |

---

### Caso 3: Errore di tipo in un oggetto di configurazione

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | Un collega ha passato un numero dove era attesa una stringa nel file di configurazione dell'applicazione. L'errore si manifesta solo a runtime, quando l'app tenta di chiamare `.toUpperCase()` su un valore numerico. |
| **Contesto** | Il progetto usa JavaScript senza tipizzazione. Errori come questo sfuggono fino all'esecuzione. |
| **Test consigliato** | **Static test** (analisi statica / tipizzazione) |
| **Perché** | Introducendo TypeScript o un sistema di type checking, l'errore verrebbe segnalato *prima ancora di eseguire il codice*. L'editor evidenzierebbe immediatamente che `config.apiUrl` è un numero e non una stringa. Questo tipo di bug si previene alla radice, senza dover scrivere test espliciti. |

---

### Caso 4: Flusso completo di registrazione utente

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | Devi verificare che un nuovo utente possa: aprire la pagina di registrazione, compilare il form con nome, email e password, cliccare "Registrati", vedere un messaggio di conferma e ricevere un'email di benvenuto. Inoltre, l'utente deve poter fare login subito dopo. |
| **Contesto** | Il flusso coinvolge frontend (form, validazioni client-side), backend (API, database), servizio email e reindirizzamenti. È un percorso critico per il business. |
| **Test consigliato** | **E2E test** |
| **Perché** | Solo un test end-to-end può verificare che *tutto funzioni insieme* dal punto di vista dell'utente. Un integration test potrebbe verificare che l'API crei l'utente, ma non che il form si comporti correttamente, che i messaggi di errore appaiano, o che il redirect post-registrazione funzioni. Per i flussi critici, l'E2E è l'unica garanzia completa. |

---

### Caso 5: Calcolo del prezzo con sconti multipli

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | Il sistema di e-commerce deve calcolare il prezzo finale applicando: sconto quantità (es. 10% sopra 5 pezzi), coupon promozionale, IVA e spese di spedizione gratuite sopra una certa soglia. Le regole sono complesse e cambiano spesso. |
| **Contesto** | La funzione `calculateFinalPrice(cart, coupon, shippingAddress)` contiene tutta la logica di pricing. È una funzione pura con input complessi ma senza dipendenze esterne. |
| **Test consigliato** | **Unit test** |
| **Perché** | La complessità delle regole richiede molti casi di test: carrello vuoto, singolo prodotto, quantità sopra soglia, coupon valido/scaduto/non applicabile, spedizione gratuita o a pagamento. Gli unit test ti permettono di documentare ogni scenario e proteggerti da regressioni quando le regole cambiano. |

---

### Caso 6: Form di contatto con invio email

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | La pagina "Contattaci" ha un form che, alla sottomissione, deve validare i campi, mostrare un messaggio di successo e inviare un'email all'assistenza. Occasionalmente gli utenti segnalano che il form sembra funzionare ma l'email non arriva. |
| **Contesto** | Il form React chiama un'API backend che a sua volta usa un servizio SMTP esterno. Il problema potrebbe essere nel frontend, nel backend o nella configurazione email. |
| **Test consigliato** | **Integration test** (più un E2E per il flusso critico) |
| **Perché** | Un integration test può verificare che: (1) il componente React invii correttamente i dati all'API, (2) l'API processi la richiesta e chiami il servizio email. Puoi usare un mock del servizio SMTP per verificare che venga chiamato con i parametri corretti. Se questo flusso è critico, aggiungi anche un E2E che verifichi l'intero percorso utente. |

---

### Caso 7: Refactoring di una utility condivisa

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | Devi fare refactoring di una funzione utility `formatDate(date, locale)` usata in 47 punti dell'applicazione. Vuoi essere sicuro di non introdurre regressioni. |
| **Contesto** | La funzione è pura e ben definita, ma il suo comportamento è usato ovunque: dashboard, report, notifiche, export PDF. |
| **Test consigliato** | **Unit test** (come rete di sicurezza) |
| **Perché** | Prima di toccare il codice, scrivi unit test che documentino il comportamento attuale per tutti i formati e le lingue supportate. Poi esegui il refactoring: se i test passano, hai la certezza che il comportamento è rimasto invariato. Gli unit test sono perfetti per proteggere funzioni pure durante i refactoring. |

---

### Caso 8: Verifica che un pulsante sia disabilitato durante il caricamento

| Aspetto | Descrizione |
|---------|-------------|
| **Problema** | Il pulsante "Invia" di un form deve essere disabilitato mentre la richiesta è in corso, per evitare doppi invii. Alcuni utenti lamentano addebiti duplicati. |
| **Contesto** | È un comportamento UI che dipende dallo stato interno del componente React durante una chiamata asincrona. |
| **Test consigliato** | **Integration test** (component test) |
| **Perché** | Puoi renderizzare il componente in un ambiente di test, simulare il click sul pulsante, e verificare che durante la chiamata (mockando l'API per ritardare la risposta) il pulsante risulti effettivamente disabilitato. Questo è più affidabile di un unit test sullo stato e meno costoso di un E2E completo. |

---

## 4. Testing Trophy (moderno per JavaScript)

```mermaid
flowchart TB
    subgraph trophy [" "]
        direction TB
        E2E["🏆 E2E<br/>Lenti • Pochi<br/>━━"]
        INT["Integration<br/>⭐ Punto di forza • Molti<br/>━━━━━━━━━━━━━━━━"]
        UNIT["Unit Test<br/>Veloci • Abbastanza<br/>━━━━━━"]
        STATIC["Static Analysis<br/>Velocissimi • Tantissimi<br/>━━━━━━━━━━━━━━━━━━"]
    end
    
    E2E --> INT --> UNIT --> STATIC

    style E2E fill:#ff6b6b,color:#fff,stroke:#ff6b6b
    style INT fill:#feca57,color:#333,stroke:#feca57
    style UNIT fill:#48dbfb,color:#333,stroke:#48dbfb
    style STATIC fill:#1dd1a1,color:#333,stroke:#1dd1a1
    style trophy fill:none,stroke:none
```

Il "Testing Trophy" è un modello più moderno per applicazioni JavaScript/TypeScript che suggerisce:
- **Tantissimi** controlli statici (TypeScript, ESLint)
- **Abbastanza** unit test
- **Molti** integration test (sono il punto di forza)
- **Pochi** E2E test

> 💡 Nel mondo JavaScript moderno, i test di integrazione offrono il miglior rapporto costo/beneficio.

---

## 5. Quale modello scegliere? Piramide vs Trophy

Il Testing Trophy è un modello nato specificamente nel contesto **JavaScript/TypeScript**, introdotto da Kent C. Dodds. Non è un sostituto universale della piramide, ma una risposta alle caratteristiche specifiche dell'ecosistema JS.

### Perché il Testing Trophy funziona in JavaScript

| Fattore | Spiegazione |
|---------|-------------|
| **Static analysis era storicamente debole** | JavaScript nasce come linguaggio dinamico senza tipizzazione. TypeScript ed ESLint hanno colmato questa lacuna, diventando fondamentali per catturare errori prima dell'esecuzione. |
| **I test di integrazione sono economici** | Con strumenti come React Testing Library, testare componenti che interagiscono con la logica di business è veloce, realistico e non richiede browser reali. |
| **Gli unit test "classici" in frontend erano fragili** | Spesso testavano dettagli implementativi (stato interno dei componenti, chiamate a metodi privati) invece di comportamenti reali, risultando fragili e costosi da mantenere. |

### Per Java: la Piramide Classica è ancora il modello consigliato

In Java e in altri linguaggi con tipizzazione forte e ecosistemi backend consolidati, la situazione è diversa:

| Aspetto | Java | JavaScript |
|---------|------|------------|
| **Tipizzazione** | Forte e obbligatoria (il compilatore cattura errori di tipo) | Opzionale (richiede TypeScript) |
| **Static analysis** | Già integrata nel compilatore + strumenti maturi (SpotBugs, SonarQube, Checkstyle) | Richiede setup esplicito (ESLint, TypeScript) |
| **Unit test** | Molto maturi, veloci, economici (JUnit, Mockito, AssertJ) | Meno enfatizzati nel Trophy |
| **Integration test** | Più costosi: caricano contesti Spring, avviano container Docker, richiedono database | Relativamente leggeri nel frontend |

### Perché la Piramide funziona meglio in Java

| Fattore | Spiegazione |
|---------|-------------|
| **Unit test molto economici** | Scrivere e eseguire unit test in Java è velocissimo. Un progetto può avere migliaia di test che girano in pochi secondi. |
| **Integration test più pesanti** | Un test con `@SpringBootTest` carica l'intero contesto dell'applicazione. Test con database reali (Testcontainers) aggiungono ulteriore overhead. |
| **Tipizzazione forte già presente** | Il compilatore Java cattura molti errori che in JavaScript richiederebbero TypeScript o test espliciti. |
| **Rapporto costo/beneficio** | Favorisce ancora una base larga di unit test, con integration test mirati per i punti di integrazione critici. |

### Tabella riassuntiva

| Linguaggio/Contesto | Modello consigliato | Motivazione |
|---------------------|---------------------|-------------|
| **JavaScript/TypeScript frontend** | Testing Trophy | Integration test economici, static analysis fondamentale |
| **JavaScript/TypeScript backend (Node.js)** | Dipende | Valutare caso per caso; spesso un ibrido funziona bene |
| **Java, C#, Go, linguaggi tipizzati** | Piramide Classica | Unit test economici, integration test costosi |
| **Python** | Piramide Classica (con enfasi su static typing) | Simile a JS: type hints + mypy aiutano molto |

> 💡 Non esiste un modello "migliore" in assoluto. La scelta dipende dal linguaggio, dal framework e dal tipo di applicazione che stai sviluppando.

---

## Riepilogo

- Il testing serve a garantire che il software funzioni correttamente e continui a farlo nel tempo
- Esistono diversi livelli di test (Static, Unit, Integration, E2E), ognuno con un ruolo specifico
- La **Piramide dei test** è il modello classico, consigliato per linguaggi tipizzati come Java, C#, Go
- Il **Testing Trophy** è un modello moderno nato per JavaScript/TypeScript, dove i test di integrazione sono più economici
- La scelta del modello dipende dal linguaggio, dal framework e dal tipo di applicazione

---

## Prossima lezione
Nella prossima lezione impareremo **come progettare i test** prima di scriverli, con un metodo strutturato in 5 passi.
