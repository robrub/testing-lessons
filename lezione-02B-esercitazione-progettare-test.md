# LEZIONE 2B
Esercitazione: Progettare i Test

## Obiettivi dell'esercitazione

In questa esercitazione metterai in pratica la metodologia appresa nella Lezione 2:
- Scrivere User Stories complete nel formato dettagliato
- Identificare i criteri di accettazione
- Applicare la classificazione Happy Path / Edge Case / Error
- Creare la matrice dei test

> 💡 Non scriverai codice in questa esercitazione. L'obiettivo è **progettare** i test prima ancora di pensare all'implementazione.

---

## Il Brief: SplitBill

### Contesto

Un gruppo di amici ti ha chiesto di sviluppare una piccola web app per gestire le spese condivise. Ogni volta che escono insieme (cene, viaggi, attività), qualcuno paga e poi devono ricordarsi chi deve cosa a chi. Attualmente usano un foglio Excel condiviso, ma è scomodo e spesso dimenticano di aggiornarlo.

### Obiettivo dell'app

**SplitBill** è una web app che permette a un gruppo di persone di:
1. Tenere traccia delle spese condivise
2. Sapere automaticamente chi deve soldi a chi
3. Segnare i debiti come saldati

### Utenti target

- Gruppi di amici che condividono spese (cene, viaggi, coinquilini)
- Nessuna registrazione richiesta per la prima versione (accesso tramite link condiviso)
- Utilizzo principalmente da smartphone

---

## Funzionalità richieste

### F1. Creazione gruppo

L'utente può creare un nuovo gruppo di spesa. Deve inserire:
- Nome del gruppo (es. "Vacanza Sardegna 2024", "Cene del sabato")
- Il proprio nome (diventa automaticamente il primo partecipante)

Dopo la creazione, l'utente riceve un link da condividere con gli altri partecipanti.

### F2. Partecipazione a un gruppo

Un utente può unirsi a un gruppo esistente tramite il link condiviso. Deve inserire solo il proprio nome.

### F3. Aggiunta spesa

Un partecipante può registrare una spesa. Deve specificare:
- Descrizione (es. "Cena pizzeria", "Benzina")
- Importo totale
- Chi ha pagato (seleziona tra i partecipanti)
- Come dividere: in parti uguali tra tutti, oppure selezionando chi partecipa alla spesa

### F4. Visualizzazione bilancio

Ogni partecipante può vedere:
- Il proprio saldo (quanto è in credito o in debito complessivamente)
- La lista dettagliata: "Devi €XX a Mario", "Luca ti deve €YY"
- Lo storico delle spese del gruppo

### F5. Saldo di un debito

Un partecipante può segnare un debito come saldato (es. "Ho pagato Mario"). Questo aggiorna i saldi di entrambi.

---

## Regole di business

1. **Divisione equa**: quando si divide in parti uguali, l'importo viene diviso per il numero di partecipanti alla spesa (non necessariamente tutti i membri del gruppo)

2. **Arrotondamento**: gli importi sono sempre arrotondati a 2 decimali. I centesimi di differenza vanno a chi ha pagato

3. **Saldo minimo**: debiti inferiori a €0,50 vengono ignorati nel calcolo finale (per evitare micro-transazioni)

4. **Nomi univoci**: all'interno di un gruppo, ogni partecipante deve avere un nome diverso

5. **Gruppo non vuoto**: un gruppo deve avere almeno 2 partecipanti per poter registrare spese

---

## Esercizio 1: Scrivi le User Stories

Per ciascuna delle 5 funzionalità (F1-F5), scrivi una User Story completa usando il formato dettagliato.

### Template da utilizzare

Per ogni User Story, usa questa struttura:

---

**[ID] — [Nome funzionalità]**

| Sezione | Contenuto |
|---------|-----------|
| **Scopo** | Obiettivo che l'utente vuole raggiungere |
| **Precondizioni** | Stato del sistema prima di iniziare |
| **Trigger** | Azione che avvia il flusso |
| **Passi** | 1. Primo passo<br/>2. Secondo passo<br/>3. ... |
| **UI Prima** | Cosa vede l'utente all'inizio |
| **UI Dopo** | Cosa vede l'utente dopo il successo |
| **Microcopy** | Testi, placeholder, messaggi specifici |
| **Errori/Edge** | Casi di errore e come gestirli |
| **Accettazione** | ✅ Criterio 1<br/>✅ Criterio 2<br/>✅ ... |

---

### Da completare

Scrivi le User Stories per:

1. **US-01**: Creazione gruppo
2. **US-02**: Partecipazione a un gruppo
3. **US-03**: Aggiunta spesa
4. **US-04**: Visualizzazione bilancio
5. **US-05**: Saldo di un debito

> 💡 **Suggerimento**: Per ogni storia, chiediti "Cosa potrebbe andare storto?" e inseriscilo nella sezione Errori/Edge.

---

## Esercizio 2: Identifica i test per US-03 (Aggiunta spesa)

La funzionalità "Aggiunta spesa" è la più complessa. Partendo dalla User Story che hai scritto, crea la matrice dei test.

### Passo 1: Identifica Input / Output / Side Effect

Compila questa tabella:

| Elemento | Cosa sono in questa funzionalità? |
|----------|-----------------------------------|
| **Input** | (elenca tutti gli input) |
| **Output** | (elenca tutti gli output) |
| **Side Effect** | (elenca tutti i side effect) |

### Passo 2: Classifica i test

Per ogni categoria, elenca almeno 3 scenari:

**Happy Path** (casi normali, tutto funziona)

| # | Scenario | Input | Output Atteso |
|---|----------|-------|---------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

**Edge Case** (casi limite, valori speciali)

