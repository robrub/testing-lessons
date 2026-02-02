# LEZIONE 4
Mocking con Vitest

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Capire **cosa sono** i mock e **perché** sono essenziali nel testing
- Scegliere **quando usare `vi.fn()` vs `vi.spyOn()`**
- Applicare tecniche di mocking avanzato
- Evitare gli antipattern comuni

---

## 1. Cosa sono i mock e perché servono

### Il problema: le dipendenze esterne

Immagina di testare una funzione che calcola i saldi delle spese. Questa funzione deve:
1. Chiamare un'API per recuperare le spese dal server
2. Usare la data corrente per filtrare le spese del mese
3. Inviare una notifica push se qualcuno è in debito

**Come puoi testarla in modo affidabile?**

- L'API potrebbe essere lenta, offline, o restituire dati diversi ogni volta
- La data cambia ogni giorno (il test di oggi fallisce domani)
- Non vuoi inviare notifiche reali durante i test

### La soluzione: i mock

I **mock** sono **sostituti controllati** che prendono il posto delle dipendenze problematiche. Sono come le **controfigure** nel cinema: sembrano l'attore vero, ma puoi controllare esattamente cosa fanno.

```mermaid
flowchart LR
    subgraph real["🔴 CODICE REALE"]
        F1[Funzione da testare]
        API1[("API reale<br/>❌ Lenta<br/>❌ Instabile<br/>❌ Non controllabile")]
        F1 --> API1
    end
    
    subgraph test["🟢 CODICE IN TEST"]
        F2[Funzione da testare]
        API2[("Mock API<br/>✅ Veloce<br/>✅ Prevedibile<br/>✅ Controlli tu!")]
        F2 --> API2
    end
    
    real -.->|"Sostituisci con mock"| test
```

### I 3 vantaggi dei mock

| Vantaggio | Senza mock | Con mock |
|-----------|------------|----------|
| **Velocità** | Attese reali (rete, DB) | Risposta istantanea |
| **Affidabilità** | Fallisce se API offline | Sempre prevedibile |
| **Controllo** | Non sai cosa torna | Decidi tu cosa restituire |

### Quando usare i mock

| Situazione | Usare mock? | Perché |
|------------|-------------|--------|
| Chiamate API esterne | ✅ Sì | Lente, instabili, non controllabili |
| Database | ✅ Sì | Stato condiviso, lento, richiede setup |
| Date e orari (`Date.now()`) | ✅ Sì | Cambiano continuamente |
| Funzioni random | ✅ Sì | Non deterministiche |
| Servizi esterni (email, SMS) | ✅ Sì | Effetti collaterali reali |
| **Logica pura interna** | ❌ No | È quella che vuoi testare! |
| **Test di integrazione** | ❌ No | Vuoi verificare le connessioni reali |

> 💡 **Regola d'oro**: Mocka solo ciò che rende il test **lento**, **instabile** o **non deterministico**. Non mockare mai la funzione che stai testando.

---

## 2. I due strumenti fondamentali: `vi.fn()` vs `vi.spyOn()`

Vitest offre due strumenti principali per creare mock. **Capire quando usare l'uno o l'altro è fondamentale.**

### Panoramica rapida

