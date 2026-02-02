# LEZIONE 3
Setup Vitest e Primi Unit Test

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Comprendere cos'è un framework di testing e perché è importante
- Capire perché i test automatici sono meglio di console.log e test manuali
- Capire cos'è il regression testing e il suo valore nelle applicazioni reali
- Installare e configurare Vitest in un progetto
- Scrivere la struttura base di un test
- Applicare il pattern A-A-A (Arrange, Act, Assert)

---

## 1. Cos'è un framework di testing

Prima di parlare di Vitest, capiamo perché abbiamo bisogno di un **framework di testing**.

Immagina di dover testare una funzione manualmente: dovresti scrivere del codice che la chiama, stampare il risultato, confrontarlo visivamente con quello atteso... un processo lento, ripetitivo e soggetto a errori.

Un **framework di testing** è uno strumento che:
- **Automatizza l'esecuzione** → esegue centinaia di test in pochi secondi
- **Fornisce assertion** → metodi per verificare facilmente i risultati (`expect(x).toBe(y)`)
- **Organizza i test** → raggruppa i test in suite logiche
- **Genera report** → mostra quali test passano/falliscono e perché
- **Rileva regressioni** → identifica quando una modifica rompe funzionalità esistenti

---

## 2. "Ma io testo già... avvio l'app e controllo!"

Questa è la reazione più comune quando si parla di test automatici. E ha senso: tutti iniziamo così.

### Il metodo "classico" del junior developer

Aggiungi `console.log` ovunque nella funzione che vuoi testare. Poi avvii l'app, navighi fino alla pagina del gruppo, aggiungi una spesa, controlli i bilanci, guardi la console del browser... e ripeti. Ogni. Singola. Volta.

### Perché questo approccio non scala

| Test manuale con console.log | Test automatici |
|------------------------------|-----------------|
| Devi ricordarti tutti i casi da testare | I casi sono documentati nel codice |
| Ogni test richiede minuti di navigazione | Tutti i test girano in secondi |
| Devi rifare tutto dopo ogni modifica | Si rieseguono automaticamente |
| "Funzionava ieri..." - non hai prove | Hai una storia di cosa funzionava |
| Testi solo il caso felice | Testi anche errori ed edge case |
| Impossibile in CI/CD | Si integra perfettamente |

### Esempio concreto: la funzione dividiSpesa (SplitBill)

**Approccio manuale:**
1. Avvia `npm run dev`
2. Apri il browser
3. Crea un nuovo gruppo "Test Cena"
4. Aggiungi 3 partecipanti: Alice, Bob, Carlo
5. Inserisci una spesa di €30 pagata da Alice
6. Naviga alla pagina bilanci
7. Apri la console, cerca i log
8. Verifica mentalmente: Bob deve €10, Carlo deve €10
9. Ripeti per: spesa con 2 partecipanti, importo dispari, un solo partecipante...

**Tempo stimato**: 5-10 minuti per un singolo scenario

**Approccio con test automatici:**
Scrivi 4 test che coprono tutti questi scenari. Li esegui con un comando.

**Tempo stimato**: 0.1 secondi per eseguire tutti e 4 i test

### Il vero problema del test manuale

Non è solo la lentezza. Il problema è che:

1. **Non è ripetibile** → Oggi testi 5 casi, domani ne ricordi 3
2. **Non è condivisibile** → Come fai a dire al collega cosa hai testato?
3. **Non è automatizzabile** → Non puoi metterlo nella CI/CD pipeline
4. **È noioso** → E le cose noiose si smettono di fare

### Quando il console.log è ancora utile

I `console.log` non sono il male assoluto! Sono utili per:
- Debug rapido durante lo sviluppo
- Capire il flusso di esecuzione
- Investigare un bug specifico

Ma non sono **test**. Sono strumenti di debug temporanei che vanno rimossi prima del commit.

> 💡 **Regola pratica**: Se stai aggiungendo un console.log per verificare che qualcosa funzioni, probabilmente dovresti scrivere un test.

---

## 3. Il problema delle regressioni

### Cos'è un Regression Test?

Un **regression test** (test di regressione) verifica che le funzionalità esistenti continuino a funzionare dopo una modifica al codice.

> 💡 **Regressione** = quando una modifica rompe qualcosa che prima funzionava

### Perché è fondamentale?

Immagina queste situazioni reali, usando **SplitBill** come esempio:

#### Esempio 1: Il calcolo dei bilanci si rompe

Un developer modifica la funzione che calcola i bilanci per ottimizzare le performance. Dopo la modifica, i calcoli sono più veloci ma... **l'arrotondamento non funziona più**! 

Quando dividi €10 tra 3 persone, invece di mostrare €3.33 a testa, l'app mostra €3.3333333. I centesimi si perdono e gli utenti vedono bilanci sbagliati.

