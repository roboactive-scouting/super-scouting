# Build context — binding rules for every build chat

**This file is binding.** A build chat reads it before touching anything, and follows
it even where it contradicts a skill, a habit, or a plausible-looking shortcut.

It exists because every fact below was learned the expensive way — a failed
deployment, a leaked key, an evening lost to a 500 with no message. None of it is
guessable from the code. Re-deriving any of it costs hours.

**When a fact here changes, change it here.** This file is the one copy. A prompt that
restates a rule instead of pointing at this file will go stale the first time the rule
moves, and nothing will catch it.

---

## 1. The machine

- Repo: `C:\dev\frc-scouting`. Moved out of OneDrive — nothing under OneDrive is live.
- Windows 11. **Every command runs in Git Bash** (`C:\Program Files\Git\bin\bash.exe`).
  The terminal panel opens **PowerShell by default** — check before assuming.
  **Never tell the user to run bare `bash`**; on Windows 11 that can hit WSL.
- Node **v22.12.0**, pnpm **9.12.3**, `gh` **2.97.0** (authenticated). `openssl`
  available in Git Bash.
- **Avast intercepts HTTPS on this machine. Git Bash's own `curl` has no CA bundle and
  fails every TLS handshake** with "unable to get local issuer certificate". Use
  `node -e "fetch(...)"` or `/c/Windows/System32/curl.exe`. A `curl` failure here is
  the shell's, not the server's.
- **Do not install Docker.** Disk is tight. `supabase db dump` wants it; that is a
  documented limitation, not a task to solve.
- No local `supabase` binary. Always `npx -y supabase@latest`.
- **The agent's Bash tool is not the user's terminal**, even though both see the same
  project directory. Never conclude from the agent's environment that a global tool
  exists on the user's machine — that has already been wrong once. The Code-tab "Run"
  button on a bash block executes in the **agent's** environment, not the user's, which
  matters for anything that must never run through an agent.
- **Before typing into a browser pane, confirm which tab is focused.** During phase 1B
  a subagent typed into the wrong tab and wrote records into the IndexedDB of a
  `localhost:5173` dev server this project never started, then removed them. Harm was
  nil — dev data, reverted — but an agent wrote to something outside the project
  because it assumed the focused tab. Read the tab list, act on an explicit tab id, and
  never assume focus carried over from an earlier call.
- **Never type a real credential into a browser pane**, even a non-secret dev one like
  `seedpass1`. Anything typed there lands in a screenshot, a page-text read and the
  transcript. Drive authenticated flows through the API with `node -e "fetch(...)"`,
  or have the page read the credential from storage the app already populated.

## 2. Identifiers — all non-secret

| Thing | Value |
|---|---|
| GitHub | `roboactive-scouting/super-scouting`, public, default branch `main` |
| Supabase **dev** | `frc-scouting-dev`, ref `oqvoqddoizhhwvjwejtm`, `eu-central-1` |
| Supabase **prod** | `frc-scouting-prod`, ref `ezrgtroyofuxkkktnino`, `eu-central-1` |
| Vercel scope | `roboactive` |
| Vercel projects | `frc-scouting-client`, `frc-scouting-server` |
| Client Production | `https://frc-scouting-client.vercel.app` |
| Client Preview | `https://frc-scouting-client-git-develop-roboactive.vercel.app` |
| Server Production | `https://frc-scouting-server.vercel.app` |
| Server Preview | `https://frc-scouting-server-git-develop-roboactive.vercel.app` |

Preview URLs are the **stable `develop` branch aliases**, never per-deployment URLs.
Per-deployment URLs go stale on the next push and must not be written into a secret,
a config file or a workflow.

## 3. Secrets

**Never print a secret, never ask the user for one, never write one into a file, a
commit message, or a chat message.** The only things said aloud are the two Supabase
refs, the Vercel scope, and the four URLs above.

**Never `source` or `.` an `.env` file.** Sourcing executes it as a shell script, and
an unquoted value lands verbatim in a "command not found" error. That leaked the dev
service-role key once already and forced a rotation. If a process needs the server
environment, let it read the file itself — `packages/db/src/seed/run.ts` shows the
dotenv pattern, including the guard that refuses to run against production — or parse
it explicitly. **Never put a key on a command line.**

To inspect an `.env` without exposing values:

```bash
awk -F'=' '{v=substr($0, index($0,"=")+1); print $1 "=" (length(v) ? "<set, " length(v) " chars>" : "<EMPTY>")}' apps/server/.env
```

