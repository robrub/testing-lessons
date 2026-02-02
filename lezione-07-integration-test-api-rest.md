# LEZIONE 7
Integration Test su API REST

## Obiettivi della lezione
Al termine di questa lezione sarai in grado di:
- Capire la differenza tra unit e integration test
- Configurare Supertest per testare API
- Scrivere test reali per endpoint REST

---

## 1. Differenze tra Unit e Integration Test

### Unit Test
- Testano una **singola unità** in isolamento
- Le dipendenze sono **mockate**
- Molto **veloci**

### Integration Test
- Testano l'**interazione tra componenti**
- Alcune parti sono **reali** (es. database in-memory)
- Più **lenti** ma più realistici

### Cosa è reale, cosa è mockato

| Componente | Unit Test | Integration Test |
|------------|-----------|------------------|
| Funzione/modulo | ✅ Reale | ✅ Reale |
| Database | ❌ Mock | ✅ Reale (in-memory) |
| API esterne | ❌ Mock | ❌ Mock |
| File system | ❌ Mock | Dipende |

> 💡 Negli integration test per API, testi l'app intera ma con un database finto e senza chiamate a servizi esterni.

---

## 2. Setup per API Test

### Strumenti necessari

```bash
npm install -D supertest @types/supertest
```

### Struttura del progetto consigliata

```
src/
├── app.ts          # Express app (esportata, senza listen)
├── server.ts       # Avvia il server (chiama app.listen)
├── routes/
├── controllers/
└── __tests__/
    └── api.test.ts
```

### Esportare l'app senza avviarla

```typescript
// app.ts
import express from 'express'
import { groupRoutes } from './routes/groups'
import { expenseRoutes } from './routes/expenses'

const app = express()
app.use(express.json())
app.use('/groups', groupRoutes)
app.use('/groups/:groupId/expenses', expenseRoutes)

export { app }
```

```typescript
// server.ts
import { app } from './app'

const PORT = process.env.PORT || 3000
app.listen(PORT, () => console.log(`SplitBill API running on port ${PORT}`))
```

> 💡 Separare `app` da `server` permette di testare senza avviare il server su una porta.

---

## 3. Concetti chiave di Supertest

### Struttura base

```typescript
import request from 'supertest'
import { app } from '../app'

describe('GET /users', () => {
  it('dovrebbe restituire la lista degli utenti', async () => {
    const response = await request(app)
      .get('/users')
      .expect(200)
      .expect('Content-Type', /json/)
    
    expect(response.body).toEqual([])
  })
})
```

### Metodi HTTP

```typescript
request(app).get('/users')           // GET
request(app).post('/users')          // POST
request(app).put('/users/1')         // PUT
request(app).patch('/users/1')       // PATCH
request(app).delete('/users/1')      // DELETE
```

### Inviare dati

```typescript
await request(app)
  .post('/users')
  .send({ name: 'Mario', email: 'mario@example.com' })
  .expect(201)
```

### Header e autenticazione

```typescript
await request(app)
  .get('/protected')
  .set('Authorization', 'Bearer token123')
  .expect(200)
```

---

## 4. Gestione del database nei test

### Opzioni comuni

| Approccio | Pro | Contro |
|-----------|-----|--------|
| Database in-memory (SQLite) | Veloce, isolato | Differenze con produzione |
| Container Docker | Identico a produzione | Più lento |
| Repository mock | Velocissimo | Meno realistico |

### Reset tra i test

```typescript
import { db } from '../database'

beforeEach(async () => {
  await db.clear()  // Pulisce tutte le tabelle
})

afterAll(async () => {
  await db.close()  // Chiude la connessione
})
```

---

## 5. Test reali di API REST con SplitBill

### Endpoint dell'app SplitBill

```
POST /groups                    → crea gruppo
GET /groups/:id                 → recupera gruppo
POST /groups/:id/join           → unisciti al gruppo
POST /groups/:id/expenses       → aggiungi spesa
GET /groups/:id/expenses        → lista spese
GET /groups/:id/balances        → calcola bilanci
```

### Casi tipici da testare

