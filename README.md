# Vibe CRM

CRM multi-tenant costruito con React, TypeScript e Supabase. Gestisce clienti, progetti, task e fatture all'interno di organizzazioni isolate con Row Level Security.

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

Configurazione Supabase richiesta: vedi [`docs/SETUP.md`](docs/SETUP.md).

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
- Fatture con voci di dettaglio, export PDF e stati (draft / sent / paid / overdue)
- Dashboard con KPI e grafico dei ricavi
- Upload allegati su progetti e task
- Gestione utenti con ruoli: `superadmin`, `owner`, `admin`, `member`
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

Il codice è stato generato da me durante un corso online, con un flusso di lavoro spec-driven assistito da strumenti di IA: le specifiche sono in `.kiro/`, gli agenti di supporto in `.claude/`. I dati e gli utenti di prova sono fittizi.

---

## Documentazione

La documentazione completa è nella cartella `/docs`:

- [`docs/SETUP.md`](docs/SETUP.md) — configurazione Supabase e variabili d'ambiente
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

MIT — vedi [LICENSE.txt](LICENSE.txt)