`VITE_DEVICE_WIPE_CODE` is `WIPE2096` and is **explicitly not a secret** — it ships in
the client bundle and is an accident guard, not a security control (SPEC-FINAL §9.9).

The seed's three dev users are `seed_scouter`, `seed_lead`, `seed_admin`, password
**`seedpass1`** (bcrypt cost 10), committed in `packages/db/src/seed/fixtures.ts`. Dev
only, and deliberately not a secret.

## 4. Environments and the production boundary

1. **CI never touches the production Supabase project.** `ezrgtroyofuxkkktnino` appears
   in exactly two files — `ENVIRONMENT.md` and `SETUP.md` — and in Vercel's Production
   scope. Never in a workflow, a script, or a GitHub secret. **Production has no GitHub
   secret at all, and that absence is deliberate.**
2. **Production migrations are applied by hand**, by the user, as one deliberate
   command. Never scripted, never in CI, never by an agent.
3. **Preview, local and CI always point at the dev project.** Never production.
4. The Supabase personal access token is account-wide. Nothing about it distinguishes
   dev from prod — **the ref is the only boundary**.

`AUTH_JWT_SECRET`, `AUTH_TOKEN_TTL_DAYS` (30) and `AUTH_TOKEN_REFRESH_AFTER_DAYS` (7)
are set in all three environments: local `apps/server/.env`, Vercel Preview, Vercel
Production. **All three `AUTH_JWT_SECRET` values are different, on purpose** — a token
minted locally will not validate against preview, and a preview token will not
validate against production. That is the design. Do not "fix" it.

## 5. Vercel — things that will waste a day if you do not know them

- **Only `main` and `develop` deploy.** Each project has an Ignored Build Step
  override:
  ```bash
  if [ "$VERCEL_GIT_COMMIT_REF" = "main" ] || [ "$VERCEL_GIT_COMMIT_REF" = "develop" ]; then exit 1; else exit 0; fi
  ```
  **The exit codes are inverted and this is not a typo: `exit 1` builds, `exit 0`
  skips.** Getting them the wrong way round silently disables the two branches that
  matter. Widening this also requires widening CORS — `ALLOWED_ORIGIN` is a **single
  origin**, so a preview from any other branch fails CORS and presents as a dead API.
- Pushing the same commit to a topic branch *and* `develop` produces a deployment for
  each. **GitHub commit statuses attach to a SHA, not a branch**, so the skipped
  topic-branch deployment's "Canceled by Ignored Build Step" label can appear on a
  commit that `develop` really did build. Verify by fingerprinting the deployed bundle
  for the commit SHA, not by reading the status label.
- **A push that changes only the client leaves the server deployment on an older commit
  (status "Skipped - Not affected").** Vercel skips a project when nothing it is built from
  changed. Root files outside every package, such as `docs/`, count as affecting both
  projects, which is why this hid until the first client-only push (2026-10-01, `a4c7717`).
  Back then, CI's `wait:deploy` demanded that `/health` report exactly the pushed commit,
  so it timed out after 8 minutes and the smoke suite never ran. **Now `wait:deploy`
  accepts an older live commit when it is an ancestor of the pushed one and
  `git diff live pushed -- <SERVER_INPUTS>` is empty**: that deployment is the same server.
  The list of inputs is in `scripts/wait-for-deploy.mjs`. **When the server starts
  depending on a new path, add it to `SERVER_INPUTS`**, or CI will accept a server that
  is really stale. The comparison needs full history, which is why CI's checkout has
  `fetch-depth: 0`. Do not "fix" this by removing it.
- **Vercel removes old preview deployments.** After about a month with no push to
  `develop` (the last build was 2026-11-01), both `develop` deployments were removed and
  their aliases returned **`410 GONE`** (2026-12-03). The keep-alive's dev ping failed,
  and the dev Supabase project paused. **An empty commit does not bring them back**: both
  projects skip it as "Skipped - Not affected". Push a change under a root path such as
  `docs/` (it counts as affecting both projects), or create a `develop` deployment by
  hand in each project. Then unpause the dev project in Supabase if it paused.
- **Preview Deployment Protection is off on both projects and must stay off.**
  Re-enabling it returns `302` to `vercel.com/sso-api` for every caller without a
  browser session, which kills the CI smoke suite, the keep-alive workflow, and every
  preview client→server call — all three presenting as a broken API.
- **`apps/server/public/` is an intentionally empty committed directory.** The "Other"
  framework preset fails the deployment without a static output directory. Do not
  delete it.
