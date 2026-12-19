# Vibe CRM

CRM multi-tenant costruito con React, TypeScript e Supabase. Gestisce clienti, progetti, task e fatture all'interno di organizzazioni isolate con Row Level Security.

---

## A cosa serve

Vibe CRM è un gestionale per chi lavora per più clienti, per esempio un'agenzia o uno studio professionale. Tiene in un unico posto clienti, progetti, attività e fatture. Più organizzazioni (i *tenant*) possono usare la stessa applicazione senza mai vedere i dati l'una dell'altra: l'isolamento è garantito dal database, non dall'interfaccia.

### Percorso tipico

1. **Accesso.** Ci si registra o si accede con email e password dalla pagina `/auth`.
2. **Dashboard.** Mostra le statistiche dell'organizzazione e il grafico dei ricavi degli ultimi 12 mesi.
3. **Clienti.** Anagrafica con contatti, indirizzo e P.IVA; ogni cliente è attivo, inattivo o prospect.
4. **Progetti.** Ogni progetto è legato a un cliente, con priorità (bassa, media, alta, urgente), stato (pianificazione, attivo, in pausa, completato, annullato), budget e scadenze.
5. **Task.** Il lavoro si divide in attività, in vista elenco o su una bacheca Kanban con cinque colonne (Backlog, To Do, In Progress, Review, Done): si spostano con il drag and drop.
6. **Allegati.** A progetti e task si possono allegare file fino a 10 MB: PDF, Word, Excel, testo e immagini (JPG, PNG, GIF, SVG).
7. **Fatture.** Si crea la fattura con le voci di dettaglio, si scarica il PDF e lo si invia via email al destinatario. Lo stato è *pending*, *sent* o *paid*. L'invio usa una funzione serverless Supabase (`send-invoice`) con il servizio Resend; senza la chiave `RESEND_API_KEY` la funzione non spedisce nulla e aggiorna solo lo stato.

### Ruoli e permessi

I ruoli sono `superadmin`, `owner`, `admin`, `member` e `client`. Dalle policy del database risulta che i membri gestiscono clienti, progetti, task e allegati della propria organizzazione, mentre fatture e gestione dei membri sono riservate agli amministratori. Il **superadmin** vede tutte le organizzazioni e può crearle, modificarle ed eliminarle dalla sezione `/organizations`, accessibile solo a lui.

### Pagine

| Percorso | Contenuto |
|---|---|
| `/dashboard` | Statistiche e grafico dei ricavi |
| `/clients`, `/projects`, `/invoices` | Elenco, creazione e modifica di ciascuna entità |
| `/tasks`, `/tasks/board` | Task in elenco e in bacheca Kanban |
| `/users`, `/profile` | Membri dell'organizzazione e profilo personale |
| `/organizations` | Gestione dei tenant (solo superadmin) |

---

## Stack

- **Frontend** — React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui
- **Backend** — Supabase (PostgreSQL + RLS)
- **State / Data** — TanStack React Query v5
- **Form** — React Hook Form + Zod
- **PDF** — @react-pdf/renderer
- **Kanban** — @dnd-kit
- **Test** — Vitest, Testing Library, Playwright

---

## Avvio rapido

```bash
npm install
cp .env.example .env    # in PowerShell: Copy-Item .env.example .env
# apri .env e inserisci URL e chiave pubblicabile del tuo progetto Supabase
npm run dev
```

L'applicazione è disponibile su `http://localhost:5173`.

Servono un progetto Supabase e le variabili del file `.env` (vedi `.env.example`). Per creare l'utente superadmin e i dati di prova: [`docs/SETUP.md`](docs/SETUP.md).

---

## Struttura del progetto

```
src/
├── pages/           # Componenti di routing (una pagina per entità)
├── components/      # Componenti UI raggruppati per dominio
│   ├── auth/        # ProtectedRoute, SuperadminRoute
│   ├── clients/     # Tabella e dialog clienti
│   ├── invoices/    # Tabella, dialog, generazione PDF
│   ├── projects/    # Dialog progetti
│   ├── tasks/       # Tabella, dialog, KanbanBoard
│   ├── dashboard/   # StatCard, RevenueChart
│   ├── layout/      # AppSidebar, DashboardLayout, Header
│   └── ui/          # Libreria shadcn/ui (Radix UI)
├── hooks/           # Custom hooks (React Query) per ogni entità
├── services/        # Logica di business Supabase
├── contexts/        # AuthContext, ThemeContext
└── integrations/
    └── supabase/    # Client e tipi generati dal database
```

---

## Funzionalità

