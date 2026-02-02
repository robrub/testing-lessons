MODULO FORMATIVO - TESTING MODERNO PER FRONTEND & BACKEND

# Introduzione al Modulo
Questo modulo ti guiderà alla scoperta del testing moderno per applicazioni web full‑stack, con un approccio pratico, progressivo e ancorato ai reali workflow di sviluppo.

Gli strumenti principali che utilizzeremo:

- **Vitest** → per unit test e alcuni integration test
- **React Testing Library** → per testare componenti React
- **Supertest** → per testare API REST
- **Playwright** → per introdurre gli E2E moderni

Il focus del corso non è soltanto "scrivere test", ma imparare a **progettare test**, scegliere la tipologia corretta, capire i trade-off, e organizzare una strategia di testing sostenibile.

---

# Obiettivi di Apprendimento
Al termine del modulo sarai in grado di:

- Comprendere profondamente le differenze tra unit, integration ed end‑to‑end test
- Utilizzare Vitest per scrivere test di qualità
- Progettare test prima di scriverli tramite un metodo strutturato
- Effettuare mock di funzioni, moduli e servizi
- Testare componenti e hook React
- Testare API REST tramite Supertest
- Capire come e quando introdurre E2E test con Playwright
- Combinare i diversi livelli di test in una strategia coerente

---

# Struttura del Modulo

Il modulo è organizzato in 9 lezioni con argomenti atomici:

## Fondamenti e Metodologia
1. [Fondamenti del Testing](./lezione-01-fondamenti-del-testing.md) — Perché esiste il testing, tipologie, piramide vs trophy
2. [Metodologia: Progettare i Test](./lezione-02-metodologia-progettare-test.md) — User stories, Input/Output/Side Effect, matrice dei test
   - [Esercitazione: Progettare i Test](./lezione-02B-esercitazione-progettare-test.md) — Caso pratico SplitBill

## Unit Testing con Vitest
3. [Setup Vitest e Primi Unit Test](./lezione-03-setup-vitest-primi-unit-test.md) — Installazione, configurazione, pattern A-A-A
4. [Mocking con Vitest](./lezione-04-mocking-con-vitest.md) — Mock base e avanzato, antipattern da evitare

## Testing React
5. [Testing Componenti React](./lezione-05-testing-componenti-react.md) — React Testing Library, query semantiche
6. [Testing Hook React](./lezione-06-testing-hook-react.md) — renderHook, test di stato e side effect

## Integration e E2E Testing
7. [Integration Test su API REST](./lezione-07-integration-test-api-rest.md) — Supertest, test di endpoint, CRUD
8. [E2E Test con Playwright](./lezione-08-e2e-test-playwright.md) — Setup, locators, primi test E2E

## Conclusione
9. [Strategia di Testing e Progetto Finale](./lezione-09-strategia-testing-progetto-finale.md) — Combinare i livelli, esercitazione finale

---

# Materiale aggiuntivo

- Glossario dei termini principali
- Best practice per scrivere test chiari
- Checklist di qualità dei test
- Errori frequenti e come evitarli
