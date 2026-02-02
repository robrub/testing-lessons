# LEZIONE 9
Strategia di Testing e Progetto Finale

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Combinare efficacemente i diversi livelli di test
- Scegliere il tipo di test giusto per ogni situazione
- Applicare tutto ciò che hai imparato in un progetto completo

---

## 1. Come combinare Unit + Integration + E2E

### La regola del 70-20-10

| Tipo | Percentuale | Cosa testare |
|------|-------------|--------------|
| **Unit test** | ~70% | Logica pura, funzioni utility, validazioni |
| **Integration test** | ~20% | Comportamenti critici, API, interazioni |
| **E2E test** | ~10% | Flussi utente fondamentali |

> 💡 Questa è una linea guida, non una regola rigida. Adatta in base al progetto.

---

## 2. Cosa testare a ogni livello (con esempi SplitBill)

### Unit Test → Logica pura

Esempi da SplitBill:
- `calculateBalances()` - calcolo dei bilanci
- `dividiSpesa()` - divisione di un importo tra partecipanti
- `arrotondaImporto()` - arrotondamento a 2 decimali
- `isValidExpense()` - validazione di una spesa

```typescript
// ✅ Perfetto per unit test
function dividiSpesa(importo: number, partecipanti: string[]): number {
  return Math.round((importo / partecipanti.length) * 100) / 100
}
```

### Integration Test → Comportamenti critici

Esempi da SplitBill:
- `POST /groups/:id/expenses` - aggiunta spesa con aggiornamento bilanci
- `POST /groups/:id/settlements` - saldo debito
- Componente `ExpenseList` che carica dati via API
- Servizio di notifica quando qualcuno si unisce al gruppo

```typescript
// ✅ Perfetto per integration test
describe('POST /groups/:id/expenses', () => {
  it('dovrebbe creare una spesa e aggiornare i bilanci', async () => {
    // Testa l'intera pipeline: controller → service → database → calcolo bilanci
  })
})
```

### E2E Test → Flussi fondamentali

Esempi da SplitBill:
- Creazione gruppo e condivisione link
- Aggiunta spesa e verifica bilanci
- Saldo di un debito
- Flusso completo: crea gruppo → invita amici → aggiungi spese → visualizza chi deve cosa

```typescript
// ✅ Perfetto per E2E
test('flusso completo di una cena tra amici', async ({ page }) => {
  // Crea gruppo → Aggiungi partecipanti → Registra spesa → Verifica bilanci
})
```

---

## 3. Linee guida per scegliere il livello