- Gestione clienti con anagrafica completa (email, telefono, indirizzo, P.IVA, stato)
- Progetti con priorità, budget, date e collegamento al cliente
- Task con vista lista e Kanban drag & drop
- Fatture con voci di dettaglio, export PDF, invio via email e stati (pending / sent / paid)
- Dashboard con KPI e grafico dei ricavi
- Upload allegati su progetti e task
- Gestione utenti con ruoli: `superadmin`, `owner`, `admin`, `member`, `client`
- Tema chiaro / scuro

---

## Multi-tenancy

Ogni risorsa (client, progetto, fattura, ecc.) appartiene a un'organizzazione tramite `organization_id`. L'isolamento è garantito da **Row Level Security** a livello di database — non solo da filtri applicativi.

La cache di React Query viene svuotata a ogni login/logout per impedire l'accesso ai dati di un utente precedente.

---

## Sicurezza e RLS

- **Chiave pubblicabile.** Il client usa solo la chiave pubblicabile (`anon`) di Supabase, pensata per stare nel browser e senza privilegi speciali. La protezione dei dati non dipende dal segreto della chiave ma dalle policy RLS. I valori stanno nel file `.env`, che non è nel repository: si parte da `.env.example`.
- **RLS attiva su 11 tabelle:** `attachments`, `clients`, `invoice_line_items`, `invoices`, `newsletter_subscriptions`, `organization_members`, `organizations`, `profiles`, `projects`, `tasks`, `user_roles`. L'ultima migrazione definisce 33 policy, 4 delle quali sul bucket di storage degli allegati.
- Le policy si appoggiano a funzioni del database (`is_org_member`, `has_org_access`, `is_superadmin`) che verificano l'appartenenza all'organizzazione o il ruolo di superadmin.
- **Test.** `tests/security/rls-policy-enforcement.property.test.ts` verifica, con test property-based (fast-check), che un utente non superadmin non riceva risultati dalla tabella `organizations`. Di default il test usa un Supabase locale (`http://127.0.0.1:54321`, avviabile con `supabase start`); se `VITE_SUPABASE_URL` è impostata punta invece a quel progetto, quindi per i test usa un'istanza locale e non quella reale.
- **Chiavi dimostrative nei test.** I token JWT presenti in `playwright.config.ts` e nei file di test (campo `iss` uguale a `supabase-demo`) sono le chiavi standard dell'istanza locale di Supabase avviata con `supabase start`: sono pubbliche nella documentazione di Supabase e non danno accesso a progetti reali.

---

## Script disponibili

```bash
npm run dev          # Avvia il server di sviluppo
npm run build        # Build di produzione
npm run preview      # Anteprima della build
npm run lint         # Linting ESLint
npm test             # Esegue i test (single run)
npm run test:watch   # Test in modalità watch
npm run test:ui      # Dashboard UI dei test
```

---

## Origine del progetto

Questo repository è una copia didattica del progetto del corso `hidran/hidran-vibe-crm` ([github.com/hidran/hidran-vibe-crm](https://github.com/hidran/hidran-vibe-crm)): quasi tutto il codice (`src/`, `tests/`, `supabase/`, `.kiro/`, `.claude/`) è identico all'originale. Le modifiche di questa copia riguardano sicurezza e documentazione: `.env` fuori dal repository con `.env.example`, nessuna password negli script, segnaposto al posto dell'email del superadmin, commenti sulle chiavi dimostrative dei test e questo README. Il flusso di lavoro è spec-driven assistito da strumenti di IA: le specifiche sono in `.kiro/`, gli agenti di supporto in `.claude/`. I dati e gli utenti di prova sono fittizi.

---

## Documentazione

La documentazione completa è nella cartella `/docs`:

- [`docs/SETUP.md`](docs/SETUP.md) — utente superadmin e dati di prova (la password si passa con `SUPERADMIN_PASSWORD`, non è nel repository)
- [`docs/architecture/overview.md`](docs/architecture/overview.md) — design del sistema
- [`docs/api/hooks.md`](docs/api/hooks.md) — reference degli hook custom
- [`docs/testing/TEST_SPECS.md`](docs/testing/TEST_SPECS.md) — specifiche dei test
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — guida per i contributori
- [`Descrizione-progetto.md`](Descrizione-progetto.md) — analisi tecnica dettagliata del progetto

---

## Contatti

Pietro Cammise · [pietro_cam@hotmail.com](mailto:pietro_cam@hotmail.com) · [linkedin.com/in/pietrocammise](https://linkedin.com/in/pietrocammise) · [github.com/Auticad](https://github.com/Auticad)

---

## Licenza

Il progetto originale dichiara la licenza MIT nel proprio README, ma il suo repository non include un file di licenza. Questa copia ha scopo didattico: per riutilizzare il codice verifica i termini con l'autore dell'originale.
