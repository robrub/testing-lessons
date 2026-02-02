# LEZIONE 5
Testing Componenti React

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Capire la filosofia di React Testing Library
- Usare `render`, `screen` e `userEvent`
- Scrivere test che verificano il comportamento dal punto di vista dell'utente

---

## 1. Filosofia di React Testing Library

> "The more your tests resemble the way your software is used, the more confidence they can give you."

React Testing Library **non testa la struttura del componente**, ma il **comportamento dal punto di vista dell'utente**.

### Cosa significa in pratica

| ❌ NON testare | ✅ Testare |
|----------------|-----------|
| L'HTML generato | Cosa vede l'utente |
| Gli stili CSS | Come l'utente interagisce |
| La struttura interna | Il risultato delle azioni |
| Lo stato del componente | Il comportamento visibile |

---

## 2. Setup

### Installazione

```bash
npm install -D @testing-library/react @testing-library/jest-dom @testing-library/user-event
```

### Configurazione Vitest per React

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    setupFiles: ['./src/test/setup.ts']
  }
})
```

```typescript
// src/test/setup.ts
import '@testing-library/jest-dom'
```

---

## 3. Concetti chiave

### `render()` - Renderizza il componente

```typescript
import { render } from '@testing-library/react'
import { Button } from './Button'

render(<Button label="Clicca" />)
```

### `screen` - Accedi agli elementi renderizzati

```typescript
import { render, screen } from '@testing-library/react'

render(<Button label="Clicca" />)

const button = screen.getByRole('button', { name: 'Clicca' })
```

### `userEvent` - Simula interazioni utente

```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'

render(<Button onClick={handleClick} />)

await userEvent.click(screen.getByRole('button'))
```

---

## 4. Query semantiche

Usa le query nell'ordine di priorità consigliato:

| Priorità | Query | Quando usarla |
|----------|-------|---------------|
| 1️⃣ | `getByRole` | Elementi accessibili (button, link, heading) |
| 2️⃣ | `getByLabelText` | Form inputs con label |
| 3️⃣ | `getByPlaceholderText` | Input con placeholder |
| 4️⃣ | `getByText` | Testo visibile |
| 5️⃣ | `getByTestId` | Ultimo resort (data-testid) |

### Esempi

```typescript
// ✅ Preferito - usa il ruolo semantico
screen.getByRole('button', { name: 'Invia' })

// ✅ Per form con label
screen.getByLabelText('Email')

// ✅ Per testo visibile
screen.getByText('Benvenuto!')

// ⚠️ Ultimo resort
screen.getByTestId('submit-button')
```

### Varianti delle query

| Prefisso | Comportamento |
|----------|--------------|
| `getBy` | Trova l'elemento, errore se non esiste |
| `queryBy` | Trova l'elemento, `null` se non esiste |
| `findBy` | Trova l'elemento (async), errore se non esiste |
| `getAllBy` | Trova tutti gli elementi |

---

## 5. Esempi pratici con SplitBill

Useremo componenti dell'app **SplitBill** per vedere come applicare i test in scenari reali.

### Test di un componente presentazionale: BalanceCard

```typescript
import { render, screen } from '@testing-library/react'
import { BalanceCard } from './BalanceCard'

describe('BalanceCard', () => {
  it('dovrebbe mostrare il debito verso un altro utente', () => {
    render(<BalanceCard name="Bob" amount={-10} />)
    
    expect(screen.getByText('Devi €10 a Bob')).toBeInTheDocument()
  })

  it('dovrebbe mostrare il credito da un altro utente', () => {
    render(<BalanceCard name="Carlo" amount={15} />)
    
    expect(screen.getByText('Carlo ti deve €15')).toBeInTheDocument()
  })

  it('dovrebbe mostrare bilancio zero', () => {
    render(<BalanceCard name="Alice" amount={0} />)
    
    expect(screen.getByText('Pari con Alice')).toBeInTheDocument()
  })
})
```

### Test di un componente con stato: ExpenseList

```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ExpenseList } from './ExpenseList'

describe('ExpenseList', () => {
  const mockExpenses = [
    { id: 1, description: 'Cena pizzeria', amount: 30, paidBy: 'Alice' },
    { id: 2, description: 'Cinema', amount: 24, paidBy: 'Bob' }
  ]

  it('dovrebbe mostrare tutte le spese', () => {
    render(<ExpenseList expenses={mockExpenses} />)
    
    expect(screen.getByText('Cena pizzeria')).toBeInTheDocument()
    expect(screen.getByText('Cinema')).toBeInTheDocument()
  })

  it('dovrebbe filtrare le spese per pagatore', async () => {
    render(<ExpenseList expenses={mockExpenses} />)
    
    await userEvent.selectOptions(
      screen.getByLabelText('Filtra per pagatore'),
      'Alice'
    )
    
    expect(screen.getByText('Cena pizzeria')).toBeInTheDocument()
    expect(screen.queryByText('Cinema')).not.toBeInTheDocument()
  })
})
```

### Test di un form: AddExpenseForm

```typescript
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { AddExpenseForm } from './AddExpenseForm'

describe('AddExpenseForm', () => {
  const participants = ['Alice', 'Bob', 'Carlo']

  it('dovrebbe chiamare onSubmit con i dati della spesa', async () => {
    const handleSubmit = vi.fn()
    render(<AddExpenseForm participants={participants} onSubmit={handleSubmit} />)
    
    await userEvent.type(screen.getByLabelText('Descrizione'), 'Cena pizzeria')
    await userEvent.type(screen.getByLabelText('Importo'), '30')
    await userEvent.selectOptions(screen.getByLabelText('Pagato da'), 'Alice')
    await userEvent.click(screen.getByRole('button', { name: 'Aggiungi spesa' }))
    
    expect(handleSubmit).toHaveBeenCalledWith({
      description: 'Cena pizzeria',
      amount: 30,
      paidBy: 'Alice',
      participants: ['Alice', 'Bob', 'Carlo']
    })
  })

  it('dovrebbe mostrare errore per importo non valido', async () => {
    render(<AddExpenseForm participants={participants} onSubmit={vi.fn()} />)
    
    await userEvent.type(screen.getByLabelText('Importo'), '-10')
    await userEvent.click(screen.getByRole('button', { name: 'Aggiungi spesa' }))
    
    expect(screen.getByText('L\'importo deve essere positivo')).toBeInTheDocument()
  })
})
```

---

## 6. Cosa NON testare

- ❌ **L'HTML** → cambia spesso, non è il comportamento
- ❌ **Gli stili CSS** → usa visual regression testing se necessario
- ❌ **La struttura interna** → implementation detail
- ❌ **Librerie di terze parti** → sono già testate

---

## Riepilogo

- React Testing Library testa il comportamento, non la struttura
- Usa `render` per renderizzare, `screen` per trovare elementi, `userEvent` per interagire
- Preferisci query semantiche (`getByRole`, `getByLabelText`)
- Non testare implementation details

---

## Prossima lezione
Nella prossima lezione impareremo a testare gli **hook React custom**.
