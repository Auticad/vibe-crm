# Vibe CRM — Descrizione tecnica dettagliata

## Sintesi

Applicazione SPA (Single Page Application) che implementa un CRM multi-tenant completo, costruita con React + TypeScript su backend Supabase. L'architettura è solida, il codice ben strutturato e commentato. Pensata per agenzie o piccole imprese che gestiscono clienti, progetti, task e fatture all'interno di organizzazioni isolate.

---

## Funzionalità principali

- **Clienti** — anagrafica con email, telefono, indirizzo, P.IVA, stato (attivo / inattivo / prospect)
- **Progetti** — collegati a un cliente, con priorità, stato, budget, date di inizio e scadenza
- **Task** — associati ai progetti, con vista lista e vista Kanban (drag & drop)
- **Fatture** — con voci di dettaglio (line items), generazione PDF nativa, stati (draft / sent / paid / overdue)
- **Dashboard** — KPI con card statistiche e grafico dei ricavi (Recharts)
- **Utenti e profili** — gestione membri dell'organizzazione con ruoli differenziati
- **Allegati** — upload di file associabili a progetti o task

---

## Stack tecnologico

| Layer | Tecnologie |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui (Radix UI) |
| Backend | Supabase (PostgreSQL + Row Level Security) |
| State / Data fetching | TanStack React Query v5 |
| Form / Validazione | React Hook Form + Zod |
| PDF | @react-pdf/renderer |
| Kanban | @dnd-kit |
| Charts | Recharts |
| Test | Vitest + Testing Library + Playwright (e2e) |

---

## Architettura e struttura del codice

Il codice segue una separazione logica in quattro livelli distinti.

**`pages/`** — componenti di routing puri (Dashboard, Clients, Projects, Tasks, Invoices, Organizations, Users). Ogni entità ha una pagina lista e un form di creazione / modifica.

**`components/`** — componenti riutilizzabili raggruppati per dominio (`clients/`, `invoices/`, `tasks/`, `dashboard/`, `layout/`, `auth/`). La cartella `ui/` contiene l'intera libreria shadcn/ui.

**`hooks/`** — custom hooks che incapsulano tutto l'accesso ai dati via React Query (`useClients`, `useProjects`, `useTasks`, `useInvoices`, ecc.). Ogni hook espone query + mutation, isolando completamente la logica di fetch dal rendering.

**`services/supabase/`** — logica di business più complessa (invoice service, project service, task service) separata dai hook per mantenere la singola responsabilità.

---

## Modello dati (tabelle Supabase)

| Tabella | Descrizione |
|---|---|
| `organizations` | Tenant principale — contiene nome, slug, P.IVA, piano, logo |
| `organization_members` | Relazione utente ↔ organizzazione con ruolo (`superadmin`, `owner`, `admin`, `member`) |
| `profiles` | Dati anagrafici utente (nome, cognome, avatar, bio) |
| `clients` | Clienti dell'organizzazione |
| `projects` | Progetti collegati a un cliente e a un'organizzazione |
| `tasks` | Task collegati a un progetto |
| `invoices` | Fatture con stato e importo totale |
| `invoice_line_items` | Righe di dettaglio della fattura (descrizione, quantità, prezzo unitario, totale) |
| `attachments` | File allegati a progetti o task |

Ogni tabella porta `organization_id` come foreign key — questo è il pilastro della multi-tenancy.

---

## Multi-tenancy e sicurezza

Il modello di isolamento si basa su **Row Level Security (RLS)** di PostgreSQL, attivata direttamente su Supabase. Ogni query è filtrata automaticamente per `organization_id`, rendendo impossibile l'accesso cross-tenant anche con richieste manipolate lato client.

I ruoli applicativi sono quattro: `superadmin`, `owner`, `admin`, `member`. Il superadmin accede alla gestione delle organizzazioni (protetto da `SuperadminRoute`); gli altri ruoli operano esclusivamente all'interno della propria organizzazione.

Il `AuthContext` gestisce un dettaglio di sicurezza critico: al login e al logout pulisce l'intera cache di TanStack React Query per impedire che i dati di un utente restino visibili a chi si autentica successivamente sullo stesso browser.

---

## Punti di attenzione architetturale

La multi-tenancy lato client assume che ogni utente appartenga a **una sola organizzazione** (`useOrganization` usa `.limit(1).maybeSingle()`). È una scelta deliberata ma costituisce un vincolo architetturale: se in futuro si volesse supportare utenti multi-organizzazione, questa logica richiederebbe una revisione completa del flusso di selezione del tenant attivo.

Le migrazioni del database presenti sono due — il progetto è giovane o ha avuto una singola migrazione iniziale massiva.

---

## Qualità del codice

Il codice è ben commentato con JSDoc inline, incluse le invarianti di comportamento (es. nel `AuthContext` è documentato esplicitamente il motivo per cui la cache viene svuotata). La separazione hooks / services / components è coerente su tutto il progetto. L'uso di TanStack Query con `invalidateQueries` rende la gestione dello stato asincrono prevedibile e testabile.

Il progetto è classificabile come un "vibe-coded" di qualità superiore alla media: la struttura suggerisce attenzione all'architettura, non solo alla velocità di prototipazione.