```
┌─────────────────────────────────────────────────────────────┐
│                    COME SCEGLIERE                           │
├─────────────────────────────────────────────────────────────┤
│  La logica è pura (stesso input → stesso output)?           │
│     → Unit Test                                             │
│                                                             │
│  Coinvolge interazione tra componenti/moduli?               │
│     → Integration Test                                      │
│                                                             │
│  È un flusso critico per l'utente finale?                   │
│     → E2E Test                                              │
│                                                             │
│  È veloce da testare in isolamento?                         │
│     → Unit Test                                             │
│                                                             │
│  Richiede setup complesso (DB, API)?                        │
│     → Integration Test                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 4. Checklist di qualità dei test

### ✅ Un buon test:
- [ ] Ha un nome che descrive il comportamento
- [ ] Segue il pattern A-A-A (Arrange, Act, Assert)
- [ ] Testa UNA cosa sola
- [ ] È indipendente dagli altri test
- [ ] Non dipende dall'ordine di esecuzione
- [ ] È deterministico (stesso risultato ogni volta)
- [ ] È veloce
- [ ] Fallisce per il motivo giusto

### ❌ Un cattivo test:
- Testa l'implementazione invece del comportamento
- Ha troppi mock
- È fragile (si rompe a ogni refactoring)
- È lento senza motivo
- Dipende da stato globale
- Ha logica complessa al suo interno

---

## 5. Errori frequenti e come evitarli

| Errore | Problema | Soluzione |
|--------|----------|-----------|
| **Over-mocking** | Il test non verifica nulla di reale | Mocka solo le dipendenze esterne |
| **Test fragili** | Si rompono a ogni piccolo cambiamento | Testa il comportamento, non l'implementazione |
| **Test lenti** | Rallentano lo sviluppo | Usa più unit test, meno E2E |
| **Test duplicati** | Stesso comportamento testato più volte | Scegli il livello giusto |
| **Test non mantenuti** | Diventano obsoleti | Aggiorna i test insieme al codice |
| **Falsi positivi** | Test che passano anche quando il codice è rotto | Verifica che il test fallisca quando deve |

---

## 6. Esercitazione finale: SplitBill

Questa esercitazione finale ti permette di applicare tutto ciò che hai imparato testando l'app **SplitBill** che hai progettato nella lezione 2B.

### Traccia
> "Come gruppo di amici vogliamo registrare le spese condivise e sapere automaticamente chi deve soldi a chi"

### Requisiti funzionali (dalla lezione 2B)

1. Un utente può creare un gruppo e ricevere un link da condividere
2. Altri utenti possono unirsi al gruppo tramite il link
3. I partecipanti possono aggiungere spese, specificando chi ha pagato e come dividere
4. Ogni partecipante può vedere il proprio bilancio (credito/debito)
5. I partecipanti possono segnare un debito come saldato
6. I bilanci si aggiornano automaticamente

### Fase 1: Progettazione (30 min)

Riprendi le User Stories e la matrice dei test che hai creato nella lezione 2B:

1. **Seleziona i comportamenti chiave** da implementare e testare
2. **Mappa Input → Output** per la funzione `calculateBalances()`
3. **Classifica** ogni comportamento: logica pura vs impura
4. **Scegli il livello** di test per ogni comportamento
5. **Prioritizza** i test più importanti

### Fase 2: Implementazione Test (1h)

Implementa la funzione `calculateBalances()` e i relativi test.

#### 4 Unit Test per calculateBalances()
Implementa e testa questi scenari:
- Nessuna spesa → tutti i bilanci a zero
- Una spesa divisa equamente tra tutti
- Una spesa divisa solo tra alcuni partecipanti
- Più spese con pagatori diversi (lo scenario dell'esempio in 2B)

```typescript
// Scenario da testare (dalla lezione 2B):
// Partecipanti: ["Alice", "Bob", "Carlo"]
// Spese:
// 1. Cena: €30, pagato da Alice, diviso tra tutti (€10 a testa)
// 2. Cinema: €24, pagato da Bob, diviso tra Bob e Carlo (€12 a testa)
// 
// Bilancio finale:
// - Alice: +€20 (in credito)
// - Bob: -€10 + €12 = +€2 (in credito)
// - Carlo: -€10 - €12 = -€22 (in debito)
```

#### 2 Integration Test
- API `POST /groups/:id/expenses` (aggiunge spesa e aggiorna bilanci)
- API `GET /groups/:id/balances` (restituisce i bilanci calcolati)

#### 1 E2E Test
- Flusso completo: crea gruppo → aggiungi partecipanti → registra 2 spese → verifica bilanci

### Fase 3: Presentazione (30 min)

Presenta il tuo lavoro:
- Come hai implementato `calculateBalances()`?
- Quali edge case hai coperto (arrotondamento, debiti sotto €0.50)?
- Come hai gestito l'aggiornamento dei bilanci quando si aggiunge una spesa?
- Quali test ti hanno aiutato a trovare bug durante l'implementazione?

---

## 7. Template per la progettazione (SplitBill)

### Comportamenti identificati

| # | Comportamento | Input | Output | Livello |
|---|---------------|-------|--------|---------|
| 1 | Calcolare quota per partecipante | importo, partecipanti[] | quota (number) | Unit |
| 2 | Calcolare bilanci gruppo | expenses[], participants[] | { [name]: amount } | Unit |
| 3 | Aggiungere spesa | expense, groupId | expense salvata + bilanci aggiornati | Integration |
| 4 | Flusso completo gruppo | - | gruppo funzionante | E2E |

### Matrice dei casi di test (calculateBalances)

| Comportamento | Happy path | Errori | Edge case |
|---------------|------------|--------|-----------|
| Calcolo bilanci | Spesa singola divisa tra tutti | Lista partecipanti vuota | Importo non divisibile (€10/3) |
| | Più spese, pagatori diversi | Pagatore non nel gruppo | Debiti che si compensano |
| | Spesa divisa tra alcuni | Importo negativo | Debiti sotto €0.50 |

---

## Conclusione del modulo

Congratulazioni! Hai completato il modulo sul testing moderno.

### Cosa hai imparato:
- ✅ Fondamenti del testing e tipologie di test
- ✅ Come progettare test prima di scriverli (User Stories, matrici)
- ✅ Setup e utilizzo di Vitest
- ✅ Mocking efficace (API, date, servizi esterni)
- ✅ Testing di componenti React (BalanceCard, ExpenseList, AddExpenseForm)
- ✅ Testing di hook custom (useExpenses, useBalances)
- ✅ Integration test per API REST (groups, expenses, balances)
- ✅ E2E test con Playwright (flussi completi SplitBill)
- ✅ Strategia di testing completa (70-20-10)

### Cosa hai costruito:
Attraverso tutte le lezioni, hai progettato e testato **SplitBill**, un'app completa per dividere le spese tra amici. Questo ti ha permesso di vedere come i test si applicano a un progetto reale, dalla progettazione all'implementazione.

### Prossimi passi:
- Applica queste conoscenze nei tuoi progetti
- Inizia sempre dalla progettazione dei test (come nella lezione 2B)
- Preferisci pochi test ben fatti a molti test superficiali
- Ricorda: il test migliore è quello che ti fa scoprire un bug prima che arrivi in produzione!

---

> "Write tests. Not too many. Mostly integration." — Guillermo Rauch
