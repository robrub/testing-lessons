# LEZIONE 2
Metodologia: Progettare i Test

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Comprendere perché progettare i test PRIMA di scrivere il codice
- Applicare il "Test-First Thinking" a qualsiasi livello (funzione, componente, user story)
- Identificare Input, Output e Side Effect di qualsiasi unità testabile
- Classificare i test in Happy Path, Edge Case ed Error Handling
- Creare una matrice dei casi di test partendo da requisiti reali

---

## 1. Perché progettare i test prima del codice?

### Il problema del "test dopo"

Quando scriviamo i test *dopo* aver scritto il codice, tendiamo a:
- **Testare l'implementazione, non il comportamento**: scriviamo test che verificano *come* il codice funziona, non *cosa* dovrebbe fare
- **Dimenticare i casi limite**: ci concentriamo sul "happy path" perché è quello che abbiamo appena implementato
- **Creare test fragili**: i test sono accoppiati ai dettagli implementativi e si rompono ad ogni refactoring
- **Sottostimare i requisiti**: scopriamo ambiguità e casi non gestiti solo a sviluppo concluso

### Il vantaggio del "test-first thinking"

Progettare i test *prima* del codice ci costringe a:

| Vantaggio | Descrizione |
|-----------|-------------|
| **Chiarire i requisiti** | Prima di scrivere codice, devi capire esattamente cosa deve fare. Se non riesci a scrivere un test, probabilmente non hai capito il requisito. |
| **Definire il contratto** | Stabilisci in anticipo quali input accetti, quali output produci e quali effetti collaterali generi. |
| **Scoprire i casi limite** | Pensando ai test, emergono naturalmente domande come: "E se l'input è vuoto? E se è negativo? E se è null?" |
| **Progettare API migliori** | Se il codice è difficile da testare, probabilmente è anche difficile da usare. Il test-first ti guida verso design più puliti. |
| **Documentare il comportamento** | I test diventano documentazione eseguibile: mostrano esattamente come il codice deve comportarsi. |

> 💡 **Il test-first thinking non significa necessariamente TDD puro**. Significa pensare ai test prima di scrivere il codice, anche se poi li scriverai subito dopo o insieme all'implementazione.

---

## 2. Input, Output e Side Effect: i tre pilastri

Per progettare un test, devi identificare tre elementi fondamentali:

### Definizioni

| Elemento | Definizione | Esempi |
|----------|-------------|--------|
| **Input** | Tutto ciò che entra nell'unità da testare: parametri, stato iniziale, configurazione, dati esterni | Parametri di funzione, props di componenti, stato del database, variabili d'ambiente |
| **Output** | Tutto ciò che l'unità produce come risultato diretto e restituisce al chiamante | Valore di ritorno, oggetto restituito, componente renderizzato, risposta HTTP |
| **Side Effect** | Qualsiasi modifica allo stato esterno che l'unità causa durante l'esecuzione | Scrittura su database, chiamata API, invio email, modifica di variabili globali, log, eventi emessi |

### Perché sono importanti?

Un test verifica sempre questa relazione:

```
Dato [INPUT] + [STATO INIZIALE]
Quando eseguo [AZIONE]
Allora ottengo [OUTPUT] e/o [SIDE EFFECT]
```

> 💡 Questa struttura è nota come **Given-When-Then** (o **Arrange-Act-Assert**) ed è la base di ogni test ben scritto.

---

## 3. I tre livelli di applicazione

La bellezza di questo approccio è che si applica a **qualsiasi livello di astrazione**: dalla singola funzione fino alla user story completa.

### Livello 1: La funzione (Unit Test)

A livello di funzione, Input/Output/Side Effect corrispondono direttamente alla **firma della funzione** e al suo comportamento:

```typescript
// Firma della funzione
function calculateDiscount(price: number, percentage: number): number

// Input: price, percentage (parametri)
// Output: number (valore di ritorno)
// Side Effect: nessuno (funzione pura)
```

| Elemento | Dove lo trovi |
|----------|---------------|
| **Input** | Parametri della funzione, variabili di stato che la funzione legge |
| **Output** | Tipo di ritorno della funzione |
| **Side Effect** | Chiamate a servizi esterni, modifiche a stato globale, scritture su file/DB |

**Esempio: funzione pura (senza side effect)**

```typescript
function formatPrice(amount: number, currency: string): string {
  return `${currency} ${amount.toFixed(2)}`;
}

// Input: amount, currency
// Output: stringa formattata
// Side Effect: nessuno ✅
```

