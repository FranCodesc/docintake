# DocIntake

> Acquisizione intelligente di fatture estere e DDT con l'AI (C# / .NET)

🚧 **Stato: in sviluppo** — vedi la [roadmap](#roadmap).

## Cosa fa

DocIntake trasforma documenti aziendali cartacei o non strutturati in dati strutturati e validati:

1. **Caricamento** — si carica un PDF o una foto di una fattura di un fornitore estero o di un DDT
2. **Estrazione** — un worker in background lo invia a un LLM e riceve un JSON strutturato
3. **Validazione** — controlli deterministici (totali delle righe, checksum di P.IVA/VAT ID, coerenza delle date) segnalano i campi incerti
4. **Revisione** — una persona controlla solo i campi segnalati, li corregge e conferma

## Perché

In Italia le fatture B2B nazionali sono già elettroniche (XML FatturaPA via SDI).
Arrivano ancora su carta o come PDF non strutturati soprattutto i **documenti di trasporto** e le **fatture dei fornitori esteri**, e spesso qualcuno li ricopia ancora a mano.

L'obiettivo è un uso dell'AI pensato per la produzione: l'LLM propone, la validazione decide, una persona conferma.

## Stack tecnologico

- **Backend:** .NET 10, ASP.NET Core Web API
- **Dati:** PostgreSQL, Entity Framework Core
- **Elaborazione:** BackgroundService + Channel\<T\>
- **AI:** Claude API con output strutturato
- **Frontend:** React
- **Dati di test:** documenti sintetici generati con QuestPDF

## Roadmap

- [ ] Fase 1 — Struttura della solution, modello dati, database
- [ ] Fase 2 — Caricamento e archiviazione dei file
- [ ] Fase 3 — Worker in background e coda
- [ ] Fase 4 — Estrazione con LLM
- [ ] Fase 5 — Validazione e revisione umana
- [ ] Fase 6 — Frontend React
- [ ] Fase 7 — Test, Docker, CI

## Autore

Francesco Benassi