| # | Scenario | Input | Output Atteso |
|---|----------|-------|---------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

**Error Handling** (errori e validazioni)

| # | Scenario | Input | Output Atteso |
|---|----------|-------|---------------|
| 1 | | | |
| 2 | | | |
| 3 | | | |

---

## Esercizio 3: La funzione di calcolo

Una delle funzioni più importanti dell'app è quella che calcola quanto ogni persona deve a ogni altra persona.

### Specifica

```
Funzione: calculateBalances(expenses, participants)

Input:
- expenses: lista delle spese registrate
- participants: lista dei nomi dei partecipanti

Output:
- Un oggetto che indica per ogni coppia di persone chi deve quanto a chi
```

### Esempio

```
Partecipanti: ["Alice", "Bob", "Carlo"]

Spese:
1. Cena: €30, pagato da Alice, diviso tra tutti (€10 a testa)
2. Cinema: €24, pagato da Bob, diviso tra Bob e Carlo (€12 a testa)

Calcolo:
- Spesa 1: Bob deve €10 ad Alice, Carlo deve €10 ad Alice
- Spesa 2: Carlo deve €12 a Bob

Bilancio finale:
- Alice: +€20 (in credito)
- Bob: -€10 + €12 = +€2 (in credito)
- Carlo: -€10 - €12 = -€22 (in debito)

Debiti:
- Carlo deve €20 ad Alice
- Carlo deve €2 a Bob
```

### Da completare

Crea la matrice dei test per questa funzione. Considera:

1. **Happy Path**
   - Spesa singola divisa equamente
   - Più spese, stesso pagatore
   - Più spese, pagatori diversi
   - Spesa non divisa tra tutti

2. **Edge Case**
   - Nessuna spesa registrata
   - Un solo partecipante paga tutto
   - Importo non divisibile esattamente (es. €10 diviso 3)
   - Debiti che si compensano (Alice deve €10 a Bob, Bob deve €10 ad Alice)
   - Debiti inferiori a €0,50

3. **Error Handling**
   - Lista partecipanti vuota
   - Spesa con importo negativo
   - Spesa con importo zero
   - Pagatore non presente nella lista partecipanti
   - Partecipanti alla spesa non presenti nel gruppo

---

## Esercizio 4: Test di integrazione

Oltre ai test unitari sulla funzione di calcolo, questa app richiede test che verifichino il flusso completo.

### Scenario da testare

Descrivi come testeresti manualmente (senza codice) il seguente scenario end-to-end:

```
Scenario: Gruppo di 3 amici gestisce le spese di una cena

1. Mario crea il gruppo "Cena del sabato"
2. Mario condivide il link con Luca e Anna
3. Luca si unisce al gruppo
4. Anna si unisce al gruppo
5. Mario paga la cena (€60) e la divide tra tutti
6. Luca paga il taxi (€15) diviso tra Luca e Anna
7. Tutti visualizzano il proprio bilancio
8. Anna salda il suo debito con Mario
9. Verifica che i bilanci siano aggiornati correttamente
```

Per ogni passo, specifica:
- **Given**: qual è lo stato iniziale
- **When**: quale azione viene eseguita
- **Then**: cosa verifichi

---

## Esercizio 5: Casi limite da discutere

Questi scenari non hanno una risposta "giusta" - richiedono decisioni di design. Per ognuno, scrivi:
1. Qual è il problema
2. Almeno due possibili soluzioni
3. Quale sceglieresti e perché

### Caso A: Il partecipante fantasma

> Carlo è stato aggiunto al gruppo ma non ha mai partecipato a nessuna spesa e non deve niente a nessuno. Deve apparire nel bilancio?

### Caso B: La modifica retroattiva

> Alice ha registrato una spesa di €100 divisa tra 4 persone. Dopo 2 giorni si accorge che l'importo era €120. Cosa succede ai bilanci già calcolati?

### Caso C: L'abbandono del gruppo

> Bob decide di lasciare il gruppo, ma ha ancora debiti pendenti. Può uscire? I suoi debiti rimangono?

### Caso D: La valuta

> Il gruppo è in vacanza all'estero. Alcune spese sono in Euro, altre in Dollari. Come gestiresti la conversione?

---

## Checklist di autovalutazione

Prima di considerare completata l'esercitazione, verifica:

### User Stories (Esercizio 1)
- [ ] Ho scritto tutte e 5 le User Stories
- [ ] Ogni storia ha tutte le sezioni compilate
- [ ] Ho identificato almeno 2 casi di errore per ogni storia
- [ ] I criteri di accettazione sono verificabili oggettivamente

### Matrice Test US-03 (Esercizio 2)
- [ ] Ho identificato tutti gli Input, Output e Side Effect
- [ ] Ho almeno 3 Happy Path
- [ ] Ho almeno 3 Edge Case
- [ ] Ho almeno 3 Error Handling
- [ ] Ogni test ha Input e Output Atteso chiari

### Funzione calculateBalances (Esercizio 3)
- [ ] Ho coperto tutti i casi suggeriti
- [ ] Ho considerato l'arrotondamento
- [ ] Ho considerato i debiti che si compensano
- [ ] Ho considerato la regola del saldo minimo (€0,50)

### Test E2E (Esercizio 4)
- [ ] Ho descritto ogni passo con Given/When/Then
- [ ] Ho verificato i bilanci attesi con calcoli corretti

### Casi limite (Esercizio 5)
- [ ] Ho analizzato tutti e 4 i casi
- [ ] Ho proposto almeno 2 soluzioni per caso
- [ ] Ho giustificato la mia scelta

---

## Prossima lezione

Nella prossima lezione configureremo **Vitest** e trasformeremo la matrice dei test in codice eseguibile.