| Caratteristica | `vi.fn()` | `vi.spyOn()` |
|----------------|-----------|--------------|
| **Cosa fa** | Crea una funzione **nuova dal nulla** | **Osserva** una funzione esistente |
| **Funzione originale** | Non esiste | Può essere preservata o sostituita |
| **Ripristino** | Non serve (non c'era nulla prima) | `mockRestore()` ripristina l'originale |
| **Uso tipico** | Callback, handler, dipendenze iniettate | Funzioni di moduli, metodi di oggetti |

### Quando usare `vi.fn()` 🎭

Usa `vi.fn()` quando **devi creare una funzione da passare** a qualcos'altro:

```typescript
// ✅ Callback da passare a un componente o funzione
const onSuccess = vi.fn()
const onError = vi.fn()

await submitForm(data, { onSuccess, onError })

expect(onSuccess).toHaveBeenCalledWith({ id: 1 })
expect(onError).not.toHaveBeenCalled()
```

```typescript
// ✅ Dipendenza iniettata come parametro
const mockLogger = vi.fn()
const calculator = createCalculator({ logger: mockLogger })

calculator.divide(10, 0)

expect(mockLogger).toHaveBeenCalledWith('Errore: divisione per zero')
```

**Casi d'uso comuni di `vi.fn()`:**
- Callback (`onClick`, `onSubmit`, `onSuccess`)
- Event handler
- Funzioni passate come dependency injection
- Qualsiasi funzione che il tuo codice **riceve** dall'esterno

### Quando usare `vi.spyOn()` 🔍

Usa `vi.spyOn()` quando **vuoi intercettare una funzione che esiste già** in un modulo o oggetto:

```typescript
import * as api from './api'

// ✅ Intercetta una funzione esistente di un modulo
const spy = vi.spyOn(api, 'fetchExpenses')
spy.mockResolvedValue([{ id: 1, amount: 50 }])

await loadExpenses()

expect(spy).toHaveBeenCalledWith('group-123')
spy.mockRestore() // Ripristina fetchExpenses originale
```

```typescript
// ✅ Intercetta un metodo nativo
const consoleSpy = vi.spyOn(console, 'error')
consoleSpy.mockImplementation(() => {}) // Silenzia console.error

doSomethingThatMightFail()

expect(consoleSpy).toHaveBeenCalledWith('Qualcosa è andato storto')
consoleSpy.mockRestore()
```

**Casi d'uso comuni di `vi.spyOn()`:**
- Funzioni importate da altri moduli
- Metodi di oggetti esistenti (`console`, `Math`, `Date`)
- Quando vuoi **preservare** il comportamento originale ma tracciare le chiamate
- Quando devi **ripristinare** l'originale dopo il test

### Differenza chiave illustrata

```typescript
// SCENARIO: testare che un form chiami l'API correttamente

// ─────────────────────────────────────────────────────────
// vi.fn() → Crei una funzione nuova e la PASSI al codice
// ─────────────────────────────────────────────────────────
const mockSubmit = vi.fn().mockResolvedValue({ success: true })
// Devi avere un modo per "iniettare" mockSubmit nel tuo codice
render(<Form onSubmit={mockSubmit} />)


// ─────────────────────────────────────────────────────────
// vi.spyOn() → INTERCETTI una funzione che il codice già usa
// ─────────────────────────────────────────────────────────
import * as api from './api'
const spy = vi.spyOn(api, 'submitForm').mockResolvedValue({ success: true })
// Non devi modificare nulla, il codice usa api.submitForm normalmente
render(<Form />)  // Form internamente chiama api.submitForm
```

### Cheat sheet: quale scegliere?

```
La funzione da mockare...

┌─ Deve essere PASSATA al codice come parametro/prop?
│   └─▶ Usa vi.fn()
│
├─ È IMPORTATA da un modulo che il codice usa internamente?
│   └─▶ Usa vi.spyOn()
│
├─ È un METODO di un oggetto esistente (console, Math, ecc)?
│   └─▶ Usa vi.spyOn()
│
└─ Devi RIPRISTINARE il comportamento originale dopo il test?
    └─▶ Usa vi.spyOn() + mockRestore()
```

---

## 3. Sintassi dettagliata

### `vi.fn()` - API completa

```typescript
import { vi } from 'vitest'

// Creazione base
const mockFn = vi.fn()

// Definire il valore di ritorno
mockFn.mockReturnValue(42)                    // Ritorna sempre 42
mockFn.mockReturnValueOnce(1)                 // Ritorna 1 solo la prima volta
mockFn.mockResolvedValue({ data: 'ok' })      // Ritorna Promise risolta
mockFn.mockRejectedValue(new Error('fail'))   // Ritorna Promise rigettata

// Definire un'implementazione custom
mockFn.mockImplementation((x) => x * 2)
mockFn.mockImplementationOnce((x) => x + 1)   // Solo la prima chiamata

// Verifiche
expect(mockFn).toHaveBeenCalled()
expect(mockFn).toHaveBeenCalledWith('argomento')
expect(mockFn).toHaveBeenCalledTimes(3)
expect(mockFn).toHaveBeenLastCalledWith('ultimo')

// Reset
mockFn.mockClear()  // Pulisce la cronologia delle chiamate
mockFn.mockReset()  // mockClear + resetta il valore di ritorno
```

### `vi.spyOn()` - API completa

```typescript
import { vi } from 'vitest'
import * as utils from './utils'

// Creazione - intercetta utils.fetchData
const spy = vi.spyOn(utils, 'fetchData')

// Ha tutte le stesse API di vi.fn()
spy.mockReturnValue(42)
spy.mockResolvedValue({ data: 'mocked' })
spy.mockImplementation((id) => ({ id, mocked: true }))

// Verifica chiamate (stesse API di vi.fn())
expect(spy).toHaveBeenCalledWith('user-123')

// ESCLUSIVO di spyOn: ripristino dell'originale
spy.mockRestore()  // Ripristina la funzione originale
```

---

## 4. Mocking avanzato

### Mock totale di un modulo

```typescript
vi.mock('./api', () => ({
  fetchUsers: vi.fn().mockResolvedValue([{ id: 1, name: 'Mario' }]),
  createUser: vi.fn().mockResolvedValue({ id: 2 })
}))
```

### Mock parziale di un modulo

```typescript
vi.mock('./utils', async () => {
  const actual = await vi.importActual('./utils')
  return {
    ...actual,
    // sovrascrivi solo alcune funzioni
    formatDate: vi.fn().mockReturnValue('01/01/2024')
  }
})
```

### Mock ripristinabile (per singolo test)

```typescript
beforeEach(() => {
  vi.clearAllMocks()  // pulisce lo stato dei mock
})

afterEach(() => {
  vi.restoreAllMocks() // ripristina le implementazioni originali
})
```

---

## 5. Esempi pratici con SplitBill

Useremo esempi dall'app **SplitBill** per vedere come applicare il mocking in scenari reali.

### Simulare `fetch` per caricare le spese

```typescript
global.fetch = vi.fn().mockResolvedValue({
  ok: true,
  json: () => Promise.resolve([
    { id: 1, amount: 30, paidBy: 'Alice', description: 'Cena pizzeria' },
    { id: 2, amount: 24, paidBy: 'Bob', description: 'Cinema' }
  ])
})

it('dovrebbe caricare le spese del gruppo', async () => {
  const expenses = await fetchExpenses('group-123')
  
  expect(expenses).toHaveLength(2)
  expect(fetch).toHaveBeenCalledWith('/api/groups/group-123/expenses')
})
```

### Simulare date per le spese

```typescript
beforeEach(() => {
  vi.useFakeTimers()
  vi.setSystemTime(new Date('2024-07-15'))
})

afterEach(() => {
  vi.useRealTimers()
})

it('dovrebbe assegnare la data corrente alla nuova spesa', () => {
  const expense = createExpense({ amount: 50, paidBy: 'Alice' })
  
  expect(expense.createdAt).toContain('2024-07-15')
})
```

### Simulare il servizio di notifica

Quando un partecipante viene aggiunto al gruppo, inviamo una notifica:

```typescript
vi.mock('./notificationService', () => ({
  sendNotification: vi.fn().mockResolvedValue({ sent: true })
}))

it('dovrebbe notificare quando un partecipante si unisce', async () => {
  await joinGroup({ groupId: 'vacanza-sardegna', name: 'Carlo' })
  
  expect(sendNotification).toHaveBeenCalledWith(
    expect.objectContaining({ 
      type: 'new_member',
      memberName: 'Carlo' 
    })
  )
})
```

### Simulare il generatore di link condivisi

```typescript
vi.mock('./linkGenerator', () => ({
  generateShareLink: vi.fn().mockReturnValue('https://splitbill.app/join/abc123')
}))

it('dovrebbe generare un link di invito univoco', async () => {
  const group = await createGroup({ name: 'Vacanza Sardegna', creator: 'Alice' })
  
  expect(group.shareLink).toBe('https://splitbill.app/join/abc123')
  expect(generateShareLink).toHaveBeenCalledWith(group.id)
})
```

---

## 6. Antipattern da evitare

### ❌ Over-mocking
Mockare tutto rende i test inutili. Se mocki troppo, non stai testando nulla di reale.

```typescript
// ❌ MALE - mock inutile della funzione che vuoi testare
const calculateBalances = vi.fn().mockReturnValue({ Alice: 20, Bob: -10 })
expect(calculateBalances(expenses, participants)).toEqual({ Alice: 20, Bob: -10 })
// Stai testando il mock, non la funzione!

// ✅ BENE - testa la funzione reale
const balances = calculateBalances(expenses, participants)
expect(balances).toEqual({ Alice: 20, Bob: -10, Carlo: -10 })
```

### ❌ Test che replicano l'implementazione
I test devono verificare il **comportamento**, non **come** è implementato.

```typescript
// ❌ MALE - replica l'implementazione
it('dovrebbe usare reduce per calcolare il totale', () => {
  const spy = vi.spyOn(Array.prototype, 'reduce')
  calculateTotalExpenses(expenses)
  expect(spy).toHaveBeenCalled()
})

// ✅ BENE - verifica il comportamento
it('dovrebbe sommare tutte le spese', () => {
  const expenses = [
    { amount: 30, paidBy: 'Alice' },
    { amount: 24, paidBy: 'Bob' }
  ]
  expect(calculateTotalExpenses(expenses)).toBe(54)
})
```

### ❌ Test fragili a ogni refactoring
Se un refactoring rompe i test senza cambiare il comportamento, i test sono troppo accoppiati all'implementazione.

---

## Riepilogo

- I mock servono per isolare dipendenze esterne (API, DB, date)
- `vi.fn()` crea funzioni fake, `vi.spyOn()` osserva funzioni reali
- Non mockare tutto: testa il comportamento, non l'implementazione
- Ripristina sempre i mock dopo ogni test

---

## Prossima lezione
Nella prossima lezione impareremo a testare i **componenti React** con React Testing Library.