**Senza test automatici:**
- L'errore viene scoperto quando un utente si lamenta
- Potrebbero passare giorni o settimane
- Gli utenti perdono fiducia nell'app

**Con test automatici:**
Hai già scritto un test che verifica: "quando divido €10 tra 3 persone, ogni persona deve €3.33". Quando il developer modifica il codice, il test fallisce **immediatamente**, prima ancora di fare il deploy. Il bug viene corretto in 5 minuti invece che in 5 giorni.

#### Esempio 2: La divisione parziale smette di funzionare

Viene aggiunta una nuova feature per gestire gruppi multipli. Tutto sembra funzionare, si fa il rilascio. Il giorno dopo arrivano segnalazioni: la divisione parziale (spesa divisa solo tra alcuni partecipanti del gruppo) non funziona più!

**Scenario:** Un gruppo di 4 amici (Alice, Bob, Carlo, Diana) è in vacanza. Bob paga il cinema €24, ma solo lui e Carlo hanno visto il film. La spesa dovrebbe essere divisa solo tra loro due.

**Prima della modifica:** Carlo deve €12 a Bob. Alice e Diana non sono coinvolte.

**Dopo la modifica (con il bug):** La spesa viene divisa tra tutti e 4! Ognuno deve €6 a Bob.

**Con test automatici:**
Avevi già un test che verificava esattamente questo scenario. Quando il developer ha modificato il codice per i gruppi multipli, il test "divisione parziale" è fallito. Il bug è stato trovato prima del rilascio.

#### Esempio 3: Il saldo debiti si rompe

Un refactoring del modulo debiti introduce un bug: quando Carlo segna di aver pagato il suo debito ad Alice, il suo bilancio si azzera... ma **il bilancio di Alice non si aggiorna**! Alice continua a vedere "Carlo ti deve €20" anche se Carlo ha già pagato.

**Senza test automatici:**
Scopri il bug solo quando Alice e Carlo litigano perché i loro bilanci non corrispondono.

**Con test automatici:**
Il test "quando un debito viene saldato, entrambi i bilanci si aggiornano" fallisce immediatamente dopo il refactoring.

### Il valore dei test automatici

| Senza test automatici | Con test automatici |
|-----------------------|---------------------|
| Bug scoperti in produzione | Bug scoperti in sviluppo |
| Debugging lungo e costoso | Errore localizzato immediatamente |
| Paura di modificare il codice | Refactoring sicuro |
| Rilasci stressanti | Rilasci confidenti |
| Ore di test manuali | Secondi di test automatici |

> 💡 **Regola d'oro**: Più l'applicazione è complessa e critica, più i test automatici diventano indispensabili.

---

## 4. Perché Vitest

Ok, hai capito che i test automatici servono. Ma perché proprio Vitest?

**Vitest** è un framework di testing moderno per JavaScript/TypeScript, nato nel 2022 come alternativa più veloce a Jest. È progettato per essere:

- **Veloce** → esecuzione parallela dei test, riutilizzo della configurazione Vite
- **Compatibile** → stessa API di Jest (migrazione semplice)
- **Integrato** → funziona nativamente con Vite, supporta TypeScript e ESM out-of-the-box
- **Developer-friendly** → watch mode intelligente, UI interattiva, messaggi di errore chiari

### Vitest vs Jest

| Aspetto | Vitest | Jest |
|---------|--------|------|
| Velocità | ⚡ Molto veloce (ESBuild) | Più lento |
| Configurazione | Minima, eredita da Vite | Richiede più setup |
| TypeScript | Nativo | Richiede ts-jest |
| ESM | Supporto nativo | Supporto sperimentale |

---

## 5. Tipi di test supportati da Vitest

Vitest può eseguire diversi tipi di test. Useremo esempi da **SplitBill**, l'app per dividere le spese tra amici che abbiamo progettato nella lezione 2B.

### Unit Test
Testano singole funzioni o moduli in isolamento.
```typescript
// Testa la funzione di calcolo della quota
it('divide la spesa equamente tra i partecipanti', () => {
  const quota = calcolaQuota(30, ['Alice', 'Bob', 'Carlo'])
  expect(quota).toBe(10)
})
```

### Integration Test
Testano come più moduli lavorano insieme.
```typescript
// Testa il servizio che crea una spesa e aggiorna i bilanci
it('crea una spesa e aggiorna i bilanci dei partecipanti', async () => {
  const expense = await expenseService.create({
    amount: 30,
    paidBy: 'Alice',
    participants: ['Alice', 'Bob', 'Carlo']
  })
  
  const balances = await balanceService.getByGroup(expense.groupId)
  expect(balances['Bob']).toBe(-10)
  expect(balances['Carlo']).toBe(-10)
})
```

### Component Test (con jsdom)
Testano componenti UI React/Vue/Svelte.
```typescript
it('mostra il bilancio del partecipante', () => {
  render(<BalanceCard name="Bob" amount={-10} />)
  expect(screen.getByText('Bob ti deve €10')).toBeInTheDocument()
})
```