- **`apps/server/vercel.json` carries no `functions.runtime` key.** Vercel parses
  `functions[].runtime` as a community runtime package name and demands an explicit
  version; `nodejs22.x` is rejected with `Function Runtimes must have a valid version`.
  The file holds only the catch-all rewrite.
- **Node 22 is pinned by `engines` in `apps/client/package.json` and
  `apps/server/package.json`**, plus the dashboard setting. Vercel reads the
  `package.json` at the project's **Root Directory**, not the repository root, and
  defaults new projects to whatever its current default is. `.npmrc` has
  `engine-strict=true`, so a mismatch fails `pnpm install` outright.
- Vercel's Root Directory browser reads the repository's **default branch**, not any
  pushed branch.

## 6. The server function is bundled, not transpiled

`apps/server/src/handler.ts` is the source. `apps/server/scripts/build-function.mjs`
bundles it — inlining every relative import and `@frc/shared` — into
`apps/server/api/index.js`, **which is committed to git deliberately**: Vercel's Node
function builder only ever compiles what is checked into `api/`, and never sees a
build script's output.

**Any change under `apps/server/src/**` requires `pnpm --filter @frc/server build` and
the regenerated `apps/server/api/index.js` committed in the same diff**, or
`apps/server/src/bundle-drift.test.ts` fails CI.

Related: `apps/server` is `"type": "module"`, and **every relative import carries an
explicit `.js` extension**. `tsconfig.base.json` sets `moduleResolution: "Bundler"`,
under which a `.js` specifier resolves to the sibling `.ts` file, so local tooling is
unaffected. Without the extension the deployed function dies at module load with
`ERR_MODULE_NOT_FOUND` — which is indistinguishable from a bad environment variable,
because both surface as a plain-text `500 FUNCTION_INVOCATION_FAILED` with no body.
Only the Vercel runtime log separates them.

## 7. Architecture rules that a task can silently break

- **`packages/shared` is browser-safe**: no Node built-ins, no `@supabase/supabase-js`,
  no `process.env`. Enforced by an ESLint rule and a test.
- **All client traffic goes through the server API.** The client never imports
  `@supabase/supabase-js` and holds no Supabase credentials, not even the anon key.
- **Every use case takes `caller` as its first argument**, and authorization reads that
  argument and nothing else — never the Hono context or ambient request state
  (SPEC-FINAL §16.5). `login` and `refreshToken` are the only exemptions.
- **Push authorization is per operation, against `op.author_user_id`, not against the
  bearer** (§7.5). That is what makes a shared collector tablet work.
- **No Postgres RLS.** Authorization lives in the use-case layer.
- **Every migration that creates a table grants it to `service_role` in the same file**:
  `grant select, insert, update, delete on public.<table> to service_role;`. Since
  2026-10-30 Supabase no longer grants new `public` tables automatically, and without
  the grant the server gets "permission denied" — on dev after CI's push, and on a
  rebuilt schema. Never grant `anon` or `authenticated`: the client does not use the
  Data API. Migration `20261023090000_service_role_grants.sql` covers every table
  that existed before the change.
- **A dead or no-show robot never records zeros** (§11.3).
- **`main` is barred from receiving phase 1A until the bearer token lands**
  (SPEC §19.4): the slice is unauthenticated, and `main` deploys to a public
  production URL backed by the production Supabase project.

## 8. Dev database

- `pnpm seed` is **idempotent** and deletes seeded entries it no longer writes.
- `pnpm db:clean` removes rows outside the deterministic seed id space
  (`00000000-0000-4000-8000-…`) — the litter rehearsals and smoke runs leave behind —
  from `scouting_entries` and `matches`, and now also non-seed `users` (e.g. a disabled
  `probe_*` account from a role probe).
  It deliberately leaves `applied_operations` alone: clearing that ledger would let an
  already-applied operation replay as a new write.
- Both refuse to run against production.
- **The single exception is `pnpm bootstrap:admin`**, which is meant for production.
  It refuses if the project has any user, and it makes the operator type the ref back.
  Never add a production refusal to it, and never run it: the user runs it by hand
  (SETUP.md, "The first admin").
- **Matches 16–20 are deliberately left unscouted**, so a rehearsal has somewhere to
  scout. The entry screen refuses a second entry for a robot already scouted on this
  device (§6.2), and a fully seeded event leaves nowhere to work.

## 9. How a build chat runs

Load **`executing-plans`** for discipline and **`subagent-driven-development`** for
delegation.

