# Bende Election Portal

Results-entry portal built from `Bende_2023_Election_Results.xlsx` (214 polling units, 13 wards, 112,155 registered voters; Presidential, Senate and House of Reps).

## Roles
- **Admin** – full control: dashboard (live, auto-refresh), create/disable users, reset passwords, assign polling units, view/correct any result, export CSV, activity log.
- **Data entry agent** – sees only the polling units assigned to them and enters PDP, APC, LP, Accredited, Valid, Rejected and notes for each contest. No dashboard access.

**One polling unit = one agent.** Enforced in the database (a PU has a single `agent_id`) and in the API (assignment to a second agent is refused with the owner named; unit must be unassigned first).

## Admin dashboard (analyst view)
Filters (contest, ward) sit in one bar at the top and drive every section.
- **Headline figures:** registered voters, polling units, average/median per unit, largest unit, results coverage, flagged results.
- **Where the voters are:** top 15 polling units by registered voters (with ward, LGA and % of all LGA voters), a concentration curve (how many units hold 50% / 80% of voters), size-class mix (A–D) and voters by ward.
- **All polling units, ranked:** sortable, searchable ranking with rank, share of LGA voters and running total; CSV export.
- **Results:** party share, results by ward (leader, margin, turnout), top 10 units by votes cast and by turnout, all contests at a glance.
- **Data quality:** result status, result-sheet quality, results needing review (with the reason) and register checks (units under 100 registered voters).
Every chart has hover/keyboard tooltips and a "View as table" equivalent. Colours were validated for colour-blind safety in light and dark mode.

## 2023 vs 2026 comparison and agent targets
**Admin → "2023 vs 2026"** compares the 2023 election with the upcoming one, for Bende LGA, each ward and each polling unit:
- **Registered voters:** 2023 register vs the 2026 register (uploaded by admin).
- **Voters:** 2023 votes cast (choose Presidential, Senate or House of Reps) vs **expected voters** for the upcoming election (entered by agents).
- **Party target:** votes the party needs at each polling unit. **Set by the administrator only** — per unit, or per agent with **Set targets** (type an agent total and spread it across their units by 2026 register, 2023 register or 2023 votes).
- Charts: column chart (2023 vs now, with target line), donut charts (target progress, register by unit size), ward bar charts, biggest register changes, agent progress, full sortable table, CSV export.

**Upload the 2026 register:** "Upload 2026 register" → choose the INEC `.xlsx` or `.csv` → confirm the PU-code and registered-voters columns → **Check file** (shows matched units, missing units, unknown codes, invalid numbers, large changes) → **Save**. Units not in the file keep their current 2026 value.

**Party settings:** set the party name when it is announced (all labels update). Optionally link it to PDP/APC/LP to show its 2023 votes beside the targets.

**Agents → "My targets"** (opens first, view only): their units only, with registered 2023 → 2026, 2023 votes per contest, and the expected voters and target set by the administrator, a progress donut and a 2023-vs-now chart. Figures above a unit's 2026 register are refused. The 2023 results entry remains under **"2023 results entry"**.

## Workbook import
`data/workbook_results.json` holds the results from `Bende_2023_Election_Results_1.xlsx`. Admins import it from **Results → Import workbook results** (keeps anything already entered unless "overwrite" is ticked). Rules: Total/Turnout/Status are recalculated; rows where all six figures were 0 are imported as blank; free-text notes are mapped to the fixed sheet-quality list and kept as notes. To regenerate from a newer workbook:
```bash
python3 tools/workbook_to_json.py path/to/workbook.xlsx
```

## Business rules (from the workbook)
Total = Valid + Rejected; Turnout = Total ÷ Registered. Status: `Missing` (no figures) → `Incomplete` (<6 figures) → `Check figures` (party sum > valid, total > accredited, accredited > registered, or invalid numbers) → `Complete`. Dashboard totals use Complete results only.

## Run locally
Requires Node.js 22+. With no `DATABASE_URL`, an embedded Postgres (PGlite) stores data in `storage/pgdata`.
```bash
npm install
ADMIN_USERNAME=admin ADMIN_PASSWORD='choose-a-strong-one' npm start   # http://localhost:3000
npm test
```

## Deploy on Vercel + Neon (free)
1. In Vercel: **Add New → Project**, import `Sheddy-03/Election-Repo`. Leave build settings as they are (`vercel.json` handles them).
2. In the project: **Storage → Create Database → Neon (Postgres)** and connect it to the project. This sets `DATABASE_URL` automatically.
3. Add environment variables: `ADMIN_USERNAME` (e.g. `admin`) and `ADMIN_PASSWORD` (a strong password).
4. Deploy. The first request creates the tables, loads the 214 polling units and creates the admin account.

## Config
| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection string (set by the Neon integration) |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` | first admin, created only if no admin exists |
| `PGLITE_DIR` | local-dev data folder (only when `DATABASE_URL` is unset) |

## Security notes
scrypt password hashing, HttpOnly SameSite=Strict Secure sessions stored in the database, JSON-only + same-origin writes, database-backed login throttling, server-side role and ownership checks, full audit log.
