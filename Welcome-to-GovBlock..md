# GovBlock

**The Foundation for Civic Engagement.** One view over all 50 states and Congress. Open Source. Open Code. Open Data.**

<img width="1093" height="536" alt="Screenshot 2026-09-03 at 10 23 36 PM" src="https://github.com/user-attachments/assets/32c09ad6-53ec-47f3-950b-64c31b4b61fe" />

<img width="1010" height="556" alt="Screenshot 2026-09-03 at 10 28 44 PM" src="https://github.com/user-attachments/assets/da36dc4a-57e9-4369-a113-158473ff52f3" />



GovBlock is a public record of all legislation, across all 52 US jurisdictions (Congress, the 50 states and the District of Columbia) stretching back nearly 20 years. It includes five specialist agents equipped with custom tools for discrete tasks; connectors for Discord, Slack, Google Drive, Calendar, Sheets, and Docs; GovBlocks own workspace modeled on GitHub repositories, commits, and diffs; and two cavas views to hold reusable components and data. Compose a view across legislatures, sessions, and topic then take the code with you. 

---

## Contents

1. [What it does](#what-it-does)
2. [The surfaces](#the-surfaces)
3. [How it is built](#how-it-is-built)
4. [Repository layout](#repository-layout)
5. [The data](#the-data)
6. [The API](#the-api)
7. [Jurisdiction and scope](#jurisdiction-and-scope)
8. [The agents](#the-agents)
9. [Sign-in and connectors](#sign-in-and-connectors)
10. [Hosting and deploys](#hosting-and-deploys)
11. [Running it locally](#running-it-locally)
12. [Conventions](#conventions)
13. [Where things stand](#where-things-stand)

---

## What it does

- **Read the record.** Every bill in every jurisdiction has a page: description, status, sponsors with party and district, the full action history, committee referrals, roll calls, subjects, hearings and the text as filed. Every member and every committee has a page too, and every name on the site links somewhere.
- **Read Congress in depth.** For the 119th Congress the site also carries what congress.gov shows: cosponsors, House votes with positions, amendments, CBO cost estimates, committee reports, CRS reports, nominations, treaties, laws, the Congressional Record, and the GPO text as printed.
- **Follow the money.** Federal lobbying filings that name a bill, and FEC totals by cycle for members of Congress with their largest reported contributions. Both are Congress-only, and the site says so rather than serving an empty result.
- **Search everything.** Members, bills and committees across all 52 jurisdictions, and the full text of the bills themselves, including the tail of documents that run past a megabyte.
- **Ask an agent.** Five specialists, named for the offices of a legislature, each holding a narrow set of tools and a system prompt that refuses to fill gaps the record does not.
- **Carry it out.** Post a digest to Discord or Slack, save a report to your Drive, put a hearing on your calendar.
- **Build a view.** The Create workspace treats a legislature like a repository: the jurisdiction is the organization, the session is the repository, and bills, committees, members and votes are the tree. A bill's text versions are its commits.
- **Browse 48,684 government forms** for benefits, grants and programs, with the PDF served from S3.

---

## The surfaces

Five top-level entries in the header. Records, Agents and Workspace open as panels.

| Route | What it is |
|---|---|
| `/` | Home: the hero and a grid of cards (bills, committees, members, votes, calendar, sessions, chambers, party, topics, lobbying, model bills, and more), all following the jurisdiction in scope. |
| `/docs/bills`, `/docs/bills/[id]` | Every bill, newest first, and a bill's whole record on its own page. |
| `/docs/committees`, `/docs/committees/[id]` | Who sits where and what is before them. A committee page carries its docket, its roster, and its latest hearing video. |
| `/docs/directory`, `/docs/directory/[id]` | Members: the sitting roster with party and district; a member's record, bills, votes and (for Congress) finance. |
| `/docs/money` | Finance: lobbying and campaign money where the record holds it. |
| `/docs/laws`, `/docs/nominations`, `/docs/reports`, `/docs/record` | The federal record: laws and the bill each began as, nominations before the Senate, committee and CRS reports, the Congressional Record issue by issue. |
| `/docs/forms`, `/docs/forms/[id]` | Government forms, with the PDF. |
| `/newsroom` | News: what the legislature did, newest first. Enacted, passed, in committee, introduced, roll calls, upcoming hearings. |
| `/search` | Everything found for a query, with a Text section and a flag on every row. The header's ⌘K menu is the fast, metadata-only version. |
| `/agents`, `/agents/[slug]` | The five agents and a chat with each. |
| `/agents/discord` | The PolicyBot Discord server as it is, and the threads the site can read. |
| `/blocks`, `/blocks/[...categories]` | The composed surfaces the site is built from, each viewable and copyable. `/blocks/intelligence` is the Agentic Inbox. |
| `/create` | The designer: compose a view (a jurisdiction, a scope, a design, a block), save it as a preset, take the code. |
| `/typeset` | Set a bill as a document and take the code. |
| `/calendar`, `/calendar/[view]/[date]` | Hearings and sessions by month, week and day. |
| `/changelog` | What shipped in this repository, by day, generated from `git log`. |
| `/connectors` | Which outside services are connected, and which are yours versus the site's. |
| `/auth` | Sign in with Google. Explains itself when sign-in is not configured. |
| `/view/[style]/[name]`, `/preview/typeset/[name]` | The iframe routes the block viewer and the typeset preview render into. |

API routes are covered under [The API](#the-api).

---

## How it is built

| Layer | Choice |
|---|---|
| Framework | Next.js 16 (App Router, Turbopack), React 19, TypeScript. Read `node_modules/next/dist/docs/` before writing Next code; this version differs from older training data (see `AGENTS.md`). |
| Styling and components | Tailwind CSS v4 and shadcn/ui, held in the workspace package `@govblock/ui`. Three shadcn styles live side by side: the base set, `nova`, and `ny4`. The web app's `components.json` is set to the `base-luma` style. Icons are Lucide, Tabler and Hugeicons. |
| Monorepo | pnpm workspaces with Turborepo. `apps/web` is the only app; `packages/ui`, `packages/eslint-config` and `packages/typescript-config` are shared. `node-linker=hoisted` so Amplify can package runtime dependencies from one `node_modules`. |
| URL state | `nuqs` for search params; the URL is the source of truth for scope and filters. |
| Editors | CodeMirror 6 for the bill-text and diff views; TipTap and ProseMirror for the inbox composer, with Markdown as the only stored representation. |
| Database | PostgreSQL 17 on Aurora Serverless v2, read over the RDS Data API (an HTTPS call signed with the hosting role, so no VPC, NAT or pool). A plain Postgres URL works too. Read-only from the site. |
| Models | Anthropic Claude on Amazon Bedrock via the Converse API, streamed. Claude Opus 4.6, Sonnet 4.6 and Haiku 4.5, always through the `us.` cross-region inference profiles. |
| Identity and secrets | Auth.js v5 with Google for sign-in. Bedrock AgentCore Identity's token vault for per-user Google grants. AWS Secrets Manager for platform credentials (Slack bot, Discord webhook and bot). |
| Hosting | AWS Amplify Hosting (WEB_COMPUTE), built from `amplify.yml`. Data API cached at the CloudFront edge. |

Runtime dependencies that matter: `@aws-sdk/client-rds-data`, `@aws-sdk/client-bedrock-runtime`, `@aws-sdk/client-bedrock-agentcore`, `@aws-sdk/client-secrets-manager`, `@neondatabase/serverless`, `next-auth@5.0.0-beta.32` (pinned exactly), `ai` and `@ai-sdk/react`.

---

## Repository layout

```
govblock/
├── amplify.yml                 Build spec for Amplify. The whole runtime environment is written here.
├── turbo.json                  build / dev / lint / format / typecheck. Local build cache is off.
├── pnpm-workspace.yaml         apps/* and packages/*
├── apps/web/                   The site.
│   ├── app/                    Routes (see The surfaces). app/api/* are the API routes.
│   ├── components/             Site components. policy/ = record surfaces, create/ = the designer,
│   │                           calendar/ = the calendar, cards/ = the home grid, agents live under app/agents.
│   ├── lib/
│   │   ├── policy/             The record: db.ts (the driver), db-queries.ts (every legislative read,
│   │   │                       ~2,300 lines), forms-queries.ts, texts.ts, jurisdiction.tsx, scope.tsx,
│   │   │                       snapshot.ts (offline fallback), stream.ts, types.ts.
│   │   ├── agents/             registry.ts (the five agents), tools.ts (what they may call), loop.ts
│   │   │                       (one round of the loop), bedrock.ts, models.ts, inbox.ts, connections/.
│   │   ├── auth/               contract.ts (the user-id contract), config.ts (Auth.js), user-id.ts.
│   │   ├── calendar/, create/, changelog/
│   │   ├── data/               Committed snapshots: Congress fixtures, congress.gov families, a few
│   │                           bills and texts, block JSON. What the pages serve with no database.
│   │   └── filters.ts          The one filter model every legislative surface speaks.
│   ├── registry/blocks/        The block sources (dashboard-01, sidebar-03/05/08/09/11/12).
│   └── public/                 flags/, chambers/ (state and chamber seals), seals/ (federal agencies),
│                               logos/. Each seal directory carries a SOURCES.md with file, licence and origin.
├── packages/ui/                @govblock/ui: shadcn components in three styles, globals.css, typeset.css.
├── packages/eslint-config/, packages/typescript-config/
├── sql/001_policy_matviews.sql The stream and newsroom materialized views and their refresh function.
├── ops/refresh-matviews.sh     The by-hand refresh.
└── scripts/
    ├── agents/                 connect-slack.sh, connect-discord.sh, connect-discord-bot.sh, probe-models.sh,
    │                           discover-committee-youtube.py, the Slack app manifest, the IAM policy.
    ├── changelog/build.mjs     Writes lib/changelog/entries.json from git log on main.
    └── search/                 bill-text-chunks.sql/.sh (full text past 1 MB), people-aliases.sql, verify-search.mjs.
```

---

## The data

### Sources and tables

The record is one Postgres database named `policy`. The site never writes to it.

| Family | Tables | Covers |
|---|---|---|
| LegiScan | `Bills`, `People`, `SessionPeople`, `Sponsors`, `Roll Call`, `Votes`, `Calendar`, `Documents`, `BillTexts`, `Subjects`, `Referrals`, `SameAs`, `Committees`, `LegiscanDatasets` | All 52 jurisdictions. `LegiscanDatasets` gives each state's sessions and bill counts; `SessionPeople` holds only current rosters, so presence there means "sitting now". |
| congress.gov | `congress_bills`, `congress_bill_actions`, `congress_cosponsors`, `congress_summaries`, `congress_titles`, `congress_related_bills`, `congress_amendments`, `congress_house_votes`, `congress_house_vote_positions`, `congress_committees`, `congress_committee_reports`, `congress_committee_meetings`, `congress_hearings`, `congress_crs_reports`, `congress_nominations`, `congress_treaties`, `congress_laws`, `congress_record_daily`, `congress_communications`, `congress_cbo_estimates`, `congress_members`, and more | The 119th Congress only. Joined to LegiScan people by `bioguide_id`. |
| Federal money | `LobbyingFilings`, `LobbyingBills`, `FecTotals`, `fec_candidate_ids` | Congress only. Every joinable lobbying row lands on a US bill; every FEC total belongs to a member of Congress. |
| New York | `member_vote_tallies`, `Discretionary`, contracts, capital, `County`, school funding | New York only; these tables carry no state column. |
| Forms | `Forms` | 392,182 catalogued PDFs from the 2026-08-30 harvest, 369,735 fetched into S3. 48,684 pass the "is a form" test and show by default; the rest are behind an All documents toggle. |
| Search | `BillTexts.search_tsv` (generated), `BillTextChunks`, `People.aliases` | See Search below. |

### Derived views

`sql/001_policy_matviews.sql` defines a view of each state's latest session with bills, and two materialized views:

- `mv_stream_latest`: each jurisdiction's 40 most recently acted-on bills in its latest session. Capped at today, because LegiScan records a law's effective date as its last action and Ohio, DC and Michigan were sorting to the top of a changelog with October dates.
- `mv_newsroom_latest`: one row per state with the newsroom's sections as JSON (enacted, passed, committee, introduced, roll calls, upcoming hearings).

They refresh concurrently through `refresh_policy_matviews()`. The schedule is nightly on the worker box after the syncs, driven by the livingston repository's job manifest; `ops/refresh-matviews.sh` is the by-hand run. Not pg_cron.

### Snapshots

Everything under `lib/data` is a committed snapshot of what the API answered for Congress on 2026-09-01. When no database is configured, `lib/policy/snapshot.ts` answers the same URLs from those files, so a build without secrets still renders. This is why `DEFAULT_STATE` is `US`: it is the only default under which the offline fallback tells the truth.

### Search

- Members, bills and committees search across all 52 jurisdictions, with a flag on each result. Sitting members outrank former ones.
- `People.aliases` holds the name forms a person might be typed under, built from middle names, nicknames and the bioguide form, so "holmes" finds Eleanor Holmes Norton. Rebuild with `scripts/search/people-aliases.sql` after a people sync.
- Full text searches `BillTexts.search_tsv`, a generated tsvector over the first megabyte of each document. The tsvector output ceiling is hard (1,048,575 bytes), so `BillTextChunks` indexes the tail of the 2,110 documents that run past it, in 80,000-character overlapping chunks. Chunks are that small because tsvector positions clamp at 16,383, which silently breaks phrase search in larger chunks. Build with the `.sql` then the `.sh` under `scripts/search`.
- Nothing refreshes the chunks or the generated column on a schedule yet. They are a snapshot of the same moment.

### Imagery

Member portraits come from bioguide. State, chamber and federal-agency seals are harvested from Wikimedia Commons, rendered to a fixed width, never cropped or recoloured, and logged with file, licence and Commons page in `public/chambers/SOURCES.md` and `public/seals/SOURCES.md`. A chamber key exists only where that chamber has a seal of its own; otherwise the jurisdiction's Great Seal stands in.

---

## The API

`/api/policy/[resource]` is every legislative read the client makes, scoped by `?state=` and `?session=`. The resources, as the route's switch names them:

- **Scope and lists:** `states`, `sessions`, `options`, `subjects`, `search`, `stream`, `newsroom`, `activity`
- **Members:** `members`, `member`, `record`, `sponsors`, `seats`, `tallies`, `member-votes`, `member-detail`
- **Committees:** `committees`, `committee`, `roster`, `committee-bills`, `committee-detail`, `committee-meetings`, `committee-reports`
- **Bills:** `bills`, `bill`, `text`, `bill-texts`, `texts`, `text-versions`, `bill-record`, `actions`, `bill-sponsors`, `bill-committees`, `bill-subjects`, `cosponsors`, `summaries`, `titles`, `related-bills`, `amendments`, `cbo-estimates`
- **Votes and hearings:** `rollcalls`, `rollcall`, `votes`, `house-votes`, `hearings`, `hearings-recent`, `hearing-days`, `latest-hearing`, `hearings-congress`
- **The federal record and money:** `laws`, `nominations`, `treaties`, `crs-reports`, `record-issues`, `communications`, `lobbying`, `fec`

Rules the route enforces:

- **No jurisdiction's rows are ever served under another's name.** A New York-only resource asked for under Texas throws a sentence saying so. A Congress-only resource asked for under any state does the same.
- **Half an hour at the edge.** `Cache-Control: public, s-maxage=1800, stale-while-revalidate=86400`. CloudFront caches per URL, so 52 jurisdictions cost about 52 database reads per half hour, not one per visitor.
- **The Data API caps a result at 1 MB.** Bill text is capped in SQL, the stream is read in batches of eight states, and a member's vote history is bounded in the query.

Other routes:

| Route | Purpose |
|---|---|
| `/api/policy/forms`, `/api/policy/forms/[id]` | The forms list and one form, with a signed S3 URL. |
| `/api/agents/chat` | One round of an agent's loop. Can frame events as SSE because Amplify buffers ndjson. |
| `/api/auth/[...nextauth]` | Auth.js. |
| `/api/connectors/[service]/connect`, `/api/connectors/callback`, `/api/connectors/save` | Start or resume a Google grant, receive the return from consent, save a report or add a hearing. |
| `/api/connectors/slack/connect` | Slack as a user grant. |
| `/api/health` | Which database answered, whether a real query came back, and how long it took. The number to watch after a long idle, because Aurora scales to zero. |

The agents read the record through these same routes, not the query layer beneath them, so an agent asking a page's question gets the page's cached answer and the same scoping guards.

---

## Jurisdiction and scope

Every legislative surface reads one scope: a jurisdiction (`US` for Congress, otherwise the postal code) and a session inside it.

- The URL is the source of truth (`?state=TX`, `?session=2025`). localStorage remembers the last choice for a visitor who arrives without one. New York is the last resort.
- The session is computed per state as the latest session that has bills, and only rides the URL once a widget sets it, so a shared link stays stable while the default follows the data.
- The prerendered HTML is shared by every visitor, so before hydration nothing may claim a jurisdiction. A script in `<head>` (`lib/policy/scope-script.ts`) keeps Congress off a Texas reader's screen until the client takes over.
- Filters beyond scope (`chamber`, `committee`, `member`, `party`, `status`, `subject`, `vote`, `bill`) are the one model in `lib/filters.ts`. The Create rail writes them into the URL, the preview iframe receives them, the widgets fetch with them.

---

## The agents

Five specialists over one record, named for the offices of a legislature. They differ only in which tools they hold, which model tier answers, and what their system prompt refuses to do. All of them stand on the same ground: the record outranks the model, nothing is stated that did not come back from a tool, an empty result is reported as empty, claims are cited inline, and jurisdiction is never assumed.

| Office | Slug | Model | Does |
|---|---|---|---|
| Clerk | `bill-reader` | Sonnet 4.6 | Reads one bill's whole record and gives a sourced brief. |
| Parliamentarian | `jurisdiction-guide` | Sonnet 4.6 | Who represents, which committee holds it, where a bill sits, across all 52. |
| Treasurer | `money-follower` | Opus 4.6 | Bill to sponsors to committees to lobbying filings and FEC totals, with every gap in the record named. |
| Whip | `tracker` | Haiku 4.5 | The agentic one: given a topic and a jurisdiction, searches, opens each bill, composes a digest, posts it to Discord or Slack, and reports back. |
| Librarian | `researcher` | Sonnet 4.6 | Writes a long sourced report over the whole record, section by section, and delivers it through a live connection. Runs from the Inbox, not the chat. |

Model choices were measured, not assumed. Sonnet and Opus produced indistinguishable briefs on the Clerk's prompt; Sonnet cost about half and answered faster. `scripts/agents/probe-models.sh` invokes every Anthropic inference profile the account lists and prints which actually answer, because the catalogue and the availability API both advertise models a Converse call refuses.

### How a run works

- `lib/agents/loop.ts` runs **one round per HTTP request**. Converse returns the tool calls it wants, the server runs them and appends the results, and the browser asks for the next round. Amplify buffers response bodies, so a server-side loop would deliver a finished transcript after a silent minute; a round per request is what makes the Whip's steps arrive as they happen.
- **Amplify cuts a response off at 30 seconds**, silently, with a 500 and an empty body. Each model's output per round is therefore its measured writing speed times 17 seconds. A round that runs out of room continues in the next one.
- A single tool result is capped at 8,000 characters. Older tool results are compacted after two rounds; the model's own prose survives, raw records do not. That is why the Librarian writes each section as it gathers it.
- Tools are defined once in `lib/agents/tools.ts`. Each is one `/api/policy` resource plus a `shape` that trims the payload before it is billed as input tokens. Posting tools (`post_to_discord`, `post_to_slack`, `deliver_report`) are contributed by whichever connection is live, so an agent is never offered a way to post that does not work.
- Cost per exchange is computed from Bedrock list prices, cache reads and writes included.

### The Agentic Inbox

`/blocks/intelligence` is mail: a task is a thread, the message you send is in Sent immediately, and the report arrives as an unread reply. The store is this browser's localStorage and nothing else, by design: the site is public, and a server-side inbox with no accounts would be one shared inbox. The surface says so.

---

## Sign-in and connectors

### Two kinds of connector

- A **platform** connector is one credential the site holds and everyone shares its destination: Discord's webhook (the Whip posts through it) and bot (the site reads the PolicyBot channel), Slack's bot. These live in Secrets Manager under `govblock/slack-*`, `govblock/discord-*` and `govblock/discord-bot-*`, written by the scripts under `scripts/agents/`. Tokens are passed as arguments, never echoed, never committed.
- A **user** connector is yours: an OAuth grant to your own Google Drive or Calendar (or Slack workspace), held in Bedrock AgentCore Identity's token vault and keyed to you. The site never stores the token; it asks the vault, with your key, when you ask it to act. Docs and Sheets ride on the Drive grant (the `drive.file` scope covers files this app creates), so they are one consent, not three.

The ruling on when to adopt the vault is recorded in `lib/agents/connections/index.ts`: at the first per-user token, which Drive was. Adding a connection is one new file in `lib/agents/connections/` and one line in the list.

### Sign-in and the user-id contract

Sign-in is Auth.js v5 with Google, a signed JWT cookie and no database. It uses a dedicated `govblock-signin` OAuth client, deliberately separate from the client the connectors vault uses, so the two have independent blast radii.

One string keys everything a reader accumulates: their vault grants, their inbox threads, their tasks. `lib/auth/contract.ts` is the whole rule for that string: `u-` plus the Google subject, matching `/^[A-Za-z0-9-]{8,64}$/`, stable across sign-outs. A subject that cannot be minted within the contract refuses the sign-in visibly rather than reshaping the id. A signed-out reader's key is a random claim check minted by the browser.

The vault mints a token for any well-formed user id, including one belonging to nobody. **The security boundary is `lib/auth/`, not AgentCore.** Whoever `identify()` says the reader is, is who the vault hands their tokens to.

---

## Hosting and deploys

- **Amplify Hosting**, app root `apps/web`, built by `amplify.yml`. The workspace root owns the lockfile; the build installs with `pnpm -C ../.. install --frozen-lockfile` and runs `turbo build --filter=web`.
- **The runtime environment is the list in `amplify.yml`.** Next 16 does not inline `env` into the server bundle, so the build writes a real `.env.production` from the variables Amplify holds. Adding a variable in the Amplify console and not in that file is a no-op at runtime. The YouTube key sat unused for a whole deploy this way.
- **Missing is a state the app renders; blank is not.** Each optional variable is written only when Amplify actually holds a value, so an absent `AUTH_SECRET` makes `/auth` explain itself instead of leaving Auth.js half-configured.
- **Aurora pauses at 0 ACU after five idle minutes.** The build knocks on the database before install and waits for it to answer before building, and static generation runs three pages at a time with retries, because a stampede of prerenders against a just-resumed cluster made every page take over a minute.
- The `/docs` pages prerender against the live database and revalidate hourly. Bill pages do the same.
- `GET /api/health` after a deploy tells you which backend answered and how long it took.
- The compute role's permissions are in `scripts/agents/iam/govblock-data-access.json`: the Data API on the policy cluster, the named secrets, read on the lake bucket, invoke on the three models, and the two AgentCore Identity calls.

### Environment variables

| Variable | Used for |
|---|---|
| `POLICY_DATABASE_URL` | A plain Postgres URL. Wins when set. |
| `POLICY_CLUSTER_ARN`, `POLICY_SECRET_ARN`, `POLICY_DATABASE` | The Aurora Data API. `POLICY_DATABASE` defaults to `policy`. |
| `AWS_REGION` | Defaults to `us-east-1`. |
| `AUTH_SECRET`, `AUTH_URL`, `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` | Sign-in. All four or none. |
| `YOUTUBE_API_KEY` | The committee page's latest-hearing video. Absent makes the card say so. |
| `AGENTCORE_WORKLOAD`, `GOOGLE_PROVIDER` | The vault's workload name and OAuth2 provider. Default `govblock` and `govblock-google`. |

With neither a URL nor the ARNs, `sql` is null and every page serves its committed snapshot.

---

## Running it locally

```sh
corepack enable
corepack prepare pnpm@10.33.4 --activate
pnpm install
pnpm dev          # turbo dev → next dev in apps/web
```

- Node 20 or newer.
- Put `POLICY_DATABASE_URL` in `apps/web/.env.local` to read a real database. Without it the site runs on snapshots, which is Congress only.
- Sign-in needs the four `AUTH_*` variables; the connectors and agents need AWS credentials with the compute role's permissions. Everything else degrades to a sentence on the surface.
- `pnpm build`, `pnpm lint`, `pnpm typecheck`, `pnpm format` run across the workspace through Turbo. Amplify gates the build on type errors, so run `typecheck` before pushing.
- Local build cache is disabled in `turbo.json`: it was writing 1.1 GB per build.

Adding a shadcn component:

```sh
pnpm dlx shadcn@latest add button -c apps/web
```

It lands in `packages/ui/src/components` and imports as `@govblock/ui/components/button`.

---

## Conventions

- **Commit messages are sentences under a section.** `area: what changed, and why`, where the area is `create`, `agents`, `search`, `policy`, `connectors`, `auth`, `build`, `fix`, `feat`, `docs`, `nav`, `home`, `forms`, `inbox`, `rail`, `canon`, `bill`. The changelog page is generated from them, so the subject is the release note.
- **Comments carry the decisions and the measurements.** A file's header says what it is for, what alternative was rejected and the number that decided it, and who ruled and when. The date on a ruling is part of the record. Read the comment before changing the code beneath it.
- **Measured, not assumed.** Model tiers, chunk sizes, cache TTLs, the 30-second cutoff, the 1 MB cap, the session cookie size, all have a number beside them and the day it was measured.
- **Name the gap.** A surface says what is missing (a jurisdiction the record holds thinly, a key that is not configured, a dataset that is Congress-only) rather than serving an empty result. Errors are sentences a person can act on.
- **One name per page.** Members, not Directory; News, not Newsroom. The nav panel and the docs rail read from one list so they cannot disagree.
- **The canon item.** One list-item component, `components/policy/record-item.tsx`, draws every bill, member and committee everywhere: the lists, the search results, the rails, the committee docket.
- **Jurisdiction scoping is a rule, not a feature.** No jurisdiction's rows under another's name, anywhere.
- **Nothing secret in the repo.** The repository is public. ARNs and keys reach the runtime through Amplify and Secrets Manager. Scripts that take a token take it as an argument and never write it down.
- **Lanes.** Comments refer to lanes (AUTH, C, D, S, X): parallel workstreams whose briefs and rulings live in prompt documents outside this repository. The `§` references point into those.
- **Ported from livingston-v3.** Much of the site began as a port from the earlier codebase, and file headers say so. The port replaced per-request fan-out with materialized views and a generated changelog with one built from this repository's own log.

---

## Where things stand

As of September 3, 2026:

- **Branch `create/jurisdiction-tree`** is where the Create workspace became a repository browser over a legislature: the jurisdiction tree, rosters from votes, the filter-key URL, bill versions as commits with Changes and History tabs, and a file-actions menu. Uncommitted on the branch: every state's Great Seal and chamber seals under `public/chambers` with their sources, California bill texts cleaned of the leginfo page scrape, and the bill table reduced to GitHub's three columns (bill, commit, last activity).
- **Live and measured:** all 52 jurisdictions on one site; the federal depth congress.gov shows; full-text search including the tail past a megabyte; five agents on Bedrock with a visible round loop; Discord and Slack as platform connections; Drive and Calendar as user grants; Google sign-in; 48,684 forms.
- **Known limits, stated on the surfaces:** the inbox is per-browser; `BillTexts`, its generated index and the chunks refresh on no schedule yet; lobbying and FEC are Congress-only; several New York datasets have no equivalent elsewhere; the committee video card needs a YouTube key in `amplify.yml`.
- **Named upgrades not built:** a one-unit `videos.list` confirm for a truly live hearing badge; moving Slack's bot to the vault at a second workspace; a server-side inbox once there is an identity to key it to.

### Pages this wiki should grow

- **Data model**: the tables column by column, and the nightly sync that fills them.
- **Adding a connection**: the file, the status function, the tools it contributes, the secret.
- **Adding an agent**: the registry entry, the tool grant, the tier, and how to measure before choosing.
- **The Create workspace**: nodes, the URL keys, presets, and the preview iframe.
- **Deploy runbook**: the Amplify build, the Aurora wake, the health check, what to do when a page 500s after idle.
