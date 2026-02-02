# LEZIONE 6
Testing Hook React

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Capire perché è importante testare gli hook
- Testare hook custom con `renderHook`
- Verificare cambiamenti di stato e side effect

---

## 1. Perché testare gli hook

Gli hook custom contengono spesso **logica di business** del frontend:
- Gestione dello stato complesso
- Chiamate API
- Sincronizzazione con storage locale
- Logica di validazione

> 💡 Se un hook contiene logica non banale, merita i suoi test dedicati.

---

## 2. Setup

### Installazione

```bash
npm install -D @testing-library/react
```

### Import necessari

```typescript
import { renderHook, act } from '@testing-library/react'
```

---

## 3. `renderHook` - Testare hook in isolamento

```typescript
import { renderHook } from '@testing-library/react'
import { useCounter } from './useCounter'

describe('useCounter', () => {
  it('dovrebbe inizializzare con il valore di default', () => {
    const { result } = renderHook(() => useCounter())
    
    expect(result.current.count).toBe(0)
  })
})
```

### Struttura del risultato

```typescript
const { result, rerender, unmount } = renderHook(() => useMyHook())

// result.current → valore attuale dell'hook
// rerender() → ri-renderizza con nuove props
// unmount() → smonta l'hook
```

---

## 4. Cosa testare in un hook

Useremo esempi dall'app **SplitBill** per vedere come testare hook realistici.

### Comportamento iniziale

```typescript
it('dovrebbe avere stato iniziale corretto', () => {
  const { result } = renderHook(() => useExpenses('group-123'))
  
  expect(result.current.expenses).toEqual([])
  expect(result.current.loading).toBe(true)
})
```

### Cambiamenti di stato con `act`

Quando chiami funzioni che modificano lo stato, usa `act`:

```typescript
import { renderHook, act } from '@testing-library/react'

it('dovrebbe incrementare il contatore', () => {
  const { result } = renderHook(() => useCounter())
  
  act(() => {
    result.current.increment()
  })
  
  expect(result.current.count).toBe(1)
})
```

### Side effect asincroni

```typescript
it('dovrebbe caricare le spese del gruppo', async () => {
  const { result } = renderHook(() => useExpenses('group-123'))
  
  // Attendi che il loading sia completato
  await waitFor(() => {
    expect(result.current.loading).toBe(false)
  })
  
  expect(result.current.expenses).toHaveLength(3)
})
```

### Gestione errori

```typescript
it('dovrebbe gestire errori di rete', async () => {
  // Mock dell'API che fallisce
  vi.mocked(fetchExpenses).mockRejectedValue(new Error('Gruppo non trovato'))
  
  const { result } = renderHook(() => useExpenses('gruppo-inesistente'))
  
  await waitFor(() => {
    expect(result.current.error).toBe('Gruppo non trovato')
  })
})
```

---

## 5. Esempio completo: `useExpenses` (SplitBill)

### L'hook da testare

```typescript
// useExpenses.ts
import { useState, useEffect } from 'react'
import { fetchExpenses, addExpense, deleteExpense } from './api'

export function useExpenses(groupId: string) {
  const [expenses, setExpenses] = useState([])
  const [loading, setLoading] = useState(true)
  const [error, setError] = useState(null)

  useEffect(() => {
    fetchExpenses(groupId)
      .then(setExpenses)
      .catch(e => setError(e.message))
      .finally(() => setLoading(false))
  }, [groupId])

  const add = async (expense) => {
    const newExpense = await addExpense(groupId, expense)
    setExpenses(prev => [...prev, newExpense])
  }

  const remove = async (id) => {
    await deleteExpense(groupId, id)
    setExpenses(prev => prev.filter(e => e.id !== id))
  }

  return { expenses, loading, error, add, remove }
}
```

### I test

```typescript
// useExpenses.test.ts
import { renderHook, act, waitFor } from '@testing-library/react'
import { vi } from 'vitest'
import { useExpenses } from './useExpenses'
import * as api from './api'

vi.mock('./api')

describe('useExpenses', () => {
  const groupId = 'vacanza-sardegna'

  beforeEach(() => {
    vi.mocked(api.fetchExpenses).mockResolvedValue([
      { id: 1, description: 'Cena pizzeria', amount: 30, paidBy: 'Alice' },
      { id: 2, description: 'Cinema', amount: 24, paidBy: 'Bob' }
    ])
  })

  it('dovrebbe caricare le spese all\'avvio', async () => {
    const { result } = renderHook(() => useExpenses(groupId))
    
    expect(result.current.loading).toBe(true)
    
    await waitFor(() => {
      expect(result.current.loading).toBe(false)
    })
    
    expect(result.current.expenses).toHaveLength(2)
  })

  it('dovrebbe aggiungere una nuova spesa', async () => {
    vi.mocked(api.addExpense).mockResolvedValue({ 
      id: 3, 
      description: 'Benzina', 
      amount: 50, 
      paidBy: 'Carlo' 
    })
    
    const { result } = renderHook(() => useExpenses(groupId))
    
    await waitFor(() => expect(result.current.loading).toBe(false))
    
    await act(async () => {
      await result.current.add({ 
        description: 'Benzina', 
        amount: 50, 
        paidBy: 'Carlo' 
      })
    })
    
    expect(result.current.expenses).toHaveLength(3)
    expect(result.current.expenses[2].description).toBe('Benzina')
  })

  it('dovrebbe rimuovere una spesa', async () => {
    vi.mocked(api.deleteExpense).mockResolvedValue(undefined)
    
    const { result } = renderHook(() => useExpenses(groupId))
    
    await waitFor(() => expect(result.current.loading).toBe(false))
    
    await act(async () => {
      await result.current.remove(1)
    })
    
    expect(result.current.expenses).toHaveLength(1)
    expect(result.current.expenses[0].id).toBe(2)
  })

  it('dovrebbe gestire errori di fetch', async () => {
    vi.mocked(api.fetchExpenses).mockRejectedValue(new Error('Gruppo non trovato'))
    
    const { result } = renderHook(() => useExpenses('gruppo-inesistente'))
    
    await waitFor(() => {
      expect(result.current.error).toBe('Gruppo non trovato')
    })
  })
})
```

---

## 6. Mini-workshop: Costruisci e testa

### Esercizio: useBalances (SplitBill)

Costruisci e testa un hook `useBalances` che:
1. Accetta un `groupId`
2. Carica le spese del gruppo
3. Calcola automaticamente i bilanci
4. Espone `balances`, `loading`, `error`
5. Si aggiorna quando le spese cambiano

### Casi da testare

- [ ] Stato iniziale (loading true, balances vuoti)
- [ ] Bilanci calcolati correttamente dopo il caricamento
- [ ] Aggiornamento bilanci quando si aggiunge una spesa
- [ ] Gestione errore (gruppo non trovato)
- [ ] Bilanci a zero quando non ci sono spese

---

## Riepilogo

- Gli hook con logica complessa meritano test dedicati
- Usa `renderHook` per testare hook in isolamento
- Usa `act` per operazioni che modificano lo stato
- Usa `waitFor` per operazioni asincrone
- Mocka le dipendenze esterne (API, storage)

---

## Prossima lezione
Nella prossima lezione passeremo ai **test di integrazione per API REST** con Supertest.