**Esempio: funzione con side effect**

```typescript
async function saveUser(user: User): Promise<void> {
  await database.insert('users', user);  // Side effect: scrittura DB
  await emailService.send(user.email, 'Welcome!');  // Side effect: invio email
  logger.info(`User ${user.id} created`);  // Side effect: log
}

// Input: user
// Output: void (nessun valore di ritorno significativo)
// Side Effect: inserimento DB, invio email, scrittura log
```

---

### Livello 2: Il componente (Integration Test)

A livello di componente UI, gli elementi si traducono in:

| Elemento | Significato nel componente |
|----------|---------------------------|
| **Input** | Props, contesto, stato iniziale, dati da API |
| **Output** | Elementi renderizzati, testo visibile, attributi accessibilità |
| **Side Effect** | Eventi emessi, chiamate a callback, navigazione, chiamate API |

**Esempio: componente React**

```tsx
function LoginForm({ onSuccess, onError }: LoginFormProps) {
  // Input: props onSuccess e onError
  // Output: form renderizzato con campi email/password e bottone
  // Side Effect: 
  //   - chiamata API di login al submit
  //   - invocazione onSuccess o onError in base al risultato
}
```

---

### Livello 3: La User Story (Acceptance Test)

A livello di user story, gli elementi diventano i **criteri di accettazione**:

| Elemento | Significato nella User Story |
|----------|------------------------------|
| **Input** | Precondizioni, dati inseriti dall'utente, stato del sistema |
| **Output** | Risultato visibile all'utente, messaggi, cambiamenti di stato UI |
| **Side Effect** | Modifiche persistenti (DB, file), notifiche, email, integrazioni esterne |

**Esempio: User Story**

```
Come utente registrato
Voglio poter effettuare il login
Per accedere alla mia area personale
```

| Elemento | Criteri di Accettazione |
|----------|------------------------|
| **Input** | Email e password inserite nel form, utente esistente nel sistema |
| **Output** | Redirect alla dashboard, messaggio "Benvenuto [nome]" visibile |
| **Side Effect** | Sessione creata nel server, token JWT salvato nel browser, evento "login" tracciato in analytics |

---

## 4. Le User Stories: il punto di partenza

Prima di progettare i test, dobbiamo avere requisiti chiari. Nel mondo Agile, il modo più comune per esprimere i requisiti è la **User Story**.

### Cos'è una User Story?

Una User Story è una descrizione di una funzionalità dal punto di vista dell'utente finale. Non descrive *come* implementare qualcosa, ma *cosa* l'utente vuole ottenere e *perché*.

### Il formato classico

Il formato più semplice è:

```
Come [tipo di utente]
Voglio [azione/funzionalità]
Per [beneficio/obiettivo]
```

**Esempio:**
```
Come cliente dell'e-commerce
Voglio aggiungere prodotti al carrello
Per poterli acquistare successivamente
```

Questo formato è utile per capire *chi* vuole *cosa* e *perché*, ma spesso non è sufficiente per progettare i test. Servono più dettagli.

### Il formato dettagliato per la progettazione dei test

Per progettare test efficaci, una User Story dovrebbe includere informazioni più precise. Ecco un formato completo che puoi usare come template:

| Sezione | Descrizione |
|---------|-------------|
| **ID e Nome** | Identificativo univoco e nome descrittivo della funzionalità |
| **Scopo** | Obiettivo principale che l'utente vuole raggiungere |
| **Precondizioni** | Stato del sistema prima che l'utente inizi (pagina, login, dati esistenti) |
| **Trigger** | Azione che avvia il flusso (click, submit, evento) |
| **Passi** | Sequenza numerata delle azioni dell'utente e delle risposte del sistema |
| **UI Prima** | Descrizione dell'interfaccia nello stato iniziale |
| **UI Dopo** | Descrizione dell'interfaccia dopo il completamento con successo |
| **Microcopy** | Testi specifici: placeholder, messaggi, label, help text |
| **Errori/Edge** | Casi di errore e situazioni limite da gestire |
| **Accettazione** | Criteri oggettivi per considerare la storia "completata" |

### Esempio completo: Aggiunta prodotto al carrello

Vediamo un esempio reale di User Story nel formato dettagliato. Useremo questo stesso esempio per tutto il resto della lezione.

---

**CART-01 — Aggiunta prodotto al carrello**

