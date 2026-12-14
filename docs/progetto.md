# DocIntake — Documento di progetto

Dec 14, 2026 · @Francesco

## Obiettivo e contesto

DocIntake trasforma fatture di fornitori esteri e DDT (PDF o foto) in dati strutturati, con estrazione AI, validazione automatica e revisione umana dei campi incerti.

- **Perché questi documenti**: in Italia le fatture B2B nazionali sono già elettroniche (XML FatturaPA via SDI). Restano cartacei o non strutturati i DDT, le fatture di fornitori esteri, le ricevute e le note spese.
- **Perché questo progetto**: è un progetto da portfolio in C#/.NET che unisce un gestionale "da azienda" a un uso dell'AI da produzione (estrazione, validazione, revisione), diverso dal chatbot RAG del progetto finale del master (ScoutEdge).
- **Sviluppo futuro**: riconciliazione DDT ↔ fattura, cioè verificare che la merce fatturata corrisponda a quella consegnata.

## Perimetro MVP

L'MVP copre il ciclo completo di un singolo documento, dal caricamento alla conferma.

**Incluso**

- Upload di PDF o immagine (fattura estera o DDT)
- Elaborazione in background: invio all'LLM e ricezione di un JSON strutturato
- Validazione automatica (somme, checksum P.IVA/VAT ID, date coerenti, campi mancanti)
- Schermata di revisione con i campi incerti evidenziati, correzione e conferma
- Archivio con ricerca e filtri

**Escluso (per ora)**

- Riconciliazione DDT ↔ fattura (lo schema non deve impedirla)
- Entità Fornitore separata (il mittente resta un insieme di campi del documento)
- Autenticazione multiutente e ruoli
- Storage cloud (Azure Blob / S3): previsto tramite interfaccia, non implementato

## Stack tecnologico

Backend in C#/.NET, frontend in React, con l'AI come servizio esterno dietro un'interfaccia.

| Area | Scelta | Note |
| --- | --- | --- |
| Runtime | .NET 10 (LTS) | ASP.NET Core Web API |
| Database | PostgreSQL + EF Core | Avviato in locale con Docker Compose |
| Coda di lavoro | `BackgroundService` + `Channel<T>` | Nessuna infrastruttura esterna nell'MVP |
| AI | Claude API | Input PDF/immagine, output strutturato JSON |
| Storage file | File system locale dietro `IFileStorage` | Percorso configurabile, cartella in `.gitignore` |
| Frontend | React | Revisione e archivio; lo sforzo principale resta sul backend |
| Dati di test | QuestPDF | Generatore di fatture e DDT fittizi |
| Qualità | Test, Docker, GitHub Actions | Fase finale della roadmap |

## Architettura

La solution `DocIntake.sln` è divisa in tre progetti, e ogni documento attraversa un ciclo di stati gestito da un worker in background.

**Progetti**

- `DocIntake.Api`: endpoint, configurazione, dependency injection.
- `DocIntake.Core`: entità, enum e regole di dominio. Non dipende da nessun altro progetto.
- `DocIntake.Infrastructure`: `AppDbContext` (EF Core), implementazione di `IFileStorage`, client LLM.

**Storage dei file**

- Percorso configurabile in `appsettings.json`; la cartella è esclusa da Git e, in Docker, montata come volume.
- Ogni file è salvato con un GUID come nome; nel DB restano nome originale, content type, dimensione e hash SHA-256.
- L'hash SHA-256 ha un indice unico, così lo stesso documento non viene caricato due volte.

**Ciclo di vita del documento**

```mermaid
stateDiagram-v2
    [*] --> Caricato
    Caricato --> InElaborazione: il worker prende il documento
    InElaborazione --> DaRevisionare: estrazione riuscita
    InElaborazione --> Errore: chiamata fallita
    Errore --> InElaborazione: nuova estrazione
    DaRevisionare --> Confermato: revisione umana
    Confermato --> [*]
```

Il worker porta il documento da Caricato a DaRevisionare; se la chiamata all'LLM fallisce passa in Errore e si rielabora con una nuova Estrazione.

## Modello dati

`Documento` è l'entità centrale: tiene i campi comuni e usa la composizione per i dettagli specifici di fattura e DDT.

| Entità | Ruolo | Relazione con Documento |
| --- | --- | --- |
| `Documento` | File, stato, dati comuni estratti | — |
| `RigaDocumento` | Righe con articolo, quantità, prezzo | N:1 |
| `DettagliFattura` | Valuta, imponibile, imposta, totale, scadenza | 1:1 (opzionale) |
| `DettagliDdt` | Destinatario, consegna, causale, vettore, colli, peso | 1:1 (opzionale) |
| `Estrazione` | Storico delle chiamate all'LLM con JSON grezzo | N:1 |
| `Segnalazione` | Campo incerto o non valido, con motivo | N:1 |