```typescript
import request from 'supertest'
import { app } from '../app'
import { db } from '../database'

describe('SplitBill API', () => {
  beforeEach(async () => {
    await db.clear()
  })

  describe('POST /groups', () => {
    it('dovrebbe creare un nuovo gruppo', async () => {
      const response = await request(app)
        .post('/groups')
        .send({ name: 'Vacanza Sardegna', creator: 'Alice' })
        .expect(201)
      
      expect(response.body).toMatchObject({
        id: expect.any(String),
        name: 'Vacanza Sardegna',
        participants: ['Alice'],
        shareLink: expect.stringContaining('/join/')
      })
    })

    it('dovrebbe restituire 400 per nome gruppo vuoto', async () => {
      await request(app)
        .post('/groups')
        .send({ name: '', creator: 'Alice' })
        .expect(400)
    })
  })

  describe('POST /groups/:id/expenses', () => {
    it('dovrebbe aggiungere una spesa al gruppo', async () => {
      // Arrange - crea gruppo con partecipanti
      const groupRes = await request(app)
        .post('/groups')
        .send({ name: 'Cena sabato', creator: 'Alice' })
      
      await request(app)
        .post(`/groups/${groupRes.body.id}/join`)
        .send({ name: 'Bob' })
      
      // Act
      const response = await request(app)
        .post(`/groups/${groupRes.body.id}/expenses`)
        .send({ 
          description: 'Cena pizzeria',
          amount: 30,
          paidBy: 'Alice',
          participants: ['Alice', 'Bob']
        })
        .expect(201)
      
      expect(response.body).toMatchObject({
        id: expect.any(String),
        description: 'Cena pizzeria',
        amount: 30,
        paidBy: 'Alice'
      })
    })

    it('dovrebbe restituire 400 per importo negativo', async () => {
      const groupRes = await request(app)
        .post('/groups')
        .send({ name: 'Test', creator: 'Alice' })
      
      await request(app)
        .post(`/groups/${groupRes.body.id}/expenses`)
        .send({ description: 'Test', amount: -10, paidBy: 'Alice' })
        .expect(400)
    })

    it('dovrebbe restituire 400 per pagatore non nel gruppo', async () => {
      const groupRes = await request(app)
        .post('/groups')
        .send({ name: 'Test', creator: 'Alice' })
      
      await request(app)
        .post(`/groups/${groupRes.body.id}/expenses`)
        .send({ description: 'Test', amount: 30, paidBy: 'Carlo' })
        .expect(400)
    })
  })

  describe('GET /groups/:id/balances', () => {
    it('dovrebbe calcolare i bilanci correttamente', async () => {
      // Arrange - crea gruppo e aggiungi spesa
      const groupRes = await request(app)
        .post('/groups')
        .send({ name: 'Test bilanci', creator: 'Alice' })
      
      await request(app)
        .post(`/groups/${groupRes.body.id}/join`)
        .send({ name: 'Bob' })
      
      await request(app)
        .post(`/groups/${groupRes.body.id}/expenses`)
        .send({ description: 'Cena', amount: 30, paidBy: 'Alice', participants: ['Alice', 'Bob'] })
      
      // Act & Assert
      const response = await request(app)
        .get(`/groups/${groupRes.body.id}/balances`)
        .expect(200)
      
      expect(response.body).toEqual({
        Alice: 15,  // in credito
        Bob: -15    // in debito
      })
    })

    it('dovrebbe restituire 404 per gruppo inesistente', async () => {
      await request(app)
        .get('/groups/gruppo-inesistente/balances')
        .expect(404)
    })
  })
})
```

---

## 6. Mini-workshop: API complete di SplitBill

### Esercizio

Implementa e testa le API per la gestione del saldo debiti:

| Endpoint | Descrizione |
|----------|-------------|
| `POST /groups/:id/settlements` | Registra un saldo (es. "Carlo ha pagato Alice") |
| `GET /groups/:id/settlements` | Lista dei saldi effettuati |
| `GET /groups/:id/debts` | Lista dei debiti ancora da saldare |
| `DELETE /groups/:id/settlements/:settlementId` | Annulla un saldo |

### Casi da testare (6-8 test)

- [ ] Registrazione saldo corretto (aggiorna i bilanci)
- [ ] Validazione: importo maggiore del debito reale
- [ ] Validazione: saldo tra persone senza debiti
- [ ] Lista saldi vuota
- [ ] Lista saldi con elementi
- [ ] Lista debiti dopo alcune spese
- [ ] Lista debiti dopo un saldo parziale
- [ ] Annullamento saldo (ripristina i bilanci)

---

## Riepilogo

- Gli integration test verificano l'interazione tra componenti
- Supertest permette di testare API senza avviare il server
- Separa `app` da `server` per facilitare il testing
- Resetta il database prima di ogni test
- Copri happy path, errori e edge case

---

## Prossima lezione
Nella prossima lezione impareremo i **test End-to-End con Playwright**.