| Sezione | Contenuto |
|---------|-----------|
| **Scopo** | Aggiungere un prodotto al carrello per acquistarlo successivamente |
| **Precondizioni** | Utente sulla pagina dettaglio prodotto, prodotto disponibile (stock > 0), carrello esistente (vuoto o con altri prodotti) |
| **Trigger** | Click sul pulsante "Aggiungi al carrello" |
| **Passi** | 1. L'utente seleziona la quantità desiderata (default: 1, max: stock disponibile)<br/>2. Click su "Aggiungi al carrello" → il sistema verifica disponibilità<br/>3. Se disponibile → prodotto aggiunto, aggiornamento contatore carrello nell'header<br/>4. Se prodotto già presente → incremento quantità esistente |
| **UI Prima** | Nome prodotto, prezzo (€XX,XX), selettore quantità, CTA "Aggiungi al carrello", indicatore stock ("Disponibili: X pezzi") |
| **UI Dopo** | Toast/notifica "Prodotto aggiunto al carrello" (auto-dismiss 3s), contatore carrello nell'header incrementato, CTA cambia in "Vai al carrello" per 5s |
| **Microcopy** | CTA principale: "Aggiungi al carrello"<br/>Toast successo: "✓ [Nome prodotto] aggiunto al carrello"<br/>Stock basso: "Solo X disponibili!"<br/>Ultimo pezzo: "Ultimo disponibile!" |
| **Errori/Edge** | Stock esaurito durante l'aggiunta → messaggio "Prodotto non più disponibile"<br/>Quantità richiesta > stock → messaggio "Disponibili solo X pezzi"<br/>Rete lenta → spinner sul pulsante + "Aggiunta in corso..."<br/>Errore server → "Si è verificato un errore. Riprova." |
| **Accettazione** | ✅ Prodotto appare nel carrello con quantità corretta<br/>✅ Totale carrello aggiornato (prezzo × quantità)<br/>✅ Se prodotto già in carrello, quantità incrementata (non duplicato)<br/>✅ Non è possibile aggiungere più unità dello stock disponibile<br/>✅ CTA disabilitata se stock = 0 |

---

### Perché questo formato è utile per i test?

Ogni sezione della User Story si traduce direttamente in elementi del test:

| Sezione User Story | Elemento del Test |
|--------------------|-------------------|
| **Precondizioni** | **Given** (stato iniziale) |
| **Trigger + Passi** | **When** (azioni da eseguire) |
| **UI Dopo + Accettazione** | **Then** (verifiche da fare) |
| **Errori/Edge** | **Test cases negativi e edge case** |
| **Microcopy** | **Asserzioni sui testi esatti** |

> 💡 Una User Story ben scritta è già mezza matrice dei test. Se la storia è vaga, chiedi chiarimenti PRIMA di iniziare a progettare i test.

---

## 5. Il percorso: dalla User Story ai Test

Vediamo ora come applicare questa metodologia partendo da un requisito reale e arrivando ai test concreti.

### Fase 1: Analisi della User Story

Partiamo da questa user story:

```
Come cliente di un e-commerce
Voglio aggiungere prodotti al carrello
Per poterli acquistare successivamente
```

**Criteri di accettazione:**
1. Posso aggiungere un prodotto disponibile al carrello
2. La quantità del prodotto nel carrello aumenta se aggiungo lo stesso prodotto
3. Non posso aggiungere un prodotto non disponibile (stock = 0)
4. Non posso aggiungere una quantità superiore allo stock disponibile
5. Il totale del carrello si aggiorna automaticamente

### Fase 2: Identificazione di Input/Output/Side Effect

Analizziamo il criterio di accettazione principale "Aggiungere un prodotto al carrello":

| Elemento | Dettaglio |
|----------|-----------|
| **Input** | ID prodotto, quantità richiesta, stato attuale del carrello, stock disponibile |
| **Output** | Carrello aggiornato con il nuovo prodotto, nuovo totale |
| **Side Effect** | Persistenza del carrello (localStorage/DB), evento analytics "add_to_cart" |

### Fase 3: Progettazione della funzione

Dalla nostra analisi, possiamo progettare la firma della funzione:

```typescript
interface CartItem {
  productId: string;
  name: string;
  price: number;
  quantity: number;
}

interface Cart {
  items: CartItem[];
  total: number;
}

interface Product {
  id: string;
  name: string;
  price: number;
  stock: number;
}

function addToCart(
  cart: Cart,           // Input: stato attuale
  product: Product,     // Input: prodotto da aggiungere
  quantity: number      // Input: quantità richiesta
): Cart                 // Output: nuovo stato del carrello
```