**Regole di tipo**

- Soldi e quantità in `decimal`, mai `double`.
- Dati estratti nullable: al caricamento non esistono ancora.
- Numeri di documento e codici articolo in `string` (contengono lettere e zeri iniziali).
- `DateOnly` per le date documento, `DateTime` dove conta l'ora (inizio trasporto).

```csharp
public enum TipoDocumento { FatturaEstera, Ddt }

public enum StatoDocumento { Caricato, InElaborazione, DaRevisionare, Confermato, Errore }

public class Documento
{
    public int Id { get; set; }
    public TipoDocumento Tipo { get; set; }
    public StatoDocumento Stato { get; set; } = StatoDocumento.Caricato;
    public DateTime CaricatoIl { get; set; }
    public DateTime? ConfermatoIl { get; set; }

    public string NomeFileOriginale { get; set; } = "";
    public string ChiaveFile { get; set; } = "";
    public string ContentType { get; set; } = "";
    public string HashSha256 { get; set; } = "";
    public long DimensioneByte { get; set; }

    public string? Numero { get; set; }
    public DateOnly? DataDocumento { get; set; }
    public string? MittenteNome { get; set; }
    public string? MittenteIdFiscale { get; set; }

    public List<RigaDocumento> Righe { get; set; } = new();
    public List<Estrazione> Estrazioni { get; set; } = new();
    public List<Segnalazione> Segnalazioni { get; set; } = new();
    public DettagliFattura? DettagliFattura { get; set; }
    public DettagliDdt? DettagliDdt { get; set; }
}

public class RigaDocumento
{
    public int Id { get; set; }
    public int NumeroRiga { get; set; }
    public string? CodiceArticolo { get; set; }
    public string Descrizione { get; set; } = "";
    public decimal Quantita { get; set; }
    public string? UnitaMisura { get; set; }
    public decimal? PrezzoUnitario { get; set; }
    public decimal? ImportoRiga { get; set; }

    public int DocumentoId { get; set; }
    public Documento Documento { get; set; } = null!;
}

public class DettagliFattura
{
    public int Id { get; set; }
    public string? Valuta { get; set; }
    public decimal? Imponibile { get; set; }
    public decimal? Imposta { get; set; }
    public decimal? Totale { get; set; }
    public DateOnly? DataScadenza { get; set; }
    public string? CondizioniPagamento { get; set; }

    public int DocumentoId { get; set; }
    public Documento Documento { get; set; } = null!;
}

public class DettagliDdt
{
    public int Id { get; set; }
    public string? DestinatarioNome { get; set; }
    public string? LuogoConsegna { get; set; }
    public string? CausaleTrasporto { get; set; }
    public string? Vettore { get; set; }
    public int? NumeroColli { get; set; }
    public decimal? PesoKg { get; set; }
    public DateTime? InizioTrasporto { get; set; }

    public int DocumentoId { get; set; }
    public Documento Documento { get; set; } = null!;
}

public class Estrazione
{
    public int Id { get; set; }
    public DateTime AvviataIl { get; set; }
    public DateTime? CompletataIl { get; set; }
    public string Modello { get; set; } = "";
    public string VersionePrompt { get; set; } = "";
    public string? JsonGrezzo { get; set; }
    public bool Riuscita { get; set; }
    public string? MessaggioErrore { get; set; }
    public int? TokenInput { get; set; }
    public int? TokenOutput { get; set; }

    public int DocumentoId { get; set; }
    public Documento Documento { get; set; } = null!;
}

public class Segnalazione
{
    public int Id { get; set; }
    public string Campo { get; set; } = "";
    public string Motivo { get; set; } = "";

    public int DocumentoId { get; set; }
    public Documento Documento { get; set; } = null!;
}
```

## Estrazione AI e validazione

L'LLM propone i dati, ma è la validazione deterministica a decidere cosa finisce in revisione.

**Estrazione**

- Il worker invia il file all'LLM e riceve un JSON con uno schema fisso (output strutturato).
- Ogni chiamata, riuscita o fallita, diventa una `Estrazione` con JSON grezzo, modello, versione del prompt, timestamp e token. Così si possono confrontare i prompt e stimare il costo per documento.

**Validazione e segnalazioni**

Un campo genera una `Segnalazione` (campo + motivo) quando:

- manca un dato obbligatorio;
- fallisce un controllo: somma delle righe diversa dal totale, `ImportoRiga` diverso da quantità × prezzo, checksum P.IVA/VAT ID non valido, date incoerenti;
- la confidenza dichiarata dall'LLM è sotto soglia.