---

## 6. Installazione

```bash
npm install -D vitest
```

### Script consigliati nel `package.json`

```json
"scripts": {
  "test": "vitest --run",
  "test:watch": "vitest"
}
```

- `test` → esegue i test una volta e termina
- `test:watch` → esegue i test in modalità watch (ri-esegue ad ogni modifica)

---

## 7. Configurazione minimale

Crea un file `vitest.config.ts` nella root del progetto:

```typescript
import { defineConfig } from 'vitest/config'

export default defineConfig({
  test: {
    environment: 'node', // oppure 'jsdom' per test con DOM
    coverage: {
      reporter: ['text', 'html']
    }
  }
})
```

### Opzioni principali

| Opzione | Descrizione |
|---------|-------------|
| `environment` | `node` per backend, `jsdom` per frontend |
| `coverage` | Configura il report di copertura |
| `alias` | Permette di usare alias dei path |

---

## 8. Struttura base di un test

```typescript
describe('nome del gruppo', () => {
  it('descrizione del comportamento', () => {
    // codice del test
  })
})
```

### Elementi chiave

- **`describe`** → raggruppa test correlati
- **`it`** (o `test`) → definisce un singolo caso di test
- La descrizione deve descrivere il **comportamento**, non l'implementazione

### Esempio (SplitBill)

```typescript
describe('calculateBalances', () => {
  it('dovrebbe restituire bilanci a zero senza spese', () => {
    const balances = calculateBalances([], ['Alice', 'Bob'])
    expect(balances['Alice']).toBe(0)
    expect(balances['Bob']).toBe(0)
  })

  it('dovrebbe calcolare i debiti per una singola spesa', () => {
    const expenses = [{ amount: 30, paidBy: 'Alice', participants: ['Alice', 'Bob', 'Carlo'] }]
    const balances = calculateBalances(expenses, ['Alice', 'Bob', 'Carlo'])
    
    expect(balances['Alice']).toBe(20)  // in credito
    expect(balances['Bob']).toBe(-10)   // in debito
    expect(balances['Carlo']).toBe(-10) // in debito
  })
})
```

---

## 9. Il pattern A-A-A (Arrange, Act, Assert)

Ogni test dovrebbe seguire questa struttura. Usiamo un esempio da **SplitBill**:

```typescript
it('dovrebbe calcolare i bilanci per una spesa divisa tra tutti', () => {
  // Arrange - prepara i dati
  const participants = ['Alice', 'Bob', 'Carlo']
  const expenses = [
    { amount: 30, paidBy: 'Alice', participants: ['Alice', 'Bob', 'Carlo'] }
  ]

  // Act - esegui la funzione
  const balances = calculateBalances(expenses, participants)

  // Assert - verifica il comportamento
  expect(balances['Alice']).toBe(20)  // Alice è in credito di €20
  expect(balances['Bob']).toBe(-10)   // Bob deve €10
  expect(balances['Carlo']).toBe(-10) // Carlo deve €10
})
```

### Spiegazione

| Fase | Cosa fare |
|------|-----------|
| **Arrange** | Prepara i dati di input, lo stato iniziale, i mock necessari |
| **Act** | Esegui l'azione da testare (chiama la funzione, triggera l'evento) |
| **Assert** | Verifica che il risultato sia quello atteso |

> 💡 Mantieni i test semplici. Se la fase di Arrange è troppo lunga, probabilmente il codice da testare è troppo complesso.

---

## 10. Assertion comuni in Vitest

```typescript
expect(value).toBe(expected)           // uguaglianza stretta (===)
expect(value).toEqual(expected)        // uguaglianza profonda (oggetti)
expect(value).toBeTruthy()             // valore truthy
expect(value).toBeFalsy()              // valore falsy
expect(value).toBeNull()               // null
expect(value).toBeUndefined()          // undefined
expect(value).toContain(item)          // array contiene elemento
expect(fn).toThrow()                   // funzione lancia eccezione
```

---

## Riepilogo

- Un **framework di testing** automatizza l'esecuzione dei test e fornisce strumenti per verificare i risultati
- I **console.log** sono utili per il debug, ma non sostituiscono i test automatici
- Test manuali (avvia app → naviga → controlla) non scalano e non sono ripetibili
- I **regression test** proteggono le funzionalità esistenti quando si modifica il codice
- Più l'applicazione è complessa, più i test automatici sono fondamentali
- **Vitest** è un framework moderno, veloce e compatibile con Jest
- Vitest si installa con `npm install -D vitest`
- I test si scrivono con `describe` e `it`
- Ogni test segue il pattern A-A-A: Arrange, Act, Assert
- Le assertion verificano che il risultato sia quello atteso

---

## Prossima lezione
Nella prossima lezione impareremo a usare i **mock** per isolare le dipendenze nei nostri test.
