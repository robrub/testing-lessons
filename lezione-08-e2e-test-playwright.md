# LEZIONE 8
E2E Test con Playwright

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Capire la differenza tra E2E e UI test
- Configurare Playwright
- Scrivere i primi test E2E

---

## 1. Perché E2E ≠ UI test

### Cosa sono i test E2E

I test End-to-End simulano un **flusso utente completo**, dall'inizio alla fine:
- Aprono il browser
- Navigano nell'applicazione
- Interagiscono come farebbe un utente reale
- Verificano il risultato finale

### Cosa NON sono i test E2E

| E2E test | UI test |
|----------|---------|
| Testa un flusso completo | Testa l'aspetto grafico |
| Verifica comportamento | Verifica pixel/layout |
| Pochi test critici | Molti screenshot |

> 💡 L'E2E non è un sostituto dell'integration test. Non serve averne tanti: concentrati sui flussi più critici.

---

## 2. Setup Playwright

### Installazione

```bash
npm init playwright@latest
```

Questo comando:
- Installa Playwright
- Scarica i browser (Chromium, Firefox, WebKit)
- Crea la configurazione base

### Configurazione (`playwright.config.ts`)

```typescript
import { defineConfig } from '@playwright/test'

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
  },
  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
})
```

### Script nel `package.json`

```json
"scripts": {
  "test:e2e": "playwright test",
  "test:e2e:ui": "playwright test --ui"
}
```

---

## 3. Concetti principali

### Page e Browser

```typescript
import { test, expect } from '@playwright/test'

test('esempio base', async ({ page }) => {
  await page.goto('/')
  await expect(page).toHaveTitle('La mia app')
})
```

### Locators

I locator trovano elementi nella pagina:

```typescript
// Per ruolo (preferito)
page.getByRole('button', { name: 'Invia' })

// Per testo
page.getByText('Benvenuto')

// Per label
page.getByLabel('Email')

// Per placeholder
page.getByPlaceholder('Cerca...')

// Per test-id (ultimo resort)
page.getByTestId('submit-button')
```

### Interazioni

```typescript
await page.getByRole('button').click()
await page.getByLabel('Email').fill('test@example.com')
await page.getByRole('link', { name: 'Home' }).click()
await page.keyboard.press('Enter')
```

### Assertion

```typescript
await expect(page).toHaveURL('/dashboard')
await expect(page.getByText('Successo')).toBeVisible()
await expect(page.getByRole('button')).toBeEnabled()
await expect(page.getByRole('list')).toContainText('Item 1')
```

---

## 4. Attese automatiche

Playwright gestisce automaticamente le attese:

```typescript
// ✅ Playwright attende che il bottone appaia e sia cliccabile
await page.getByRole('button', { name: 'Invia' }).click()

// ✅ Playwright attende che il testo appaia
await expect(page.getByText('Salvato!')).toBeVisible()
```

> 💡 Non serve usare `sleep` o `waitForTimeout` nella maggior parte dei casi.

---

## 5. Modalità Headless e Headed

```bash
# Headless (default) - senza interfaccia grafica
npx playwright test

# Headed - con browser visibile
npx playwright test --headed

# UI mode - interfaccia interattiva
npx playwright test --ui
```

---

## 6. Esempi pratici con SplitBill

Useremo l'app **SplitBill** per vedere come scrivere test E2E realistici.

### Creazione di un gruppo

```typescript
test('dovrebbe creare un nuovo gruppo', async ({ page }) => {
  await page.goto('/')
  
  await page.getByRole('button', { name: 'Crea gruppo' }).click()
  await page.getByLabel('Nome gruppo').fill('Vacanza Sardegna')
  await page.getByLabel('Il tuo nome').fill('Alice')
  await page.getByRole('button', { name: 'Crea' }).click()
  
  await expect(page).toHaveURL(/\/groups\//)
  await expect(page.getByRole('heading', { name: 'Vacanza Sardegna' })).toBeVisible()
  await expect(page.getByText('Alice')).toBeVisible()
})
```