La confidenza dell'LLM da sola non basta: il modello può dichiararsi sicuro anche quando sbaglia. Per questo pesa insieme ai controlli deterministici.

## Dati di test

I documenti di test sono generati in C# con QuestPDF, così per ognuno esiste la risposta corretta e si può misurare l'accuratezza dell'estrazione.

- Aziende fittizie, con P.IVA/VAT ID inventati ma dal checksum valido.
- 3–4 layout diversi, per non far "imparare" all'LLM un solo formato.
- Casi sporchi: documenti stampati e rifotografati, storti, con poca luce.
- Errori voluti (totale che non torna, ID fiscale errato, data mancante) per testare la validazione.
- Accanto a ogni PDF, il JSON corretto: insieme formano il set di valutazione, con l'accuratezza misurata campo per campo.
- Mai documenti reali con dati di persone o aziende, salvo anonimizzazione.

## Registro decisioni

Ogni scelta di progetto viene registrata qui con il suo motivo; le nuove vanno in cima.

| Data | Decisione | Motivo |
| --- | --- | --- |
| 14/12/2026 | Frontend in React (non Blazor) | Già conosciuto e molto richiesto; il valore del progetto sta nel backend C# e nell'AI |
| 14/12/2026 | Nome del progetto: DocIntake | Termine del settore, si capisce subito cosa fa; nessun repo GitHub rilevante con lo stesso nome |
| 14/12/2026 | Segnalazioni per campo invece di un flag booleano | Dicono quale campo è incerto e perché |
| 14/12/2026 | Entità `Estrazione` con JSON grezzo, modello, prompt e token | Debug, confronto tra prompt, costo per documento |
| 14/12/2026 | File salvati con GUID dietro `IFileStorage` | Niente collisioni o path traversal; storage sostituibile |
| 14/12/2026 | Composizione (`DettagliFattura?`, `DettagliDdt?`) invece di ereditarietà | Campi comuni in un posto, specifici separati e opzionali |
| 14/12/2026 | Documenti target: fatture estere + DDT | Le fatture B2B italiane sono già XML via SDI |
| 14/12/2026 | Gestionale con AI nel flusso di lavoro, non in chat | Distinguersi dal progetto finale del master (ScoutEdge) |

## Roadmap e stato

Il progetto è nella fase 1: le entità sono definite, manca la creazione della solution e del database.

| Fase | Contenuto | Stato |
| --- | --- | --- |
| 1. Struttura e DB | Solution, entità, PostgreSQL, prima migration, endpoint di prova | In corso |
| 2. Upload | Caricamento e salvataggio file con `IFileStorage` | Da fare |
| 3. Worker e coda | `BackgroundService` + `Channel<T>`, gestione stati | Da fare |
| 4. Estrazione LLM | Chiamata con output strutturato, salvataggio `Estrazione` | Da fare |
| 5. Validazione e revisione | Regole, `Segnalazione`, API di correzione e conferma | Da fare |
| 6. Frontend | React: upload, revisione, archivio | Da fare |
| 7. Qualità e rilascio | Test, Docker, CI con GitHub Actions, README | Da fare |

**Fase 1 — passi**

- [x] Definire le entità del dominio
- [x] Verificare prerequisiti: .NET 10 SDK, Docker Desktop, IDE
- [ ] Creare la solution con i progetti Api, Core, Infrastructure
- [ ] Avviare PostgreSQL con `docker-compose.yml`
- [ ] Scrivere `AppDbContext` (precisione dei decimal, indice unico su `HashSha256`, enum come testo)
- [ ] Connection string negli user secrets
- [ ] Prima migration (`Iniziale`) e `database update`
- [x] Repo GitHub, `.gitignore`, primo commit
- [ ] Endpoint `GET /documenti` che risponde con una lista vuota

## Metodo di lavoro e convenzioni

Lo sviluppo procede per fasi, con questo documento come riferimento.

Repository: [github.com/FranCodesc/docintake](https://github.com/FranCodesc/docintake) (pubblico).

**Metodo**

- Una fase alla volta, ognuna chiusa da un endpoint o una funzionalità verificabile.
- Questo documento è la fonte di verità e si aggiorna alla fine di ogni fase.
- Task di ogni fase tracciati con le GitHub Issues.

**Convenzioni di codice**

- Classi, proprietà e metodi in PascalCase; variabili locali e parametri in camelCase.
- Nomi del dominio in italiano (`Documento`, `RigaDocumento`), termini tecnici in inglese (`Repository`, `Service`).
- Namespace che seguono i progetti: `DocIntake.Api`, `DocIntake.Core`, `DocIntake.Infrastructure`.
- Segreti (API key, connection string) mai nel repo: user secrets in sviluppo, variabili d'ambiente in produzione.