> 💡 Nota come la firma della funzione emerge naturalmente dall'analisi dei requisiti!

---

## 6. Classificazione dei test: Happy Path, Edge Case, Error

Una volta identificati Input/Output/Side Effect, dobbiamo identificare **tutti i casi da testare**. Li classifichiamo in tre categorie:

### Happy Path (Percorso felice) ✅

Il caso in cui tutto funziona come previsto. L'utente fa esattamente quello che ci aspettiamo con dati validi.

| Caratteristiche | Esempi |
|-----------------|--------|
| Input validi e tipici | Aggiungere 1 prodotto disponibile al carrello |
| Flusso principale | Login con credenziali corrette |
| Nessuna condizione eccezionale | Calcolare il totale di un carrello con 3 prodotti |

### Edge Case (Casi limite) 🔄

Situazioni ai confini del comportamento normale. Non sono errori, ma richiedono gestione specifica.

| Caratteristiche | Esempi |
|-----------------|--------|
| Valori ai limiti | Carrello vuoto, quantità = 1, ultimo prodotto in stock |
| Condizioni speciali ma valide | Sconto del 100%, prezzo = 0, stringa vuota ma valida |
| Transizioni di stato | Primo elemento aggiunto, ultimo elemento rimosso |

### Error Handling (Gestione errori) ❌

Situazioni in cui l'operazione non può completarsi. Il sistema deve gestire l'errore gracefully.

| Caratteristiche | Esempi |
|-----------------|--------|
| Input non validi | Quantità negativa, ID prodotto inesistente |
| Violazione di regole business | Stock insufficiente, utente non autorizzato |
| Errori esterni | API non disponibile, timeout, errore di rete |

---

## 7. Esempio pratico completo: `addToCart`

Applichiamo ora tutto quello che abbiamo imparato alla funzione `addToCart`.

### Passo 1: Elenca gli Happy Path

Parti sempre dal comportamento normale e atteso:

| # | Scenario | Input | Output Atteso |
|---|----------|-------|---------------|
| 1 | Aggiungere un prodotto a carrello vuoto | cart vuoto, prodotto valido, qty=1 | Cart con 1 item, total = prezzo prodotto |
| 2 | Aggiungere un prodotto a carrello con altri prodotti | cart con items, nuovo prodotto, qty=2 | Cart con nuovo item aggiunto, total aggiornato |
| 3 | Aumentare quantità prodotto già nel carrello | cart con prodotto X, stesso prodotto X, qty=1 | Quantità di X incrementata, total aggiornato |

### Passo 2: Elenca gli Edge Case

Pensa ai confini e alle situazioni speciali:

| # | Scenario | Input | Output Atteso |
|---|----------|-------|---------------|
| 4 | Aggiungere esattamente tutto lo stock disponibile | prodotto con stock=5, qty=5 | Prodotto aggiunto con qty=5 |
| 5 | Prodotto con prezzo = 0 (omaggio) | prodotto.price=0, qty=1 | Prodotto aggiunto, total invariato |
| 6 | Quantità = 0 (edge case da decidere) | qty=0 | Comportamento da definire: errore o no-op? |

### Passo 3: Elenca gli Error Case

Pensa a cosa può andare storto:

| # | Scenario | Input | Output Atteso |
|---|----------|-------|---------------|
| 7 | Prodotto non disponibile (stock = 0) | prodotto.stock=0 | Errore: "Prodotto non disponibile" |
| 8 | Quantità richiesta > stock | stock=3, qty=5 | Errore: "Stock insufficiente" |
| 9 | Quantità negativa | qty=-1 | Errore: "Quantità non valida" |
| 10 | Prodotto null/undefined | product=null | Errore: "Prodotto non valido" |

### Passo 4: Crea la matrice completa

Ecco la matrice finale dei casi di test:

| ID | Categoria | Scenario | Precondizioni | Input | Output Atteso |
|----|-----------|----------|---------------|-------|---------------|
| T1 | Happy | Aggiunta a carrello vuoto | cart.items = [] | product(id=1, price=10), qty=1 | cart.items.length=1, total=10 |
| T2 | Happy | Aggiunta a carrello esistente | cart.items.length=2 | nuovo product, qty=1 | cart.items.length=3, total aggiornato |
| T3 | Happy | Incremento quantità esistente | cart contiene product(id=1, qty=2) | product(id=1), qty=1 | item.qty=3, total aggiornato |
| T4 | Edge | Stock esatto | product.stock=5 | qty=5 | Successo, item.qty=5 |
| T5 | Edge | Prodotto omaggio | product.price=0 | qty=1 | Successo, total invariato |
| T6 | Error | Stock zero | product.stock=0 | qty=1 | Errore "Non disponibile" |
| T7 | Error | Stock insufficiente | product.stock=3 | qty=5 | Errore "Stock insufficiente" |
| T8 | Error | Quantità negativa | - | qty=-1 | Errore "Quantità non valida" |
| T9 | Error | Prodotto nullo | - | product=null | Errore "Prodotto non valido" |

> 💡 Questa matrice è la tua **specifica eseguibile**. Ogni riga diventerà un test case.

---

## 8. Dalla matrice ai test: come eseguirli manualmente

Una volta completata la matrice, ogni riga diventa un test da eseguire. Vediamo come descrivere i test in linguaggio naturale, come se dovessi eseguirli a mano prima ancora di avere un framework di testing.

### Test T1: Aggiunta a carrello vuoto (Happy Path)

| Fase | Descrizione |
|------|-------------|
| **Preparazione (Given)** | Preparo un carrello vuoto (nessun prodotto, totale = 0). Preparo un prodotto "Libro" con prezzo 10€ e 5 unità disponibili in magazzino. |
| **Azione (When)** | Chiamo la funzione `addToCart` passando il carrello vuoto, il prodotto "Libro" e quantità = 1. |
| **Verifica (Then)** | Controllo che il carrello restituito contenga esattamente 1 prodotto. Verifico che il prodotto sia "Libro" con quantità 1. Verifico che il totale sia 10€. |
| **Risultato atteso** | ✅ Il test passa se tutte le verifiche sono soddisfatte. |

---

### Test T3: Incremento quantità prodotto esistente (Happy Path)

| Fase | Descrizione |
|------|-------------|
| **Preparazione (Given)** | Preparo un carrello che contiene già il prodotto "Libro" con quantità 2 e totale 20€. Preparo lo stesso prodotto "Libro" (prezzo 10€, stock 5). |
| **Azione (When)** | Chiamo la funzione `addToCart` passando il carrello esistente, lo stesso prodotto "Libro" e quantità = 1. |
| **Verifica (Then)** | Controllo che il carrello contenga ancora 1 solo prodotto (non 2 prodotti separati). Verifico che la quantità del "Libro" sia ora 3 (era 2, ho aggiunto 1). Verifico che il totale sia 30€ (era 20€, ho aggiunto 10€). |
| **Risultato atteso** | ✅ Il test passa se la quantità è stata incrementata anziché aggiungere un duplicato. |

---

### Test T7: Stock insufficiente (Error Handling)

| Fase | Descrizione |
|------|-------------|
| **Preparazione (Given)** | Preparo un carrello vuoto. Preparo un prodotto "Libro" con prezzo 10€ ma solo 3 unità disponibili in magazzino. |
| **Azione (When)** | Chiamo la funzione `addToCart` passando il carrello, il prodotto e quantità = 5 (più dello stock disponibile). |
| **Verifica (Then)** | Controllo che la funzione restituisca un errore con messaggio "Stock insufficiente". Verifico che il carrello originale NON sia stato modificato. |
| **Risultato atteso** | ✅ Il test passa se viene segnalato l'errore e il carrello rimane intatto. |

---

### Il pattern Given-When-Then

Nota come ogni test segue sempre la stessa struttura in tre fasi:

| Fase | Domanda chiave | Cosa fai |
|------|----------------|----------|
| **Given** (Dato che...) | Qual è lo stato iniziale? | Prepari tutti i dati necessari: oggetti, valori, condizioni di partenza |
| **When** (Quando...) | Quale azione eseguo? | Chiami la funzione o esegui l'operazione da testare |
| **Then** (Allora...) | Cosa mi aspetto? | Verifichi che il risultato sia quello atteso |

> 💡 Questo pattern è universale: lo userai sia per descrivere test a parole, sia quando scriverai codice di test con un framework (che vedremo nella prossima lezione).

---

## 9. Il processo in sintesi

Ecco il processo completo da seguire ogni volta che devi progettare test:

```mermaid
flowchart TB
    subgraph step1 [" "]
        A1[<b>1. ANALISI</b>]
        A2[Leggi la User Story / il requisito<br/>Identifica i Criteri di Accettazione]
    end
    
    subgraph step2 [" "]
        B1[<b>2. IDENTIFICAZIONE I/O/SE</b>]
        B2[Per ogni criterio identifica:<br/>• Input - cosa entra<br/>• Output - cosa esce<br/>• Side Effect - cosa cambia all'esterno]
    end
    
    subgraph step3 [" "]
        C1[<b>3. PROGETTAZIONE FIRMA</b>]
        C2[Definisci la firma della funzione/componente<br/>Parametri = Input<br/>Return type = Output<br/>Dipendenze esterne = Side Effect da mockare]
    end
    
    subgraph step4 [" "]
        D1[<b>4. CLASSIFICAZIONE TEST</b>]
        D2[✅ Happy Path: casi normali<br/>🔄 Edge Case: limiti, valori speciali<br/>❌ Error: input invalidi, violazioni]
    end
    
    subgraph step5 [" "]
        E1[<b>5. MATRICE DEI TEST</b>]
        E2[Crea tabella con: Scenario, Input, Output Atteso<br/>Questa è la tua specifica eseguibile]
    end
    
    subgraph step6 [" "]
        F1[<b>6. DESCRIZIONE TEST</b>]
        F2[Traduci ogni riga della matrice in un test<br/>Segui il pattern Given-When-Then]
    end
    
    step1 --> step2 --> step3 --> step4 --> step5 --> step6
    
    style A1 fill:#4ECDC4,color:#000,stroke:#4ECDC4
    style B1 fill:#45B7D1,color:#000,stroke:#45B7D1
    style C1 fill:#96CEB4,color:#000,stroke:#96CEB4
    style D1 fill:#FFEAA7,color:#000,stroke:#FFEAA7
    style E1 fill:#DDA0DD,color:#000,stroke:#DDA0DD
    style F1 fill:#98D8C8,color:#000,stroke:#98D8C8
    
    style step1 fill:#f8f9fa,stroke:#dee2e6
    style step2 fill:#f8f9fa,stroke:#dee2e6
    style step3 fill:#f8f9fa,stroke:#dee2e6
    style step4 fill:#f8f9fa,stroke:#dee2e6
    style step5 fill:#f8f9fa,stroke:#dee2e6
    style step6 fill:#f8f9fa,stroke:#dee2e6
```

---

## 10. Checklist di verifica

Prima di considerare completa la progettazione dei test, verifica:

### Copertura dei casi

- [ ] Ho identificato tutti gli Happy Path?
- [ ] Ho considerato i valori limite (0, 1, max, vuoto)?
- [ ] Ho considerato i valori nulli/undefined?
- [ ] Ho identificato tutti gli errori possibili?
- [ ] Ho considerato le combinazioni di input?

### Qualità dei test

- [ ] Ogni test verifica UN solo comportamento?
- [ ] I test sono indipendenti l'uno dall'altro?
- [ ] I nomi dei test descrivono chiaramente lo scenario?
- [ ] Ho usato il pattern Given-When-Then?

### Collegamento ai requisiti

- [ ] Ogni criterio di accettazione ha almeno un test?
- [ ] Posso tracciare ogni test a un requisito specifico?

---

## Riepilogo

In questa lezione hai imparato:

1. **Perché progettare i test prima del codice** porta a design migliori e requisiti più chiari
2. **Input, Output e Side Effect** sono i tre pilastri di ogni test, applicabili a tutti i livelli
3. **Il percorso dalla User Story al test** passa per: analisi → identificazione I/O/SE → progettazione firma → classificazione → matrice
4. **Happy Path, Edge Case ed Error** sono le tre categorie per classificare ogni test case
5. **La matrice dei test** è la tua specifica eseguibile: prima la crei, poi la implementi

> 💡 Ricorda: se non riesci a progettare il test, probabilmente non hai capito il requisito. Torna indietro e chiarisci prima di scrivere codice.

---

## Prossima lezione

Prima di passare al codice, metti in pratica questa metodologia con l'[Esercitazione 2B](./lezione-02B-esercitazione-progettare-test.md): progetterai i test per una piccola app reale (SplitBill).

Nella lezione successiva configureremo **Vitest** e trasformeremo le matrici dei test in codice eseguibile.