### Partecipazione a un gruppo tramite link

```typescript
test('dovrebbe unirsi a un gruppo esistente', async ({ page }) => {
  // Simula l'apertura del link di invito
  await page.goto('/join/abc123')
  
  await page.getByLabel('Il tuo nome').fill('Bob')
  await page.getByRole('button', { name: 'Unisciti' }).click()
  
  await expect(page.getByText('Bob')).toBeVisible()
  await expect(page.getByText('Ti sei unito al gruppo!')).toBeVisible()
})
```

### Aggiunta di una spesa

```typescript
test('dovrebbe aggiungere una spesa', async ({ page }) => {
  await page.goto('/groups/vacanza-sardegna')
  
  await page.getByRole('button', { name: 'Aggiungi spesa' }).click()
  await page.getByLabel('Descrizione').fill('Cena pizzeria')
  await page.getByLabel('Importo').fill('30')
  await page.getByLabel('Pagato da').selectOption('Alice')
  await page.getByRole('button', { name: 'Salva' }).click()
  
  await expect(page.getByText('Cena pizzeria')).toBeVisible()
  await expect(page.getByText('€30')).toBeVisible()
})
```

### Verifica bilanci aggiornati

```typescript
test('dovrebbe mostrare i bilanci corretti dopo una spesa', async ({ page }) => {
  // Setup: gruppo con Alice, Bob e una spesa di €30 pagata da Alice
  await page.goto('/groups/vacanza-sardegna')
  
  await page.getByRole('tab', { name: 'Bilanci' }).click()
  
  // Alice è in credito di €15 (ha pagato €30, la sua quota era €15)
  await expect(page.getByText('Alice: +€15')).toBeVisible()
  // Bob deve €15
  await expect(page.getByText('Bob deve €15 a Alice')).toBeVisible()
})
```

---

## 7. Mock delle API

Playwright può intercettare le chiamate API. Utile per testare scenari specifici in SplitBill:

```typescript
test('dovrebbe gestire un gruppo con molte spese', async ({ page }) => {
  // Intercetta la chiamata API per le spese
  await page.route('/api/groups/*/expenses', async route => {
    await route.fulfill({
      status: 200,
      contentType: 'application/json',
      body: JSON.stringify([
        { id: 1, description: 'Cena pizzeria', amount: 30, paidBy: 'Alice' },
        { id: 2, description: 'Cinema', amount: 24, paidBy: 'Bob' },
        { id: 3, description: 'Benzina', amount: 50, paidBy: 'Carlo' }
      ])
    })
  })
  
  await page.goto('/groups/vacanza-sardegna')
  
  await expect(page.getByRole('listitem')).toHaveCount(3)
})

test('dovrebbe mostrare errore quando il gruppo non esiste', async ({ page }) => {
  // Simula errore 404
  await page.route('/api/groups/gruppo-inesistente', async route => {
    await route.fulfill({
      status: 404,
      contentType: 'application/json',
      body: JSON.stringify({ error: 'Gruppo non trovato' })
    })
  })
  
  await page.goto('/groups/gruppo-inesistente')
  
  await expect(page.getByText('Gruppo non trovato')).toBeVisible()
})
```

> 💡 Il mock delle API negli E2E è utile per testare scenari difficili da riprodurre (errori, dati specifici, edge case).

---

## Riepilogo

- I test E2E simulano flussi utente completi
- Non sono UI test (non testano pixel)
- Playwright gestisce automaticamente le attese
- Usa locator semantici (`getByRole`, `getByLabel`)
- Concentrati sui flussi più critici (es. in SplitBill: creazione gruppo, aggiunta spesa, visualizzazione bilanci)

---

## Prossima lezione
Nella prossima lezione concluderemo il modulo con la **strategia di testing** e un **progetto finale**.