**Precedence when they disagree: the chat's prompt first, then this file, then
`executing-plans`, then `subagent-driven-development`.** Say out loud which
instruction was set aside and why, rather than silently picking one.

- The chat is an **orchestrator**: it spawns one subagent per task, **sequentially**,
  and does not write application code itself. The phase groups are dependency chains —
  parallel fan-out is wrong, and the single working copy (`CLAUDE.md` §11) makes it
  unsafe anyway.
- The orchestrator **verifies rather than trusts**: reads the diff, re-runs the suite,
  reads the output. A subagent has already reported a green suite for a fix that a
  mutation test then showed was untested.
- **The orchestrator commits**, one commit per task, with the plan's exact message.
- Push the topic branch freely. **Say so before fast-forwarding `develop`** — it costs
  two Vercel deployments. Never push `main` without explicit instruction.

### Subagent contract

Give every subagent this:

> Read the task's section of `docs/plans/IMPLEMENTATION-PLAN.md` and the files it
> touches before writing anything. Implement exactly that task — not the next one.
> Run `pnpm test && pnpm typecheck && pnpm lint && pnpm format:check` and paste the
> real output. Do not commit; the orchestrator commits.
>
> Report back exactly this, and nothing else:
> 1. **Files created/modified** — paths only.
> 2. **The interface later tasks depend on** — exported names and signatures.
> 3. **Test output** — verbatim, including counts.
> 4. **Deviations** — anything where the plan was wrong or impossible, in the
>    `DEVIATIONS.md` format, appended to that file by you.
> 5. **Anything you noticed that affects a later task** — say it even if it is outside
>    your task's scope. This is the most valuable line in the report.

## 10. Verification standard

Run the command, read the output, **then** report. Never claim something works without
having seen it work. A failing suite stops the run.

- For anything deployed, prove it from **outside** a browser session — read the served
  bundle or the HTTP response, not the dashboard. A logged-in browser passes checks
  that a CI runner will fail.
- For anything **security-shaped, prove the negative.** A token check that never
  rejects passes every happy-path test. Show that a missing token, a token signed with
  a different secret, an expired token and an unpermitted role are each refused.
- When a result contradicts an assumption, **check the assumption before theorising**.
  The seed's silent `.like()` failure on a `uuid` column looked like a logic bug for
  three attempts because the error was being discarded.

## 11. `DEVIATIONS.md`

`docs/plans/DEVIATIONS.md` is **append-only**. Never replace, reflow or re-order
existing entries.

One entry per departure from the plan's literal steps, in execution order:

```
## Task N.N — <short title>

**Plan said:** …

**What was wrong:** …   ← paste the real error text, not a paraphrase

**What I did instead:** …

**Risk:** …
```

Include trivial entries. An unlogged deviation is worse than a noisy log. Record
rejected alternatives and why — the next reader's instinct will be the option that was
already tried.

## 12. The UI standard for every client task

This section applies to every client task that adds or changes a screen, whether or not the task's plan text mentions UI.

1. **Build from shadcn/ui components, not hand-styled elements.** When a task needs a button, input, select, checkbox, dialog, table, tabs, badge or card, it uses the component in `apps/client/src/components/ui/`, adding it the first time. A task that changes an existing screen moves that screen's elements onto these components. It does not restyle screens outside its scope.
2. **No marketing-tone copy and no placeholder text** on any screen.
3. **Prove it with screenshots.** Run `pnpm --filter @frc/client e2e` (Playwright, `channel: 'chrome'`, the API mocked at `http://api.test`; helpers `e2e/api-mock.ts` and `e2e/shoot.ts`). `shoot(page, name, only?, {long?, themes?, before?})` writes a 1440 × 900 desktop shot and a 375 × 812 viewport phone shot to `e2e/__screens__`, runs axe and an overflow check, waits for fonts and animations, and moves the mouse away. Since task 1.38 it does this **in every theme** by itself (`<name>-<width>.png` in Light, `<name>-outdoor-<width>.png` in Outdoor) and puts the page's own theme back; `themes` narrows it for a spec that sets the theme through the app, `before` re-sets a short-lived state before each picture, and `setTextScale(page, 1.5)` takes a 150 % text shot. Every new or changed screen gets a shot at both widths (a desktop-only builder needs 1440 px only), in every theme the app offers, with realistic fixture data, never an empty screen unless the empty state is the screen being built. A flow that touches the server is also checked in the browser pane against dev seed data. §1's browser-pane rules apply: confirm the tab, and never type a credential.
4. **Report it so the user can review it.** List each screen with its route, the result
   of checking it against the task's requirements, and anything that fell short and
   why. The user checks these screens on dev at the end of the part. The report is the
   list they work from.
