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

## Documentazione

La documentazione completa è nella cartella `/docs`:

- [`docs/SETUP.md`](docs/SETUP.md) — configurazione Supabase e variabili d'ambiente
- [`docs/architecture/overview.md`](docs/architecture/overview.md) — design del sistema
- [`docs/api/hooks.md`](docs/api/hooks.md) — reference degli hook custom
- [`docs/testing/TEST_SPECS.md`](docs/testing/TEST_SPECS.md) — specifiche dei test
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — guida per i contributori
- [`descrizione.md`](descrizione.md) — analisi tecnica dettagliata del progetto

---

## Contatti

Pietro Cammise · [pietro_cam@hotmail.com](mailto:pietro_cam@hotmail.com) · [linkedin.com/in/pietrocammise](https://linkedin.com/in/pietrocammise) · [github.com/Auticad](https://github.com/Auticad)

---

## Licenza

MIT — vedi [LICENSE](LICENSE)