5. **Build on the shared component system** *(redesign build RB.1–RB.20, 2026-10-07)*. Every later task uses these rather than inventing its own:
   - `components/ui/*`: `action-bar`, `action-menu`, `alliance-buttons`, `button`, `card`, `category-switch` (task 1.58: THEME "Category switch", two views of one list as a radio group — the ranking's Scoring · Availability; `compact` is the phone's two 44 px segments), `counter`, `described-choice`, `destructive-confirm` (a confirm that is not a delete; task 1.61 moved every delete to `DeleteDialog`), `dialog` (task 1.61: `band`, THEME "Delete bill"'s `--ink` band drawn above the title; `sheet` and `responsive-dialog` take it too, a bottom sheet's band holding its grab handle; user 2026-11-01, the app's one dialog standard: every `Dialog` draws the × at its top right — an icon-headed one in its corner, and the `showClose` prop is gone — and Escape, the × and a click on the backdrop (pointer down AND up on the backdrop itself) all close it, none of them while `dismissible={false}`, and the backdrop click not once a field in it has been typed into (an `input` event), so a half-filled form survives a stray click; phone sheets keep their own behaviour), `empty-state` (task 1.53: `align="start"`, the team page's card), `filter-chips`, `goto-tile`, `handover`, `initials`, `input`, `label`, `link-row` (task 1.51: a row whose whole area opens a page, `LinkRow` and `LinkTableRow`; task 1.52: `LinkTableRow` without an `endLabel` is THEME "Table row as a link", and `LinkCard` its phone card twin), `live-checks`, `notice`, `option-buttons`, `password-input`, `radio-keys` (review of PR #42: `onRadioGroupKey`, the WAI-ARIA radio group's keys written once; `Segmented`, `CategorySwitch` and the Sort builder's direction pair use it, with a roving tabIndex), `rank-badge` (task 1.51: the side rank, a medal on the top 3), `responsive-dialog`, `search-field`, `segmented`, `select`, `sheet`, `sortable-grip`, `stat-tile`, `station-pill`, `suggest-input`, `surface-actions` (Phase 1 I side task 3: the one action row), `switch`, `table` (user 2026-11-01: `scrollLabel`, the table scrolling inside its own labelled, focusable box — the computer's ranking, whose header sticks to that box), `tabs` (task 1.53: `fit`, each tab as wide as its words, and `tight`, four flush tabs at 375 px), `tag` (task 1.52 adds `SuperTag compact` and `FormKindTag`), `textarea`, `toast` (task 1.34: one line with an Undo, e.g. "Match timer reset · Undo") (plus the `useModalFocus` hook). Beside them: `ShadedValue` (task 1.53: THEME "Value shading" from `@frc/shared`'s `shadeFor`, the value always printed), the ranking's locked pieces in `features/ranking/` (task 1.58: `parts.tsx` — `RankMedal`, the Numbered sort badge `SortBadge` and the faint `SortGlyph`, the By-phase bar `PhaseBar` with `PhaseLegend`, the Robot status `StatusShape`, `StatusMarks`, the Status spread bar `StatusSpread` with `SpreadHead`, and `FigureValue`, the one figure cell task 1.59 shades; `SortControls.tsx` — the Sort control, the Sort builder as `SortPopover` on a computer and `SortSheet` on a phone; `TeamStudy.tsx` — the Team study panel and the summary sheet; the ranking's one data source is `useRanking`; task 1.58b: `useRankingBefore`, the same source's table before a match), `Sparkline` (task 1.58b: the team page's trend line, now `components/Sparkline.tsx`; `tone="faint"` is Top teams' other teams), Home's ranking cards in `features/home/` (task 1.58b: `OurTeamCard`, the dark rank card with the places moved, and `TopTeamsCard`; both read `useRanking`) with our team's number written once in `lib/ourTeam.ts`, the one delete in `features/admin/` (task 1.61: `DeleteDialog` — the faces Bill + type, Are you sure?, Blocked and a match's Choice, drawing THEME's Delete bill, Are-you-sure pop-up, Blocked tag and ways forward, Station tiles and Backup command box, with `BACKUP_LINES`, SETUP.md's two backup lines; `DeleteFlow`, which counts with `getDeleteImpact`, picks the face from its answer and runs every delete, the entry's soft delete through the outbox (`features/entry/softDeleteEntry.ts`) when the device holds the entry; a page opens it through `LazyDeleteFlow`, its own chunk, never by importing `DeleteFlow`; `DeleteAction`, the Edit season and event dialogs' Delete button), `StateMessage`, `Skeleton`, `DesktopOnly`, and `OfflineGate` with `lib/useCapability.ts` (task 1.45: SPEC-FINAL 9.6 as data in `data/offlineCapability.ts`; every server-only action is held through it, never by its own `navigator.onLine` check).
   - `lib/paths.ts`: every path, written once.
   - `features/shell/nav.ts`: one row per nav destination. Never hand-write a shell link.
   - Anything that moves respects `prefers-reduced-motion`: reduced motion gets still screens.
   - **Guards:** `pnpm bundle:check` (run after `pnpm build`; initial JS at most 240 KB gzip (raised from 232 by the user at a measured 231.9 KB after task 1.61, headroom for Phase 1 K, 2026-10-29; from 230 by the task 1.58b build chat at a measured 230.4 KB — `useRanking` in the first chunk for Home's Our team card and Top teams; the engine stays lazy — 2026-10-28; from 229 by the task 1.50 build chat at a measured 229.4 KB — the four browse-and-search rows of the shared API map — 2026-10-26; from 228 by the Phase 1 H side task 5 build chat at a measured 228.9 KB — side tasks 1–4 had left it at 228.0 KB — 2026-10-26; from 226 by the orchestrator merging UI fix round 3 into Phase 1 F at a measured 226.2 KB, 2026-10-20; round 3 alone had taken develop from 220 to 222; from 224 by the task 1.43 build chat at a measured 224.1 KB, 2026-10-13; from 220 by the task 1.42 build chat at a measured 223.0 KB — HEAD `bcb8d51` already measured 220.8 KB — 2026-10-13; from 218 by the task 1.37 build chat at a measured 218.2 KB, 2026-10-11; from 215 by the task 1.36 build chat at a measured 216.6 KB, 2026-10-11; from 212 by the user, 2026-10-11; from 205, 2026-10-09). A build chat may raise `BUDGET_KB` further when it needs to (user, 2026-10-11): log the measured size and the new budget in `DEVIATIONS.md` and update this line; it deletes the build manifest) and the `styles/classes.test.ts` test (no palette colours, retired tokens or unguarded motion classes).
   - **Pinned foot:** a page with an `ActionBar` marks its `<main>` with `data-pinned-foot` and `flex flex-1 flex-col`, so a short page still has the bar at the bottom.
   - **Pinned foot in a sheet or dialog** *(Phase 1 I side task 1)*: pass it as `foot` to `Sheet`, `Dialog` or `ResponsiveDialog`, never a `sticky` div of your own in the content. The surface draws it (`components/ui/surface-foot.tsx`, `[data-surface-foot]`) as the scroller's last child, edge to edge, opaque down to the bottom edge (the scroller drops its bottom padding; the foot carries it and the safe-area inset), with a `--line` hairline while content is under it.
   - **Action row in a sheet or dialog** *(Phase 1 I side task 3)*: `footer` on `Dialog`/`ResponsiveDialog`, or `SurfaceActions` (`components/ui/surface-actions.tsx`) inside a `foot` or the content; never a `flex` row of your own, and no `size`/`flex-1`/`w-full` on its buttons. Below 1024 px it is full width with equal 52 px buttons, and stacks them full width, one per line, when any label would not fit its share on one line (measured; a label never wraps); at 1024 px and up, right-aligned 44 px buttons; secondary first, primary or destructive last. `Button` takes the row's size by itself (a `size` given there is set aside); a link drawn as a button takes `actionButtonClass(variant)`. `surface-actions.test.tsx` fails on the old per-page row classes.
   - **Sticky under the top bar** *(Phase 1 I side task 2)*: `top-[var(--top-bar,0px)]`. `ShellLayout` publishes `--top-bar` from `features/shell/barHeights.ts` (`TOP_BAR`, the only copy of the bars' heights; `TopBar` and `CrumbBar` are exactly that tall), and `styles/classes.test.ts` fails on a bar height in a `top-[…]` class. A page header with something pinned under it (tabs) is ONE sticky block holding both, never two sticky elements at a measured offset (the team page's `[data-team-head]`).

   **One copy of each nav destination is in the DOM at a time.** jsdom has no `matchMedia`, so the shell renders its desktop layout under test.
