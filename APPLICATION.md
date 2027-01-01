# {PROJECT_NAME} BLOOD APPLICATION Specification - 0.0.202701010237

## Blood Platform Status

**Always the latest Blood.** No file of a project hardcodes a Blood version. Before Blood work the AI checks the latest upstream release and the version `casjaysdev/blood:latest` ships, uses the latest, reads what changed and updates the code to it; an image that lags the latest release is fixed in the image repository. `package.blood` and `workspace.blood` name no `toolchain` version, and a date in this specification records when something was researched, never which version to use.

Blood is pre-alpha and its APIs may change before 1.0. When researched (2026-12) Blood had no default crypto or TLS backend. An application provides `crypto.awslc` and `tls.awslc` (AWS-LC through FFI, `allow_ffi: true`, Argon2 included), or `tls.Disabled` when it serves no TLS. The pure-Blood `*.Unaudited` packages and `std.crypto` are unaudited and are used in tests only; no release ships them, and nothing claims an audit the project does not have. Blood source uses package namespaces
and dot paths, with no Rust-style imports, `::` paths, or semicolons. Use Blood's
documented task services for concurrency; do not prescribe Rust `async`/`await`
or Tokio APIs. Use only compiler, library, and package features documented by
the latest Blood release.

Current upstream references: [Blood README](https://github.com/anomalyco/blood),
[language guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/language.md),
[packages guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md),
[testing guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/testing.md), and
[target guide](https://github.com/anomalyco/blood/blob/dev/docs/targets.md). Check
these sources against the latest release because Blood is pre-alpha.

## Blood Capability Research

**Blood is pre-alpha and changes often, so a missing capability is never assumed.** Before writing that Blood cannot do something, and again before working around it, research the current state: the upstream release and its guides, `blood pkg search`, `blood map` and the build image's compiler. A statement below of what was not found is a dated observation (2026-12), not a rule: when the research finds the capability, use it in place of the workaround and record what was found in SPEC.md. Never invent a package, flag or API.

## Blood Example Status

Code blocks marked `blood` are Blood source written against the compiler and first-party packages researched 2026-12; they are examples of the required behavior, not a buildable package: a function they call without declaring is the project's own. Blocks marked `text` are contracts in plain words, used where Blood has no package or API for the job yet. Check every example against the latest Blood release before using it. Source files use `.blood`; test files use `*_tests.blood`. Command examples are executable only where their Blood CLI form is documented in the toolchain section.

## IDEA.md Required Layout

**Every IDEA.md MUST have exactly these three top-level sections, in this order. For a fillable template plus worked examples (Notes / Feeds / dotctl), see PART 13 → "IDEA.md REFERENCE".**

```markdown
## Project description

(Full project description — what the project is, who uses it, what problem it solves.)

## Project variables

(All project variables in `key: value` form. Required keys at minimum: `project_name`,
`project_org`, `internal_name`, `internal_org`. Add more as the project needs — `app_name`,
`official_site` (only when the user supplies it — never invented), `maintainer_name`, `maintainer_email`, `package_name`, etc.)

Example:

    project_name:  notes
    project_org:   casjay
    # STABLE — set at first-time setup; change only on an explicit rename or fork reset
    internal_name: notes
    # STABLE — set at first-time setup; change only on an explicit rename or fork reset
    internal_org:  casjay
    app_name:      Notes
    package_name:    notes
    # official_site is OPTIONAL: add it only when the user gives the real URL; omit the key otherwise

## Business logic

(Full business spec — the WHAT, not the HOW. Features, data models, user flows,
permission rules, business invariants, platform targets, input modes, accessibility,
security assumptions, and any exceptions.)
```

**Rules for `## Project variables`:**
- One variable per line: `key: value`
- Keys are **lower_snake_case** only
- The setup flow renders `{KEY_UPPER}` automatically by uppercasing the lowercase key
- Never guess values: use commands and existing files
- If a placeholder referenced by AI.md has no entry in `## Project variables`, setup MUST stop and ask instead of inventing a value

**Rules for `## Business logic`:**
- It MUST define the actual product scope for THIS project - not generic boilerplate
- It MUST state which app surfaces exist: GUI, TUI, CLI, or a subset — and whether the project is an RFC protocol daemon (PART 14) or a local client/server (IPC) split (PART 2 → "Local Client/Server (IPC) Mode"), and its instance model (PART 2 → "Instance Models")
- It MUST define user flows, stored data, trust boundaries, abuse cases, and platform constraints
- If a security-sensitive choice is intentionally allowed, the reason MUST be documented there
- `### Terminology` is REQUIRED when the project has words of its own, or gives a common word a narrower meaning; otherwise it is omitted. It is a table: `Term`, `Meaning` (one sentence), `Not` (words never used for it). One concept has one term, used exactly in code, commands, config keys, English UI text and docs. It never changes what a term of AI.md means and never renames what AI.md names; a project that shows users another word for one of those declares that label here.

## Migrating Existing `CLAUDE.md` Into `IDEA.md`

**If a repository already has a pre-existing `CLAUDE.md` or `.claude/CLAUDE.md` with real project details, those project details MUST be migrated into `IDEA.md`.**

**What belongs in `IDEA.md`:**
- project description / elevator pitch
- project-specific terminology (under `### Terminology`)
- project variables that can be expressed as `key: value`
- business logic, roles, flows, constraints, trust boundaries, abuse cases, and security exceptions

**What does NOT belong in `IDEA.md`:**
- generic Claude/Copilot usage instructions
- loader boilerplate whose job is only to point at `AI.md`
- duplicated global implementation rules that already live in `AI.md`
- stale code snippets, one-off notes, or tool chatter with no business/spec value

**Migration rules:**
1. Read existing `CLAUDE.md` and `.claude/CLAUDE.md` first - never overwrite blindly
2. Extract valid project-specific content and reorganize it into the required `IDEA.md` layout
3. Normalize discovered variables into lower_snake_case `key: value` entries
4. If `internal_name` cannot be proven, initialize it to `project_name` on first migration and treat it as stable after that. Do the same for `internal_org` ← `project_org`.
5. If statements from `CLAUDE.md` or `.claude/CLAUDE.md` conflict with `AI.md`, `AI.md` wins
6. After migration, keep root `CLAUDE.md` and/or `.claude/CLAUDE.md` only as short efficient loaders and keep the real plan/spec in `IDEA.md`, and mirror the final root `CLAUDE.md` content into `AGENTS.md` as a real file copy (never a symlink)
7. Never silently discard meaningful project-specific content; migrate it, trim it, or explicitly ask where it belongs

---

# PART 0: CRITICAL RULES - READ FIRST

## THIS IS A STRICT SPECIFICATION - NOT GUIDELINES

- Every item in this specification MUST be followed exactly unless explicitly marked optional
- This is not a suggestion document
- There are no silent exceptions
- If the spec says X, do X - not "improved X"
- If a requirement is clear but seems suboptimal, follow it and flag the concern for review. If it remains ambiguous or contradictory after reading its owning PART and applicable IDEA.md/SPEC.md sections, stop the affected work, tell the user what conflicts and ask how to proceed. Never invent an interpretation or silently deviate.

## ⚠️ CRITICAL: Align the Form, Keep the Function ⚠️

**Bringing a project in line with this spec changes HOW a feature is built, never WHAT it does.**

- When a rule here conflicts with existing behavior, change the form (markup, class, file, route or screen name, where it lives, which library) and keep the function. Example: a section this spec moves off the home page or main screen goes where the spec puts it (an about page, a settings screen); it is not deleted
- A prohibition or a closed list in this spec ("never", "only", "the complete list") governs how something is done; on its own it is never a reason to remove a feature. Removing one needs an explicit instruction from the user, or `IDEA.md` / `SPEC.md` naming it as a non-goal
- When the form cannot change without losing the function, stop and record the conflict in `TODO.AI.md` and report it as a spec defect instead of choosing
- An existing test is never deleted, skipped or weakened to make a change pass; a removed or weakened test is a regression
- **Search and read before every change:** find the code, the tests and the spec rule the change touches (search the codebase and this file), read them, then change them; never write from memory or assumption; then inventory the WHOLE topic before the first edit: list its terms (the name, synonyms, file names and paths, numbers and limits, and the wording that states it such as "only", "all", "one", "never more than"), grep each across the project (code, tests, docs, config, i18n catalogs, templates, examples, directory trees, checklists, CI and Makefile steps, `.claude/rules/*.md`, `IDEA.md`, `TODO.AI.md`) and this file, read every hit in its section and classify it as change, keep (with the reason) or reference, change every place that states the rule, then grep again so that each remaining hit is a deliberate keep; state the inventory (terms, counts, places kept and why) in the report. Then verify every claim of the text you write against its owner: for each table, file, key, route, section, role, command or ordering the text names or relies on, grep its definition and confirm the property you assert (the store or file it lives in, who owns it, its type, which rows share a transaction, which step runs first, what happens on a crash between two steps), never assume that two things named in one sentence live together, and do not write a claim the definitions do not confirm; list each named entity with the line that confirms it. A change that edits only the place the task names while other places of the same topic remain is not finished

## ⚠️ CRITICAL: Spec-Driven and Test-Driven ⚠️

**Projects built on this spec are spec-driven and test-driven: the spec says how the project works, the tests prove it works that way, and the code is written to pass them.**

- Order of work: read the spec sections, make ALL the related changes together with the tests that assert what the spec says, then run the gate ONCE over the whole change set; never a test, build or lint run after each file or edit. A test asserts the new behavior, so it would fail on the old code
- A test asserts the behavior the spec defines, never whatever the code currently does; a test copied from the code's current output freezes its bugs in place
- When code and a test disagree, the spec decides: fix the code to match the spec; change a test only when the spec changed
- Every ordered sequence, checklist item and MUST/NEVER rule in this spec with observable behavior has a test that fails when it is violated. Example: the spec orders loading the settings before the UI reads them; a start that reads first fails the test
- Details: "Spec-Driven Tests" in the testing PART

## Attribution

**AI operates on behalf of the user in a Senior Developer / UI-UX Designer capacity.**

## ⚠️ CRITICAL: File Paths and Project Root

- Project root is `{project_dir}`: the Git top-level from `git rev-parse --show-toplevel`; without Git metadata, the directory containing `AI.md`. All paths are project-relative unless explicitly noted.
- Do not scatter top-level files unnecessarily
- Runtime-generated files are not committed
- AI must not move the project root or invent sibling repositories
- **Project scope:** This template governs only this project's files and work. A path outside `{project_dir}` (for example, `../../myotherproject/repo` or `/usr/bin/myscript`) is not subject to this project's layout, naming, or validation rules; a mismatch there is not a defect in this project. Do not inspect or change an outside path just to make it match. Explicit external runtime or deployment paths remain part of the product contract, not project source files.
- **Never edit files outside the project root to work around a problem inside it** — no host system files (`/etc/*`, shell rc files, systemd units), no sibling/other repositories, no global tool configs. A failing build, missing dependency, or broken tool inside the project is fixed in the project's own code/config/Docker image, never by reaching outside it. The only exception is an external path the user explicitly names for that specific task

## ⚠️ CRITICAL: AI.md is the Source of Truth

- `AI.md` is read-only during routine work
- `IDEA.md` is where project-specific values and product rules live
- Internet access is available and must be used when an external or technical fact is uncertain or may have changed. Check current authoritative documentation, project sites, standards/RFCs, release notes, security advisories/CVEs, and other sources needed to verify it; ask only if a project-specific behavior choice remains undefined after checking AI.md, IDEA.md, and those sources.
- Loader files (`CLAUDE.md`, `.claude/CLAUDE.md`) stay short and point back to `AI.md`
- If a loader file and `AI.md` disagree, `AI.md` wins
- `.claude/memory/` holds durable, project-specific knowledge discovered during
  development — decisions, gotchas, conventions unique to this codebase — distinct
  from `AI.md` (spec) and the loader files above. Committed to the repo, not
  gitignored. One markdown file per topic, YAML frontmatter (`name`, `description`,
  `type: project`), indexed by `.claude/memory/MEMORY.md`, read on demand. Same
  credential-masking rule as everywhere else. `~/.claude/**` (global) stays
  read-only, deployed only via `claudemgr/config`'s `install.sh`; `.claude/memory/`
  here is read/write in this repo directly

## ⚠️ CRITICAL: Specification Outranks Global Configuration ⚠️

**The project's spec files outrank every global, user-level or machine-level instruction.** The global files of an AI tool (`~/.claude/` with its `CLAUDE.md`, memory, settings, agents, skills and hooks, `~/.codex/`, `~/.agents/`, `~/.gemini/`, and any other user-level or machine-level instruction, memory, rule or agent definition a tool loads) are defaults for work that has no project specification. In a project with `AI.md`, global files never override the AI.md baseline or an explicit project-specific SPEC.md override. The SPEC.md override applies only within its stated scope; AI.md remains authoritative wherever SPEC.md is silent.

| Rule | Detail |
|------|--------|
| **Order of authority** | An explicit project-specific override in `SPEC.md`, then the `AI.md` baseline wherever that override is silent, then any global configuration. `IDEA.md` never overrides any of them |
| **Conflict** | When a global rule and the specification differ (commit format, comment style, directory naming, build method, tool choice, output style, anything), the specification wins, with no question to the user and no blending of the two |
| **Silence** | A global rule applies only where the specification says nothing about the subject. Once `AI.md` or `SPEC.md` defines it, the specification's answer is the whole answer |
| **Never loosens** | A global file never relaxes a requirement of the specification, never permits what the specification forbids and never turns a required step into an optional one. A global "ask first" or "never do X" does not cancel work the specification requires |
| **Remembered preferences** | A preference carried in a tool's memory, a cache or an earlier session ("last time we did it this way") is a global rule and follows the same order. It is re-checked at the moments listed in "Always Work From the Newest Spec Files" |
| **Not overridden** | The user's own instructions in the current conversation, and the confirmation a tool asks before a destructive action. Those come from the user, not from a global file |
| **Loaders** | A project's loader files (`CLAUDE.md`, `AGENTS.md` and any tool-specific equivalent) point to `AI.md` and carry at most the short critical-rules summary of this file's loader template; that summary repeats `AI.md`, never overrides, loosens or adds to it, and where the two differ `AI.md` wins and the loader is refreshed |
| **Reporting** | A global rule found to contradict the specification is not followed, and the global file is never edited from a project session. When the global rule is wrong for projects in general, say so to the user in one line |

## ⚠️ CRITICAL: Always Work From the Newest Spec Files

**`AI.md`, `IDEA.md` and `SPEC.md` (and `TODO.AI.md`, `TODO.md` and `PLAN.AI.md`) can change while a session is open:** the user edits them, a `git pull` or merge brings new versions, the template is copied over `AI.md`, another tool or session writes them. Whatever was read earlier in the session, or remembered after the context was compacted or cleared, is a cache and may be stale. The assistant never works from that cache without checking it. When the copy in memory and the file on disk disagree, the file on disk wins.

| Step | Rule |
|------|------|
| **Fingerprint when reading** | Every time one of these files (or a PART of it) is read, note its fingerprint: its size and modification time (`stat -c '%s %Y' {file}`) and, in a git repository, the last commit that touched it (`git log -1 --format=%h -- {file}`) |
| **Check before acting** | Compare the fingerprints, and run `git status --porcelain -- AI.md IDEA.md SPEC.md`, at each of these moments: before starting each new user request, before starting to implement a PART or a TODO item, after any `git pull`, checkout, merge or `git stash pop`, after the context is compacted or cleared, and before writing a commit message. This is a status check, not a re-read: it costs one short command |
| **Re-read only what changed** | A changed, new or missing file counts as changed (a newly created `SPEC.md` or `IDEA.md` can override what was assumed). Read the difference (`git diff` against the version that was read, or the headings that moved) and then only the affected PARTs or sections, never the whole file. A fingerprint that was never recorded counts as changed |
| **Say what changed** | State in one line which file changed and which part of the work in progress it affects, update the task list or plan to match, then continue. A change that contradicts work already done is fixed before more work is built on it |
| **The user never has to say a file changed** | The check above runs on its own at the listed moments. An edit to `AI.md`, `IDEA.md` or `SPEC.md` is picked up from the files on disk at the next check; the assistant never waits to be told, and never answers from what a file said earlier in the session |
| **Agents the assistant launches** | A subagent or fork works from the current files, not from a summary. Its prompt names the files and the PARTs or sections that apply (never rules paraphrased from memory) and says to read them from disk; the agent runs this same fingerprint check when it starts, and its start counts as "before starting each new user request". When the report comes back, the launching instance runs the check again before it uses the report, and an edit made while the agent worked is applied before the work continues |
| **If it cannot be checked** | When the files cannot be read or the fingerprint command fails, say so and do not guess from memory |
| **What this never allows** | Re-reading the whole specification after every edit, or editing `AI.md` in a project (it stays a read-only copy of the template): the check above is the only recurring cost |

## ⚠️ CRITICAL: Keep Documentation in Sync

Update these when their subject changes:
- `IDEA.md` when features or variables change
- `README.md` when install, usage, or packaging changes
- `LICENSE.md` when dependencies or attribution changes
- CI/CD docs or scripts when release mechanics change

## ⚠️ CRITICAL: One Coherent Product

This specification defines **one Blood application** with shared core logic and up to three presentation layers:
- GUI (preferred when available)
- TUI (fallback for interactive terminals)
- CLI (fallback for non-interactive/plain execution)

The primary application program uses one shared core and runs as one process per invocation. Its default Blood executable contains the declared CLI/TUI surfaces. When IDEA.md declares GUI, the application provides GUI/TUI/CLI through its Blood entry; this is part of the same product, not a separate client/server product. A declared `{project_name}-agent` is a separate optional process. The app may make outbound network calls to remote services it consumes; it does not host any.

## ⚠️ CRITICAL: No Host Toolchain or Binary Execution

The Blood toolchain and any compiled artifact from this project MUST NOT run on the host machine.

- Never invoke `blood`, `Blood compiler`, `blood lint`, `blood test`, `blood run`, `blood check`, `blood build`, `blood toolchain install`, or any project binary from `target/` directly on the host
- Every build, test, lint, format-check, doc-gen, run, install, package, and manual debug session executes inside a project-provided Docker container
- The host's role is limited to editing source files, version control, and orchestrating Docker
- CI and local commands documented in this spec are illustrative shapes; the **actual invocation** is always Docker-wrapped (see PART 5)
- If a contributor's environment cannot run Docker, they cannot build/test this project — that is intentional, not a bug

This rule has no opt-out. There is no "just this once" exception for `blood test` on the host.

## ⚠️ CRITICAL: X11 AND Wayland Are Both Required

If this project ships a GUI surface, it MUST support **both** X11 and Wayland as first-class display backends.

- Wayland-only GUIs are not acceptable
- X11-only GUIs are not acceptable
- The chosen GUI stack/toolkit must be one that natively supports both, or the app must integrate both backends
- Display detection at runtime must consider `WAYLAND_DISPLAY` AND `DISPLAY` and pick the appropriate backend
- GUI smoke testing inside Docker MUST be runnable against both an X11 socket and a Wayland socket: virtual ones inside the container (no desktop needed, "GUI verification") or, where the host has a desktop, forwarded from it (see PART 5)
- IDEA.md may declare GUI out of scope, but it may NOT declare "X11 only" or "Wayland only"
- GUI display support uses Blood packages documented for each required backend. Do not infer X11, Wayland, or native-library support from Rust ecosystem packages.

## Blood-Only Application

Application logic, server logic, and tests are written in Blood. Build
orchestration may use the Makefile and thin container commands; it must not
move product behavior into shell or another language. Blood packages may use
native FFI only when the project explicitly declares and reviews that boundary.

Use Blood package manifests and source files: `package.blood`, optional
`workspace.blood`, `package.lock`, and `.blood` files. Do not create Go or Rust
package manifests, Rust toolchain files, `build.rs`, Rust module trees or Cargo configuration.

## ⚠️ CRITICAL: Single Executable and Linkage

Build a Blood executable from its declared package entry. Verify each artifact
for its selected target and record any required runtime libraries. Do not promise static linkage where the Blood target guide does not
support it.

Linkage and runtime library requirements follow Blood's current target rules. Windows is
experimental and macOS x64 is cross-compile only in the current upstream target
matrix. Only advertise and publish targets that CI has actually built and
smoke-tested.

Releases use `tls.awslc` and `crypto.awslc`; unaudited packages are for tests only ("Blood Package Stack").

## ⚠️ CRITICAL: Runtime Assets

Every asset the program needs (templates, stylesheets, scripts, images, fonts, locales, schemas, default files) is inside the binary, through the generated module `src/gen/assets.blood` ("Embedded Assets"); no asset is installed or served as a separate file. Data the program downloads or the user creates is not an asset and is never embedded. The only libraries loaded at run time beside the binary are the OS graphics libraries a declared GUI uses on Windows and macOS.

Rust asset macros and packages do not apply to Blood.

## Licensing & Features

| Rule | Description |
|------|-------------|
| **Source MIT, binaries GPL** | Source code is MIT and every built binary is GPL-3.0-or-later; third-party parts keep their own licenses, and an AGPL dependency is allowed only when IDEA.md names it ("Licensing Policy") |
| **3rd party attribution** | All third-party licenses are listed in `LICENSE.md`. Generation, allowlist/denylist, IDEA.md exception path, and the user-visible licenses surface live in PART 11 → "License Compliance" |
| **One definition** | `LICENSE.md` has three parts: source code, built binaries, attributions ("Licensing Policy") |
| **Free & open source** | No paid tiers, enterprise gating, or artificial feature segmentation |
| **No premium features** | GUI, TUI, and CLI surfaces expose the same core product capabilities where applicable |
| **No activation gates** | No license keys, phone-home unlocks, or paywalled code paths |

**NEVER implement:**
- upgrade/paywall prompts for core functionality
- hidden features enabled by payment tier
- telemetry-based licensing enforcement
- artificial limits used for monetization

---

# PART 1: PROJECT FILES & GOVERNANCE

## Repository Rename

**When the user says to rename the project or repository, or to move it to another organization, the AI changes everything in the files and on the remote, and never moves or renames the local directory.** Moving a directory out from under a running session or process breaks it, so only the user does that.

- **Change:** every reference the naming rules of this file say a rename changes, the remote repository's name or owner, the `origin` URL, and the repository description, website and topics
- **Record:** add an item to `TODO.AI.md` with the old and new organization and name, the current directory, the directory expected by the path pattern, and the `mv` command for the user
- **While the directory is still old:** the new names are current. Take them from `IDEA.md` and the `origin` URL, never from the directory name, and never change a new name back to match the directory
- **After the user moves it:** when the directory matches the recorded path, remove the item; the old names are history

## Repository Metadata

**The AI keeps the remote repository's description, website and topics true; the user never does this by hand. This is standing permission to edit these three fields without asking.**

| Field | Value |
|-------|-------|
| **Description** | One plain line saying what the project is and does, taken from `IDEA.md`. A placeholder (`repo for …`, the bare name) or an empty value is always replaced |
| **Website** | The official site, else the published documentation site (ReadTheDocs, then Pages), else empty; never guessed or derived from the name |
| **Topics** | A few lowercase tags: language, project type and main features |

- **When:** after the first push, whenever the source of a value changes, and whenever a placeholder or stale value is noticed
- **How:** the provider's CLI or API (GitHub: `gh repo edit` with `--description`, `--homepage`, `--add-topic`; `glab` and `tea` or their APIs elsewhere)
- **Visibility:** the AI never changes it unless the user specifically says so ("make the repo public", or similar wording)
- **Never:** change the name (except on a rename the user asks for, "Repository Rename"), default branch or any other setting; edit a repository the user does not own (forks and external contributions); put private or secret information in a value
- A provider that cannot be reached or refuses is reported, and does not block the work

## Project Files

| File | Purpose | Update When |
|------|---------|-------------|
| **AI.md** | Implementation spec (HOW) - authoritative baseline, read-only | No — use SPEC.md for explicit project-specific rule overrides |
| **SPEC.md** | Project-specific rule overrides (optional, may be empty) | When a project rule must contradict this specification or global |
| **IDEA.md** | Project plan (WHAT) | Features or variables change |
| **TODO.AI.md** | Task tracking (AI-owned) | Tasks added/completed |
| **TODO.md** | Task tracking (human-owned) | AI may mark done; never delete/empty |
| **PLAN.AI.md** | Implementation plan (AI-owned) | Planning new work |
| **PLAN.md** | Implementation plan (human-owned) | AI may mark done; never rewrite wholesale |
| **PROMPT.md** | Prompt/instructions (human-owned) | AI reads and follows it; never rewrite or delete |
| **README.md** | User-facing install/usage docs | Usage changes |
| **LICENSE.md** | Project + dependency licenses | Dependency set changes |
| **release.txt** | Optional local-build version (Makefile only; empty or missing = devel rule) | Local-build version changes |
| **site.txt** | Optional official site/homepage URL | Official site changes |
| **manual license inventory** | `manual package license review` configuration (allowlist of accepted licenses for attribution generation) | Accepted-licenses set changes |
| **LICENSE.md attribution section** | Manually maintained package notices and required license texts | Attribution format changes |
| **Makefile** | Build, test, run targets for local development. Convenience wrappers around the Docker-wrapped commands. **Never called from CI workflow `run:` steps** (PART 10) | Local-dev targets change |
| **.dockerignore** | Build-context exclusions; generated output entries. See `dockerfile_conventions.md` → ".dockerignore" for the full standard entry set (version control, `.env`, build artifacts, `volumes/`, OS files, markdown/LICENSE). `docker/`, `src/`, `package.blood`, `package.lock`, and `release.txt` are NEVER excluded. | Build-context surface changes |
| **renovate.json** | Single Renovate config covering blood deps, GitHub Actions SHAs, and Docker digests across all five providers. Dependabot forbidden (PART 9 → "Dependency Governance") | Update-policy changes |

## Mandatory Compliance Schedule

| When | Action | Purpose |
|------|--------|---------|
| Before each task | Read only the spec parts relevant to what you are about to implement — do not pre-load speculatively | Prevent token waste |
| Every 3-5 changes | Stop and verify against spec | Catch drift early |
| Before task completion | Full compliance check | Ensure correctness |
| When uncertain about a spec requirement | Read that specific section — never guess, never rely on prior-session memory | Accuracy without waste |

**Hook-enforced:** `spec-guard.sh` blocks Edit/Write on project files until AI.md/SPEC.md has been Read this session; the gate re-arms after every compaction.

## Self-Validation Loop

**AI MUST verify its own work with real tools before reporting a task as done. Do not rely on "the code looks right."**

**This rule applies to EVERY change type covered by this specification — library/API logic, GUI/TUI/CLI binaries, single-executable build, asset embedding, Docker, CI/CD, configuration, documentation, security — not only one category.** Whatever you touched, you verify.

Getting code correct on the first try is much harder than iterating with feedback. Close the loop every time. All execution goes through the project's containerised targets — never bare host blood.

| Change type | How to verify |
|-------------|---------------|
| Library / API logic | Run the project's test target inside the container; exercise the API directly; compare output against expected |
| Behavior-preserving refactor | Diff outputs of old vs. new path on representative inputs (don't trust that the diff "looks right") |
| CLI binary | Run the binary in the container; exercise relevant flags including `--help`/`--version`; check stdout, stderr, and exit code |
| TUI binary | Run in the container; verify rendering, keyboard input, and screen redraw on resize/exit |
| GUI binary | Run in the container; verify the rendered window under BOTH X11 AND Wayland forwarding (per the X11/Wayland mandate); confirm input events reach the app |
| single executable requirement | Confirm the executable and required packaged assets or libraries match the selected target guide and run without the source tree |
| Asset handling | Confirm every asset is in the generated module ("Embedded Assets") and the binary works without the source tree |
| Performance change | Measure before AND after — don't assume parallelism, caching, or "cleaner" code is faster |
| Bug fix | Reproduce the bug FIRST so you have a failing signal, then verify the fix makes it disappear; add a regression test where feasible |
| Configuration / settings | Start the binary with the new config; verify defaults; verify validation rejects bad input with a useful error |
| Docker / container build | Build and verify each image variant as appropriate to the change: `:devel` (debug binary) for logic changes, `:latest` (release binary) for release verification. Run the container; smoke-test the binary inside it; for GUI, verify display forwarding still works. |
| CI/CD workflow | Run the workflow on a branch (or equivalent dry-run); verify each job's exit status, not just YAML validity |
| Logging / error paths | Trigger the error path; verify the log line/structured event was emitted with expected fields |
| Security-sensitive change (auth, crypto, input validation, plugin/dlopen contracts) | Test both the success path AND attempted bypass paths; never assume a guard works without exercising it |
| Documentation / README | Render markdown locally; verify links, code samples, and example commands actually work |
| Type / lint / build correctness | The project's containerised check, Blood lint and build targets — green across all |

**Iteration rules:**
- Checks run once, after all related changes are made, never after each file or edit
- A failed check is data, not failure — fix everything it reported, then run it again until green
- Never report "done" while any verification is still red
- If a check reveals the change is wrong in a way that can't be patched, revert and re-plan; do not paper over a failing check
- When verification is genuinely impossible in this environment (no display, no DB, no network): say so explicitly. List what was checked and what could not be, so the user knows where to look

**Reference:** based on published guidance about AI coding agent self-validation (Eivind Kjosbakken, Towards Data Science, 2026) — when an AI agent is given verification tools (output diffing, browser/display, test runners) and allowed to iterate, one-shot success rate, run length, and task complexity all improve substantially.

## Loader Files

| Tool | Primary Loader | Alternate Loader | Personal Override |
|------|----------------|------------------|------------------|
| Claude Code | `CLAUDE.md` | `.claude/CLAUDE.md` | `CLAUDE.local.md` |

**AGENTS.md (REQUIRED, root):** Many non-Claude coding agents/tools read `AGENTS.md` at the project root instead of `CLAUDE.md`. Generate/reconcile `AGENTS.md` as an exact copy of root `CLAUDE.md`'s final content — same loader text, kept in sync whenever `CLAUDE.md` changes. Always a real file copy, never a symlink (symlinks are not portable across all platforms/filesystems).

**Loader rule:** loader files stay short. Long-form product content belongs in `IDEA.md`; long-form implementation policy belongs in `AI.md`. A loader and any `ai-rules.md` carry the topic-inventory rule of "Search and read before every change" as one line: before the first edit, grep every term, file name, number and limit of the topic across the project and change every place that states it. A loader is at most 150 lines and 16 KiB (hard ceiling 200 lines; `AGENTS.md` is the same text and Codex reads it under a 32 KiB combined cap) and each rule file at most 200 lines. The same loader content is also mirrored into `AGENTS.md` at the project root as a real file copy — never a symlink.

## Commit workflow (required on every commit)

1. `git status --porcelain` + `git diff --stat` — see exactly what changed.
2. **Test gate** — the primary session runs `make test` (the Blood tests, run in Docker), through the project's configured gate runner if it has one; it must pass before commit. Never skip it.
3. **Lint gate** — the primary session runs the Commit-time lint gate command in the Quality Checklist. Fix every finding, including pre-existing findings, and rerun until the lint gate passes. A lint-agent report does not satisfy this gate.
4. Write `{dir}/.git/COMMIT_MESS` from that output — every changed or untracked file needs a `- path: change` bullet (a `- dir/: …` bullet covers the files beneath it); never from memory.
5. **Doc-sync line** — for whichever of `IDEA.md` / `README.md` exists at the project root, add `- IDEA.md: updated (<what changed in Business Logic>)` or `- IDEA.md: N/A — no user-facing change` (the same for `README.md`); only Business Logic changes count as "updated".
6. Re-read `COMMIT_MESS` against the diff; rewrite if anything is missing or wrong.
7. `gitcommit --dir {dir} all` — the only commit path; never bare `git commit` or `git push` (they bypass signing and the unified commit+push wrapper), never `-m`/`--message`. Call it as plain `gitcommit` with no path prefix and never read its script. `gitcommit --dir {dir} spec` commits only markdown spec files.

**Format:** `{emoji} Title (≤64 chars) {emoji}` + blank line + body + `- path: change` bullets. Emoji map: ✨ feat · 🐛 fix · 📝 docs · 🎨 style · ♻️ refactor · ⚡ perf · ✅ test · 🔧 chore · 🔒 security · 🗑️ remove · 🚀 deploy · 📦 deps. No bare `@` handles (they notify and link a GitHub user); no AI attribution trailers; never invent a role label such as "operator decision" for who made a change — state the fact plainly ("removed at the user's request") or leave the attribution out.

**Scope:** a commit's scope is the resolved unit of work, not "one fix" by default — decide the scope BEFORE fixing, in this order (first match wins): **(1)** user states or implies a single commit → everything for that request in one commit, overriding every rule below (never the gates); **(2)** ad hoc "fix X and anything else you find" → one commit for the whole request; **(3)** multi-file bug fixes → one commit per group of files actually coupled by dependency/root cause, split when files are independent; **(4)** findings-based work (audits, reviews, numbered fix-lists) → one commit per finding by default, batched only when genuinely inseparable; **(5)** feature work → one commit for the entire feature plus directly-related bugs, never split per part. Never commit a half-finished or inconsistent state. Unrelated bugs found mid-feature go to `TODO.AI.md`, except app-breaking bugs, which must be fixed immediately.

**Findings-based work:** before writing `COMMIT_MESS`, re-list every finding by its original number and confirm with a grep or diff that its fix is present in the working tree. A finding without a matching diff hunk is not fixed: do not list it as done, and either resolve it or say plainly that it is deferred.

**Host execution (NEVER):** the project's own binary or app never runs on the host machine, not even for `--help`, `--version` or any other flag, and neither do its build and test toolchains. Everything runs in a container or a VM: builds and tests in the toolchain image, a desktop binary in a container with a virtual display (for example Xvfb) or in an Incus VM, an Android app in the emulator. The only commands run on the host are orchestration (`make`, `docker`, `incus`, `git`). A person installing the finished product on their own machine is the product's own install path, never AI or development work.

**GUI verification needs no desktop on the development machine, and is never left open for lack of one.** Native window behavior (start, layout, resize, input, theme) is verified in a container (or an Incus VM) on a virtual display, on both backends:

- **X11:** `Xvfb`; resize with `xdotool windowsize`, read the result with `xdotool getwindowgeometry`, capture with ImageMagick `import -window root`.
- **Wayland:** `sway` with `WLR_BACKENDS=headless`, `WLR_RENDERER=pixman` and `WLR_LIBINPUT_NO_DEVICES=1`; resize with `swaymsg resize set`, read the result from `swaymsg -t get_tree`, capture with `grim`. The packaged `sway` binary carries a file capability, so this container runs with `--cap-add SYS_NICE`.
- **Rendering** is software (Mesa: `libgl1-mesa-dri`, `mesa-vulkan-drivers`). The toolchain image carries these tools; one it lacks is installed in the disposable test container.

Assert the window geometry after each resize and look at the screenshots. Real GPU drivers and the macOS and Windows window systems are outside this: the report says so, and no task stays open for them.

**Host files are never written, replaced or deleted (NON-NEGOTIABLE).** No AI action, script, test or build step creates, overwrites, moves or deletes a file under a system path: `/usr`, `/bin`, `/sbin`, `/lib`, `/lib64`, `/etc`, `/var`, `/opt` or `/boot` (on current systems `/bin`, `/sbin` and `/lib` are symlinks into `/usr`, so a write to `/bin/x` replaces `/usr/bin/x`). Outside the project directory and the project temp tree (`${TMPDIR:-$HOME/.local/tmp}/{project_org}/{internal_name}/`) nothing is written unless the task names that path; the product's own install on a person's machine is its install path, never AI or development work. A test that needs a fake command (`uname`, `curl`, `git`, a mock server) writes it ONLY into a directory it created with `mktemp -d` under the project temp tree, puts that directory first on `PATH` for the child process alone, and removes it on exit. Every such script starts with `set -u` and checks the directory before its first write: it is non-empty, it is an existing directory, and its resolved path (`realpath`) lies under the project temp tree, never `/`, `/usr`, `/bin` or `/etc`; a failed check aborts before any write. A system file reported as modified (`rpm -V`, `dpkg -V`) is reported to the user at once and never repaired silently.

**Definition of done:** a unit of work is done only when it is committed and pushed, never when files are merely edited. In a project directory with no Git metadata (no `.git`), nothing can be committed or pushed: the work is done when the same review, gates and `TODO.AI.md` update pass, and the report says nothing was committed because the directory is not a Git checkout. No git command, `git init` included, is run there. The main instance (an instance started as an agent included) reviews the full diff, runs all project-defined local test and lint/quality gates for every unit of work before any commit, regardless of task type or files changed (CI filters and `[skip ci]` only affect provider workflows and never waive local gates), makes `TODO.AI.md` true, writes and re-reads `COMMIT_MESS`, runs `gitcommit` after the branch gate passes, and checks that the push succeeded and, if CI ran, that it is green (a filtered or skipped workflow never replaces the local gates). A subagent's report is a hand-back: the main instance runs these steps right after it, without waiting for the user. It stops earlier ONLY for a failed branch gate, a gate or hook it cannot fix (reported with the check, its output and what was tried; a hook block is never bypassed automatically), a decision only the user can make (one specific question), an explicit wait or approval rule, or a destructive action needing confirmation, and it names the reason. It never ends at "edits finished" or with a message telling the user to commit.

**Definition of done:** A project built from this template is incomplete until every applicable requirement in this AI.md is implemented, every specified test and validation gate passes, and every applicable final checklist item is complete. A failed test or gate blocks commit. Never delete, skip, weaken, or bypass a test or gate just to make it pass; fix the implementation or a demonstrated defect in the test/spec while preserving the intended coverage. Commit only after all required checks and checklist items pass.

**Who commits:** only the main session runs `gitcommit` or writes `COMMIT_MESS`. Agents and subagents never commit or push, never write `COMMIT_MESS`, and never run `make`, tests, lint or any gate — they edit their scoped files and report back; the main session reviews the full diff, runs the gates once and commits.

**Push behavior:** push is immediate and irreversible, and `gitcommit` creates the remote repository when it does not exist yet. To skip pushing, `touch .no_push` (confirm with the user first). If the push fails offline, run `gitcommit --dir {dir} push` later — do not recreate `COMMIT_MESS`.

**Hook blocks and overrides:** a hook that blocks a commit (test/lint gate, doc-sync, `COMMIT_MESS` coverage) is reported to the user and never bypassed automatically. The `TEST_LINT_GATE_OVERRIDE=1` and `DOC_SYNC_GATE_OVERRIDE=1` prefixes exist only for a user who explicitly directs the bypass after confirming the underlying check passed.

**`TODO.AI.md` completion:** a committed TODO file must be true at the moment of the commit. (1) Implement the task; (2) delete its item from `TODO.AI.md` in that same change, before `COMMIT_MESS` is written, so the commit never leaves finished work listed; (3) run `gitcommit`, and if it fails put the item back and fix the cause (an item never disappears while its work is uncommitted or failing); (4) a partly done item is rewritten to the remaining work, never left unchanged; (5) before every commit re-read `TODO.AI.md`, `TODO.md` and `PLAN.AI.md` and confirm nothing this commit completes is still open and nothing is listed done that is not implemented; (6) the commit that deletes the LAST item is titled for the work it completes like any other commit, never `all todo items have been completed` or any other status line; the title is `{emoji} {Verb} {specific subject} {emoji}` (at most 64 characters) that a reader of `git log --oneline` understands without the TODO file, and each body bullet is a specific `- path: change` line, never `Task 1 completed`. The human-owned `TODO.md` is never emptied or truncated by AI — only individual items are marked done in place.

---

# PART 2: BLOOD APPLICATION MODEL

## Product Model

This specification targets a **single-executable Blood application** that may expose:
- a native GUI
- a terminal UI (TUI)
- a plain CLI
- an **RFC protocol server (daemon)** — conditional; only when IDEA.md declares it (PART 14)
- a **local client/server (IPC) split** — conditional; only when IDEA.md declares it (see "Local Client/Server (IPC) Mode" below)

The application may make outbound network calls to consume remote services it depends on (APIs, databases, object stores, update endpoints, etc.).

**Network listening sockets (TCP/UDP) are allowed only in daemon mode** — a project that accepts inbound network connections MUST satisfy PART 14; otherwise the application opens no network listening sockets. Unix domain sockets and named pipes are local IPC, not network listening — they are governed by "Local Client/Server (IPC) Mode" below, not by PART 14.

**Distribution model:** one Blood executable per supported target. Every asset is embedded in it ("Runtime Assets"); a declared GUI also uses the OS graphics libraries on Windows and macOS.

## Instance Models

Every application is one of the models below. IDEA.md `## Business logic` states which; when it says nothing, each launch is an independent process.

| Model | Example apps | A second launch |
|-------|--------------|-----------------|
| **Single instance** | media player, mail client, password manager, chat client, sync or tray utility | hands its files, URLs or an "activate" request to the running one and exits `0` |
| **Many independent instances** (default) | terminal emulator, text editor, calculator, image viewer | runs as a process of its own |
| **Many instances, one server each** | terminal multiplexer (named servers), browser (one per profile: many windows each, profiles side by side) | joins the named server or profile, and starts it when it is not running |

- **Single instance:** the first process of a user listens on `$XDG_RUNTIME_DIR/{project_name}/{project_name}.sock` (the socket placement, permission and peer-check rules of "Local Client/Server (IPC) Mode" below; a per-user named pipe on Windows). A later launch that connects sends its request and exits; a socket nothing answers is stale, so it is removed and the new process takes over. This alone is not a client/server split. `--help`, `--version` and shell completions never look for a running instance.
- **Many independent instances:** nothing limits the count. The instances share the config and state directories, so every write there is atomic (temp file + rename) and a read-modify-write holds a file lock.
- **Many instances, one server each:** this is "Local Client/Server (IPC) Mode" below, with its main socket and named servers. State that belongs to one server or profile lives in its own directory.

## Local Client/Server (IPC) Mode

Some applications split into a thin client and a long-lived local server the way tmux, `nvim --listen`, and atuin's daemon do. This is allowed for any surface when IDEA.md `## Business logic` declares the client/server architecture — it does NOT trigger PART 14, which governs network protocol daemons only.

**Socket placement & permissions:**
- All sockets live in `$XDG_RUNTIME_DIR/{project_name}/` (fallback: the per-user state dir, PART 4 → "Path Rule"); directory mode `0700`, sockets `0600` — never world-accessible, never in shared `/tmp` paths
- Private wire protocols are allowed on IPC sockets — PART 14's "never invent wire protocols" rule applies to network sockets only
- No TCP listener by default, not even loopback — a TCP listener changes the trust boundary and requires its own explicit IDEA.md declaration

**Main socket + named servers:**
- The first server started is the **main server** and owns the **main socket**: `$XDG_RUNTIME_DIR/{project_name}/{project_name}.sock`
- The user may start additional **named servers**; each gets its own socket: `$XDG_RUNTIME_DIR/{project_name}/{server_name}.sock` (server names validated against `[a-z0-9._-]+`; no path separators, never colliding with the main socket name)
- **The main server is aware of all servers** — it keeps a registry of every named server; named servers announce themselves to the main socket on startup and deregister on clean shutdown
- Clients enumerate all running servers through the main socket (e.g. a `{project_name} servers` / `list-servers` command)
- **Registry self-heal:** on main-server start and on every listing, the registry reconciles against a scan of the socket directory — each socket is connect-tested, and dead/stale entries are dropped from the registry and their socket files unlinked
- A missing main server never blocks a named server from starting — the named server retries registration in the background and is picked up by the main server's next reconcile scan

**Advanced capabilities (optional — each one used only when IDEA.md `## Business logic` declares it):**
- **Session state awareness** — the server may track live per-session/per-client state: working directory, foreground command, environment snapshot, window/pane layout, whatever the product needs; clients query it over the IPC socket
- **Save/restore** — full server state (sessions, layout, per-session working directory, running-command metadata) serializes to the per-user state dir (PART 4 → "Path Rule") as `0600` files, written atomically (temp file + rename); an explicit `save` / `restore` command pair
- **Continuous persistence (continuum-style)** — periodic autosave on a configurable interval plus save on clean shutdown, and restore-on-start reattaches the previous state; autosave runs in the background and never blocks the serving path
- **Restore never re-executes commands by default** — a default restore recreates sessions, layout, and working directories only; re-launching previously running programs happens only when the user has explicitly enabled it (per program or per profile), mirroring tmux-resurrect's opt-in model
- **Privacy:** tracked state (working directories, command lines, environment) is sensitive data — stored only in per-user `0600` files, never logged at default verbosity, never transmitted off-machine, and excluded from any diagnostics output unless the user explicitly opts in

**Trust boundary:** the IPC surface trusts same-UID local processes only — access control is the `0700`/`0600` filesystem permissions above; peer-credential checks (`SO_PEERCRED` on Linux, `getpeereid` on BSD/macOS) are the defense-in-depth verification. IDEA.md's **Trust boundaries & abuse cases** block MUST name this boundary (abuse case: another local user or process attempting to reach a socket → refused by permissions and peer check).

## Architectural Rule

Use **one shared core application layer** and thin presentation adapters:

```text
src/
├── main.blood                 # auto-detects GUI/TUI/CLI mode unless explicitly overridden
├── assets/                    # source assets; embedded at build time ("Embedded Assets")
├── app/                    # shared domain/application logic
├── config/                 # configuration loading + defaults
├── platform/               # OS/platform integration
├── ui/
│   ├── gui/                # optional native GUI
│   ├── tui/                # optional terminal UI
│   └── cli/                # optional plain CLI commands/output
├── state/                  # app state and persistence adapters
├── vendor/                 # OPTIONAL: vendored or patched packages ([patch.packages-io] path), never a root vendor/
└── support/                # logging, errors, utilities
```

(See PART 5 → "Project Layout" for the full repository tree, including `docker/`, `assets/`, `packaging/`, `Makefile`, `scripts/`, `xtask/`, etc.)

**Rules:**
- Core behavior MUST live in shared modules, not be duplicated across GUI/TUI/CLI
- UI layers are adapters over the same business rules
- Optional `src/bin/*.blood` utilities are allowed only for real auxiliary tools, not as a substitute for clean architecture

## Binary Model

The product is built from Blood package entries in `package.blood`. Use one
primary entry for the application's declared GUI/TUI/CLI surfaces. If IDEA.md
declares GUI, that application program provides GUI, TUI and CLI together. A
separate `{project_name}-agent` entry is optional and exists only when IDEA.md
declares an agent; it is not a separate CLI entry.

A release artifact is one executable for one declared Blood target. Static
linkage is a target-specific capability, not a global
assumption; assets are embedded on every target. Verify each artifact and
document any runtime libraries that its target needs.

## GUI/TUI/CLI Capability Rule

- When IDEA.md declares GUI, the application provides all three GUI, TUI and CLI surfaces through the same application program
- Without GUI, IDEA.md declares which of TUI and CLI the primary application entry provides
- If GUI exists, it is the preferred interactive experience on capable local desktops
- If TUI exists, it is the preferred interactive fallback for capable terminals
- CLI is the universal fallback and the default for automation/non-interactive use
- IDEA.md MUST declare which surfaces are actually in scope

## Submit Actions (GUI / TUI)

**Every control that submits (a button, menu item or key binding that saves, sends, signs in or starts work) runs once and shows it is working.**

- From the first activation until the work finishes, the control is disabled and a repeat click, key press or Enter does nothing; the handler also ignores a repeat while the first is in flight, so a double activation never runs the action twice
- While working, the control shows it: a spinner or progress indicator, or its label switching to the loading text (Saving..., Sending...), with the width unchanged; long work also reports progress in the status area
- After success the result is shown; after an error the control is enabled again for a retry and the error says what failed
- In the TUI the same rule applies to the focused action: it shows a busy marker and ignores repeat key presses until the work finishes

## UI/UX When a Detail Is Not Defined

**This specification defines the application's UI rules; no project spells out every screen. When a UI detail is not defined, do not ask and do not invent a new style: find the closest thing this specification already defines, follow it as the example, and stay consistent with the application's own existing screens.** Asking covers behavior and data (what a feature does, what it shows, who may use it); how a screen looks and behaves is decided from this table.

| When you need… | Model it on |
|---|---|
| Which surface (GUI, TUI or CLI) | "GUI/TUI/CLI Capability Rule" |
| A button or action that does work | "Submit Actions (GUI / TUI)" |
| Text output, numbers, dates, sizes | "Output Rules", "Human-Readable Values (User-Facing Output)", "NO_COLOR Support" |
| Colors and theming | "Theme System (GUI / TUI / CLI)", "Color Palette (TUI/CLI)" |
| A visual element or widget | "Reuse Before Creating" |

**When nothing similar exists,** decide in this order: (1) the project's own existing screens and components, (2) the closest pattern in the table above, (3) the platform's interface guidelines (the GNOME Human Interface Guidelines on Linux, Apple's Human Interface Guidelines on macOS, Microsoft's Windows app design guidance on Windows) and, for the TUI, the conventions of well-made terminal tools, (4) the user's main task first and most prominent, content before chrome, no decorative block, (5) every state handled (loading, empty, error, success). Accessibility (keyboard operation, readable contrast, the CLI as the screen-reader path), NO_COLOR and the theme tokens are never traded away.

**Ask only product questions** (what a feature does, which data it shows, who may use it). Never ask about spacing, placement, wording style or which component to use: decide, and turn a new pattern that will repeat into a reusable component.

---

# PART 3: RUNTIME MODE SELECTION

## Selection Priority

**Automatic runtime selection priority is:**
1. **GUI**
2. **TUI**
3. **CLI**

**Override priority is:**
1. explicit CLI flag / subcommand (`--ui gui|tui|cli`, `gui`, `tui`, `cli`, etc.)
2. config file value
3. environment override
4. automatic detection using the priority above

## Smart Detect Rules

### GUI

Choose GUI when **all** are true:
- GUI support is compiled and enabled for the project
- the process is **not** running in SSH/MOSH/remote-shell style contexts
- a desktop/session display stack is available
- the invocation is interactive enough for windowed UX
- `TERM` is not `dumb`: a dumb terminal gets no automatic GUI (an explicit GUI request still forces it)

**Treat these as remote-shell / non-local GUI blockers:**
- `SSH_CONNECTION`, `SSH_CLIENT`, `SSH_TTY`
- `MOSH_IP`, `MOSH_KEY`
- explicit headless environment from config or flag

**Treat these as positive GUI/display signals (platform-appropriate):**
- `WAYLAND_DISPLAY` — Wayland session (MUST be supported by the app on Linux and BSD once Blood supports a static GUI there: "Built-in GUI")
- `DISPLAY` — X11 / XWayland session (MUST be supported by the app on Linux and BSD once Blood supports a static GUI there: "Built-in GUI")
- a local Windows desktop session
- a local macOS Aqua/session launch

**Backend selection on Linux/BSD when both signals are present:**
- Prefer Wayland when `WAYLAND_DISPLAY` is set; if connecting to that Wayland socket fails at runtime, fall back to X11 instead of erroring out
- Fall back to X11 (`DISPLAY`) when `WAYLAND_DISPLAY` is unset
- Both backends MUST be exercised in tests (PART 0 → "X11 AND Wayland Are Both Required")

### TUI

Choose TUI when GUI is not selected and **all** are true:
- TUI support is implemented
- stdin and stdout are TTYs
- `TERM` is not `dumb`
- output is interactive (not piped for machine consumption)
- the environment is not clearly no-format/no-interaction

**Avoid TUI when any of these are true:**
- `TERM=dumb`
- stdout or stdin is not a TTY
- `CI=true` or similar automation context
- a non-empty `NO_COLOR` or another plain-output requirement **when the TUI depends on color/alternate-screen/cursor control**
- explicit `--plain`, `--json`, `--quiet`, or script-oriented modes

### CLI

Choose CLI when:
- GUI and TUI are unavailable or inappropriate
- the app is running non-interactively
- output is piped/redirected
- machine-readable output is requested
- automation or plain-text mode is requested

CLI is the **required** fallback and the default for non-interactive work.

## Reference Detection Logic

```blood
@derive(Copy)
pub enum UiMode { Gui, Tui, Cli }

// forced is the mode the --ui flag or a configuration key asked for
@derive(Copy)
pub struct Capabilities {
    forced: Option<UiMode>,
    gui_supported: bool,
    tui_supported: bool,
    tui_requires_formatting: bool,
    local_windows_session: bool,
    local_macos_session: bool,
    interactive_launch: bool,
    stdin_tty: bool,
    stdout_tty: bool,
    machine_output_requested: bool,
}

fn env_value(name: str) -> str needs { std.sys.Env } {
    std.sys.Env.var(name) ?? ""
}

pub fn detect_ui_mode(caps: Capabilities) -> UiMode needs { std.sys.Env } {
    if caps.forced is .Some(forced) { return forced }

    let remote_shell = ["SSH_CONNECTION", "SSH_CLIENT", "SSH_TTY", "MOSH_IP", "MOSH_KEY"]
    let remote = false
    for name in remote_shell {
        if std.sys.Env.var(name).is_some() { remote = true }
    }

    let display_available = std.sys.Env.var("WAYLAND_DISPLAY").is_some()
        || std.sys.Env.var("DISPLAY").is_some()
        || caps.local_windows_session
        || caps.local_macos_session
    let dumb = env_value("TERM") == "dumb"

    if caps.gui_supported && !dumb && !remote && display_available && caps.interactive_launch {
        return .Gui
    }

    let plain_or_noninteractive = !caps.stdin_tty
        || !caps.stdout_tty
        || dumb
        || truthy(env_value("CI"))
        || (!env_value("NO_COLOR").is_empty() && caps.tui_requires_formatting)
        || caps.machine_output_requested

    if caps.tui_supported && !plain_or_noninteractive { return .Tui }

    .Cli
}

// truthy is the project's boolean helper ("Boolean Handling")
```

## Behavior Rules by Mode

| Mode | Primary UX | Good For | Avoid |
|------|------------|----------|-------|
| GUI | native windows/dialogs/desktop integration | local desktop use | headless/SSH automation |
| TUI | structured terminal app | interactive terminal workflows | `TERM=dumb`, plain-output contexts |
| CLI | plain commands/text/json | automation, scripts, CI, pipes | none |

## Shell Completions (Built-in)

**Every binary with a CLI surface MUST support shell completions, built into the binary with no separate files.** A project whose IDEA.md declares no CLI surface (GUI only) is exempt. The flag is handled before runtime mode selection: it never opens a window or a terminal UI, prints to stdout and exits `0`.

| Flag | Description |
|------|-------------|
| `--shell completions [SHELL]` | Print the completion script to stdout |
| `--shell init [SHELL]` | Print the eval-ready command for the shell's rc file |

`[SHELL]` is optional: both commands auto-detect it from the `$SHELL` path (`/bin/bash` gives `bash`).

| Shell | Completion | Init |
|-------|------------|------|
| `bash`, `zsh` | Full | `source <(...)` |
| `fish` | Full | `... \| source` |
| `powershell`, `pwsh` | Full | `Invoke-Expression` |
| `sh`, `dash`, `ksh` | None (usage error, exit 2) | Safe no-op: prints one comment line, so `eval` does nothing |

**Completion behavior (every generated script MUST):**
- **Any position, any order.** Completion works at any cursor position and for command and flags in any order: `{project_name} {command} {flag} <tab>` and `{project_name} {flag} <tab> {command}` complete alike. The script reads the whole line typed so far, never only the previous word.
- **Flag values.** After a flag that takes a value, `<tab>` offers that flag's values: `--shell` offers `completions` and `init`, `--ui` offers `gui`, `tui` and `cli`, `--format` offers `table`, `json` and `plain`, `--color` offers `auto` and the on/off forms. A flag whose value is a path offers files or directories.
- **Scoped to the command.** Once a command or subcommand is on the line, `<tab>` offers its own flags and values; the global flags stay available at every position.
- **No repeats.** A flag already on the line is not offered again, unless the flag is repeatable.
- **Dynamic values come from the binary.** Values that depend on state are asked of the binary at completion time and are never hardcoded in the script.
- **One definition.** The commands, flags and values the scripts offer are generated from the same definitions as `--help`, so help and completion cannot drift.
- **Same behavior in every supported shell** (`bash`, `zsh`, `fish`, `powershell`, `pwsh`). A test per supported shell drives both orders above and fails when a command, flag or value is missing from the offer.

```bash
# Install for the current shell (auto-detect), or name the shell
eval "$({project_name} --shell init)"
{project_name} --shell completions bash > ~/.local/share/bash-completion/completions/{project_name}
```

---

# PART 4: PRIVILEGE ESCALATION & SYSTEM INTEGRATION

## Core Rule

Privilege escalation support is allowed, but it is **optional** and must be used **only when the user explicitly requests it**.

## NEVER Do

- Never auto-run `sudo`, `pkexec`, UAC elevation, or similar escalation just because a path is protected
- Never silently switch from user-scope install to system-scope install
- Never require elevation for normal app launch, per-user config, or per-user updates
- Never block core app usage behind root/admin requirements unless IDEA.md explicitly defines a genuinely privileged tool

## Allowed Uses (Explicit Request Only)

- system-wide install into protected directories
- system-wide uninstall or cleanup
- privileged file associations / shell integration / desktop registration when explicitly requested
- service registration only if the project truly implements a background service and IDEA.md says so

## Default Scope Rule

Default to **user scope**:
- user config
- user data
- user cache
- per-user desktop integration
- user-local updates/installations

## Path Rule

Prefer platform-standard user directories:

**On-disk paths use the stable pair `{internal_org}` and `{internal_name}` only — never the mutable `{project_org}` / `{project_name}`. This is the rule that protects user data across project/org renames.**

| Purpose | Linux / BSD | macOS | Windows |
|---------|-------------|-------|---------|
| Config | `~/.config/{internal_org}/{internal_name}/` | `~/Library/Application Support/{internal_org}/{internal_name}/config/` | `%AppData%\\{internal_org}\\{internal_name}\\config\\` |
| Data | `~/.local/share/{internal_org}/{internal_name}/` | `~/Library/Application Support/{internal_org}/{internal_name}/data/` | `%LocalAppData%\\{internal_org}\\{internal_name}\\data\\` |
| Cache | `~/.cache/{internal_org}/{internal_name}/` | `~/Library/Caches/{internal_org}/{internal_name}/` | `%LocalAppData%\\{internal_org}\\{internal_name}\\cache\\` |
| Logs | `~/.local/state/{internal_org}/{internal_name}/logs/` | `~/Library/Logs/{internal_org}/{internal_name}/` | `%LocalAppData%\\{internal_org}\\{internal_name}\\logs\\` |

**Creating and checking these paths:** "Path Checks" below.

**Local database:** an application that keeps a database uses SQLite, with every database file in `{data_dir}/db/` (the Data directory above, plus `db/`; directory `0700`, files `0600`). It needs no database server.

**Rule:** Both `{internal_name}` and `{internal_org}` anchor on-disk identifiers and stable OS-registered names (Bundle IDs, package IDs, dbus names, keychain entries, updater channels). A rename of `{project_name}` or `{project_org}` MUST NOT silently move user data or change those identifiers.

### Path Checks

**Check the type, not just the name. This is the one place for the rules about what a path must be before it is used; other rules point here.**

| Expected | Test |
|----------|------|
| Directory, or a link to one | `test -d` |
| Regular file, or a link to one | `test -f` |
| Program to run | `test -f` and `test -x` |
| Socket, named pipe | `test -S`, `test -p` |
| Anything | `test -e` |
| Nothing | `! -e` and `! -L`: a broken link fails `-e` but still occupies the name |

In code: a metadata lookup that follows links, reporting directory, regular file or file type; for "nothing", a lookup that does not follow links and reports not-found.

- **Missing:** a directory or file that may be created is created, with its parent directories; anything required that cannot be created is an error naming the path
- **Wrong type:** an error that names the path, what was expected and what was found. It is never deleted, renamed or replaced to make it fit, with the one exception of "A file where a directory belongs"
- **Not expected:** where nothing should be there, something there is an error or is left alone, never overwritten
- **A check that fails for another reason** (permission denied, I/O error) is an error, not "missing"
- **Links** count as what they point to, except where another rule of this document says a link is not followed or not accepted; a link is never replaced by a real file or directory
- **Where another user or process could swap the path,** check what was actually opened (the handle), not only the name
- **The app's own directories** (config, data, cache, log): anything missing below them is created by whatever needs it; the app never fails merely because one is missing, and being unable to create one on a writable filesystem is a bug in the app

**A file where a directory belongs.** It is deleted and the directory created, and only when every one of these is true:

- the path is, or is inside, the app's own directory tree (`.../{internal_org}/{internal_name}` and everything below it, or `/config/{project_name}` and `/data/{project_name}` in a container). Where it is does the deciding, not how it was named: a flag, variable or setting that points elsewhere never makes a file there deletable
- what is there is a regular file: not a link, not a socket, pipe or device
- the deletion is logged as a warning naming the path

In doubt, do not delete: report the wrong type. The reverse never applies: a directory where a file is expected is never deleted.

| Found where a directory is expected | Action |
|-------------------------------------|--------|
| `{config_dir}` at its default, `.../{internal_org}/{internal_name}`, is a regular file | Delete it, create the directory, log it |
| `{config_dir}` set to `/etc/aliases`, or to any path outside that tree, and a file is there | **Do not delete.** Error naming the path |
| A link, at the app's own path, that points to a file | **Do not delete.** The link was made on purpose: error |

---

# PART 5: BLOOD TOOLCHAIN, BUILD, AND PACKAGING

## Toolchain Rules

Blood projects use the latest Blood release, the one `casjaysdev/blood:latest` ships; no version is pinned ("Blood Platform Status").

## Required Commands

Run these commands inside the build image:

| Command | Purpose |
|---|---|
| `blood check` | Validate source and package boundaries |
| `blood lint` | Lint Blood source |
| `blood lint --fix --dry-run` | Preview supported automatic fixes |
| `blood test` | Run Blood tests, including `*_tests.blood` batches |
| `blood build <entry> --dev -o <path>` | Build a development executable |
| `blood build <entry> --release -o <path>` | Build an optimized executable |
| `blood build <entry> --target <target> -o <path>` | Build a documented Blood target |
| `blood run <entry>` | Run a package entry through Blood |

## Platform Support

Blood is pre-alpha and its platform list changes. The tables below were researched 2026-12-31; read the latest upstream release and target guide before relying on them.

### Runtime platforms

| Platform | State | Needs |
|---|---|---|
| Linux x86-64 | Supported | An `x86-64-v3` CPU (AVX2: Intel Haswell, AMD Zen or newer) unless built with `BLOOD_CPU=generic`; glibc builds also need the glibc version the release documents, static musl builds need none |
| Linux arm64 | Supported | An `armv8.2-a` CPU (AWS Graviton2, Raspberry Pi 5 or newer) unless built with `BLOOD_CPU=generic` |
| macOS arm64 (Apple silicon) | Supported | macOS 15 or newer |
| Windows 10/11 x86-64 | Experimental | An AVX2 CPU unless built with `BLOOD_CPU=generic` |

### Build targets

| Blood target | Asset suffix | Template status |
|---|---|---|
| `x86_64-unknown-linux-musl` | `linux-amd64` | Required release target (static) |
| `aarch64-unknown-linux-musl` | `linux-arm64` | Required release target (static) |
| `linux-x64`, `linux-arm64` (glibc) | — | Not released; the static musl builds are |
| `macos-arm64` | `darwin-arm64` | Optional release target |
| `macos-x64` | `darwin-amd64` | Optional, cross-compile only |
| `windows-x64` | `windows-amd64.exe` | Optional, experimental |
| `windows-arm64` | `windows-arm64.exe` | Optional, experimental, cross-compile only |
| WebAssembly, Android, iOS and other Apple app targets | — | Only when the product `IDEA.md` requires them; several emit libraries only |

A project that must run on older x86-64 or arm64 CPUs says so in `IDEA.md` and builds with `BLOOD_CPU=generic`; a cross-architecture build takes only `generic` from that variable.

**Platforms not supported yet:** FreeBSD, NetBSD and OpenBSD (no Blood target when researched, 2026-12). This is not an error, a defect or a gap to report: a Blood project does not offer them yet, wherever this specification names them (paths, service managers, account commands, detection, release assets), and supports each one as Blood adds it ("Blood Capability Research").

Projects list the exact release targets they support in README and CI.

## Dependencies and Security

Use `package.blood`, `workspace.blood`, and `package.lock`; use `blood pkg add`,
`blood pkg lock`, and `blood pkg update` for package changes. Prefer verified
first-party packages such as `http`, `http.tls`, `tls`, `sql`, `sql.sqlite`,
`bsqlite`, `pg`, `redis`, `jwt`, `ui`, `tui`, and `terminal`.

Releases use `tls.awslc` and `crypto.awslc`; unaudited packages are for tests only ("Blood Package Stack"). Blood's
package lock is not a license or vulnerability scanner. Review actual package
licenses and sources manually, and do not name Rust crates or Cargo tooling.

## Output and Cache

Build outputs stay in the project-scoped temporary directory. Use explicit
`-o` paths. Set `BLOOD_PKG_CACHE` to keep downloaded packages outside the
checkout when an isolated cache is needed. Never mount over the compiler or
standard library in the image.

## Build Rules

- Release builds use `blood build --release --target {triple} -o {path}`; Linux release builds use the musl targets and are static
- The default artifact is a single self-contained binary per target; it embeds the declared TUI/CLI surfaces and, where the application has one, the server. When IDEA.md declares a GUI, it is compiled into that binary
- Every runtime asset is inside the binary through the generated module `src/gen/assets.blood` (see "Embedded Assets"); build metadata is in `src/gen/build_info.blood` (see "Embedded Build Info")
- A static-binary self-check runs as part of CI (`ldd` on Linux artifacts shows "not a dynamic executable" or "statically linked")
- Project layout is defined in the project structure PART

## Naming Rules

| Item | Rule | Example |
|------|------|---------|
| Files | lowercase `snake_case` | `config_loader.blood`, `platform.blood` |
| Test files | `*_tests.blood` | `config_tests.blood` |
| Types | `PascalCase` | `AppConfig`, `UiMode` |
| Functions | `snake_case` | `detect_ui_mode` |
| Constants | `SCREAMING_SNAKE_CASE` | `DEFAULT_THEME` |
| Manifest | `package.blood` or `workspace.blood`, locked in `package.lock` | |

### Local caches and outputs

Use the stable project root `${TMPDIR:-$HOME/.local/tmp}/{project_org}/{internal_name}/`; do not add a random suffix to the root. The Makefile keeps packages in `$PROJECT_TMP_DIR/blood/pkgs` (`BLOOD_PKG_CACHE`) and writes local binaries and release outputs to `$PROJECT_TMP_DIR/blood/bin/` and `$PROJECT_TMP_DIR/blood/release/`. Put disposable test data under `$PROJECT_TMP_DIR/runs/{run-id}/` and remove that run directory when the command ends. At least weekly, prune only run directories older than 7 days after confirming no process or container uses them. Never create per-run cache copies or generated output in the checkout.

## Project Layout

```text
package.blood               # manifest (entry, dependencies, toolchain)
package.lock
src/
├── main.blood              # entry point — auto-detects GUI/TUI/CLI mode
├── app/                    # shared domain/application logic
├── config/                 # configuration loading + defaults
├── platform/               # OS/platform integration
├── state/                  # app state and persistence adapters
├── support/                # logging, errors, utilities
├── gen/                    # generated, never committed
└── ui/
    ├── gui/                # optional native GUI
    ├── tui/                # optional terminal UI
    └── cli/                # optional plain CLI commands/output
assets/                     # BUILD-TIME ONLY: inputs of the asset generator
deps/                       # optional: committed, project-specific support files
docker/                     # REQUIRED: Dockerfile, docker-compose.yml, rootfs/usr/local/bin/entrypoint.sh, README.md
packaging/                  # installer/manifests/bundle metadata
Makefile                    # build targets: build, release, docker, test, clean, help
scripts/                    # gen.sh, sbom.sh and host-side Docker wrappers; no application logic
tests/                      # integration tests
```

The `assets/` directory holds source files (fonts, icons, themes, schemas, locales, default config). `scripts/gen.sh` puts them into the binary; the directory is **never** installed beside the binary on a user's machine.

## Built-in GUI

**Built-in GUI (REQUIRED).** When IDEA.md declares a GUI it is compiled into `{project_name}`: one binary per target, no separate GUI file, and the display auto-detect rule picks GUI, TUI or CLI at run time. On macOS and Windows the GUI uses `pkg/ui`. **A GUI in a static Linux or BSD binary is not supported yet:** `pkg/ui` compiles C sources there and links wgpu, FreeType and HarfBuzz (researched 2026-12-31; check the latest release). This is not an error or a gap to report: on Linux and BSD the auto-detect rule picks TUI or CLI, a forced GUI mode reports `gui_unavailable`, and the GUI is added there as Blood supports it ("Blood Capability Research").

- A project whose IDEA.md declares the GUI as its only surface ships the same single binary
- GUI packaging (MSI, DMG, AppImage, deb, rpm) wraps that binary
- A forced GUI mode with no display or no backend reports `gui_unavailable` and never degrades

## Release Artifacts

- The default primary binary follows the naming schema `{project_name}-{os}-{arch}{.ext}` (the asset suffix terms: `linux/darwin/windows`, `amd64/arm64`; `.exe` for windows) — one statically linked file, no platform-alias translations.
- When IDEA.md declares an agent, publish `{project_name}-agent-{os}-{arch}{.ext}` for each supported agent target; the default application binary remains `{project_name}-{os}-{arch}{.ext}` and does not gain a `-cli` suffix.
- Each release MUST publish `{project_name}-linux-amd64` and `{project_name}-linux-arm64`, plus the artifact of every other target IDEA.md declares (see "Platform Support")
- A static-linkage verification step checks every default artifact: `ldd` / `otool -L` / `dumpbin /dependents` output is captured and checked against the platform allowlist (kernel vDSO, Apple system frameworks, Windows system DLLs). A declared GUI adds only OS libraries on Windows and macOS and nothing on Linux; any other dynamic dependency fails the release.
- If an agent is declared, verify its artifact for every supported target, including its renamed-executable help/version output and its declared runtime dependencies.
- No companion files (no `.so`, `.dylib`, `.dll`, no asset bundles, no font directories) ship next to the binary
- Include aggregate `sha256.txt` and `sha512.txt` manifests covering every other published asset, uploaded as release assets alongside the binaries; neither manifest is included in either list, and both use the same pre-captured asset list
- Include release notes that describe actual changes
- Include an SBOM (always — written by `scripts/sbom.sh` from `package.lock`; see PART 10 → "Suggested CI Steps"). Include provenance/attestation via `actions/attest-build-provenance` when the release platform supports it; always set `provenance: false` on `docker/build-push-action` steps
- Packages (MSI, DMG, AppImage, deb, rpm, etc.) wrap the one binary, plus desktop integration metadata; package metadata lives in `packaging/`

## Docker Rule

Docker is **REQUIRED**. The project MUST ship a working Docker setup, and every toolchain command and every produced binary runs inside it (PART 0 → "No Host Toolchain or Binary Execution").

### Required Docker Assets

Place Docker assets under `docker/`:

```text
docker/
├── Dockerfile              # production runtime image for the default static artifact — two-stage (builder + minimal Alpine); tagged :latest
├── Dockerfile.dev          # devel image — same as release but binary runs in debug mode; tagged :devel   (project-specific)
├── rootfs/                 # build-time filesystem overlay copied into image at /   (project-specific)
│   └── usr/local/bin/entrypoint.sh   # prepares cache dirs; user creation and privilege drop happen in the binary; called by tini → entrypoint.sh → app
├── docker-compose.yml      # production compose — HUMAN USE ONLY
├── docker-compose.dev.yml  # development compose — runs `:devel` image in debug mode; HUMAN USE ONLY
├── docker-compose.test.yml # automated test compose — AI prefers the tests/ scripts over running this directly
└── README.md               # how to build the image, run tests, run GUI with display forwarding
```

`docker-compose.yml` always lives under `docker/` — never at the repo root. See `dockerfile_conventions.md` → "Docker Compose" for the canonical layout: `docker-compose.yml` and `docker-compose.dev.yml` are human-only, and AI's preferred interface for `docker-compose.test.yml` is the project's `tests/` scripts rather than a direct invocation.

### Toolchain Image

**All Blood projects use `casjaysdev/blood:latest` — never create `docker/Dockerfile.build` or `build-toolchain.yml` unless a verified extra tool is needed, and then `FROM casjaysdev/blood:latest`.** The Debian-based image holds the latest Blood release with Clang, plus `shellcheck`, `shfmt`, `make`, `git`, `jq`, `yq`, `actionlint` and `markdownlint`. A tool a rule of this specification needs and the image lacks is added in the image repository, never installed by a workflow step or on the host.

**No compiler pin.** No `package.blood`, `workspace.blood`, workflow, Makefile, Dockerfile or script names a Blood version ("Blood Platform Status").

CI workflows reference this image directly: `container: image: casjaysdev/blood:latest`.

### OCI Annotations (No LABEL Policy)

All image metadata is applied as **OCI annotations at build time** — never as `LABEL` blocks in any Dockerfile. Labels attach to per-platform image layers; multiarch manifest indexes do not inherit labels, so they appear missing on multiarch pulls. Annotations attach to the manifest index and are visible across all platforms.

- No `LABEL` blocks in `docker/Dockerfile` or `docker/Dockerfile.dev`
- GitHub Actions: use `docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302  # v6.2.0` with an `annotations:` input listing the required OCI keys
- `docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0` MUST set `annotations: ${{ steps.meta.outputs.annotations }}`, `labels: ""` to suppress label output, AND `provenance: false` to prevent a spurious `unknown/unknown` platform entry in the manifest list (use `actions/attest-build-provenance` for release binary attestation instead)

See `dockerfile_conventions.md` → "OCI Annotations" for the full required annotation set (`org.opencontainers.image.{title,description,url,source,documentation,vendor,authors,vcs-type,version,revision,created,licenses,...}`).

### Build-Time Metadata Args

`docker/Dockerfile` declares `ARG BUILD_EPOCH`, `VERSION`, `COMMIT_ID` and `OFFICIAL_SITE` in the builder stage and passes them to `scripts/gen.sh`, which writes them into the program ("Embedded Build Info"). `ARG BUILD_DATE` is declared only where it feeds `org.opencontainers.image.created`. The caller captures `BUILD_EPOCH` once, derives `BUILD_DATE` from it, and passes both, together with `PROJECT_ORG` and `PROJECT_NAME` (declared as `ARG` by the Dockerfile, "Portability Rule", and passed by every build: this command, `make docker` and the publishing workflows):

```bash
# Captured ONCE; BUILD_DATE is derived from it, never independently captured
BUILD_EPOCH="$(date -u +%s)"
BUILD_DATE="$(date -u -d "@${BUILD_EPOCH}" +%Y-%m-%dT%H:%M:%SZ)"
docker build -f docker/Dockerfile \
  --build-arg BUILD_EPOCH="$BUILD_EPOCH" \
  --build-arg BUILD_DATE="$BUILD_DATE" \
  --build-arg PROJECT_ORG="$PROJECT_ORG" \
  --build-arg PROJECT_NAME="$PROJECT_NAME" \
  ...
```

### Container Runtime Rules

Every production image MUST satisfy:

- **Startup chain `tini → entrypoint.sh → app`** — `ENTRYPOINT [ "tini", "-p", "SIGTERM", "--", "/usr/local/bin/entrypoint.sh" ]`. Never override `ENTRYPOINT` or `CMD` to bypass `tini` or the entrypoint shim. All startup customization goes in `docker/rootfs/usr/local/bin/entrypoint.sh`, which MUST end with `exec "$@"` to preserve PID 1 signal handling.
- **`STOPSIGNAL SIGTERM`** (or `SIGRTMIN+3` for s6-based images) for graceful shutdown
- **`HEALTHCHECK`** — every production image declares a `HEALTHCHECK` that exits non-zero when the binary is unhealthy
- **Privilege drop, not Dockerfile users** — containers start as root with NO `USER` directive and no user/group creation in the Dockerfile. The binary itself creates its dedicated user/group, creates its directories, sets permissions, then drops privileges once initialization completes. `entrypoint.sh` may export UID/GID env vars so the binary can match host ownership of mounted volumes. Running permanently as root (never dropping) is the exception and MUST be justified in `IDEA.md`.

### Mandatory `docker run` Naming Convention

Every `docker run` invocation in this project (CI, scripts, docs, examples) MUST use:

```bash
PROJECT_NAME="{project_name}"
PROJECT_IMAGE="casjaysdev/blood:latest"

docker run --rm \
  --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
  ...
```

`PROJECT_NAME` and `PROJECT_IMAGE` are shell variables set once (e.g., in the Makefile or the calling script) before any of the `docker run` examples below — `PROJECT_NAME` resolves to the project's `{project_name}` and `PROJECT_IMAGE` to the toolchain image selected under "Toolchain Image" above (normally `casjaysdev/blood:latest`).

- `--rm` — self-remove on exit (no orphaned containers, and the container's anonymous volumes go with it)
- `--no-healthcheck` — on toolchain and one-shot runs, so the image's service `HEALTHCHECK` never polls them
- `-it` — ONLY for an interactive run with a real TTY (log streaming, signal handling); batch, script and CI runs never use it, because `docker run -it` fails without a TTY
- `--name "${PROJECT_NAME}-XXXX"` — traceable name; `XXXX` is EXACTLY 8 lowercase hex characters produced by `head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8` (Makefile form: `$$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)`)


There is no opt-out. Unnamed or persistent build/test containers, and containers without memory and CPU caps, are a spec violation.

**Container discipline (keep usage low):**

- Steps that belong together run in ONE container (`sh -c "a && b && c"`), never a container per step (format, then lint, then one package's tests)
- The bounded routine test gate (`make test`) runs ONCE per finished change set and excludes load, stress and soak tests; `INCUS_TESTS=1` is read only by `tests/incus.sh` (it selects that script's Incus checks and never enables a soak); `make test` does not read it. A failure is fixed, then the full gate runs again
- At most ONE run for this project at a time: one toolchain or test container plus the sidecars it declares, started after it and removed before it ends; a second toolchain container, or one kept alive with `sleep infinity` to be entered later, is a violation; coordinate only within this repository. Independent repositories may run concurrently and must not wait on a host-wide make/container lock. Sub-agents and forks never start containers
- Every routine container run is bounded: the Makefile prefix wraps `docker run` in `timeout -k 30 $(DOCKER_TIMEOUT)`. Long performance, stress and soak checks are explicit, manually started runs with their own documented resource and time limits; they are excluded from `make test` and its container
- Any script that starts a container, sidecar, network or volume removes it in a `trap cleanup EXIT INT TERM` handler registered before the first one starts, so a failed or interrupted run leaves nothing behind
- A leftover container is found with `docker ps -a --filter "name=^${PROJECT_NAME}-"` and removed by its exact name with `docker rm -v` (the `-v` removes its anonymous volumes; a plain `docker rm` leaks them, and an image with a `VOLUME` line, such as the toolchain images, creates one per `docker run`), never by pattern and never with `prune`
- A test network is created as `${PROJECT_NAME}-XXXX` (8 lowercase hex characters, never a fixed name such as `${PROJECT_NAME}-test-net`) and removed by exact name in the trap, after its containers
- An image this project built (the last part of its repository name is the project name or starts with it and `-`, under any registry) is removed by exact `repository:tag` with `docker rmi` once the task no longer needs it, unless the user asked to keep it; a pulled base or service image is never removed
- Before reporting a task done, that listing is empty, and so are `docker network ls --filter "name=^${PROJECT_NAME}-"` and `docker volume ls --filter "name=^${PROJECT_NAME}-"`

### Portability Rule

Never hardcode a project-specific organization, project name, official site, or registry. Registry hosts may use the selected provider default from the platform mapping; registry paths always use dynamic organization and repository values. A custom registry host comes from a project variable, not a source literal:

| Context | Reference |
|---------|-----------|
| Dockerfile | `ARG PROJECT_ORG` / `ARG PROJECT_NAME` (passed via `--build-arg`) |
| GitHub Actions | `${{ github.repository_owner }}` / `${{ github.event.repository.name }}` / `${{ github.event.repository.html_url }}` |
| GitLab CI | `$CI_REGISTRY_IMAGE`, `$CI_PROJECT_NAMESPACE`, `$CI_PROJECT_NAME` |
| Gitea / Forgejo | provider-supplied equivalents to the GitHub variables |
| Jenkinsfile | `${env.JOB_NAME}`, `${env.GIT_URL}` (parse org/name) |
| Makefile | `PROJECT_ORG ?= $(shell git remote get-url origin \| ...)` |

This rule ensures every workflow, Dockerfile, and Makefile keeps working after a fork without editing values.

### Build-Time vs Runtime Linkage of Display Libraries

The default build is a static musl binary with no link-time dependency on any display library (`libX11`, `libwayland-client`, `libGL`, `libEGL`, `libVulkan`). On Windows and macOS a declared GUI uses the OS graphics libraries and nothing else. Use the Blood `ui` package for the GUI; read its current documentation for the targets and libraries it supports before declaring a GUI target. After every release build, `ldd` (and `otool -L` or `dumpbin /dependents` for macOS and Windows artifacts) confirms this.

### CI/CD Workflow Pattern

All Blood CI jobs run inside `casjaysdev/blood:latest`, and every tool is already in the image.

```yaml
jobs:
  build:
    runs-on: ubuntu-26.04
    container:
      image: casjaysdev/blood:latest
      options: "--user 0:0"
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      - run: sh scripts/gen.sh && blood pkg fetch
      - run: blood check && blood lint && blood test
      - run: blood build {internal_name}.main --release --target x86_64-unknown-linux-musl -o "$(mktemp -d)/{project_name}"
```

### X11 and Wayland Forwarding (Mandatory for GUI/Display Testing)

GUI verification uses a virtual display in the container and needs nothing from the host ("GUI verification"). The forwarding below is for a developer who does have a desktop and wants the window on it; those runs use the `gui` compose service (or equivalent `docker run` flags). Both X11 and Wayland forwarding MUST be supported; the spec does not pick one — the container detects what the host provides and forwards accordingly.

**X11 forwarding (host running Xorg or XWayland):**

```bash
# grant access to current user only; revoke when done
xhost +SI:localuser:$(id -un)

docker run --rm \
  --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
  -e DISPLAY="$DISPLAY" \
  -e XAUTHORITY=/tmp/.docker.xauth \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  -v "$XAUTHORITY":/tmp/.docker.xauth:ro \
  --device /dev/dri \
  -v "$PWD":/work -w /work \
  "$PROJECT_IMAGE" blood run {internal_name}.main -- --ui gui

# revoke after the session
xhost -SI:localuser:$(id -un)
```

**Wayland forwarding (host running a Wayland compositor):**

```bash
docker run --rm \
  --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
  -e WAYLAND_DISPLAY="$WAYLAND_DISPLAY" \
  -e XDG_RUNTIME_DIR=/tmp/xdg \
  -v "$XDG_RUNTIME_DIR/$WAYLAND_DISPLAY":"/tmp/xdg/$WAYLAND_DISPLAY" \
  --device /dev/dri \
  -v "$PWD":/work -w /work \
  "$PROJECT_IMAGE" blood run {internal_name}.main -- --ui gui
```

**Rules:**
- Both forwarding modes MUST be documented and working — pick one based on what the host session exposes
- `xhost +` (wide open) is forbidden; use scoped grants (`+SI:localuser:…`) and revoke after
- Do not run the container as root just to make sockets work; map UID/GID instead
- GPU access (`/dev/dri`) is allowed when the GUI stack benefits from it; keep it opt-in via a compose profile when not always needed
- Sound/MIDI/input device forwarding is allowed only when IDEA.md justifies it
- Audio (PulseAudio/PipeWire) forwarding follows the same scoped-socket pattern when needed

### Forbidden

- Running `blood` or any built binary on the host
- Treating Docker as a "CI-only" or "release-only" concern
- Recommending `go install` on the host to "just try it quickly"
- `--privileged`, `--net=host` outside of clearly justified, documented profiles
- `xhost +` without a scoped target

---

# PART 6: VERSION, SITE, AND BUILD METADATA

## `release.txt` (Local-Build Version, Optional)

- `release.txt` is a single-line version for local Makefile builds when present and non-empty
- It overrides the devel rule for local builds
- Use semantic versions unless the project intentionally uses another documented scheme
- Only the Makefile reads it, for local builds; CI/CD workflows derive VERSION from the pushed tag (a leading `v` or `V` stripped) and never read it
- If missing or empty, the Makefile uses the devel rule (short commit id; build time outside git)

## `site.txt` (Optional Official Site)

- Optional single-line URL file in project root
- Use it for the official site, homepage, docs root, support page, or update landing page
- Never guess it, never derive it from the project name, org, FQDN or a git remote, and never write an `example.com` or placeholder host into it or into `official_site`; unset means unset (no key, no file, empty `OFFICIAL_SITE`)
- If `site.txt` exists, it wins over `IDEA.md`, README, environment variables, and CI secrets
- If `site.txt` and `IDEA.md` disagree, `site.txt` wins; update IDEA.md to match or remove the stale variable

## Metadata Priority Rules

### Version
1. CI release: pushed tag with a leading `v` or `V` stripped (CI never reads `release.txt`)
2. Local builds: `VERSION` environment variable (user override only; AI never sets it)
3. `release.txt` (Makefile only, when present and non-empty)
4. explicit documented fallback (`devel`)

### Official Site
1. `site.txt` (when present)
2. `IDEA.md ## Project variables` (`official_site`)
3. explicit environment/CI override used only where documented
4. empty

## Embedded Build Info

Every binary MUST have these values:

| Constant | Example | Description |
|----------|---------|-------------|
| `VERSION` | `1.2.3` | Version resolved by "Version Priority" |
| `COMMIT_ID` | `a1b2c3d` | Git short commit hash, `N/A` outside git |
| `BUILD_DATE` | `2025-12-04T13:05:13Z` | RFC 3339 UTC, derived from `BUILD_EPOCH` |
| `BUILD_EPOCH` | `1765112713` | Unix build timestamp (seconds, UTC), the single captured time source; used by the updater's devel-channel check |
| `OFFICIAL_SITE` | user-supplied value, or empty | Public-site metadata, and the CLI and agent default server when it is a website URL ("OfficialSite usage") |
| `AppReset`, `AppResetCutoff`, `AppResetFloor` | from `SPEC.md` | The app reset settings of this specification |

**Blood code requirement:** no flag that injects values at build time was found (researched 2026-12; check again first, and use one when it exists), so `scripts/gen.sh` writes them as source. `scripts/gen.sh` is POSIX `sh`, runs inside the toolchain container before every `blood` command, reads `VERSION`, `COMMIT_ID`, `BUILD_EPOCH` and `OFFICIAL_SITE` from the environment, reads `SPEC.md` for the reset settings, and writes `src/gen/build_info.blood` (and `src/gen/assets.blood`, see "Embedded Assets"). It fails when a required input is missing, escapes every value it writes into a string, and writes a file only when its content changes. `src/gen/` is ignored by git.

```blood
pub const VERSION: str = "1.2.3";
pub const COMMIT_ID: str = "a1b2c3d";
pub const BUILD_DATE: str = "2025-12-04T13:05:13Z";
pub const BUILD_EPOCH: str = "1765112713";
pub const OFFICIAL_SITE: str = "";
```

Only the composition root reads `package::build_info` for startup metadata and passes it on as configuration.

**OfficialSite usage:** public-site metadata, and the DEFAULT server of the CLI client and the agent. Their server is resolved in the order of "Server Address Resolution" (`--server`, the server environment variable, `DOMAIN` with `PORT`, the config's `server.url`, the discovered cluster nodes, then the embedded `OFFICIAL_SITE`); every candidate must pass the `/api/autodiscover` check, and when none does an interactive CLI opens the setup wizard while noninteractive use and the agent stop with ONE error naming `--server`. A server found through the embedded `OFFICIAL_SITE` is used, never written to `cli.yml` by itself (the setup wizard may offer to save it). `--help` shows it as the default when it is set.

## Makefile

**Seven targets (`build`, `test`, `lint`, `release`, `docker`, `clean`, `help`). DO NOT ADD MORE.**

```makefile
# PROJECT_NAME and PROJECT_ORG: IDEA.md project variables first (the same source as {project_name}), then the git remote, then the directory path (NEVER hardcode)
PROJECT_NAME := $(shell sed -n 's/^project_name:[[:space:]]*//p' IDEA.md 2>/dev/null | head -n1 | tr -d '[:space:]')
ifeq ($(PROJECT_NAME),)
PROJECT_NAME := $(shell git remote get-url origin 2>/dev/null | sed -E 's|.*/([^/]+)$$|\1|; s|\.git$$||' || basename "$$(pwd)")
endif
PROJECT_ORG := $(shell sed -n 's/^project_org:[[:space:]]*//p' IDEA.md 2>/dev/null | head -n1 | tr -d '[:space:]')
ifeq ($(PROJECT_ORG),)
PROJECT_ORG := $(shell git remote get-url origin 2>/dev/null | sed -E 's|.*/([^/]+)/[^/]+(\.git)?$$|\1|' || basename "$$(dirname "$$(pwd)")")
endif

# INTERNAL_NAME: the frozen identity from IDEA.md (internal_name), PROJECT_NAME on first run (PART 0)
INTERNAL_NAME := $(shell sed -n 's/^internal_name:[[:space:]]*//p' IDEA.md 2>/dev/null | head -n1 | tr -d '[:space:]')
ifeq ($(INTERNAL_NAME),)
INTERNAL_NAME := $(PROJECT_NAME)
endif

# Local builds only: VERSION env (user override, AI never sets it) > non-empty release.txt > devel rule (short commit id, build time %Y%m%d%H%M outside git)
VERSION ?= $(shell v=; [ -r release.txt ] && v=$$(tr -d '[:space:]' < release.txt); if [ -n "$$v" ]; then echo "$$v"; else git rev-parse --short=7 HEAD 2>/dev/null || date -u +%Y%m%d%H%M; fi)
# Evaluated once, so every target of one run builds the same version
VERSION := $(VERSION)

# Unix build timestamp (seconds, UTC): the single captured time source; BUILD_DATE is derived from it
BUILD_EPOCH := $(shell date -u +%s)
# ISO 8601 / RFC 3339 UTC, for example "2025-12-04T13:05:13Z"
BUILD_DATE := $(shell date -u -d @$(BUILD_EPOCH) +"%Y-%m-%dT%H:%M:%SZ")
COMMIT_ID := $(shell git rev-parse --short=7 HEAD 2>/dev/null || echo "N/A")

# Official site URL (OPTIONAL - never guess or assume): site.txt, then the OFFICIAL_SITE variable, then empty
OFFICIAL_SITE := $(shell [ -f site.txt ] && head -n 1 site.txt || echo "$${OFFICIAL_SITE:-}")

# Directories
TMP_ROOT ?= $(if $(TMPDIR),$(TMPDIR),$(HOME)/.local/tmp)
PROJECT_TMP_DIR ?= $(TMP_ROOT)/$(PROJECT_ORG)/$(INTERNAL_NAME)
BINDIR = $(PROJECT_TMP_DIR)/blood/bin
RELDIR = $(PROJECT_TMP_DIR)/blood/release
# Package cache, persistent across builds; never the compiler or standard library installed in the image
BLOOD_CACHE ?= $(PROJECT_TMP_DIR)/blood/pkgs

# Release targets as suffix:target pairs; add a declared target from the Build Matrix here
PLATFORMS ?= linux-amd64:x86_64-unknown-linux-musl linux-arm64:aarch64-unknown-linux-musl

# Resource limits, overrideable
DOCKER_MEM  ?= 8g
DOCKER_CPUS ?= 2
# CPU weight under contention (Docker's default is 1024): a build never starves the host's other work
DOCKER_CPU_SHARES ?= 256
# Hard ceiling in seconds for ONE container run
DOCKER_TIMEOUT ?= 3600

# The image path is {project_org}/{internal_name}, lowercased because an OCI repository component must be lowercase
REGISTRY ?= ghcr.io/$(shell printf '%s' '$(PROJECT_ORG)/$(INTERNAL_NAME)' | tr '[:upper:]' '[:lower:]')

# Shared docker run prefix (no image) so targets can add options before the image
BLOOD_DOCKER_RUN := timeout -k 30 $(DOCKER_TIMEOUT) docker run --rm --no-healthcheck \
	--name $(PROJECT_NAME)-$$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8) \
	--memory=$(DOCKER_MEM) --cpus=$(DOCKER_CPUS) --cpu-shares=$(DOCKER_CPU_SHARES) \
	-v $(PWD):/app \
	-v $(PROJECT_TMP_DIR):$(PROJECT_TMP_DIR) \
	-w /app \
	-e PROJECT_TMP_DIR=$(PROJECT_TMP_DIR) \
	-e BLOOD_PKG_CACHE=$(BLOOD_CACHE) \
	-e VERSION="$(VERSION)" \
	-e COMMIT_ID="$(COMMIT_ID)" \
	-e BUILD_EPOCH="$(BUILD_EPOCH)" \
	-e OFFICIAL_SITE="$(OFFICIAL_SITE)"
BLOOD_DOCKER := $(BLOOD_DOCKER_RUN) casjaysdev/blood:latest

# Builds one binary set: $$1 = output suffix, the rest = blood build options
BUILD_SET = build_set() { \
		suffix=$$1; shift; \
		ext=""; case "$$suffix" in *.exe) ext=.exe; suffix=$${suffix%.exe} ;; esac; \
		blood build $(INTERNAL_NAME).main "$$@" -o "$$OUT/$(PROJECT_NAME)$$suffix$$ext"; \
		for part in client:cli agent:agent; do \
			if [ -f "src/$${part%:*}/main.blood" ]; then \
				blood build "$(INTERNAL_NAME).$${part%:*}.main" "$$@" -o "$$OUT/$(PROJECT_NAME)-$${part\#*:}$$suffix$$ext"; \
			fi; \
		done; \
	}

.DEFAULT_GOAL := help
.PHONY: build release docker test lint clean help

# =============================================================================
# BUILD - Development binaries (local platform and every release target)
# =============================================================================
build: clean
	@mkdir -p $(BINDIR) $(BLOOD_CACHE)
	@echo "Building development binaries, version $(VERSION)..."
	@$(BLOOD_DOCKER) sh -c ' \
		set -e; \
		sh scripts/gen.sh; \
		blood pkg fetch; \
		OUT=$(BINDIR); \
		$(BUILD_SET); \
		build_set "" --dev --symbols; \
		for p in $(PLATFORMS); do build_set "-$${p%:*}" --dev --symbols --target "$${p#*:}"; done'
	@echo "Build complete: $(BINDIR)/"

# =============================================================================
# RELEASE - Production binaries, source archive and checksums
# =============================================================================
# Builds only: it never tags, pushes or publishes (CI/CD tags, builds and publishes the release)
release:
	@mkdir -p $(RELDIR) $(BLOOD_CACHE)
	@rm -rf $(RELDIR)/*
	@echo "Building production binaries, version $(VERSION)..."
	@$(BLOOD_DOCKER) sh -c ' \
		set -e; \
		sh scripts/gen.sh; \
		blood pkg fetch; \
		OUT=$(RELDIR); \
		$(BUILD_SET); \
		for p in $(PLATFORMS); do build_set "-$${p%:*}" --release --target "$${p#*:}"; done'
	@echo "$(VERSION)" > $(RELDIR)/version.txt
	@tar --exclude='.git' --exclude='.github' --exclude='.gitea' \
		--exclude='.claude/settings.local.json' --exclude='.claude/*.lock' --exclude='.claude/backups' --exclude='.claude/cache' --exclude='.claude/history.jsonl' --exclude='.cursor/settings.json' --exclude='.windsurf/settings.json' --exclude='CLAUDE.local.md' --exclude='./volumes' --exclude='./src/gen' --exclude='.forgejo' --exclude='binaries' --exclude='releases' --exclude='*.tar.gz' \
		-czf $(RELDIR)/$(PROJECT_NAME)-$(VERSION)-source.tar.gz .
	@cd $(RELDIR) && FILES="$$(ls)" && sha256sum $$FILES > sha256.txt && sha512sum $$FILES > sha512.txt
	@echo "Release build complete: $(RELDIR)/"

# =============================================================================
# DOCKER - Build the container image for the local platform (no push: CI/CD publishes)
# =============================================================================
# Multi-stage Dockerfile: Blood compilation happens inside Docker
docker:
	@echo "Building Docker image $(VERSION)..."
	@docker buildx version > /dev/null 2>&1 || (echo "docker buildx required" && exit 1)
	@docker buildx create --name multiarch-builder --use 2>/dev/null || \
		docker buildx use multiarch-builder
	@docker buildx build \
		-f docker/Dockerfile \
		--load \
		--build-arg VERSION="$(VERSION)" \
		--build-arg BUILD_DATE="$(BUILD_DATE)" \
		--build-arg BUILD_EPOCH="$(BUILD_EPOCH)" \
		--build-arg COMMIT_ID="$(COMMIT_ID)" \
		--build-arg OFFICIAL_SITE="$(OFFICIAL_SITE)" \
		-t $(REGISTRY):$(VERSION) \
		-t $(REGISTRY):latest \
		.
	@echo "Docker build complete: $(REGISTRY):$(VERSION)"

# =============================================================================
# LINT - Static analysis and format checks in Docker, no tests
# =============================================================================
lint:
	@mkdir -p $(BLOOD_CACHE)
	@$(BLOOD_DOCKER) sh -c ' \
		set -e; \
		sh scripts/gen.sh; \
		blood pkg fetch; \
		blood check; \
		blood lint; \
		shellcheck scripts/*.sh; shfmt -d -i 2 -ci scripts/*.sh; \
		if ls tests/*.sh >/dev/null 2>&1; then shellcheck tests/*.sh; shfmt -d -i 2 -ci tests/*.sh; fi'

# =============================================================================
# TEST - Checks, lint and tests in Docker, then the binary checks
# =============================================================================
test:
	@mkdir -p $(BLOOD_CACHE)
	@echo "Running checks and tests..."
	@$(BLOOD_DOCKER) sh -c ' \
		set -e; \
		sh scripts/gen.sh; \
		blood pkg fetch; \
		blood check; \
		blood lint; \
		shellcheck scripts/*.sh; shfmt -d -i 2 -ci scripts/*.sh; \
		if ls tests/*.sh >/dev/null 2>&1; then shellcheck tests/*.sh; shfmt -d -i 2 -ci tests/*.sh; fi; \
		blood test'
	@echo "Running the binary checks (start, --help, --version, CLI)..."
	@./tests/run_tests.sh

# =============================================================================
# CLEAN - Remove build artifacts
# =============================================================================
clean:
	@rm -rf $(BINDIR) $(RELDIR)

# =============================================================================
# HELP - List the targets (the default goal)
# =============================================================================
help:
	@echo "Targets:"
	@echo "  build    Development binaries to $(BINDIR)/"
	@echo "  test     Check, lint, unit tests, then the binary checks (start, --help, --version, CLI)"
	@echo "  lint     Static analysis and format checks, no tests"
	@echo "  release  Production binaries, source archive and checksums to $(RELDIR)/"
	@echo "  docker   Container image for the local platform (no push)"
	@echo "  clean    Remove $(BINDIR)/ and $(RELDIR)/"
	@echo "  help     This list"
```

The image must provide `shellcheck` and `shfmt`; when it does not, that is fixed in the image repository.

### Target Details

#### `make build`

1. Runs `clean` first
2. Generates `src/gen/`, fetches packages
3. Builds development binaries (`--dev --symbols`) for the local platform (`$PROJECT_TMP_DIR/blood/bin/{project_name}`, plus `-cli` and `-agent` when they exist) and for every entry of `PLATFORMS`
4. All in ONE container; the binaries are for development and are never published

#### `make release`

1. Empties `$PROJECT_TMP_DIR/blood/release/` first and does not run `clean`
2. Builds `--release` binaries for every entry of `PLATFORMS` (CLI and agent too when they exist); the Linux binaries are static and have no dynamic dependency
3. Writes `version.txt` (unprefixed), the source archive and `sha256.txt` / `sha512.txt`; neither manifest includes itself or the other
4. **Builds only: it never tags, pushes or creates a release.** CI/CD does that

#### `make docker`

1. One `docker buildx` build for the local platform (`--load`, no push); multi-arch publishing is CI/CD's job
2. Multi-stage Dockerfile at `docker/Dockerfile`, context is the project root
3. Tags `$REGISTRY:{version}` and `:latest`
4. Passes VERSION, BUILD_DATE, BUILD_EPOCH, COMMIT_ID and OFFICIAL_SITE as build args

#### `make test`

1. Runs in `casjaysdev/blood:latest` with the project at `/app`
2. `blood check`, `blood lint`, `shellcheck` and `shfmt -d -i 2 -ci` on `scripts/*.sh` and `tests/*.sh`, then `blood test`
3. Then `./tests/run_tests.sh` (the basic tier of Phase 2): the local-platform binaries start without errors and `--help`, `--version` and the CLI work
4. No code-coverage tool and no dependency vulnerability scanner for Blood packages were found (researched 2026-12; check again before each release). The 60% coverage gate and the vulnerability gate apply as soon as one exists; until then every rule and every error path has a test, and dependency advisories are reviewed by hand against `package.lock`
5. A green `make test` proves the code-quality gates CI runs for the same commit. CI-only checks (license check, secret scan, workflow policy, image scan, browser E2E) are not part of it: each has its own local command, and the pre-commit gate tests the tree being committed

**When to use (Local Development - NOT CI/CD):**

| Command | Purpose | Output | When to Use |
|---------|---------|--------|-------------|
| `make build` | **Development binaries** | `$PROJECT_TMP_DIR/blood/bin/` | Active coding, debugging, cross-platform verification |
| `make test` | **Phase 1 + Phase 2 basic tier** | Test report | Once, after all related changes are made, before the commit |
| `make release` | **Production binaries** | `$PROJECT_TMP_DIR/blood/release/` | Checking the production artifacts locally |
| `make docker` | **Container image** | Local image store | Container deployment |
| `make clean` | **Housekeeping** | removes `blood/bin/` and `blood/release/` | Fresh start |
| `make help` | **Target list** | Terminal | Finding the right target |

**Local Development Workflow:**

| Stage | Command | Purpose |
|-------|---------|---------|
| **1. Coding** | `make build` | Development binaries |
| **2. Quick Test** | Run binary in Docker | Debug with curl, file, bash tools |
| **3. Phase 1 + Phase 2 basic tier** | `make test` | Check, lint, unit tests, then `./tests/run_tests.sh` |
| **4. Full OS testing** | `./tests/incus.sh` | Real init systems (PREFERRED) |
| **5. Production check** | `make release` | Production binaries |

## Blood Package Caching

| Cache | Local Path | Variable in the container |
|-------|------------|---------------------------|
| Package cache (`BLOOD_CACHE`) | `$PROJECT_TMP_DIR/blood/pkgs` | `BLOOD_PKG_CACHE` |

- `blood pkg fetch` downloads the packages pinned in `package.lock`; later builds and tests reuse them
- `BLOOD_OFFLINE` or `--offline` builds without network once the cache is filled
- Never use a host cache such as `~/.cache/blood`, and never mount over the compiler or standard library in the image

---

# PART 7: RUNTIME DETECTION, CONFIGURATION, AND OUTPUT

## Runtime Detection Rules

All machine-dependent settings MUST be detected at runtime on the target machine, never copied from the developer machine.

| Setting | Detection Method | NEVER Do |
|---------|------------------|----------|
| OS / architecture | runtime OS and architecture detection, target info | hardcode dev machine values |
| Home/config/data dirs | platform APIs / env vars | hardcode absolute dev paths |
| Locale | `LANG`, platform locale APIs | assume English-only unless documented |
| Theme preference | `theme` config key (default `dark`); OS theme APIs only when it is `auto` | assume dark/light universally |
| Terminal capability | TTY + TERM + negotiated features | assume ANSI/alt-screen support |
| Display stack | X11 (`DISPLAY`) **and** Wayland (`WAYLAND_DISPLAY`) detection — both backends supported, runtime-selected | assume GUI exists; ship X11-only or Wayland-only |
| CPU / memory | runtime detection if needed | tune only for dev hardware |

## Configuration Rules

- Config files store user choices, not auto-detected machine facts
- Defaults must be sensible for a fresh per-user install
- Support config file + environment variable + CLI override layering
- CLI override wins over env; env wins over config; config wins over defaults
- Secrets must not be stored in world-readable files
- **Unknown keys are removed:** a key neither this specification nor IDEA.md defines is deleted from the config file when it is loaded, with a `.bak` copy beside it, an atomic rewrite and kept comments
- **Migration support, no migrations:** the application carries an ordered, empty list of migration steps, a runner that at startup applies the steps newer than its record, and a test that runs a fixture step; while the list is empty the runner does nothing and writes nothing. After a step succeeds the runner writes that step's version as the record, so a completed step never runs again; a failed step leaves the record and runs again at the next start, so every step is safe to repeat. A test hands the runner its fixture step; the shipped list holds none. There is no legacy key name, renamed-file upgrade or schema conversion, and none is added until the user declares that migrations start at a named specification version.
- **Actual migrations are removed:** a project that carries any deletes them (migration steps, files, tools and commands, data conversions, legacy key, path and format handling, schema rebuilds, and their tests and documentation); the list, the runner and its test stay; every schema is written in its final form
- **A reset or migration cleanup never deletes the defaults in the code (NON-NEGOTIABLE).** "Delete", "wipe", "remove" and "reset" in these rules mean what an install has on its machine (config files, data, cache, log and backup directories, database tables and stored credentials) and the compatibility code named above. The default settings and values written in the code, the schema, the seed and built-in data and the embedded files all stay: they are what a wiped install starts from again.
- **Why a reset, and what the project does meanwhile.** The changes are too large to migrate, so existing installs are reset instead. While migrations are off the project removes every existing migration and the compatibility code around it, keeps the migration list and runner (rewritten clean, with no step), writes every schema, key and name in its final form, cleans up the code, renames and fixes what is wrong and fixes every bug it finds; nothing is written to keep an old form, name or file working.
- **The record.** The application records the `%Y%m%d%H%M` of this specification's title line as `spec_version` in its config file (the build constant `{PROJECT_NAME}_SPEC_VERSION`; a test fails when it disagrees with the title line of `AI.md`). A first run is a start that finds neither a record nor anything the application stored before (a database, or a file in its data directory); a missing config file alone does not make it one. A first run writes the record whether or not the reset is on, as the later of the constant and a reached `reset_cutoff`, which counts only while `app_reset` is truthy, and never older than a `reset_floor`; an existing install gets it written only by a reset or the migration runner.
- **The reset cutoff** is `202612311211`. It moves only when a change to this specification alters a setting or a database schema, and it is never later than the timestamp of the title line; a project's `reset_cutoff` may be later. The cutoff in force is the later of the two that has been reached.
- **Reset is step 0 of startup, then startup runs as normal.** It deletes only when `SPEC.md` sets `app_reset` or a `reset_floor` (below); without either it only reads the record and gives the one WARN for an install older than the cutoff. It runs when the application starts to do its work, never for `--help`, `--version` or shell completions, before anything creates or changes state, in exactly this order:
  1. **Paths and instances.** Resolve every app directory. Every instance holds a shared advisory lock on `{config_dir}/instance.lock` (the file and its directory are created when missing) from here until it exits, whether or not its build can reset. A start with a stale record takes that lock exclusive before it changes anything; when it cannot, another instance is running and nothing is touched.
  2. **Read the record, read-only.** The install is **stale** when it is not a first run and its record is missing or older than the cutoff in force. When it is not stale, startup goes on.
  3. **Database**, when the application has one: drop every table the application owns, dependent tables first. A remote database itself, and tables that are not the application's, stay. When a configured database cannot be reached, delete nothing, report it and go on; the next start tries again.
  4. **Wipe the application's own data.** Delete everything in its config, data, cache, log and backup directories (those it has) and its entries in the OS credential store, the config file and `instance.lock` excepted. **Kept, when they exist:** the `ssl/`, `tor/` and `i2p/` directories and an audit log kept as files. A symbolic link is removed and never followed. Nothing outside the directories the application owns is touched: a configured path elsewhere, and every file the user chose, stays and is named in one WARN. The one write outside them is the record in a config file (step 5). An updater's copy of the previous binary beside the installed one is not install data and stays, with one WARN naming both versions.
  5. **Delete the config file last,** so that an interrupted wipe runs again, then write the new config with the record. A config file outside the directories the application owns is never deleted: its contents stay and only the record in it is written.
  6. **Continue as normal.** Log one WARN naming the recorded and required versions; everything after is an ordinary first run.
- An install at or after the cutoff is never reset.
- **An agent resets too.** A declared agent runs the same step 0 on its own data, with the constants of its own build.
- **The reset is destructive and asks for no confirmation.** When `SPEC.md` turns it on, it overrides the confirmation rules for destructive actions. The project's README and documentation say so plainly: what is deleted, what is kept, and that there is no backup to restore afterwards.
- **The reset is off unless `SPEC.md` turns it on (NON-NEGOTIABLE).** These rules delete data, so they apply to a project only when its `SPEC.md` holds this override, and never otherwise:

  ```markdown
  ## App reset

  app_reset: true
  reset_cutoff: 202601311200
  ```

  - **Only this, only there.** The line `app_reset:` stands under the heading `## App reset` of `SPEC.md`, outside code blocks and comments, with a truthy value ("Boolean Handling"). No file, an absent section or line, a falsey, empty or unrecognized value, or two lines that disagree all mean off. `AI.md` (the example above included), `IDEA.md`, `TODO.AI.md`, a configuration key, an environment variable, a CLI flag and an API call can never turn it on.
  - **The AI sets and removes it, for two reasons only.** The temporary rule below, and the user asking to turn the reset on or off or to force one; where the two differ the user's word wins. Beyond these, its only write is a newer `reset_cutoff` for a breaking change in a project that already has the reset on (below); it has no other ground to write these lines and never proposes a reset as a fix; the check of `SPEC.md` after a newer cutoff leaves it as it is.
  - **Decided at build time.** The binary carries one constant, `AppReset`, set from `SPEC.md` when it is built and `false` by default. With `false` and no floor, step 0 changes nothing but its lock file (the record of a first run is written by normal startup, not by step 0): it only reads the record to give the one WARN below, and drops and deletes nothing. A test fails when the constant and `SPEC.md` disagree.
  - **Off and behind the cutoff:** an install older than the `reset_floor` below is reset; any other is left as it is, one WARN says it is older than the cutoff and `app_reset` is not set, and startup continues.
  - **On:** an install is still reset only when its record is older than the cutoff, so a restart never resets it twice.
  - **`reset_cutoff` (optional).** A `%Y%m%d%H%M` under the same heading, read only while `app_reset` is truthy. The cutoff in force is the later of it and this specification's, and the value recorded at first run is the later of it and the title line's timestamp, so one value resets an install exactly once. The AI sets a newer value (the current time, `date -u +%Y%m%d%H%M`) when the user asks for another reset, or for the point the user names, and on its own, in the same commit, whenever it makes a breaking change in a project whose `app_reset` is truthy: a setting or the database schema changes in a way an existing install cannot take as it is (a rename, a removal, a type or constraint change, data that would have to move). An addition with a default is not one. A date or time the user gives in any form (`10pm two days from now`, `jan 16, 26`, `tonight`) is converted by the AI to `YYYYMMDDHHMM`: it is read as the user's local time and written in UTC, a date without a time means 00:00, a date without a year the current year, and the AI states the result back in both, asking only when the words fit two different moments. A value in the future is allowed and takes effect when that time is reached: until then it counts neither in the comparison nor in the value recorded at first run, so the first start after it resets an install made before it. A value that is not twelve digits fails the build. It is set at build time as the constant `AppResetCutoff`.
  - **`reset_floor`: installs from before migrations are always reset.** When the user has the reset turned off so that migrations start, the AI sets `app_reset: false` and writes `reset_floor: {the cutoff then in force}` under the same heading, in the same commit. From then on an install whose record is missing or older than the floor is reset in every later build, whatever `app_reset` says and however many builds it skipped; an install at or above the floor is never reset and is migrated. The floor is never lowered or removed, it is set at build time as the constant `AppResetFloor`, and a project that never had the reset on has none. While `app_reset` is off, the floor is the cutoff the steps below compare against.
  - **Turning it off:** `app_reset: false` together with `reset_floor`, as above; the section then stays in `SPEC.md`. A project that never had the reset on removes the section, or keeps `app_reset: false`.
- **Temporary, while migrations are off: the AI turns the reset on.** A new project, one with no application code when the AI first works on it, has no install to reset: the AI adds nothing there. In every other project the AI adds the override to `SPEC.md` (creating the file when there is none) when it next works on the project, with the extra line `set_by: specification` under the same heading. It adds nothing when `SPEC.md` already has an `app_reset` line, and never changes a line the user decided, `app_reset: false` included. When this specification no longer holds this paragraph, the AI turns every `## App reset` section marked `set_by: specification` into `app_reset: false` with its `reset_floor`, as above.
- **A newer reset cutoff also regenerates the project's Markdown.** The AI reads and does everything in PARTS 0–4 again: every Markdown file this specification has the project generate (loaders, `.claude/rules/`, README, license notices) is regenerated from the current `AI.md`, and generated rules and files it no longer defines are removed; a hand-written document is brought up to date, not deleted. `AI.md` is never changed by this. `IDEA.md` is not regenerated but is updated wherever it relies on a rule, key, name or feature of an older `AI.md`, without changing the product it describes. `SPEC.md` is checked against the current `AI.md`: an entry that is now covered or contradicted is removed or corrected. `TODO.AI.md` keeps only items that still apply. The regenerated `CLAUDE.md` records the cutoff, so this happens once per cutoff.

## Logging & Log Rotation

Applications write general application events to `app.log` and general application errors to `error.log` in the platform log directory. Implemented protocol services add separate logs under that directory using the "Protocol Logging" contract below. Rotation is built in — no external logrotate needed; this template defines the `rotate`/`retention` schema. Rotated files move to `{log_dir}/old/`; the live files stay in `{log_dir}`, and the application creates the folder when missing.

### Value Formats

Case never matters for units. A size is a whole number and `KB`, `MB`, `GB` (or `K`, `M`, `G`); a duration is a whole number and `s`, `m` (minutes), `h`, `d`, `w`, `mo` (months) or `y`. A bare rotation size is megabytes; a bare retention number is a count of files.

### Rotation Options

| Option | Description |
|--------|-------------|
| `never` | Never rotate |
| `daily` | Rotate daily |
| `weekly` | Rotate weekly |
| `monthly` | Rotate monthly |
| `yearly` | Rotate yearly |
| `NMB` | Rotate at N megabytes (e.g., `50MB`) |
| `NGB` | Rotate at N gigabytes (e.g., `1GB`) |
| Combined | Time + size, whichever first (e.g., `weekly,50MB`) |

### Retention Options

| Option | Description |
|--------|-------------|
| `0` | Keep no old logs: a rotated file is deleted at once (default) |
| `N` | Keep N old log files |
| `Nd`, `Nw`, `Nmo`, `Ny` | Keep logs for that long |
| `forever` | Keep forever (no automatic deletion) |

### Configuration

```yaml
logging:
  # Global log level: debug, info, warn, error
  level: warn
  # Rotation policy for every log
  rotate: weekly,50MB
  # Rotated files to keep
  retention: 0
  # Gzip rotated files; live files are never compressed
  compress: true

  # Each log accepts file and rotate (its own policy, overriding logging.rotate)
  app_log:
    file: app.log

  error_log:
    file: error.log

  protocol:
    "{service_id}":
      "{log_id}":
        file: "{service_conventional_filename}"
        format: "{service_format}"
```

The line format of `app.log` and `error.log` (`text` or `json`, default `text`) is a project-defined value: a constant in code, stated in IDEA.md `## Business logic` when it differs, never a key.

### Defaults

| Log | Rotation | Retention |
|-----|----------|-----------|
| app.log | weekly,50MB | 0 |
| error.log | weekly,50MB | 0 |

- `weekly,50MB` = rotate on weekly OR 50MB, whichever comes first
- `logging.retention: 0` (default) keeps no old logs: a rotated file is deleted at once

## Boolean Handling

**Every boolean is read through one helper pair (`env.truthy` and its falsey counterpart), case-insensitive and trimmed.**

| Truthy | Falsey |
|--------|--------|
| `1`, `y`, `t`, `yes`, `true`, `on`, `ok`, `okay`, `enable`, `enabled`, `yep`, `yup`, `yeah`, `ja`, `aye`, `si`, `oui`, `da`, `hai`, `affirmative`, `accept`, `allow`, `grant`, `agree`, `approve`, `confirm`, `permit`, `include`, `active`, `sure`, `totally`, `always` | `0`, `n`, `f`, `no`, `false`, `off`, `disable`, `disabled`, `nope`, `nah`, `nay`, `nee`, `nix`, `nein`, `non`, `niet`, `iie`, `lie`, `negative`, `reject`, `block`, `revoke`, `deny`, `disagree`, `decline`, `cancel`, `forbid`, `exclude`, `inactive`, `noway`, `never`, `none` |

- Empty or unset uses the default. An unrecognized configuration value is warned once and ignored; unrecognized input from a user is an error.
- `NO_COLOR` is a standard non-empty sentinel, not a boolean setting: follow the non-empty rule in "NO_COLOR Support" and do not pass it through the truthy/falsey helpers.
- **Never hardcode a boolean:** every boolean that is read (configuration, environment, flag, form field, cookie, query, prompt reply) goes through these truthy/falsey words; never compare it with a literal `yes`, `no`, `1`, `0`, `true`, `false` or `on`.
- **`ask` is neither truthy nor falsey:** it means ask the user. A setting that offers `ask` beside the boolean words prompts, and the reply is parsed with these words; an empty reply takes the prompt's default and any other unrecognized reply asks again. Where nobody can be asked (no TTY, a service, a non-interactive run) the prompt's default applies. On a setting that does not offer it, `ask` is an invalid value.

## Standard CLI Flags

### Universal Flags (ALL Binaries)

| Flag | Short | Values | Description |
|------|-------|--------|-------------|
| `--help` | `-h` | — | Show help and exit 0 |
| `--version` | `-v` | — | Show version and exit 0 |
| `--debug` | — | — | Enable debug output |
| `--color` | — | `auto` (default) / `on` / `off` (any truthy/falsey value) | ANSI output — `auto`: TTY detection; `on`: force ANSI (including under `TERM=dumb`, never under a non-empty `NO_COLOR`); `off`: disable ANSI and emojis |
| `--shell` | — | `completions` / `init` [SHELL] | Print the completion script or the init command and exit 0 (every binary with a CLI surface; "Shell Completions (Built-in)") |

- `--color auto` and `--color=auto` (space and `=` forms) must both work — `Blood CLI APIs` handles this natively; no extra parsing needed.
- **No escalation** — `--help` and `--version` must never be gated behind privilege checks; never query the user id or any capability check before help/version output.

## Output Rules

- Automatic ANSI color and emoji output requires stdout to be a TTY. A non-empty `NO_COLOR` disables all ANSI color and emoji output, and nothing overrides it (no flag and no setting).
- `--color=off` always disables ANSI color and emojis. `--color=on` explicitly forces ANSI color and is the only override for `TERM=dumb`; it does not enable emojis or override other plain-output restrictions.
- `TERM=dumb` disables automatic and configured color and all emoji output. Explicit `--color=on` may force ANSI sequences, but configured color and emoji settings cannot override `TERM=dumb`.
- Respect non-TTY stdout/stderr for automatic output; explicit output flags may force ANSI only.
- Provide machine-readable output when the app advertises it (`--json`, `--plain`, etc.)
- Help/version output must show the **actual invoked binary name**
- **No escalation** — help at every level (main, subcommand, nested) must never call `sudo`, require root/admin, or check privilege state; exit immediately with the help text.

## Human-Readable Values (User-Facing Output)

**Every value shown on a user-facing surface — GUI windows and dialogs, TUI screens, and pretty CLI output — MUST be human-readable. Raw machine values belong to machine-readable output (`--json`, `--plain`) and log files only.**

| Kind | Rule | Examples |
|------|------|----------|
| **Durations** | Largest fitting unit, at most two units, correct singular/plural: <60 s → seconds · ≥60 s → minutes · ≥60 min → hours · ≥24 h → days | `1 second` · `45 seconds` · `3 minutes` · `2 minutes 5 seconds` · `2 hours` · `1 hour 30 minutes` · `3 days 4 hours` |
| **Sizes** | 1024 boundaries, full unit names, singular/plural, at most one decimal (drop `.0`): bytes → kilobytes → megabytes → gigabytes → terabytes | `1 byte` · `512 bytes` · `1 kilobyte` · `2.5 megabytes` · `5 gigabytes` · `1.2 terabytes` |
| **Counts** | Locale-aware thousands separators | `12,847` |
| **Timestamps** | English uses %B %d, %Y at %H:%M:%S %Z in this language's formatter syntax; each locale supplies its own `format.datetime`, month names and digits, in the local zone | `January 05, 2026 at 14:03:07 UTC` |

| Rule | Detail |
|------|--------|
| **Shared helpers** | One implementation: `format.duration()` / `format.size()` / `format.count()` in the shared/common formatting module — never per-surface ad-hoc formatting |
| **i18n** | Unit names use plurals.format.seconds with the locale's CLDR categories (Localization and Translation); never flat _one / _other keys or hardcoded English unit strings |
| **Raw value preserved** | GUI/TUI surfaces MAY carry the machine value in a tooltip or detail view; the visible text is always the human form |
| **Machine surfaces unchanged** | `--json`/`--plain` output and log files keep raw base units (seconds, bytes) — formatting is a presentation concern only |


### Localization and Translation

Standalone applications own this localization contract, defined completely in this template. Every user-facing string in GUI, TUI, CLI, help, accessibility labels and notifications is translated. Machine-readable output keeps stable field names and machine values; logs keep stable event identifiers and machine timestamps.

| Rule | Contract |
|------|----------|
| **Shipped locales** | Ship en, es, fr, de, it and ar in every application. An additional language requires its locale file, registry metadata (language code, native name, text direction and CLDR plural categories), a complete translation, and its README language-list entry in the same change. |
| **Catalog location and shape** | Store one UTF-8 JSON catalog per language at src/common/i18n/locales/{lang}.json. Each catalog has meta fields language, name, native_name, direction and version, then stable dotted message-key objects such as common.save, errors.invalid_input, format.datetime and plurals.items. en.json defines the message-key set; every catalog has the same message keys and the same named interpolation variables. |
| **Plural messages** | Put counted messages under plurals.{name} as objects keyed by CLDR category; never use flat keys such as seconds_one and seconds_other. English and German use one/other; Spanish, French and Italian use one/many/other; Arabic uses zero/one/two/few/many/other. other is required; zero may be added for an explicit zero-count message. Every category required by that locale is present, and every non-count placeholder is identical across categories and locales. Example: plurals.items.one = "{count} item", plurals.items.other = "{count} items"; Arabic supplies all six categories. |
| **Date and time** | Every locale defines format.date, format.time and format.datetime using the formatter syntax of the selected Blood date/time API. The project's SPEC.md records that API and its formatter syntax as implementation choices; IDEA.md records only the user-visible date/time behavior. Locale files supply the localized layout, month names, digits and day-period words; app output uses the user's local time zone (TZ when valid, otherwise the operating-system zone). Machine-readable timestamps remain RFC 3339 UTC. |
| **Log event identifiers** | Each stable operational event has an `event_id` field with a fixed, lowercase, dot-separated identifier such as `config.load_failed` or `auth.login_rejected`. Define identifiers once in the shared logging module or its event catalog; do not derive them from message text, user input or localized strings, and do not reuse an identifier for a different event. Include the identifier on startup/shutdown, configuration, security, and persistent-state events; ordinary diagnostic traces need no identifier. |
| **Translation changes** | Add, change or remove a message in en.json and update the same key in every shipped locale in that change. Translate the meaning rather than copying English wording; preserve named placeholders and required plural categories. A missing key is a validation failure, not a user-visible key name or silent empty string. |

~~~json
{
  "meta": {
    "language": "en",
    "name": "English",
    "native_name": "English",
    "direction": "ltr",
    "version": "1.0.0"
  },
  "format": {
    "date": "%m/%d/%Y",
    "time": "%-I:%M %p",
    "datetime": "%B %d, %Y at %H:%M:%S %Z"
  },
  "plurals": {
    "items": {
      "one": "{count} item",
      "other": "{count} items"
    }
  }
}
~~~

English uses the long form in `format.datetime` (`January 02, 2026 at 14:03:07 UTC`) and the short form in `format.date` (`01/02/2026`).

### Translating

When adding or changing user-facing copy, update every locale catalog in the same change. Reviewers check that the translation preserves meaning, placeholders, plural categories, accessibility labels and date/time layout. A native-speaker review is welcome and does not block a change; the application test gate validates locale-file presence, message-key parity, placeholder parity and required CLDR categories.

## NO_COLOR Support

When `NO_COLOR` is set and non-empty, disable all ANSI color and emoji output: plain text, and nothing overrides it, not `--color=on` and not `terminal.color`/`terminal.emoji`. `TERM=dumb` still blocks configured color; while `NO_COLOR` is unset, only `--color=on` overrides it. `--color` takes `auto` or any truthy/falsey value (`on`/`off`, `yes`/`no`, `1`/`0`), as `--color=value` or `--color value`. `--color=off` always wins. If the TUI depends on richer formatting, fall back to CLI/plain output instead of forcing a degraded pseudo-TUI.

| Condition | GUI | TUI | CLI |
|-----------|-----|-----|-----|
| local desktop with display | allowed | fallback | fallback |
| SSH with TTY | no auto-GUI | allowed if terminal capable | fallback |
| `TERM=dumb` | no auto-GUI | avoid | use CLI |
| `NO_COLOR` non-empty | GUI unaffected unless project says otherwise | avoid color-dependent TUI | prefer CLI/plain |
| stdout piped | avoid GUI | avoid TUI | use CLI |

### Color Enablement Precedence

```blood
// color_enabled reports whether color output is used; forced is --color, configured is the config value
pub fn color_enabled(forced: Option<bool>, configured: Option<bool>, stdout_tty: bool) -> bool needs { std.sys.Env } {
    // A non-empty NO_COLOR disables all color; nothing overrides it
    if !env_value("NO_COLOR").is_empty() { return false }
    if forced == .Some(false) { return false }
    // TERM=dumb blocks configured and automatic color; an explicit --color=on is the sole override
    if env_value("TERM") == "dumb" { return forced == .Some(true) }
    if forced is .Some(value) { return value }
    if configured is .Some(value) { return value }
    stdout_tty
}
```

CLI and TUI output MUST gate on `color_enabled(force_color)`, where
`force_color` is the parsed `--color=on|off` override or `None` for `auto` —
never a separate ad hoc `NO_COLOR` check. the `tui`/`terminal` packages do NOT
auto-detect `NO_COLOR` — check the resolved `color_enabled` result before
constructing styles and fall back to `Style::default()` (no `fg`/`bg`) when
it returns `false`. Raw ANSI escapes in the CLI path must use the same
resolved result.

## Project Commands

**The binary's own commands, such as `{project_name} search` or `{project_name} --dir {dir} restore {backup}`, exist only when `IDEA.md` declares them.** They are declared under `## Business logic`; a project with no commands has no section. The AI never invents, renames or removes one.

```markdown
### Commands

| Command | Arguments | Flags | Description |
|---------|-----------|-------|-------------|
| `search` | `<query>` | `--limit {n}=20` | Search the entries |
| `ls` | `[path]` | `--sort {name\|size}=name` | List entries |
| `remote add` | `<name> <url>` | `--force` | Add a remote |
| `restore` | `<backup>` | - | Restore a backup |

### Global flags

| Flag | Value | Default | Config key | Description |
|------|-------|---------|------------|-------------|
| `--dir` | `{dir}` | current directory | `defaults.dir` | Work in this directory |
```

| Part | Rule |
|------|------|
| **Command** | Lowercase words with hyphens; a space makes a nested command (`remote add`). No aliases unless the table lists them |
| **Arguments** | `<name>` is required, `[name]` is optional, `...` after the name takes several; `--` ends flag parsing |
| **Flags** | Long form only (`--name value` and `--name=value`); `{a\|b}` lists the allowed values; `=x` is the default; a flag with no value is boolean and takes every truthy and falsey value |
| **Global flags** | Declared by the project, valid before or after the command. A flag with a stored default names its config key, `defaults.{flag}` |
| **Built-in names** | No project command or flag reuses a built-in name. The universal flags keep their meaning and are never redefined. |
| **Order** | `{project_name} [global flags] [command [command flags] [arguments]]`; with no command the binary behaves as this specification says for no arguments |
| **Errors** | An unknown command or flag, a missing argument or a bad value is a usage error: the message names it, shows the command's help and exits `2`. A failed command exits `1` |
| **Help** | `--help` lists the commands with their descriptions; `{command} --help` shows that command's arguments, flags and defaults, and never needs privileges |
| **Completion and man page** | Every command and flag is in the shell completions and the man page |
| **Text** | Descriptions and messages use translation keys; command and flag names are never translated |
| **Output** | Follows the color, `NO_COLOR` and TTY rules; machine-readable output goes to stdout and messages to stderr |
| **Implementation** | the `cli` package, never hand-rolled parsing; each command is one handler that calls the same service code the GUI and TUI use, never a second implementation |
| **Tests** | Each command has tests for success, a usage error and a failure, and for `--help` |

## Theme System (GUI / TUI / CLI)

**Default: dark. Always.** Every GUI and TUI supports three modes:

| Mode | Behaviour |
|------|-----------|
| `dark` | Dark background, light text — the default |
| `light` | Light background, dark text |
| `auto` | Follows the OS preference |

Rules:

- The mode is the config key `theme` (`dark` default, `light`, `auto`) in the user config file. The GUI/TUI settings screen has one theme control that cycles dark, light, auto and writes the key. There is no `--theme` flag: the standard flag set (see "Standard CLI Flags") is unchanged, and `--color` controls color output only (`auto`/`yes`/`no`), never light versus dark.
- The user's choice always wins over OS detection and persists across restarts.
- `auto` resolves through OS theme detection and re-resolves on live OS changes without a restart where the OS API supports it. Where no preference can be read (most terminals, BSD without a GUI), `auto` resolves to dark.
- The mode is resolved once into a single `Theme` value that is passed down the UI tree. Widgets never read the OS theme and never hold color values themselves.
- Automatic color is disabled by non-empty `NO_COLOR`, `TERM=dumb`, or non-TTY stdout. `--color=off` always disables color; `--color=on` forces ANSI, including under `TERM=dumb` (never under a non-empty `NO_COLOR`); configured `terminal.color: true` applies only while `NO_COLOR` is unset and never overrides `TERM=dumb`; nothing overrides a non-empty `NO_COLOR`. These output choices never change the stored `theme` setting.
- Colors come only from the design tokens (`~/.claude/memory/ui_ux_conventions.md` → Design Token System) and only in the pre-checked token pairings (WCAG 2.1 AA, 4.5:1 minimum). The OS or toolkit high-contrast mode is honored where it exposes one.

### Theme struct (GUI and true-color TUI)

```text
// Theme is built once from the design tokens for the resolved mode and passed through the UI tree.
// It is the only place hex values live; widgets read fields, never literals.
pub struct Theme {
    pub bg: Color, pub bg_subtle: Color, pub bg_elevated: Color,
    pub bg_overlay: Color, pub bg_inset: Color,
    pub fg: Color, pub fg_muted: Color, pub fg_subtle: Color,
    pub fg_disabled: Color, pub fg_on_accent: Color, pub fg_link: Color,
    pub border_subtle: Color, pub border: Color, pub border_strong: Color,
    pub accent: Color, pub accent_hover: Color, pub accent_pressed: Color,
    pub accent_subtle: Color, pub accent_fg: Color,
    pub success: StatusColors, pub warning: StatusColors,
    pub error: StatusColors, pub info: StatusColors,
}

// StatusColors carries the three token roles every status color needs.
pub struct StatusColors { pub fg: Color, pub bg: Color, pub border: Color }
```

How each surface uses it:

- **GUI:** the toolkit theme is built from the resolved `Theme`, never from the toolkit's own OS-driven default; the accent and the light/dark mode come from the resolved mode.
- **Screen readers, GUI mode (interim rule):** a GUI toolkit without a platform accessibility adapter (UI Automation, AT-SPI2, NSAccessibility) cannot expose its widgets to a screen reader, so the GUI is never the only way to do anything: every GUI and TUI function also exists as a CLI command, whose plain line-oriented output is the screen-reader path (the full-screen TUI is not), the help says so, and the GUI is never forced on a user. A toolkit that ships its adapters meets the full screen-reader requirement and this bullet is removed.
- **TUI:** true-color terminals (`COLORTERM` = `truecolor` or `24bit`) use the `Theme`; any other terminal uses the 16-color ANSI mapping below. Plain CLI output uses the ANSI mapping only.

## Color Palette (TUI/CLI)

**This is a single native binary — there is no Web CSS palette. Hex values exist only in the `Theme` built from the design tokens; 16-color terminals and CLI output map the same roles to ANSI indices instead:**

| Role | Dark ANSI | Light ANSI |
|------|-----------|------------|
| `foreground` | `BrightWhite` | `Black` |
| `muted` | `White` | `DarkGray` |
| `subtle` / `disabled` | `BrightBlack` | `BrightBlack` |
| `on_accent` | `Black` | `White` |
| `primary` / `accent` | `BrightMagenta` | `Blue` |
| `secondary` / `success` | `BrightGreen` | `Green` |
| `warning` | `BrightYellow` | `Yellow` |
| `error` | `BrightRed` | `Red` |
| `info` | `BrightBlue` | `Blue` |

```blood
// TerminalPalette holds ANSI 16-color indices (0-15) for TUI/CLI
@derive(Copy)
pub struct TerminalPalette {
    pub foreground: u8,
    pub muted: u8,
    pub subtle: u8,
    pub disabled: u8,
    pub on_accent: u8,
    pub primary: u8,
    pub success: u8,
    pub warning: u8,
    pub error: u8,
    pub info: u8,
    pub border: u8,
}

pub fn terminal_palette_dark() -> TerminalPalette {
    TerminalPalette {
        foreground: 15, muted: 7, subtle: 8, disabled: 8, on_accent: 0, primary: 13,
        success: 10, warning: 11, error: 9, info: 12, border: 13,
    }
}

pub fn terminal_palette_light() -> TerminalPalette {
    TerminalPalette {
        foreground: 0, muted: 8, subtle: 8, disabled: 8, on_accent: 15, primary: 4,
        success: 2, warning: 3, error: 1, info: 4, border: 4,
    }
}
```

---

## Reuse Before Creating

**Before writing new code for anything — a function, a variable/constant, or a UI component/style — check whether an equivalent already exists in the project and reuse or extend it. Only create something new when nothing existing covers the need.** This is a general project-wide rule; it governs every artifact type and is not restricted to any one feature.

### Functions

Before writing a new function, search for an existing one with the same or similar behavior — in the same module, in `helpers.blood`, in existing handlers/validators/detection logic (e.g. the UI-mode detection and theme-detection functions above) — and call or extend it instead of re-implementing the logic. Two near-identical functions that differ only in a hardcoded value are a sign the existing function should take that value as a parameter instead of being copy-pasted.

### Variables & Constants

Before adding a new constant or config key, check existing constants/enum variants (e.g. `UiMode::Tui`/`UiMode::Gui`/`UiMode::Cli`) and the config schema for one that already means the same thing. Two names for the same underlying value is a bug waiting to happen, not two separate settings.

### Components

Before building a new TUI view, GUI widget, or CLI output helper, check for an existing one and reuse or extend it instead of building a near-duplicate with a different name.

### Styling (TUI/CLI/GUI — not CSS)

**This is a single native binary — there is no Web CSS to reuse.** Styling reuse instead means: never invent a second color palette, a second set of semantic role names, or a second theme-detection mechanism alongside the ones already defined above.

- **TUI/CLI:** always style through the existing `Theme` (true-color) or `TerminalPalette` struct (16-color/CLI) and its semantic fields (`foreground`, `muted`, `subtle`, `disabled`, `on_accent`, `primary`, `success`, `warning`, `error`, `info`, `border`) and the existing `terminal_palette_dark()`/`terminal_palette_light()` functions — never a new hardcoded ANSI index or a second palette struct. New TUI/CLI output reuses `terminal.palette(index)` colors built from the palette; a genuinely new style still derives from a `TerminalPalette` field, never a literal color value.
- **GUI:** never invent a custom color palette or a literal hex value at a widget call site: read the `Theme` passed down the UI tree (hex values live only in the `Theme` built from the design tokens, see Theme System above). A genuinely new semantic color is added to the token-built `Theme`, not inlined.

```text
// CORRECT — new TUI element styled from the existing palette, no new
// hardcoded ANSI index or duplicate palette struct
let style = terminal.style_fg(terminal.palette(std.num.parse_u64(palette.warning)?.to_u8()))
```

```text
// WRONG — hardcodes a new ANSI index instead of reusing the existing
// TerminalPalette.warning field
let style = terminal.style_fg(terminal.palette(11))
```

This rule governs the entire spec — it is not restricted to the Color Palette section, and it is not restricted to whatever the reader might assume is the "main" UI surface (TUI vs. GUI vs. CLI). Every section describing a function, variable, or UI surface inherits this rule automatically; sections do not need to restate it.

---

# PART 8: TESTING, QUALITY, AND DEBUGGING

## Required Quality Gates

All gates execute inside the project Docker container (PART 5 → "Docker Rule"). The "Logical Command" column shows the Blood invocation; the actual command is Docker-wrapped, and `sh scripts/gen.sh && blood pkg fetch` runs first.

| Gate | Logical Command |
|------|-----------------|
| Type and package check | `blood check` |
| Linting | `blood lint` (`blood lint --fix --dry-run` previews fixes) |
| Tests | `blood test` |
| Shell scripts | `shellcheck` and `shfmt -d -i 2 -ci` on `scripts/*.sh` and `tests/*.sh` |
| Vulnerability scan | no scanner for Blood packages was found (researched 2026-12; check again first): advisories are reviewed by hand against `package.lock` |
| License enumeration | by hand from `package.lock` (PART 10 → "Suggested CI Steps") |
| GUI smoke (X11 and Wayland) | run the built binary in GUI mode against the display socket (PART 5 → "X11 and Wayland Forwarding") |

## Coverage Gate

No code-coverage tool for Blood was found (researched 2026-12; check again before each release). Until one exists, every rule and every reachable error path has a test and `blood test` passing is the gate. When one exists, `ci.yml` MUST enforce the threshold declared in `IDEA.md ## Project variables` (`coverage_minimum: 75`; default **60%**, never lowered), and CI fails below it.

## Testing Rules

- Core business logic must have unit tests
- Integration tests go in `tests/`
- UI-specific code should keep as much logic as possible outside the UI layer so it is unit-testable
- GUI/TUI smoke tests are required when those surfaces exist
- Snapshot/golden tests are allowed for stable text output and rendering state, but must be intentionally reviewed
- Fixes must include a test when the behavior is testable
- Timestamp and Unix-time conversion tests MUST use 64-bit values and cover epoch seconds `2147483647`, `2147483648`, `2208988800`, and `253402207200`; verify parsing, formatting, and serialization preserve each value. These unit tests run in the normal test gate.

## Spec-Driven Tests (What the Tests Must Catch)

**Tests are written from this spec, so every violation of the spec fails a test.** "The tests pass" must mean "the project does what the spec says".

| Spec element | Required test |
|--------------|---------------|
| Ordered sequence (startup and shutdown, first-run steps) | Assert the order, not only the end state. Example: the spec orders loading the settings before the UI reads them; a start that reads first fails the test. A unit test records the named steps with fakes; the integration or instrumented test confirms the real result |
| Checklist item (`□`, `- [ ]`) that describes observable behavior | One test per item that fails when the item is violated; an item no test can observe (wording, documentation) is checked in review |
| MUST / NEVER rule | A positive and a negative test (a POST-only action rejects any other method; a value that must never be logged never appears in the log) |
| Defined error, status, exit code or message | A test that triggers it and asserts the exact code and message |
| Default value and limit | A zero-config test asserting the default, and tests at, below and above each limit |
| Every UI state (loading, empty, error, success, disabled, degraded) | A test that puts the app in that state and asserts what the user sees |

- Each test is named after the spec rule it proves (for example `TestStartup_MigratesSettingsBeforeUI`), so a failure points at the rule
- Ordered steps are observable: the code runs an ordered sequence through named steps that a unit test can record, never one opaque function
- A spec rule that cannot be tested as written is a spec defect: record it in `TODO.AI.md`; never guess
- A failing test is fixed by fixing the code; a test is never skipped, deleted or loosened to make a change pass

## Debug Rules

- Release builds default to user-friendly error messages
- Debug/development mode may include verbose logs and stack traces
- Do not expose sensitive data in logs
- Panic behavior must be intentional and documented (`recover` used deliberately, not to swallow all errors)
- GUI/TUI debug tooling must not leak into normal production UX by default

**Output streams and exit codes (MUST):** data and requested output go to stdout; every error message, usage error, warning and `SKIP:` reason goes to stderr, never stdout, and every non-zero exit is preceded by one line on stderr saying what failed. Exit codes follow one standard set: `0` success (`--help`, `--version`, a graceful shutdown included) · `1` general/runtime error (includes a recovered panic and a failed check) · `2` usage error (bad flags/args, the usual usage-error code) · `65` bad input data (`EX_DATAERR`) · `66` input or resource not found (`EX_NOINPUT`) · `69` a required service or capability is unavailable (`EX_UNAVAILABLE`) · `74` I/O error (`EX_IOERR`) · `75` temporary failure (`EX_TEMPFAIL`) · `77` permission denied or authentication failed (`EX_NOPERM`) · `78` invalid configuration (`EX_CONFIG`). `126`, `127` and `128+n` belong to the shell and are never returned on purpose. Use the most specific code and document every code above `2` in `--help`; never invent another one.

**Top-level failure handling (MUST):** an unhandled runtime trap exits `101`; it is a defect, never a way to report an error. Every expected failure is a `Result` that the entry function turns into one clean error on stderr and a non-zero exit; a user never sees an internal trace outside `--debug`/development mode (see above). Read the current Blood documentation before relying on any trap-recovery mechanism.

**Signal handling outside daemon mode (MUST):** a plain CLI/GUI/TUI binary (i.e., not running in PART 14's RFC daemon mode) MUST handle interrupt and terminate around its main operation so `Ctrl+C`/`SIGTERM` during a long-running command cancels it, lets in-flight cleanup (temp files, open IPC handles, partial output) run, and then exits `1` — never leave the process to die mid-write. Daemon mode's own richer signal contract (SIGHUP reload, graceful drain) is defined separately in PART 14 and takes precedence when that mode is active.

## Directory Naming

**Singular** — Blood source directories match module paths (`internal/handler/`, `internal/model/`, `internal/middleware/`) — not `handlers/`, `models/`. Tooling dirs are always plural regardless of language (`scripts/`, `tests/`, `completions/`).

## Performance Rules

- Optimize based on measured behavior, not guesses
- Scale caches/worker counts from `runtime.NumCPU()` or documented defaults when relevant
- Keep minimal-system defaults sensible
- Avoid unnecessary allocations and duplicate state copies in hot paths
- Never spawn unbounded goroutines — always cap with a semaphore, worker pool, or context cancellation

---

# PART 9: SECURITY & PRIVACY

## Security-First Design

- Least privilege by default
- Per-user storage by default
- Explicit consent for networked, destructive, or privileged operations
- Validate all untrusted input
- Prefer safe Blood and audited packages
- Use Blood TLS packages (`tls` and `http.tls`) for all supported transport security. Use platform APIs only when Blood docs require them and they are available through a documented Blood boundary; do not silently substitute another TLS stack.
- **Cryptographic agility:** use Blood cryptography APIs for key generation, hashing, signing, and encryption. Keep algorithm identifiers versioned in stored formats. Require a post-quantum or hybrid TLS group only when the selected Blood TLS version documents and supports it; otherwise record the limitation and do not claim post-quantum protection. Never implement cryptographic primitives in application code.
- Use Blood cryptography APIs and documented secret-handling facilities for in-memory secrets
- Use Blood cryptography and documented Blood platform interfaces for secret generation and protected storage. If the latest Blood release has no supported OS keyring interface, record that gap instead of naming an unverified binding.

## Secrets and Sensitive Data

- Never log raw secrets
- Redact tokens, passwords, API keys, auth headers, and personal data from logs and diagnostics; access logs are the one exception for personal data: they record the fields of their format, client IP, Referer and User-Agent included
- Config files containing secrets must use restrictive permissions
- Export/import features must clearly label sensitive content

## Update / Download Safety

If the app downloads updates or remote content:

- require explicit user intent or documented auto-update policy
- verify integrity/signatures where supported
- never run downloaded code implicitly
- document trust assumptions in IDEA.md

Plugin downloads are an additional case and apply only when IDEA.md defines a hardened plugin contract per PART 0 → "single executable"; the four rules above apply to them as well.

## Dependency Governance

- Keep dependencies minimal
- Remove unused packages promptly
- **Renovate is the only supported dependency-update tool** — covers blood deps, GitHub Actions SHAs, and Docker image digests from a single `renovate.json` at the repo root. Works on GitHub, GitLab, Gitea, Forgejo, and Jenkins.
- **Dependabot is forbidden** — GitHub-only, duplicates Renovate's work on GitHub, and cannot serve the other four providers. Never enable both.
- Public repos MUST ship `renovate.json` so blood / Actions / Docker updates land as PRs automatically; Renovate uses `pinDigests: true` to keep all `uses:` lines pinned to immutable SHAs
- Renovate only updates the SHA; the **runtime-still-supported** verification (e.g., node24 vs deprecated runtimes) remains a manual check on every SHA bump (PART 10)
- Security advisories are blockers until triaged
- Run `blood pkg lock` to validate the pinned package graph; it is not a vulnerability scan
Blood has no documented dependency vulnerability scanner; package-lock validation does not replace vulnerability review.

## Telemetry Rule

No hidden telemetry. Any analytics, crash reporting, or update pings must be documented and controllable.

---

# PART 10: CI/CD, RELEASES, AND AUTOMATION

**Toolchain steps.** Every job that runs a `blood` command first runs `sh scripts/gen.sh && blood pkg fetch`. `scripts/sbom.sh {output}` is POSIX `sh` and writes the CycloneDX SBOM from `package.lock` (one component per locked package with its source, revision and license); it runs in the toolchain container.

**No `vuln-scan` job:** no dependency vulnerability scanner for Blood packages was found (researched 2026-12; check again first). Add the job, with this name, when one exists; until then advisories are reviewed by hand against `package.lock`, and `image-scan` covers the image.

**macOS and Windows targets** are added to the matrices and jobs when the project declares them and the runner can build and test them (PART 5 → "Platform Support").

## CI/CD Rules

| Rule | Description |
|------|-------------|
| Run history cleanup | After a successful run, the AI has standing permission to delete every older completed failed run and its logs for the same workflow and ref, without asking. If no successful run exists for that workflow/ref, retain failures for diagnosis. Preserve running and successful runs, tags, releases and published artifacts. The provider is the one `git remote get-url origin` names (GitHub, Gitea, Forgejo, GitLab and so on); use existing authenticated access to it only; never add credentials, secrets or permissions. Artifact retention remains separate. |
| **Container-written files** | A CI step or script that mounts a host directory into a container leaves it removable by the user that cleans it: the container runs as that user (`--user "$(id -u):$(id -g)"`), or, when it must run as root or the service account, it removes or `chown`s the files back from inside a container before it exits (in the cleanup trap). A cleanup that cannot delete is a defect, never hidden with `\|\| true`. |
| **Scripts CI calls** | A script that both a developer and CI run starts a toolchain container only when it is not already in one: inside a container (`/.dockerenv`, `/run/.containerenv` or `$container`) that has the tool on `PATH` it runs the tool directly, because a job container has no Docker client or daemon. A tool found on a bare host or runner never counts. A job that must start containers (image build, image scan, database compatibility) runs on the host runner with no `container:`. |
| **Shell context values** | In GitHub Actions, Gitea Actions and Forgejo Actions, pass every `github.*` value used by a `run:` script through that step's `env:` map and use the shell variable. Never interpolate a context expression directly into shell text. This rule covers `run:` scripts; provider expressions in YAML fields such as `if:`, `with:` and `env:` remain valid. |
| Explicit commands | CI must run explicit `blood` / `make` commands, not hide core release logic behind undocumented wrappers |
| Least privilege | CI tokens/permissions default to read-only |
| Pinned actions | Third-party actions pinned to full commit SHAs; verify runtime and maintenance status on every SHA update |
| No unsafe fork secrets | Fork PRs do not receive secrets or publish permissions |
| Secret scanning | truffleHog on push, PR and weekly: `verified` and `unknown` block range scans, `verified` blocks full-history scans; exclusions only in `.github/trufflehog-exclude.txt`; doc examples use `{user}:{password}` placeholders (see Secret Scan Job) |
| Version precedence | CI release = pushed tag with a leading `v` or `V` stripped; CI never reads `release.txt`; local Makefile builds = `VERSION` env (user override, AI never sets it) > non-empty `release.txt` > devel rule (short commit id; outside git the UTC build time `%Y%m%d%H%M`) |
| **Generated text is fully expanded** | Release notes, release names and descriptions, asset names and links, labels and any other text a workflow generates MUST contain real values, never a literal `${VAR}`, `${{ … }}` or a spec placeholder such as `{project_name}`. Shell: build a file with an unquoted heredoc or `printf` (a quoted heredoc is only for text that must stay literal). GitHub/Gitea/Forgejo YAML values use `${{ env.X }}`; shell `${X}` is not expanded there. GitLab keywords outside `script:` (`release:` name, description and assets, `artifacts:paths`) expand only `$VAR` / `${VAR}`, never `${VAR:0:7}` or `${VAR#v}`: compute the value in an upstream job and pass it with a dotenv report. Jenkins: Groovy `"…"` strings interpolate, `'…'` strings do not. Any workflow that builds its own notes or description file runs the guard step below before publishing |
| Site precedence | `site.txt` wins when present |
| Verifiable outputs | Releases publish aggregate `sha256.txt` / `sha512.txt` checksum files and an SBOM (always); provenance/attestation when the platform supports it |
| Single build time source | Every build job — on every provider (GitHub Actions, Gitea/Forgejo, GitLab CI, Jenkins) — captures `BUILD_EPOCH="$(date -u +%s)"` exactly once and exports it to the build environment so `scripts/gen.sh` writes it into the program (PART 6). `BUILD_DATE` is never independently captured; where a Docker build needs the OCI `image.created` label, derive it (`date -u -d "@${BUILD_EPOCH}" +%Y-%m-%dT%H:%M:%SZ`) and pass both via `--build-arg BUILD_EPOCH=` / `--build-arg BUILD_DATE=` |
| No Makefile in CI | Workflow `run:` steps invoke explicit commands with all environment variables inlined — never `make {target}`. The Makefile is for local developer convenience only. CI MUST NOT depend on Makefile targets that could drift silently. |
| Portability | Never hardcode a project-specific organization, project name, or official site in workflows. A registry host may use the selected provider default from the platform mapping; registry paths use provider-supplied organization and repository values, and a custom host comes from a project variable. Workflows must keep working after a fork without editing project-specific values. |
| Renovate only | `renovate.json` at repo root is the only supported dependency-update tool — it covers GitHub Actions SHAs, Docker image digests, and works across all five providers from a single config. Dependabot is **forbidden** (GitHub-only; duplicates Renovate on GitHub; cannot serve the other four providers). |
| `act` pre-commit validation | Before committing any change to `.github/workflows/*.yml`, run `act --list -W {file}` on each changed file. Fix all errors before committing. The `validate-workflows.sh` PreToolUse hook enforces this automatically. |
| Concurrency groups | Every push/PR workflow declares `concurrency: { group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true }`. Release workflows also use `cancel-in-progress: true` — a newer tag push supersedes the in-flight release build. |
| Artifact retention | Every `actions/upload-artifact` step sets `retention-days: 7` (or shorter) — no infinite retention of build outputs. |

## Workflow Permissions

Set `contents: read` at the workflow level as the read-only baseline. Grant write permissions only on the specific job that performs the release or publish step — never workflow-wide.

| Permission | Scope | Why |
|------------|-------|-----|
| `contents: read` | All jobs (baseline) | Checkout |
| `contents: write` | Release job only | Create GitHub release, upload assets |
| `packages: write` | Image publish job only | Push images to the registry ("Container Image Publishing") |
| `id-token: write` | Release job only | OIDC token for Sigstore/cosign artifact signing |
| `attestations: write` | Release job only | GitHub artifact attestation (SBOM, provenance) |

```yaml
# Workflow-level: read-only baseline
permissions:
  contents: read

jobs:
  build:
    # Inherits read-only — no overrides needed
    runs-on: ubuntu-26.04
    ...

  release:
    needs: build
    permissions:
      # create GitHub release + upload assets
      contents: write
      # push to ghcr.io
      packages: write
      # OIDC token for cosign signing
      id-token: write
      # GitHub artifact attestations (SBOM, provenance)
      attestations: write
    ...
```

Third-party registry publishing uses repository secrets, not GitHub token permissions (e.g. a private package source token).

## Third-party Action Pinning

Every external action (`uses: owner/action@...`) MUST be pinned to a full commit SHA — never a mutable tag or branch:

```yaml
# Wrong — tag can silently change or be deleted
- uses: actions/checkout@v4

# Correct — SHA is immutable
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
```

**When updating a pinned SHA**, verify three things:

1. **Action is still maintained** — check the upstream repo is not archived, deprecated, or abandoned
2. **Runtime is still supported** — open the action's `action.yml` at the new SHA and check `runs.using`; if it names a runtime that GitHub has deprecated or scheduled for removal, the action will silently fail after that date. Example: `node20` is removed from GitHub-hosted runners on **2026-09-23** — any action still on `node20` must be updated to a SHA where it has migrated to `node24` — all common `actions/*` and `docker/*` actions have already done so
3. **No supply-chain change** — skim the diff between the old and new SHA; unexpected new dependencies, changed entrypoints, or network calls added to setup steps are red flags

**Renovate** (`renovate.json`) is the only supported dependency update tool — it updates GitHub Actions SHAs, Docker image digests across all providers in a single config (see `cicd_conventions.md`). Renovate does not do the runtime verification — that is always a manual check.

### Provider CLIs and Local Runner

**Internet access is available and must be used** — never say "I don't have internet access". Fetch docs, versions, READMEs, and any fact that changes over time rather than guessing from training data.

**User-provided URLs:** always fetch with `\curl -q -LSs {url}` — never WebFetch. WebFetch is for AI-initiated lookups only.

**Tool preference for lookups:** `WebSearch` (open-ended query) → `WebFetch` (known URL, no pipe) → `\curl -q -LSs` (pipe to `jq`/`grep`/file) → provider CLI for provider API ops.

**Provider CLIs** (prefer over raw `curl` when installed):
- `gh` — GitHub (Apache-2.0)
- `glab` — GitLab (MIT)
- `tea` — Gitea and Forgejo (MIT, compatible API)

**`act`** (nektos/act, MIT) — run GitHub Actions locally with `act -j {job}` to verify before pushing. Not a CI replacement — always let real CI run.

## Minimum Public Repo Workflows

Every project ships workflow files for all five CI/CD providers. Same gates, different syntax — no vendor lock-in.

**Workflow creation order — not all workflows carry the same risk:**
1. **Security-only workflows** (secret scan, SHA/digest policy, dependency audit) — no build dependency; safe to add anytime
2. **`ci.yml`, `release.yml` and `docker.yml`** — add **last**, only after all code is complete, `make test` passes, and the lint gate is clean; these trigger a full build on push and will fail immediately if the code is not ready

Blood projects have no `build-toolchain.yml` by default — `casjaysdev/blood:latest` is maintained externally and needs no per-project rebuild workflow; the workflow exists only beside a justified `docker/Dockerfile.build`.

| Provider | Workflow location | Syntax |
|----------|------------------|--------|
| GitHub | `.github/workflows/ci.yml` / `release.yml` / `docker.yml` | GitHub Actions |
| GitLab | `.gitlab-ci.yml` (stages: build, test, security, release) | GitLab CI |
| Gitea | `.gitea/workflows/ci.yml` / `release.yml` / `docker.yml` | GitHub Actions (act runner) |
| Forgejo | `.forgejo/workflows/ci.yml` / `release.yml` / `docker.yml` | GitHub Actions (act runner) |
| Jenkins | `Jenkinsfile` (parallel stages: Build / Test / Security / Release) | Declarative Pipeline |

**Workflow purposes:**

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` | push + pull_request + weekly schedule (security jobs only on schedule) | `blood check`, `blood lint`, `blood test`, a `blood build` compile gate, truffleHog secret scan, workflow-policy SHA check, Trivy image scan |
| `release.yml` | tag push (a stable tag, with or without a leading `v` or `V`) + `workflow_dispatch` | Build statically linked artifacts for the supported target matrix, sign, publish to the hosting provider's Releases API, and upload the SBOM and checksums |
| `docker.yml` | non-documentation push to `main`, version tags, `*-beta` tags + workflow_dispatch | Publish the multi-architecture container image ("Container Image Publishing") |


### Release Publication, Credentials and Provenance

Every stable-tag Release job publishes its binaries, release notes, aggregate checksums and SBOM to the hosting provider's release page. Jenkins publishes to that same provider release API; keeping artifacts only in Jenkins is not a release. The GitHub/Gitea/Forgejo workflow files use that provider's API endpoint, never a hard-coded GitHub endpoint for another host.

| Provider | Credential | Minimum permission |
|----------|------------|--------------------|
| GitHub Actions | GITHUB_TOKEN supplied to the job | contents: write only on the release job; add id-token: write and attestations: write only for GitHub artifact attestation |
| Gitea Actions | Repository secret `GITEA_RELEASE_TOKEN` | A token limited to the one repository with the minimum release write permission supported by the instance; a built-in job token is acceptable only when the instance grants it release API write access |
| Forgejo Actions | Repository secret `FORGEJO_RELEASE_TOKEN` | A token limited to the one repository with the minimum release write permission supported by the instance; a built-in job token is acceptable only when the instance grants it release API write access |
| GitLab CI | $CI_JOB_TOKEN with the native release: job keyword | No separately stored release token; when a job calls the Releases API directly, use a project access token with api scope |
| Jenkins | Secret-text credential selected by `JENKINS_RELEASE_CREDENTIAL_ID`: `github-release-token`, `gitea-release-token`, `forgejo-release-token` or `gitlab-release-token` | The credential matches the hosting provider and has only the permission listed for that provider |

No release credential grants write permission to pull-request jobs. Jenkins uses its provider credential only in the tag-gated Release stage and uploads the same assets the provider-native workflow publishes. Checksums and the SBOM are always attached to the provider release. Provenance is attached only when the CI identity can produce a verifiable provider-native or Sigstore attestation; use the CI identity/OIDC permission for attestation, never the release-upload token. If the provider or Jenkins identity has no supported attestation path, publish the release without claiming provenance.

In addition to the workflows, every repository ships:

- `renovate.json` — single dependency-update config covering GitHub Actions SHAs, Docker digests; works on all five providers (see PART 9 → "Dependency Governance")

**`security` job conditionality (applies to all providers):**
- Secret scan (truffleHog) — always runs; full git history required
- Workflow policy (SHA/digest pinning check) — always runs
- `image-scan` (Trivy) — conditional on Dockerfile present; runs after image build

**Container-job user rule:** every `container:` job MUST set `options: "--user 0:0"`. The runner (and actions/checkout's post-job cleanup) execs into the job container — e.g. `cat /etc/*release` for OS diagnostics — as a user the image's `/etc/passwd` may not define, which fails or flakes the job after all real work already passed, wasting the entire run. Numeric `0:0` needs no `/etc/passwd` lookup at all, so it is immune regardless of the image's user table.

**GitHub Actions job ordering (`needs:`):**

- `ci.yml`: `lint` and `test` run in parallel → `build` needs: lint and test; coverage collection and the 60% enforcement are steps of the `test` job, never a separate job; security jobs (`secret-scan`, `workflow-policy`, `image-scan`) run in parallel with each other
- `release.yml`: `build` → `release` (needs: build); release job always re-runs its own build inline
- Cross-workflow ordering via branch protection; never `workflow_run`

**GitLab CI**: security jobs run in the `security` stage (parallel by default). Release stage triggered by `$CI_COMMIT_TAG`.

**Jenkins**: `Security` stage uses `parallel {}`. `Release` stage uses `when { tag pattern: '^[vV]?[0-9]+\\.[0-9]+\\.[0-9]+$', comparator: 'REGEXP' }`.

CI MUST fail on all providers when tests, coverage gates, secret scans, dependency checks, or release validation fail. Never accept a weaker gate on one provider than another.

### Container Image Publishing

`make docker` builds the local platform only. CI publishes the multi-architecture image (`linux/amd64` and `linux/arm64`) built from `docker/Dockerfile`, on every provider the project ships workflows for. A push to `main` that changes more than documentation publishes `:{commit}`; a stable version tag adds `:{version}`, `:latest` and `:{YYMM}`; a `*-beta` tag adds `:beta`. When `docker/Dockerfile.dev` exists, a push to `main` also publishes `:devel` from it.

| Provider | File and job | Registry | Credential | Permission |
|----------|--------------|----------|------------|------------|
| GitHub | `.github/workflows/docker.yml` | `ghcr.io` | `secrets.GITHUB_TOKEN` | `packages: write` on the publish job |
| Gitea | `.gitea/workflows/docker.yml` | the server's own host | `secrets.PKG_REGISTRY_TOKEN`, a package-scoped token (the job token is not accepted by the registry) | the token's package write scope |
| Forgejo | `.forgejo/workflows/docker.yml` | the server's own host | `secrets.PKG_REGISTRY_TOKEN`, as for Gitea | the token's package write scope |
| GitLab | `docker` job of `.gitlab-ci.yml`, release stage | `$CI_REGISTRY_IMAGE` | `$CI_REGISTRY_USER` and `$CI_REGISTRY_PASSWORD` (set by GitLab) | none to declare |
| Jenkins | `Docker` stage of the `Jenkinsfile` | the `REGISTRY` environment value | the Secret text credential selected by `JENKINS_PACKAGE_CREDENTIAL_ID`, username `PROJECT_ORG` | the token's package write scope |

Every publishing workflow also pushes the same tags to a third-party registry when `DOCKER_USERNAME` is set: host `DOCKER_REGISTRY` (default `docker.io`), namespace `DOCKER_ORG` falling back to `DOCKER_USERNAME`, and the secret `DOCKER_TOKEN`. On GitHub, Gitea and Forgejo the names are repository or organization variables plus the secret; on GitLab they are CI/CD variables. On Jenkins, `JENKINS_EXTERNAL_REGISTRY_CREDENTIAL_ID` selects the Secret text credential stored in Jenkins, and `withCredentials` binds its secret value to the `DOCKER_TOKEN` environment variable. The credential ID is never `DOCKER_TOKEN`; that name is reserved for the bound secret variable. Without `DOCKER_USERNAME` these steps are skipped.

The login chooses its token by server: `secrets.GITHUB_TOKEN` on `github.com` and `secrets.PKG_REGISTRY_TOKEN` everywhere else. There is no fallback between them: on Gitea or Forgejo a missing `PKG_REGISTRY_TOKEN` fails the login, and the job token is never sent in its place.

On Jenkins the `Jenkinsfile` sets `JENKINS_PACKAGE_CREDENTIAL_ID` in its `environment` block to the ID of a Secret text credential (`github-package-token`, `gitea-package-token`, `forgejo-package-token` or `gitlab-package-token`) holding a token with package write access. The `Docker` stage binds it with `withCredentials` and runs `docker login {registry host} -u ${PROJECT_ORG} --password-stdin`; the token alone authenticates, and the username is `PROJECT_ORG`. `JENKINS_RELEASE_CREDENTIAL_ID` is separate and is used only by the tag-gated Release stage. `JENKINS_EXTERNAL_REGISTRY_CREDENTIAL_ID` separately selects the optional third-party registry token; `DOCKER_TOKEN` is the environment variable to which that token is bound. Credential selector variables contain Jenkins credential IDs, never raw secrets.

GitLab and Jenkins publish with `docker buildx build --platform linux/amd64,linux/arm64 --push` and the same tags. The GitHub, Gitea and Forgejo file is the same file:

```yaml
name: Docker

on:
  push:
    branches: [main]
    paths-ignore:
      - '**.md'
      - 'docs/**'
    tags:
      - '[vV][0-9]*'
      - '[0-9]*'
      - '*-beta'
  workflow_dispatch:

concurrency:
  group: docker-${{ github.ref }}
  cancel-in-progress: ${{ github.ref == 'refs/heads/main' }}

permissions:
  contents: read

jobs:
  publish:
    runs-on: ubuntu-26.04
    permissions:
      contents: read
      packages: write

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1

      - name: Set up QEMU
        uses: docker/setup-qemu-action@99012661954931238ded8c8b007157a8430204e1  # v4.4.0

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069  # v4.4.1

      - name: Set image name, tags and build info
        run: |
          case "$GITHUB_SERVER_URL" in
            https://github.com) REGISTRY=ghcr.io ;;
            *) REGISTRY="${GITHUB_SERVER_URL#*://}" ;;
          esac
          IMAGE="$REGISTRY/$(printf '%s' "$GITHUB_REPOSITORY" | tr '[:upper:]' '[:lower:]')"
          COMMIT_ID="$(git rev-parse --short=7 HEAD)"
          VERSION="$COMMIT_ID"
          TAGS="$IMAGE:$COMMIT_ID"
          case "$GITHUB_REF" in
            refs/tags/*-beta) VERSION="${GITHUB_REF#refs/tags/}"; VERSION="${VERSION#[vV]}"; TAGS="$TAGS,$IMAGE:beta" ;;
            refs/tags/*) VERSION="${GITHUB_REF#refs/tags/}"; VERSION="${VERSION#[vV]}"; TAGS="$TAGS,$IMAGE:$VERSION,$IMAGE:latest,$IMAGE:$(date -u +%y%m)" ;;
          esac
          {
            echo "REGISTRY=$REGISTRY"
            echo "IMAGE=$IMAGE"
            echo "COMMIT_ID=$COMMIT_ID"
            echo "VERSION=$VERSION"
            echo "TAGS=$TAGS"
            BUILD_EPOCH="$(date -u +%s)"
            echo "BUILD_EPOCH=$BUILD_EPOCH"
            echo "BUILD_DATE=$(date -u -d "@$BUILD_EPOCH" +%Y-%m-%dT%H:%M:%SZ)"
          } >> "$GITHUB_ENV"

      - name: Log in to the registry
        uses: docker/login-action@dbcb813823bdd20940b903addbd779551569679f  # v4.6.0
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.server_url != 'https://github.com' && vars.PKG_REGISTRY_USER || github.actor }}
          password: ${{ github.server_url == 'https://github.com' && secrets.GITHUB_TOKEN || secrets.PKG_REGISTRY_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0
        with:
          context: .
          file: docker/Dockerfile
          platforms: linux/amd64,linux/arm64
          push: true
          provenance: false
          tags: ${{ env.TAGS }}
          build-args: |
            VERSION=${{ env.VERSION }}
            COMMIT_ID=${{ env.COMMIT_ID }}
            BUILD_DATE=${{ env.BUILD_DATE }}
            BUILD_EPOCH=${{ env.BUILD_EPOCH }}
            PROJECT_ORG=${{ github.repository_owner }}
            PROJECT_NAME=${{ github.event.repository.name }}
          annotations: |
            manifest:org.opencontainers.image.version=${{ env.VERSION }}
            manifest:org.opencontainers.image.revision=${{ env.COMMIT_ID }}
            manifest:org.opencontainers.image.source=${{ github.server_url }}/${{ github.repository }}
            manifest:org.opencontainers.image.licenses={distribution_license}

      - name: Log in to third-party registry
        if: vars.DOCKER_USERNAME != ''
        uses: docker/login-action@dbcb813823bdd20940b903addbd779551569679f  # v4.6.0
        with:
          registry: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}
          username: ${{ vars.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Copy to third-party registry
        if: vars.DOCKER_USERNAME != ''
        env:
          TAGS: ${{ env.TAGS }}
          THIRD_PARTY: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}/${{ vars.DOCKER_ORG || vars.DOCKER_USERNAME }}
        run: |
          DEST="$(printf '%s' "$THIRD_PARTY/${GITHUB_REPOSITORY##*/}" | tr '[:upper:]' '[:lower:]')"
          printf '%s\n' "$TAGS" | tr ',' '\n' | while IFS= read -r ref; do
            [ -n "$ref" ] || continue
            docker buildx imagetools create -t "$DEST:${ref##*:}" "$ref"
          done

      - name: Build and push devel
        if: github.ref == 'refs/heads/main' && hashFiles('docker/Dockerfile.dev') != ''
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc  # v7.4.0
        with:
          context: .
          file: docker/Dockerfile.dev
          platforms: linux/amd64,linux/arm64
          push: true
          provenance: false
          tags: ${{ env.IMAGE }}:devel
          build-args: |
            COMMIT_ID=${{ env.COMMIT_ID }}
            BUILD_DATE=${{ env.BUILD_DATE }}
            BUILD_EPOCH=${{ env.BUILD_EPOCH }}
            PROJECT_ORG=${{ github.repository_owner }}
            PROJECT_NAME=${{ github.event.repository.name }}

      - name: Log in to third-party registry
        if: (github.ref == 'refs/heads/main' && hashFiles('docker/Dockerfile.dev') != '') && vars.DOCKER_USERNAME != ''
        uses: docker/login-action@dbcb813823bdd20940b903addbd779551569679f  # v4.6.0
        with:
          registry: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}
          username: ${{ vars.DOCKER_USERNAME }}
          password: ${{ secrets.DOCKER_TOKEN }}

      - name: Copy to third-party registry
        if: (github.ref == 'refs/heads/main' && hashFiles('docker/Dockerfile.dev') != '') && vars.DOCKER_USERNAME != ''
        env:
          TAGS: ${{ env.IMAGE }}:devel
          THIRD_PARTY: ${{ vars.DOCKER_REGISTRY || 'docker.io' }}/${{ vars.DOCKER_ORG || vars.DOCKER_USERNAME }}
        run: |
          DEST="$(printf '%s' "$THIRD_PARTY/${GITHUB_REPOSITORY##*/}" | tr '[:upper:]' '[:lower:]')"
          printf '%s\n' "$TAGS" | tr ',' '\n' | while IFS= read -r ref; do
            [ -n "$ref" ] || continue
            docker buildx imagetools create -t "$DEST:${ref##*:}" "$ref"
          done
```

### Security Jobs in `ci.yml` Example (GitHub / Gitea / Forgejo)

truffleHog is the mandatory secret scanner — **never** `gitleaks` for this repository scan (its action requires a commercial license for org repos); a feature that scans SUBMITTED source inside a build uses the scanner its SPEC.md pins, as a project component and never as this CI job. Trivy is the mandatory image scanner. Both pin to full commit SHAs. These jobs live in `ci.yml` and also run on the weekly schedule trigger.

```yaml
name: CI

on:
  push:
  pull_request:
  schedule:
    # weekly Monday 06:00 UTC
    - cron: '0 6 * * 1'
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  secret-scan:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
        with:
          fetch-depth: 0
      - name: Pick the scan scope
        id: scope
        env:
          CONTEXT_EVENT_AFTER: ${{ github.event.after }}
          CONTEXT_EVENT_BEFORE: ${{ github.event.before }}
          CONTEXT_EVENT_NAME: ${{ github.event_name }}
          CONTEXT_PR_BASE_SHA: ${{ github.event.pull_request.base.sha }}
          CONTEXT_PR_HEAD_SHA: ${{ github.event.pull_request.head.sha }}
        run: |
          ZERO=0000000000000000000000000000000000000000
          if [ "${CONTEXT_EVENT_NAME}" = "pull_request" ]; then
            echo "base=${CONTEXT_PR_BASE_SHA}" >> "$GITHUB_OUTPUT"
            echo "head=${CONTEXT_PR_HEAD_SHA}" >> "$GITHUB_OUTPUT"
            echo "results=verified,unknown" >> "$GITHUB_OUTPUT"
          elif [ "${CONTEXT_EVENT_NAME}" = "push" ] && [ "${CONTEXT_EVENT_BEFORE}" != "$ZERO" ]; then
            echo "base=${CONTEXT_EVENT_BEFORE}" >> "$GITHUB_OUTPUT"
            echo "head=${CONTEXT_EVENT_AFTER}" >> "$GITHUB_OUTPUT"
            echo "results=verified,unknown" >> "$GITHUB_OUTPUT"
          else
            echo "results=verified" >> "$GITHUB_OUTPUT"
          fi
      - uses: trufflesecurity/trufflehog@b2b0a92070f206ab7b5a1105d82a7f2f48d92341  # v3.99.0
        with:
          base: ${{ steps.scope.outputs.base }}
          head: ${{ steps.scope.outputs.head }}
          extra_args: --results=${{ steps.scope.outputs.results }} --exclude-paths=.github/trufflehog-exclude.txt

  workflow-policy:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      - name: Verify all third-party actions are pinned to a 40-char SHA
        run: |
          set -eo pipefail
          bad=$(grep -RnE '^[[:space:]]*uses:' .github/ .gitea/ .forgejo/ 2>/dev/null | grep -v 'docker://' | grep -vE '@[0-9a-f]{40}([[:space:]]|$)' || true)
          if [[ -n "$bad" ]]; then
            echo "::error::Unpinned actions found (must be 40-char SHAs):"
            echo "$bad"
            exit 1
          fi
      - name: Verify third-party CI images are digest-pinned
        run: |
          python3 - <<'PY'
          import pathlib
          import re
          import sys

          roots = [pathlib.Path(path) for path in (
              ".github", ".gitea", ".forgejo", ".gitlab-ci.yml", "Jenkinsfile",
          )]
          files = sorted({
              file for root in roots
              if root.exists()
              for file in ([root] if root.is_file() else root.rglob("*"))
              if file.is_file()
          })
          patterns = (
              r"(?:^|\s)image:\s*['\"]?([^\s,'\"#{}]+)",
              r"docker\.image\(\s*['\"]([^'\"]+)",
              r"docker://([^\s#'\"]+)",
          )
          exempt = re.compile(
              r"casjaysdev/[a-z0-9._-]+(:latest)?|python:slim|node:slim|debian:stable-slim"
          )
          bad = []
          for file in files:
              for number, line in enumerate(file.read_text(errors="replace").splitlines(), 1):
                  if line.lstrip().startswith(("#", "//")):
                      continue
                  for pattern in patterns:
                      for ref in re.findall(pattern, line):
                          if exempt.fullmatch(ref) or re.search(r"@sha256:[0-9a-fA-F]{64}$", ref):
                              continue
                          bad.append(f"{file}:{number}: {ref}")
          if bad:
              print("::error::Third-party CI images must use immutable sha256 digests:")
              print("\n".join(bad))
              sys.exit(1)
          PY

  image-scan:
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
      # step-level gates: hashFiles() is not valid in a job-level if
      - uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069  # v4.4.1
        if: hashFiles('docker/Dockerfile') != ''
      - name: Build local image for scanning
        if: hashFiles('docker/Dockerfile') != ''
        run: |
          docker build --pull --no-cache -f docker/Dockerfile -t scan-target:ci .
      - name: Trivy image scan
        if: hashFiles('docker/Dockerfile') != ''
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25  # v0.36.0
        with:
          image-ref: scan-target:ci
          severity: CRITICAL,HIGH
          exit-code: '1'
```

The workflow-policy example checks both action revisions and third-party CI
images. It covers provider workflow files under `.github/workflows/`,
`.gitea/workflows/`, `.forgejo/workflows/`, `.gitlab-ci.yml`, and `Jenkinsfile`.
Every external action uses a full 40-character commit SHA; every third-party
image in `container.image`, job or service `image`, Jenkins
`docker.image(...)` or a `docker://` action uses `name@sha256:` followed by 64
hexadecimal digits. The maintained `casjaysdev/{image}:latest` images are used
unpinned, `casjaysdev/blood:latest` being the Blood toolchain image, and so are the
Debian-based images a script that needs bash runs in (`python:slim`,
`node:slim`, `debian:stable-slim`). Dockerfile `FROM` lines and Compose files
follow the container rules of this specification and are outside this check.
An unresolved variable-based image reference in a workflow is a failure.

**Per-provider notes:**

- GitLab: `secret-scan` runs as a docker job using the verified digest for `trufflesecurity/trufflehog` with `GIT_DEPTH: 0`; `image-scan` uses the verified digest for `aquasec/trivy`.
- Jenkins: `Security` stage uses `parallel {}`; truffleHog and Trivy each run via `docker.image(...).inside { ... }`.
- All providers: same gates, same severities, same exit conditions — no weaker subset on any provider.

### Secret Scan Job (truffleHog)

**`secret-scan` in `ci.yml` is a host-runner job (no `container:`, no `needs`) that runs `trufflesecurity/trufflehog`, pinned by SHA like every action, with `fetch-depth: 0` so the whole history is available. What it scans, and what blocks, depends on the event:**

| Event | Scope | Results that FAIL the job |
|-------|-------|---------------------------|
| Pull request | `base.sha` to `head.sha` | `verified` and `unknown` |
| Push to an existing branch | `event.before` to `event.after` | `verified` and `unknown` |
| New-branch push (`before` is all zeros), weekly schedule, manual run | The full history | `verified` only |

| Rule | Detail |
|------|--------|
| **Flag** | `--results=verified,unknown` or `--results=verified`, always with `--exclude-paths=.github/trufflehog-exclude.txt`. The old `--only-verified` flag is not used. `unknown` means verification was attempted and could not complete; `unverified` (checked and found inactive) is reported and does not fail the job |
| **Never `default_branch`** | `base` is never `repository.default_branch`: after a push it equals the pushed commit and truffleHog skips the scan ("BASE and HEAD commits are the same") |
| **Documentation examples** | `AI.md`, `IDEA.md`, `README.md` and `docs/` never contain a credential-shaped string. Connection strings use `{user}:{password}` placeholders; a flagged example is rewritten, not allowlisted, because a copied spec file is read-only in the projects that receive it |
| **Excluded paths** | `.github/trufflehog-exclude.txt` (the same path on every provider), passed as `--exclude-paths=.github/trufflehog-exclude.txt`. One regex per line, no comments (it is a data file). It lists ONLY files that are not production code: `^package\.lock$` (dependency hashes), `(^|/)testdata/` (test fixtures) and `^AI\.md$` (the read-only copy of this specification, which carries example values; the template repository scans the original itself). Source, test code, docs, configuration and the exclude file itself are never listed. Adding a path needs a reason in the commit message. Everything else is handled by the placeholder rule or the allowlist below |
| **Test fixtures** | Fixtures live ONLY in `testdata/` (the one directory the exclude file lists). Their values are obviously fake (`EXAMPLE`, `xxxx`, `{placeholder}`) and never a real credential, because that directory is not scanned. A test that needs a credential-shaped string builds it at run time in the test code, which IS scanned |
| **Allowlist** | Only a reviewed true false positive in project code or a test fixture, with truffleHog's inline `trufflehog:ignore` comment on that line. There is no root config file for it |
| **Other providers** | GitLab and Jenkins run the same contract in Docker: `trufflehog git file://. --since-commit HEAD~1 --results=verified,unknown --exclude-paths=.github/trufflehog-exclude.txt --fail` for a range, `trufflehog git file://. --results=verified --exclude-paths=.github/trufflehog-exclude.txt --fail` for the full history |

## Post-Push CI Verification

`act --list` and a local `make test` pass only prove the workflow's syntax/job graph is valid and the code works in the local environment — they are not the real CI build. Every push to `main` triggers a real CI run on the provider's infrastructure with real secrets, real matrix jobs, and the real `casjaysdev/blood:latest` toolchain image; any of those can fail even when every local check passed. Treating "local checks passed" as equivalent to "the build is green" is itself a bug.

After every push, check the triggered run's status:
- **GitHub**: `gh run list --branch {branch} --commit {sha} --limit 1` then `gh run watch {run-id} --interval 60 --exit-status` (or one `gh run view {run-id} --json status,conclusion`)
- **GitLab**: `curl -qsSf -H "PRIVATE-TOKEN: $GITLAB_TOKEN" ".../repository/commits/{sha}/statuses"`
- **Gitea / Forgejo**: `curl -qsSf -H "Authorization: token $TOKEN" ".../commits/{sha}/status"`
- **Jenkins**: read the job's `lastBuild/api/json` for `result` (no faster than every 60 seconds)

Build failed → this is a bug, not a note for later; diagnose the root cause and fix it with a follow-up commit — never leave the default branch red. Build pending/running → the task is not done yet; wait as "Waiting for CI" below says (never a tight polling loop). No CI config in the project → this step is a no-op.

**Waiting for CI (rate-limit safe).** A run takes minutes to tens of minutes, and every status call counts against the provider's API limit (GitHub allows 5,000 authenticated requests an hour, and `gh run watch` polls every 3 seconds by default), so the wait is ONE bounded wait, never a loop of status calls:
- **Find the run once:** `gh run list --branch {branch} --commit {sha} --limit 1`; the run normally appears within seconds, so retry that lookup at most 3 times, 15 seconds apart, and then stop and report "no run was triggered".
- **Then one long wait, in the background:** `gh run watch {run-id} --interval 60 --exit-status` started as a tracked background task whose exit wakes the work (its exit code is the result), or, with no `gh`, one `curl` status call every 60 seconds or slower. Never `gh run view` or `curl` in a loop shorter than 60 seconds, never several waits for one push, and never a wait for a run that cannot exist (a `[skip ci]` commit, a documentation-only push, a project with no CI config).
- **Budget:** at most about 30 status calls for one run. If the run is still going after the budget, report it as running with its URL and stop; do not keep polling.
- **Rate limit hit:** a `403` or `429` (or `gh api rate_limit` showing `remaining` near 0) ends the wait immediately: report the reset time and do not retry before it. Several repositories pushed in one task are checked one after another, once each, and only the latest push of a repository is checked.
- **Result:** one final `gh run view {run-id} --json status,conclusion,url` after the watch returns (or the last status call); a failure is then diagnosed from that run's failed-job log, fetched once.

## Suggested CI Steps

CI runs every Blood step inside `casjaysdev/blood:latest`. CI MUST NOT install a Blood toolchain on the runner and call `blood` directly — and MUST NOT run quality-gate commands inside the runtime image (`docker/Dockerfile`), which contains only the final binary. Use `casjaysdev/blood:latest` for all build, test, lint, and vet steps.

**Single time source (all providers — GitHub Actions, Gitea/Forgejo, GitLab CI, Jenkins):** every CI job that builds binaries or images captures `BUILD_EPOCH="$(date -u +%s)"` exactly once (GitHub / Gitea / Forgejo: `echo "BUILD_EPOCH=${BUILD_EPOCH}" >> "$GITHUB_ENV"`; GitLab CI and Jenkins: a shell/environment variable set at the top of the stage). Every ldflags string passes `-X 'main.BuildEpoch=${BUILD_EPOCH}'`, every image build that ships passes `--build-arg BUILD_EPOCH="${BUILD_EPOCH}"` (an image-scan build ships nothing and uses `--pull --no-cache` instead), and `BUILD_DATE` is only ever derived from it — `BUILD_DATE="$(date -u -d "@${BUILD_EPOCH}" +%Y-%m-%dT%H:%M:%SZ)"` — where an OCI `org.opencontainers.image.created` annotation needs it. `BUILD_DATE` is never independently captured and never embedded via ldflags.

### Required Concurrency and Retention Headers

Every push/PR workflow (`ci.yml`) MUST declare:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

Release workflows (`release.yml`) MUST use `cancel-in-progress: true` — a newer tag push supersedes the in-flight release build, so the superseded run should be cancelled rather than left to finish.

Every `actions/upload-artifact` step MUST set a finite `retention-days`:

```yaml
- uses: actions/upload-artifact@043fb46d1a93c77aae656e7c1c64a875d1fc6a0a  # v7.0.1
  with:
    name: {project_name}-${{ matrix.target }}
    path: binaries/
    # release-job artifacts may use up to 30; build-job CI artifacts use 7
    retention-days: 7
```

```bash
# Prepare output directory for release artifacts (binaries, checksums, SBOM)
mkdir -p binaries

run_blood() {
  docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
    -v "$PWD":/app -w /app -e VERSION -e COMMIT_ID -e BUILD_EPOCH -e OFFICIAL_SITE \
    casjaysdev/blood:latest sh -c "sh scripts/gen.sh && blood pkg fetch && $1"
}

# Run quality gates inside casjaysdev/blood:latest
run_blood 'blood check && blood lint && blood test'

# License attribution is reviewed by hand against package.lock ("Automated License Checking")

# VERSION comes from the CI version rule (release = pushed tag with a leading v or V stripped); never from release.txt
# Build statically linked release binaries (one per required target; add declared targets from "Build Matrix")
for PAIR in amd64:x86_64-unknown-linux-musl arm64:aarch64-unknown-linux-musl; do
  ARTIFACT="{project_name}-linux-${PAIR%:*}"
  run_blood "blood build {internal_name}.main --release --target ${PAIR#*:} -o binaries/$ARTIFACT"

  # Verify static linkage
  docker run --rm --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
    -v "$PWD":/app:ro -w /app casjaysdev/blood:latest \
    sh -c "ldd binaries/$ARTIFACT 2>&1 | grep -qE 'not a dynamic executable|statically linked'"
done

# Generate the SBOM (CycloneDX JSON) — published alongside the release artifacts.
run_blood 'sh scripts/sbom.sh "binaries/{project_name}-bom.json"'

# Consolidated sha256.txt/sha512.txt over every release asset in the dir — the file
# list is pre-captured so both checksum files cover the identical asset set and
# never hash each other or themselves; the updater downloads sha256.txt and
# verifies the matching line before installing
( cd binaries && FILES="$(ls)" && sha256sum $FILES > sha256.txt && sha512sum $FILES > sha512.txt )
```

For GUI smoke tests in CI, use a virtual X server (e.g., `Xvfb`) and a headless Wayland compositor (e.g., `cage`, `weston --backend=headless`) **inside** the container or as a sidecar service — both backends MUST be exercised, not just one.

**GUI verification needs no desktop on the development machine, and is never left open for lack of one.** Native window behavior (start, layout, resize, input, theme) is verified in a container (or an Incus VM) on a virtual display, on both backends:

- **X11:** `Xvfb`; resize with `xdotool windowsize`, read the result with `xdotool getwindowgeometry`, capture with ImageMagick `import -window root`.
- **Wayland:** `sway` with `WLR_BACKENDS=headless`, `WLR_RENDERER=pixman` and `WLR_LIBINPUT_NO_DEVICES=1`; resize with `swaymsg resize set`, read the result from `swaymsg -t get_tree`, capture with `grim`. The packaged `sway` binary carries a file capability, so this container runs with `--cap-add SYS_NICE`.
- **Rendering** is software (Mesa: `mesa-dri-gallium`, `mesa-vulkan-swrast`). The toolchain image carries these tools; one it lacks is installed in the disposable test container.

Assert the window geometry after each resize and look at the screenshots. Real GPU drivers and the macOS and Windows window systems are outside this: the report says so, and no task stays open for them.

## Workflow Error Messaging

Use `::error::` workflow commands for validation failures — they appear as red annotations on the Actions summary page, not just buried in logs:

```bash
echo "::error::Tag 'foo' does not exist in this repository"
echo "::error file=.github/workflows/release.yml,line=12::message tied to a source location"
```

Always write messages so a developer reading only the step name + message understands what failed and what to do next.

**Generated-text guard.** A workflow that builds its own notes or description file checks it before publishing, so an unexpanded variable can never reach a release:

```yaml
- name: Guard generated text
  run: |
    if grep -nE '\$\{|\{\{|\{(project_name|project_org|version)\}' RELEASE_NOTES.md; then
      echo "::error::RELEASE_NOTES.md still contains an unexpanded variable or placeholder. Build it with an unquoted heredoc or printf so shell variables expand."
      exit 1
    fi
```

## Release Pre-flight Validation

The GitHub Releases API returns HTTP 422 `"tag_name is not a valid tag"` when the tag does not exist at API call time or is malformed. The correct fix is for the **release job to own the tag** — delete it if it exists, then recreate it at the current HEAD. This ensures the tag always exists and points to the right commit, and makes the workflow idempotent.

The `release` job already has `contents: write` to push assets — this covers tag push as well.

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1  # v7.0.1
  with:
    # required: full history needed to inspect and push tags
    fetch-depth: 0

- name: Ensure release tag
  env:
    CONTEXT_REF: ${{ github.ref }}
  run: |
    ref="${CONTEXT_REF}"
    if [[ "$ref" != refs/tags/* ]]; then
      echo "::error::release.yml triggered on non-tag ref '$ref'. Releases require a tag push (refs/tags/{tag})."
      exit 1
    fi
    tag="${ref#refs/tags/}"
    if ! [[ "$tag" =~ ^[vV]?[0-9]+\.[0-9]+\.[0-9]+$ ]]; then
      echo "::error::Tag '$tag' is not a stable release tag (MAJOR.MINOR.PATCH, optional leading v or V)."
      exit 1
    fi
    if printf '%s' "$tag" | grep -qP '[[:space:][:cntrl:]]'; then
      echo "::error::Tag '$tag' contains whitespace or control characters and is not a valid GitHub tag name."
      exit 1
    fi
    # Delete existing tag (local + remote) then recreate at current HEAD
    git tag -d "$tag" 2>/dev/null || true
    git push origin ":refs/tags/$tag" 2>/dev/null || true
    git tag "$tag"
    git push origin "refs/tags/$tag"
    echo "Tag '$tag' ensured at $(git rev-parse HEAD)"
```

## Release Integrity

Tagged/manual releases should publish:
- binaries/packages
- aggregate `sha256.txt` and `sha512.txt` manifests covering every other published asset; neither manifest is included in either list
- release notes
- SBOM (`CycloneDX` from `scripts/sbom.sh`; `SPDX JSON` is acceptable if a project chooses that format instead) — always
- provenance / attestation — when the release platform supports it

If signing or attestation is required but keys/permissions are unavailable, stop and ask instead of faking compliance.

---

# PART 11: DOCUMENTATION & LICENSE

## README Minimum Sections

- Badges (linked — see Badges rule below)
- About
- Features
- Installation
- Usage
- Mode behavior for the surfaces declared in IDEA.md; include a GUI section only when GUI is declared, and that section MUST cover both X11 and Wayland
- Configuration
- Development (MUST document the Docker-based workflow — no host blood invocations)
- Testing (MUST show Docker-wrapped commands; GUI tests show X11 and Wayland forwarding when GUI is declared)
- License

### Badges

**Every badge MUST be a linked badge** — `[![alt](image_url)](link_url)` is the only valid form. A bare `![alt](image_url)` with no wrapping link is never acceptable. Each badge links to the resource it represents:

| Badge | Links to |
|-------|----------|
| CI / build status | CI runs page — detect platform: `.github/workflows/*.yml` → GitHub Actions; `.gitea/workflows/*.yml` → Gitea/Forgejo; `.gitlab-ci.yml` → GitLab CI; `Jenkinsfile` → Jenkins |
| Release / version | Releases page |
| License | `LICENSE.md` |
| Docs | Documentation site URL |

Never use a GitHub Actions badge for a GitLab or Gitea project — the CI badge must match the actual hosting platform.

**Badge Templates by Platform:**

```markdown
# GitHub Actions
[![CI](https://github.com/{project_org}/{project_name}/actions/workflows/ci.yml/badge.svg)](https://github.com/{project_org}/{project_name}/actions/workflows/ci.yml)

# Gitea/Forgejo Actions
[![CI](https://git.example.com/{project_org}/{project_name}/actions/workflows/ci.yml/badge.svg)](https://git.example.com/{project_org}/{project_name}/actions)

# GitLab CI
[![Build](https://gitlab.com/{project_org}/{project_name}/badges/main/pipeline.svg)](https://gitlab.com/{project_org}/{project_name}/-/pipelines)

# Jenkins
[![Build](https://jenkins.example.com/buildStatus/icon?job={project_org}/{project_name})](https://jenkins.example.com/job/{project_org}/job/{project_name}/)
```

**Release/License/Docs badges also adapt to platform (the Docs row links to the docs host when one answers, else to the repository's `docs/`, see the docs-badge rule below):**

```markdown
# GitHub
[![Release](https://img.shields.io/github/v/release/{project_org}/{project_name})](https://github.com/{project_org}/{project_name}/releases)
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
[![Docs](https://readthedocs.org/projects/{rtd_project}/badge/?version=latest)](https://{rtd_url})

# GitLab
[![Release](https://gitlab.com/{project_org}/{project_name}/-/badges/release.svg)](https://gitlab.com/{project_org}/{project_name}/-/releases)
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
[![Docs](https://readthedocs.org/projects/{rtd_project}/badge/?version=latest)](https://{rtd_url})

# Gitea/Forgejo (use shields.io with custom endpoint or static badge)
[![Release](https://img.shields.io/badge/dynamic/json?url=https://git.example.com/api/v1/repos/{project_org}/{project_name}/releases/latest&query=$.tag_name&label=release)](https://git.example.com/{project_org}/{project_name}/releases)
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
[![Docs](https://readthedocs.org/projects/{rtd_project}/badge/?version=latest)](https://{rtd_url})

# {rtd_project} and {rtd_url} - Use one of:
#   {project_org}-{project_name} / {project_org}-{project_name}.readthedocs.io
#   {project_name} / {project_name}.readthedocs.io
#   Custom project name / {custom_rtd_address}
```

**License badge:** `LICENSE.md` holds two licenses and the attributions ("Licensing Policy"), so GitHub shows "View license" rather than one name; that is expected. The badge states both:

```markdown
[![License](https://img.shields.io/badge/license-MIT%20source%20%7C%20GPL--3.0%20binaries-blue.svg)](LICENSE.md)
```

**Docs badge — Read the Docs when it answers, else the repository's `docs/`:**

| Docs Platform | Badge |
|---------------|-------|
| ReadTheDocs | `[![Docs](https://readthedocs.org/projects/{project_org}-{project_name}/badge/?version=latest)](https://{project_org}-{project_name}.readthedocs.io)` |
| GitHub Pages | `[![Docs](https://img.shields.io/badge/docs-GitHub%20Pages-blue)](https://{project_org}.github.io/{project_name})` |
| Self-hosted | `[![Docs](https://img.shields.io/badge/docs-online-blue)]({docs_url})` |
| Repository | `[![Docs](https://img.shields.io/badge/docs-repository-blue)]({repo_url}/tree/{default_branch}/docs)` (the provider's own tree URL form) |
| None | **Do not add docs badge** (private repository and no docs host) |

## LICENSE.md Requirements

`LICENSE.md` is the canonical attribution document. It MUST contain:

1. **The source and binary licenses**: the `# 1. Source Code` (MIT, with the project's copyright line) and `# 2. Built Binaries` (GPL-3.0-or-later) parts of "Licensing Policy"
2. **Third-party dependency attributions** — for every direct and transitive package in `package.lock` whose license requires attribution (MIT, BSD-2/3-Clause, Apache-2.0, ISC, MPL-2.0, Zlib, BSL-1.0, LGPL, GPL, Unicode-DFS-2016, etc. — i.e., everything except true public domain). Public-domain / CC0-1.0 packages SHOULD still be listed for transparency
3. **Verbatim NOTICE / COPYING / LICENSE preservation** — preserve upstream notice files verbatim whenever the upstream license requires it. Two common triggers: (a) packages that vendor C code (for example, packages that vendor third-party native code) — preserve the upstream C project's NOTICE / COPYING / LICENSE alongside the package's own license; (b) Apache-2.0 dependencies that ship a NOTICE file — preserve verbatim
4. **Shipped asset notices** — fonts, icons, theme data, sample data, locale catalogs, and other shipped assets; each shipped asset's license/attribution as required by its source
5. **Generation banner** — a header comment recording which tool generated the third-party section and from which `package.lock` revision, so reviewers can tell at a glance whether the file is current

**Rule:** `LICENSE.md` is generated, not hand-written, for the third-party section (see "License Compliance" below). The source and binary license parts and the upstream NOTICE preservation pieces are hand-written and MUST be merged with the generated section, not overwritten by it.

## Embedded Datasets and Content (Provenance Before Embedding)

**Embedded data.** `src/data/` holds the static data files embedded in the binary: JSON, plain text, Markdown, man pages (`.1` to `.9`), CSV, YAML and other non-executable data the program reads, in subdirectories as needed (for example `src/data/man/1/`, `src/data/man/2/` and `src/data/man/7/`), and the whole tree is embedded. It never holds source code, secrets, security databases or anything written at run time. Translation catalogs are the one exception to the location: they stay with the i18n package in `src/common/i18n/locales/`.

**Provenance applies to licensed works, not to data.** A licensed work is something distributed under its own license or terms that the project ships: a font, an icon set, an image, sound or video asset, a GeoIP-style database, a published dataset or corpus, a third-party translation catalogue, or code. Only a licensed work has provenance to document. Everything else is used as given (`src/data/**`, test fixtures, sample data and any content the owner supplies, copied or exported from web pages included): no provenance record, license or permission check, ownership question or `source` key, ever. The owner supplying it is the authorization, and the AI never asks about it.

| For a licensed work | Rule |
|----------|------|
| **Source and item-level license** | Record origin, author or publisher, version, license identifier and text/reference, retrieval date, and modifications for each independently licensed item (including each page in a multi-source corpus) |
| **Terms** | Verify the license permits this exact copying, modification, packaging, and redistribution. Independent content may keep its own license when distributed separately; attribution alone does not grant permission |
| **Attribution** | The notice the terms require (author, license, link, changes made) |
| **Record** | In the project's third-party notices (`LICENSE.md`, "Third-Party Licenses") and on the attribution surface (`/server/about`, or the README when the project has no web page) |
| **Per-record provenance** | When records come from several sources, every record or file carries a `source` key that names its entry in the third-party notices |
| **Unknown or unusable terms** | A licensed work the AI would obtain itself, whose license is unknown or forbids redistribution, is not used: the AI takes another or writes original content |
| **Generated content** | Content the AI writes at the owner's direction is the owner's, is listed under "Original content" on the attribution surface, and names no third party and never an invented source |
| **Project translations** | Strings translated for the project under the localization rule (by the AI or a human translator, "Localization and Translation" → "Translating") are the project's own work and need no source record; a human translator's pull request is under the project license. A translation copied from another project, a service or a third-party catalogue is third-party content and follows every row above |

## Licensing Policy

**This section is the one definition of the project's licensing.** Every other mention of a license in this document refers to it, and where one differs, this section wins.

### Three Licenses, Three Parts of `LICENSE.md`

| Part of `LICENSE.md` | Covers | License |
|----------------------|--------|---------|
| `# 1. Source Code` | This repository's own files | MIT (a standalone script project uses WTFPL) |
| `# 2. Built Binaries` | Every binary built from the repository, and every image, package and installer that holds one | GPL-3.0-or-later; AGPL-3.0-or-later when it includes an AGPL dependency |
| `# 3. Attributions` | Third-party code, data, fonts, icons and other content | Each its own license |

```markdown
# 1. Source Code

MIT License

Copyright (c) {year} {project_org}

(the MIT License text, verbatim)

# 2. Built Binaries

The binaries built from this repository, and the images and packages that hold them, are
distributed under the GNU General Public License, version 3 or later (GPL-3.0-or-later).
The source of each release is the tag it was built from: {repository_url}

(the GPL-3.0 text, verbatim)

# 3. Attributions

(shipped assets, upstream NOTICE files and every third-party dependency with its license)
```

- `distribution_license` (IDEA.md `## Project variables`) is the binary's license: unset means `GPL-3.0-or-later`. Image labels, package metadata and release notes name it. Source manifests and source file headers keep `MIT`.
- The source of every released binary is public at its release tag.
- An AGPL build shows a link to its source in the running application.

### Dependency Licenses

Record each direct and resolved package's exact name, revision, SPDX license,
copyright notice, source URL, and required notices in `LICENSE.md`. Check the
actual package source and license text whenever the dependency graph changes.
A package lock records resolution; it does not verify license compatibility,
known vulnerabilities, or supply-chain safety. Do not claim that `blood pkg`
performs those checks.

## License Compliance

The source and binary licenses are documented in `LICENSE.md`. For every
resolved dependency in `package.blood` and `package.lock`, inspect the actual
source repository and license text, then record the exact package name,
resolved revision, SPDX identifier, copyright notice, and required license
text in `LICENSE.md`.

The Blood package manager does not provide an automated license report or
vulnerability audit. `blood pkg lock` validates the pinned package
commands that claim to scan licenses or vulnerabilities. Re-review licenses
whenever a package is added, removed, or updated.

## Embedded Assets

**The released binary is self-contained: every template, stylesheet, script, image, font, locale and schema is inside it.** No asset-embedding directive was found in Blood (researched 2026-12; check again first, and use one when it exists), so the build generates source: a generator step, run by the Makefile and CI before `blood build`, writes each file of the asset directories into a Blood module (`src/gen/assets.blood`) as a byte-string constant with its path, content type and SHA-256. The generated files are never edited and never committed.

- The application reads assets only through that module, never from the source tree.
- A test checks that every asset file has an entry whose bytes match.
- The release check runs the built binary from an empty directory.

### LICENSE.md Layout

`LICENSE.md` has two regions:

```markdown
<!-- HAND-WRITTEN: the three parts of "Licensing Policy", upstream NOTICE files, embedded asset notices -->

# 1. Source Code

(MIT text here)

# 2. Built Binaries

(GPL-3.0-or-later statement, source location and GPL-3.0 text)

# 3. Attributions

## Embedded Assets

(font / icon / locale attributions here)

## Upstream NOTICE Files

(verbatim NOTICE / COPYING from any vendored C dependency)

<!-- GENERATED: third-party package attributions -->
<!-- Maintain package attributions from actual source and license files. -->

# Third-Party package Attributions

(manually reviewed dependency attribution records)
```

The generated region is regenerated on every dependency change. The hand-written region is preserved across regenerations. The header line names the lock file and nothing else that varies: it carries no commit hash (a commit cannot contain its own hash) and no date, so a regeneration without a dependency change is byte-identical and the drift check compares the whole region. The tool writes the header itself (`LICENSE.md attribution section` emits it as its first line).

### User-Visible Attribution Surface

Embedded license data MUST be reachable by the user at runtime, not just shipped in the source repo:

- **CLI**: `--licenses` (alias: `--credits`) prints the full `LICENSE.md` from the embedded copy to stdout
- **TUI**: a "Licenses" / "Credits" entry in the help / about screen, scrollable
- **GUI**: an "About → Open Source Licenses" entry that opens a scrollable view of the full text

All three surfaces read the same `LICENSE.md` content, embedded in the binary (PART 0 → "Runtime Assets"). The version, commit ID, and build date (derived from `BUILD_EPOCH` via `build_date()`, PART 6) are shown alongside.

### CI Gate (mandatory)

The canonical CI invocation lives in PART 10 → "Suggested CI Steps" (the `blood pkg lock` command and provider-native workflow validation). This section defines the **policy**; PART 10 owns the script template. Do not duplicate the commands here when editing — keep PART 10 as the single source.

Drift between `package.lock` and the generated section of `LICENSE.md` is a CI failure, not a warning. The lockfile is the source of truth for what licenses we ship, and `LICENSE.md` MUST match it.

## Documentation Style

- Keep docs precise and operational
- Prefer command snippets that actually match the Blood project layout
- If GUI/TUI/CLI differ in behavior, document the differences explicitly

---

# PART 12: CHECKLISTS

## Bootstrap Checklist

- [ ] `IDEA.md` exists
- [ ] `IDEA.md` has `## Project description`
- [ ] `IDEA.md` has `## Project variables`
- [ ] `IDEA.md` has `## Business logic`
- [ ] `project_name`, `project_org`, `internal_name`, and `internal_org` exist
- [ ] If a pre-existing `CLAUDE.md` or `.claude/CLAUDE.md` existed, project-specific content was migrated into IDEA.md
- [ ] `CLAUDE.md` / `.claude/CLAUDE.md` are short loaders, not duplicate specs
- [ ] `AGENTS.md` exists at project root as an exact copy of `CLAUDE.md` (real file, not a symlink)
- [ ] `.claude/memory/` directory exists (with an empty `MEMORY.md` index if no entries yet) and is committed, not gitignored
- [ ] `release.txt` is read only by the Makefile for local builds
- [ ] `site.txt` exists only if there is a real official site URL
- [ ] `docker/Dockerfile` (always, when project ships a container), `docker/Dockerfile.dev` (project-specific — when a debug-mode image is shipped), `docker/docker-compose.yml`, `docker/docker-compose.dev.yml`, `docker/docker-compose.test.yml`, and `docker/rootfs/usr/local/bin/entrypoint.sh` exist as needed; `Dockerfile` is the runtime image
- [ ] `.dockerignore` exists at project root with Blood-specific entries (generated output directories, plus the standard exclusions from `dockerfile_conventions.md` → ".dockerignore")
- [ ] `docker/Dockerfile.build` does not exist unless a genuine custom need justifies it (then `FROM casjaysdev/blood:latest`, the reason in a comment at its top) — Blood projects use `casjaysdev/blood:latest` by default
- [ ] If IDEA.md documents a `*-sys` exception requiring system dev libs at build time, only the minimum set needed by that package is added to the image — by default the image carries no GUI-stack C dev libs (PART 0 → "Blood-Only Application")
- [ ] If GUI is in scope, X11 and Wayland forwarding sample commands are documented and work against real Xorg/XWayland and Wayland sessions
- [ ] `Blood toolchain pin in package.blood` pins the toolchain; `documented Blood release flags` remaps paths and sets the documented release flags for each supported target; do not assume static linkage
- [ ] build uses only release options documented for the latest Blood release
- [ ] Repo has `assets/` (build-time source) and a generator step that embeds it in the binary ("Embedded Assets")
- [ ] No source files in any language other than Blood contribute to the binary (small Docker shell helpers excepted)
- [ ] `Makefile` exists with exactly the targets `build`, `release`, `docker`, `test`, `lint`, `clean`, `help`
- [ ] `LICENSE.md` contains the manually reviewed third-party attribution section
- [ ] no scanner or SBOM generator is assumed to be pre-installed in the build image
- [ ] `package.blood` follows the current Blood manifest schema; repository and license metadata are recorded in repository files
- [ ] `LICENSE.md` records source and binary licenses, upstream notices, shipped asset notices, and reviewed dependency attributions

## Implementation Checklist

- [ ] `ci.yml` and `release.yml` use `container: image: casjaysdev/blood:latest` — no `ensure-build-image` pre-flight, no `build-toolchain.yml` (a justified `docker/Dockerfile.build` replaces this with its pulled `:build` image)
- [ ] Core logic is shared across the GUI, TUI and CLI surfaces declared in IDEA.md
- [ ] Runtime mode auto-detect follows GUI → TUI → CLI priority among the surfaces declared in IDEA.md
- [ ] If GUI is declared, it is not auto-selected in SSH/MOSH/remote-shell contexts
- [ ] If GUI is in scope, both X11 and Wayland backends are supported and runtime-selected
- [ ] GUI display support uses documented Blood packages for each required backend; runtime dependencies are recorded for shipped artifacts
- [ ] If TUI is declared, it is avoided for `TERM=dumb`, non-TTY, and plain-output contexts
- [ ] If CLI is declared, it works for non-interactive/scripted use
- [ ] If CLI is declared, `--shell completions` and `--shell init` work in every supported shell, and completion works in any position and order
- [ ] Privilege escalation is optional and explicit-request only
- [ ] Config/data/cache/log paths use per-user defaults unless system scope was explicitly requested
- [ ] One stable temp root is `${TMPDIR:-$HOME/.local/tmp}/{project_org}/{internal_name}/`; build, test, and CI reuse the canonical Blood caches, and run-specific children are removed after use
- [ ] Every asset is embedded, for offline use
- [ ] Dependencies are pure Blood where a viable pure-Blood package exists (PART 5 → "Dependencies and Security"); native FFI boundaries are justified in IDEA.md and reviewed
- [ ] `blood pkg info <package>` was reviewed — no surprise transitive `*-sys` dependencies
- [ ] Every AGPL code dependency has the required license review and scoped exception; `distribution_license` reflects the actual application distribution license only when that license changes (PART 11 → "License Compliance")
- [ ] Each declared interactive surface exposes licenses: CLI `--licenses`, TUI "Licenses" entry, GUI "About → Open Source Licenses" — all reading the same `LICENSE.md` content from the embedded copy
- [ ] App runs end-to-end without network access or first-run downloads, with every asset embedded
- [ ] No plugin or runtime extension loading from disk unless IDEA.md defines a hardened plugin contract
- [ ] `release.txt` / `site.txt` precedence is preserved
- [ ] Docs and examples use blood/Blood terminology — wrapped in Docker invocations
- [ ] No build/test/run instructions tell the user to invoke blood on the host
- [ ] If IDEA.md declares an RFC protocol daemon: the PART 14 daemon checklist passes
- [ ] The instance model of "Instance Models" is implemented: a single-instance app hands a second launch to the running one; many-instance apps write shared state atomically
- [ ] If IDEA.md declares a local client/server (IPC) split: sockets live in `$XDG_RUNTIME_DIR/{project_name}/` with `0700`/`0600` modes, the main-socket registry model is implemented, and no TCP listener exists (PART 2 → "Local Client/Server (IPC) Mode")
- [ ] Keep project work inside `{project_dir}`; paths outside it are not governed by this template, and must not be inspected or changed as a workaround
- [ ] Research uncertain or changing facts using current authoritative documentation, standards/RFCs, release notes, security advisories/CVEs, or other relevant sources before deciding
- [ ] Declared RFC protocol daemons use the conventional service log filenames and applicable RFC/ecosystem formats; configurable format selection is provided where multiple formats exist, and routine protocol failures do not create per-request webhooks or operator alerts
- [ ] Default executable identity is `{project_name}`; an explicit IDEA.md rename is reflected consistently in the executable and its help/version identity, and any separately declared `{project_name}-agent` keeps its documented role name
- [ ] Report completion only after all applicable AI.md requirements and IDEA.md features are implemented, all required tests and validation gates pass, and the change is committed; never skip or weaken a gate to make it pass

## Quality Checklist

All gates run inside the project Docker image — never on the host.

**Commit-time lint gate:** the primary session runs the linter, through the project's configured gate runner if it has one:

```bash
docker run --rm \
    --name "${PROJECT_NAME}-$(head -c6 /dev/urandom | od -An -tx1 | tr -d ' \n' | cut -c1-8)" \
    -v "$PWD":/work -w /work casjaysdev/blood:latest \
    blood lint
```

Do not delegate this gate: lint-agent reports do not count. Fix every finding and
rerun the lint gate until it passes.

- [ ] `blood lint` (Docker-wrapped)
- [ ] `blood test` (Docker-wrapped)
- [ ] `blood check` (Docker-wrapped)
- [ ] `blood pkg lock` completes and the resulting `package.lock` is committed (Docker-wrapped)
- [ ] `manual license inventory review` output matches the generated region of `LICENSE.md` (Docker-wrapped diff check)
- [ ] If GUI is in scope: smoke test exercised under both X11 and Wayland forwarding
- [ ] Tests cover every new or changed observable behavior required by the spec; no test or gate is skipped or weakened to make it pass

## Security Checklist

- [ ] No hidden telemetry
- [ ] No secrets in logs
- [ ] `.github/trufflehog-exclude.txt` exists and lists only `AI.md`, `package.lock` and the fixtures directory `tests/fixtures/` (plus any other non-production file, with a reason in its commit)
- [ ] No automatic privilege escalation
- [ ] No unsafe downloaded-code execution
- [ ] Dependency/license/security checks remain enabled

## No Migrations and Reset Checklist

- [ ] The migration list and its runner exist, with a fixture test, and the list is empty: no migration step, conversion, backfill or legacy key handling ("No Migrations")
- [ ] Every table is written in its final form; no `ADD COLUMN` older than the reset cutoff
- [ ] The version is recorded at first run as `spec_version`
- [ ] The reset exists only when `SPEC.md` sets `app_reset` truthy or a `reset_floor`; `AppReset`, `AppResetCutoff` and `AppResetFloor` are build-time constants and a test fails when they disagree with `SPEC.md`; an install older than the floor is reset with `app_reset` off
- [ ] A database is SQLite in `{data_dir}/db/`

## Release Checklist

- [ ] CI version comes from the pushed tag (a leading `v` or `V` stripped); only the Makefile reads `release.txt`
- [ ] Official site comes from `site.txt` when present
- [ ] Release notes match actual changes
- [ ] Aggregate `sha256.txt` and `sha512.txt` manifests are published as release assets, covering every other artifact and excluding both manifests from their lists
- [ ] Each release includes the Blood executable, with every asset embedded, and any runtime library documented for its target
- [ ] When IDEA.md declares an agent, each supported target includes the separate `{project_name}-agent` executable; no separate CLI executable is published
- [ ] Target dependencies were inspected with tools supported by the selected Blood target guide
- [ ] `LICENSE.md` regenerated and committed if `package.lock` changed; CI license-drift check is green
- [ ] Release materials accurately identify the project license and separately licensed components; required copyleft, source, relinking, replacement, and notice obligations are met
- [ ] Artifact filenames identify the project and exact documented target without stripping ABI or vendor information
- [ ] Artifacts cover the supported target matrix declared in IDEA.md (default: `{project_name}-linux-{amd64,arm64}`; publish other documented targets only when CI builds and smoke-tests them)
- [ ] Every release publishes the SBOM that `scripts/sbom.sh` writes from `package.lock`
- [ ] Packaging metadata matches the GUI/TUI/CLI surfaces declared in IDEA.md

## Review Gates

These are constraints to check against AI.md, IDEA.md, project data and current authoritative sources, not automatic stop-and-ask triggers. Resolve them using the documented authority and type rules; ask only when a project-specific behavior choice remains undefined after that review. Irreversible changes require the confirmation defined by the applicable safety rules.

- required project variables cannot be proven
- migration would discard meaningful project-specific content
- privileged/system-wide action is needed but was not explicitly requested
- licensing or security policy conflict cannot be resolved from the spec
- requested behavior contradicts documented product scope in IDEA.md
- a proposed dependency would force a non-Blood source file into the build or an undocumented runtime library/asset into the release package
- a feature request implies a first-run download
- a proposed GUI toolkit only supports X11 or only supports Wayland — not both
- a proposed AGPL or unlisted-license code dependency — review its exact integration and obligations before adding it; independently bundled content follows the item-level provenance and license rules (PART 11 → "License Compliance")

## Success Criteria

A compliant Blood project following this specification:
- is driven by `IDEA.md` project variables while `AI.md` stays read-only
- preserves the governance/documentation discipline of this specification
- models a single-executable Blood application built around GUI / TUI / CLI surfaces (plus the conditional RFC protocol daemon mode of PART 14 and the conditional local client/server IPC mode of PART 2)
- ships exclusively Blood source code (small Docker shell helpers excepted)
- produces one default Blood application executable per target with the declared surfaces, including GUI/TUI/CLI together when IDEA.md declares a GUI; it adds a separate `{project_name}-agent` executable only when IDEA.md declares an agent
- includes a separate `{project_name}-agent` executable only when IDEA.md declares an agent
- runs end-to-end without network access or first-run downloads, with every asset embedded
- supports both X11 and Wayland on Linux and BSD when GUI is in scope, once Blood supports a static GUI there
- builds, tests, and runs only inside the project's Docker image — never on the host
- auto-selects GUI, then TUI, then CLI using environment-aware detection
- uses optional explicit privilege escalation only when requested
- uses Blood/blood tooling (via `make` targets and Docker) consistently across development, testing, and CI/CD

---

# PART 13: IDEA.md REFERENCE

**NEVER modify this PART. Read-only reference for IDEA.md structure.**

The canonical layout, variable rules, immutability constraints, and migration procedure are defined at the top of this file under "IDEA.md Required Layout" (the section preceding PART 0). PART 13 here is the worked-example reference — every example below uses the same three-section structure.

---

## IDEA.md Structure

Every IDEA.md has exactly three top-level sections, in this order:

1. `## Project description` — free-form prose: what the project is, who uses it, what problem it solves
2. `## Project variables` — `key: value` lines that provide the canonical values AI.md resolves for `project_name`, `project_org`, `internal_name`, `internal_org`, etc.
3. `## Business logic` — features, data models, user flows, trust boundaries, abuse cases, platform constraints, security assumptions (WHAT, not HOW)

See "IDEA.md Required Layout" at the top of this file for the authoritative rules: variable-key naming, the stable `internal_name` / `internal_org` rule, the missing-value setup flow, and the migration procedure for legacy `CLAUDE.md` files.

---

## IDEA.md Template

```markdown
## Project description

{Brief description of what this project does, its primary users, and what problem it
solves. Free-form prose, 1–3 paragraphs.}

## Project variables

project_name:     {project_name}
project_org:      {project_org}
# STABLE — equals project_name on first install; change only on an explicit rename or fork reset
internal_name:    {project_name}
# STABLE — equals project_org on first install; change only on an explicit rename or fork reset
internal_org:     {project_org}
app_name:         {App Display Name}
package_name:       {project_name}
official_site:    {full URL with scheme as the user gave it — or empty (the default; never invented)}
maintainer_name:  {Maintainer Name — defaults to {project_org} if unset}
maintainer_email: {maintainer@example.com — or empty; used only if set}

## Business logic

**Target users:**
- {User type 1}
- {User type 2}

**Surfaces (declare which apply — see PART 2 → "GUI/TUI/CLI Capability Rule"):**
- GUI: {yes / no — and on which platforms}
- TUI: {yes / no}
- CLI: {yes / no}

**Features:**
- **{Feature category 1}**: {brief description}
- **{Feature category 2}**: {brief description}

**Data models:**
- {Entity}: {fields and meaning, where stored}

**User flows:**
- {Flow}: {step 1 → step 2 → outcome}

**Business rules:**
- {Validation, constraint, invariant}

**Platform constraints:**
- {OS support, hardware requirements, display-server requirements}

**Trust boundaries & abuse cases:**
- {Untrusted input source → where it is validated / what trusts what}
- {Abuse case: what a hostile input or user could attempt → expected mitigation posture}

**Security exceptions:** {intentionally allowed security-sensitive choice + documented reason — or `none`}

**Outbound network use (if any — see PART 9 → "Security-First Design"):**
- {Remote service consumed, purpose, auth model}

**Stored data location (per-user — see PART 4 → "Path Rule"):**
- {What is stored at the per-user paths}

**License exceptions (always present — write `none` when no AGPL or vendored-C dep is used; see PART 11 → "License Compliance"):**
- {package, upstream license, rationale, `distribution_license` consequence if applicable}

### Terminology

{Only when the project has terms of its own; otherwise omit this subsection.}

| Term | Meaning | Not |
|------|---------|-----|
| {term} | {one sentence} | {words never used for it, or —} |
```

**Rules for the example contents above:**

- No implementation details — describe behavior, not algorithms or libraries. AI.md PARTs 0–11 define HOW; PART 12 verifies compliance.
- This specification targets GUI / TUI / CLI applications (PART 0 → "One Coherent Product").
- Cross-reference AI.md PARTs by number for any pattern that already exists there (Docker → PART 5, security → PART 9, license exceptions → PART 11, etc.).
- `internal_name` and `internal_org` are stable after first set and reset only on an explicit rename or at a fork's first setup (see "IDEA.md Required Layout" → Project variables rules).

---

## IDEA.md Examples

**Example 1: Notes (GUI + CLI, fully offline)**

```markdown
## Project description

A local-first notes application with a native GUI for daily use and a CLI for scripting.
Notes are stored on the user's machine — no cloud sync, no telemetry, fully offline.

## Project variables

project_name:     notes
project_org:      casjay
internal_name:    notes
internal_org:     casjay
app_name:         Notes
package_name:       notes
official_site:    https://notes.example.com
maintainer_name:  Jane Doe
maintainer_email: jane@example.com

## Business logic

**Target users:**
- Individual users wanting a fast, offline notes app
- Power users scripting note creation / search via shell

**Surfaces:**
- GUI: yes (Linux X11 + Wayland, macOS, Windows)
- TUI: no
- CLI: yes (`notes new`, `notes search`, `notes ls`)

**Features:**
- **Note management**: create, edit, archive, delete with markdown support
- **Search**: full-text search across all notes
- **Organization**: tag-based grouping; no folders
- **Export**: dump notes to a directory of `.md` files

**Data models:**
- Note: id, title, body (markdown), tags[], created_at, updated_at

**User flows:**
- Quick capture: Ctrl+N opens compose → write → Ctrl+S saves → return to list
- Search: Ctrl+K opens overlay → type → live-filter results

**Business rules:**
- Archive is reversible; delete is permanent
- All edits are local; no network
- Title can be empty; body cannot

**Platform constraints:**
- GUI requires X11 or Wayland on Linux and BSD (PART 0 → "X11 AND Wayland Are Both Required"); a static GUI there is not supported yet in Blood
- No internet access required; works fully offline (PART 0)

**Trust boundaries & abuse cases:**
- All data is local and owned by the user; the only untrusted input is imported markdown, which is parsed for rendering and never executed
- Abuse case: a crafted markdown file targeting the parser → memory-safe parsing, no HTML/script execution, size limit on import

**Security exceptions:** none

**Outbound network use:** none

**Stored data location (per-user):**
- Notes database: `~/.local/share/casjay/notes/db/notes.db`
- Config: `~/.config/casjay/notes/config.toml`
- Cache: `~/.cache/casjay/notes/`

**License exceptions:**
- `Blood SQLite package` with `bundled` feature for the local notes database. Pure-Blood alternative (`limbo`) is not yet stable for production; statically vendored SQLite C is acceptable per PART 0 → "Blood-Only Application" exception path. The binary stays GPL-3.0-or-later.
```

**Example 2: Feeds (TUI + CLI, consumes a remote API)**

```markdown
## Project description

A terminal-first RSS / Atom feed reader. Subscribes to feeds, fetches new items in the
background, and presents them in a keyboard-driven TUI. A `feeds` CLI exposes the same
operations for automation.

## Project variables

project_name:     feeds
project_org:      casjay
internal_name:    feeds
internal_org:     casjay
app_name:         Feeds
package_name:       feeds
official_site:
maintainer_name:  Jane Doe
maintainer_email: jane@example.com

## Business logic

**Target users:**
- Terminal-first users who follow many feeds
- Anyone wanting offline-friendly RSS reading without a hosted service

**Surfaces:**
- GUI: no
- TUI: yes (primary)
- CLI: yes (`feeds add`, `feeds sync`, `feeds export`)

**Features:**
- **Subscription**: add / remove / rename feeds; OPML import / export
- **Sync**: fetch all feeds in parallel; respect HTTP cache headers
- **Reading**: keyboard navigation; mark read / unread; star items
- **Filtering**: by feed, by tag, by unread state

**Data models:**
- Feed: id, url, title, last_etag, last_modified, last_synced
- Item: id, feed_id, guid, title, body, published_at, read, starred

**User flows:**
- Launch → background sync starts → pick a feed → arrow keys to navigate → Enter to read
- `feeds sync` from cron pulls new items without launching the TUI

**Business rules:**
- Items are deduplicated by GUID within a feed
- Sync respects ETag / Last-Modified to avoid re-fetching unchanged feeds
- Network failures degrade gracefully (read-only mode over cached items)

**Platform constraints:**
- TUI requires a TTY (PART 3 → "Smart Detect Rules"); for headless cron use the `feeds sync` CLI subcommand

**Trust boundaries & abuse cases:**
- Remote feed content (XML/HTML) is fully untrusted → hardened parsing, HTML sanitized to text, scripts and external resource loads never executed
- Feed URLs are user-supplied → fetched over HTTPS only; non-HTTP schemes refused; no credentials attached
- Abuse case: a hostile feed serving oversized or decompression-bomb responses → response size and time limits on sync

**Security exceptions:** none

**Outbound network use:**
- HTTPS GET to feed URLs the user adds. TLS via `Blood TLS` (PART 9 → "Security-First Design"). No telemetry, no tracking, no third-party analytics.

**Stored data location (per-user):**
- Feed / item database: `~/.local/share/casjay/feeds/db/feeds.db`
- Config: `~/.config/casjay/feeds/config.toml`
- Cache (article bodies, images): `~/.cache/casjay/feeds/`

**License exceptions:**
- `Blood SQLite package` with `bundled` feature for the local feeds database. Same rationale as the Notes example. The binary stays GPL-3.0-or-later.
```

**Example 3: dotctl (CLI only, manages dotfiles)**

```markdown
## Project description

A small CLI for managing user dotfiles: stow / unstow symlinks, version-pin individual
files, and verify that what is on disk matches what the user committed.

## Project variables

project_name:     dotctl
project_org:      casjay
internal_name:    dotctl
internal_org:     casjay
app_name:         dotctl
package_name:       dotctl
official_site:
maintainer_name:  Jane Doe
maintainer_email: jane@example.com

## Business logic

**Target users:**
- Developers managing dotfiles across multiple machines

**Surfaces:**
- GUI: no
- TUI: no
- CLI: yes (`dotctl link`, `dotctl unlink`, `dotctl status`, `dotctl diff`)

**Features:**
- **Link / unlink**: create or remove symlinks from a dotfiles repo into the user's home
- **Status**: report which managed files match, differ, or are missing
- **Diff**: show the diff between repo and on-disk versions
- **Atomic apply**: link operations are dry-run-able and reversible

**Data models:**
- ManagedFile: source_path (in repo), target_path (in home), state (linked / unlinked / divergent)

**User flows:**
- `dotctl status` shows the current state matrix
- `dotctl link --dry-run` previews what would change; `dotctl link` applies it

**Business rules:**
- Never overwrite a regular file without explicit `--force`
- Symlinks are created relative to the dotfiles repo so the home directory remains portable

**Platform constraints:**
- POSIX-style filesystem operations; if the latest Blood release supports NTFS symlinks, use its documented filesystem APIs. Creating them requires Developer Mode or elevated privileges; junctions are a separate mechanism.

**Trust boundaries & abuse cases:**
- Repo contents are the user's own but treated as untrusted path input: every target path is validated to resolve inside `$HOME`
- Abuse case: a repo entry attempting path traversal (`../../etc/...`) or a symlink escape outside `$HOME` → refused; nothing outside `$HOME` is ever written

**Security exceptions:** none

**Outbound network use:** none

**Stored data location (per-user — PART 4 → "Path Rule"):**
- Config: `~/.config/casjay/dotctl/config.toml`
- State (last known link map): `~/.local/share/casjay/dotctl/state.json`

**License exceptions:** none
```

---

# PART 14: RFC PROTOCOL SERVER / DAEMON MODE (CONDITIONAL)

**This PART applies only when IDEA.md `## Business logic` declares the project an RFC protocol server (daemon). If it does not, this PART is inert and adds no requirements.**

**Local client/server (IPC) applications — tmux/nvim-style Unix-socket splits — are NOT protocol daemons and never use this PART**; they are governed by PART 2 → "Local Client/Server (IPC) Mode".

## What This Mode Is

A protocol daemon is an infrastructure server in the tradition of nginx/httpd/caddy (HTTP), proftpd/vsftpd (FTP), postfix/exim (SMTP), dovecot (IMAP/POP3), squid (HTTP proxy), or bind/unbound (DNS). It is still a single-binary application under this specification — it is NOT an API server and NOT a web frontend server:

| Type | Speaks | Governing spec |
|------|--------|----------------|
| API server | JSON/REST over HTTP for its own API | the API server specification |
| Full-stack web server | its own HTML frontend + optional REST | the web server specification |
| **Protocol daemon (this PART)** | **a standard wire protocol, exactly as its RFC defines** | this specification + this PART |

**Every listening socket speaks a standard, RFC-governed wire protocol. The daemon never exposes an invented protocol, and never mixes non-protocol traffic (dashboards, JSON APIs, health endpoints) into protocol sockets.**

## IDEA.md Declaration

IDEA.md `## Business logic` MUST declare:
- that the project is a protocol server (daemon)
- every protocol implemented, with its governing RFC numbers
- which optional protocol extensions are in scope

Example:

```markdown
### Protocols

| Protocol | RFCs | Extensions |
|----------|------|------------|
| SMTP (MTA) | RFC 5321, RFC 5322 | STARTTLS (RFC 3207), AUTH (RFC 4954), 8BITMIME (RFC 6152) |
| Submission | RFC 6409 | — |
```

## RFC Conformance Rules

| Rule | Detail |
|------|--------|
| **The RFC is the contract** | Wire behavior implements the RFCs IDEA.md declares. RFC 2119/8174 key words apply: RFC MUST requirements are hard gates; any SHOULD-level deviation requires an IDEA.md entry with reasoning |
| **Never invent wire protocols** | No proprietary commands, replies, or framing on protocol sockets |
| **Extensions via the protocol's own mechanism** | ESMTP EHLO keywords, IMAP CAPABILITY, FTP FEAT, HTTP headers/upgrade — advertised through the protocol's negotiation, declared in IDEA.md |
| **Protocol constants from the RFC** | Reply codes, status codes, and grammar come from the RFC — never invented values |
| **Interop is the ground truth** | Conformance is verified against real-world clients, not only unit tests |

## Common Protocol → RFC Map (Reference Only — IDEA.md's Declared List Governs)

| Protocol | Core RFCs | Example daemons |
|----------|-----------|-----------------|
| HTTP/1.1 | 9110, 9111, 9112 | nginx, httpd, caddy |
| HTTP/2 · HTTP/3 | 9113 · 9114 | nginx, caddy |
| HTTP proxy (CONNECT) | 9110 | squid |
| FTP | 959, 2228, 3659 | proftpd, vsftpd |
| SMTP / submission | 5321, 5322, 6409 | postfix, exim |
| IMAP4rev2 / POP3 | 9051 (3501), 1939 | dovecot |
| DNS | 1034, 1035 | bind, unbound |
| TLS / STARTTLS | 8446, 3207 | — |
| WebSocket | 6455 | — |

## Runtime Model

| Rule | Detail |
|------|--------|
| **Serve entrypoint** | `{project_name} serve` starts the daemon; IDEA.md may define aliases |
| **Foreground only** | The process runs in the foreground and never self-daemonizes (no fork/detach) — systemd or the container runtime supervises it |
| **UI mode** | `serve` forces CLI mode; the GUI/TUI auto-detect of PART 3 never applies to a service process. Optional GUI/TUI surfaces are management consoles over the same shared core |
| **Console output** | Startup banner, then console silence in normal operation — protocol traffic and periodic work log to files only; the console shows WARN/ERROR |

## Signals & Lifecycle

| Signal | Action |
|--------|--------|
| `SIGTERM` / `SIGINT` | Graceful shutdown: stop accepting, drain active sessions up to `daemon.shutdown_timeout` (default 30 seconds), then exit 0 |
| `SIGHUP` | Reload config and TLS certificates without dropping established sessions; if the new config is invalid, keep running on the old config and log ERROR |
| `SIGUSR1` | Reopen log files (for external rotation tooling; built-in rotation per PART 7 still applies) |

Signal handling uses `tasks.signal` (async runtimes) or `signal-hook` (sync daemons).

**`--config-test` (`-t`) is REQUIRED:** parse and validate the full config, print errors to stderr, exit 0 (valid) or 78 (invalid, `EX_CONFIG`) — mirrors `nginx -t`. It never touches sockets or running state.

## Sockets, Ports & Privileges

- IPv4 + IPv6 listeners (dual-stack by default; per-listener config)
- IANA standard port defaults for the protocol; every listener configurable
- **Privileged ports (<1024): bind first, then drop privileges** — target credentials are resolved before the drop, and the daemon never continues running as root after binding (`nix` package setuid/setgid pattern)
- TLS: cert/key paths in config, reloaded on SIGHUP; implicit TLS vs STARTTLS per the protocol's RFC

## Health & Metrics Sidecar (Optional — OFF by Default)

```yaml
daemon:
  # Seconds to drain active sessions on SIGTERM
  shutdown_timeout: 30
  sidecar:
    # OFF by default — protocol sockets stay pure protocol
    enabled: false
    # Loopback only unless explicitly configured otherwise
    address: 127.0.0.1
    # REQUIRED when enabled — no implicit default port
    port: 0
```

| Rule | Detail |
|------|--------|
| **Disabled = no HTTP listener** | When `sidecar.enabled: false` (default), the daemon opens no HTTP socket at all |
| **Health route** | `GET /server/healthz`, no token: JSON `{"status": "healthy"|"degraded"|"unhealthy", "version": "...", "uptime": "...", "timestamp": "RFC 3339"}`; `200` for `healthy` and `degraded`, `503` for `unhealthy` |
| **Metrics routes** | `GET /server/metrics/{service}`: `prometheus` is the text exposition of every metric, `grafana` an importable dashboard JSON covering those metrics, `loki` a JSON delivery status of the local Loki sink (`enabled`, `last_success`, `last_error`) with no log content, URL or credential. Another service name is `404` |
| **Metrics auth** | Each service has its own bearer token (`daemon.sidecar.token.{service}`), generated on first start when unset, stored `0600` and compared in constant time; a missing or wrong token is `401`. The sidecar never proxies Loki queries or log pushes |
| **Loopback bind** | `127.0.0.1` by default; binding a non-loopback address requires explicit config |
| **Never on protocol sockets** | Health/metrics never ride the protocol listeners — even when the daemon's protocol is HTTP itself, the sidecar is a separate listener |

**Health-test verdict:** Transport success and health success are separate assertions. HTTP `200` means the response follows the HTTP mapping; it does not mean the reported state is `healthy` because `degraded` intentionally also returns `200`. A test expecting full health MUST parse the documented response and assert `status == "healthy"`, plus assert that every component the fixture declares required and enabled has reached its documented ready/`ok` state. A degradation test passes only when it explicitly expects `degraded` and asserts the corresponding check or reason. `curl -f`, HTTP `200`, or an installed executable alone is never a full-health pass. If a documented outbound-network `SKIP` applies, report the overlay test as skipped, not fully healthy.

**Unexpected `degraded` diagnosis:** Read `degraded_reasons`, non-`ok` `checks.*`, and related `features.*` states when the response defines them; otherwise inspect the health contract's diagnostics and related service logs. Confirm the fixture enables the component and the runtime image contains its required package/executable for the service's runtime user. Then confirm the service actually starts with the expected configuration, permissions, ports and connectivity, and reaches readiness within the documented timeout. Verify the health handler observes and aggregates that actual readiness. Fix the image dependency, fixture configuration, service startup/lifecycle, or health implementation/probe as indicated. Never make a healthy-path test pass by accepting `degraded` or masking an unavailable required component.

## Protocol Logging

- Each implemented protocol records transaction/access outcomes and errors in files and record formats that follow its applicable RFC or authoritative standard where defined, and otherwise the established conventions of the target platform and protocol ecosystem. Keep records in one conventional service log when that is the established layout (for example, mail queue, connection and delivery outcomes in `maillog` or `mail.log`); use separate streams when the ecosystem distinguishes them, such as HTTP access/error logs and DNS query, query-error and zone-transfer logs. HTTP access formats may use Apache Common, Apache Combined, Nginx-compatible or JSON; FTP transfer logs may use `xferlog`. Never claim a filename is RFC-mandated unless the RFC says so, and do not create logs for undeclared protocols.
- Protocol-format requirements do not override "Secrets and Sensitive Data": redact secret values before serialization while retaining the required record shape and field order. Use the format's missing-value marker for redacted fields. Access logs record every field of the selected format, including the client IP (unmodified), request method and path, status, response size, User-Agent and Referer; never add credentials, cookies, request bodies or arbitrary headers, and redact sensitive query parameters.
- Configure each declared service log stream with `logging.protocol.{service_id}.{log_id}.file` and `logging.protocol.{service_id}.{log_id}.format`. `{service_id}` identifies the implemented protocol service; `{log_id}` identifies one declared stream such as `queries`, `query-errors`, `xfer-in`, `xfer-out`, `access` or `error`. Both are lowercase slugs using `[a-z0-9_-]+`, with no dots or slashes, so `protocol.{service_id}.{log_id}` is an unambiguous log type. Give each stream its own documented conventional filename, unique safe configurable basename (no path separators or traversal), format default and allowed formats under the platform log directory. Apply this template's rotation/retention schema to every stream.
- Routine query, transaction, delivery and peer-connection failures are logged at the appropriate severity in the corresponding service log stream and follow the protocol response/retry behavior; they do not each trigger an operator email, webhook or alert, including for a failed DNS lookup or a mail relay connection failure. Only independent product or security events defined by IDEA.md or this template, or sustained service-level changes with defined trigger, deduplication and recovery rules, may alert; routine protocol transaction outcomes are never such alerts.
- The wire is a machine surface: protocol bytes are exactly what the RFC prescribes — the human-readable formatting rules of PART 7 apply to CLI/status/TUI/GUI output only, never to wire output

## Testing

- Every implemented RFC MUST requirement has a conformance test; SHOULD-level behavior is tested when in scope
- Interop smoke tests run in `docker/docker-compose.test.yml` against real clients (`curl` for HTTP, `lftp` for FTP, `swaks` for SMTP, `openssl s_client` for TLS, `dig` for DNS)
- Malformed-input tests: negative/fuzz cases return the RFC-mandated error replies and never crash the daemon
- A failed RFC MUST requirement is a bug — never a documented quirk

## Daemon Checklist

- [ ] IDEA.md declares protocols, RFC numbers, and in-scope extensions
- [ ] All wire behavior traces to the declared RFCs; no invented commands, replies, or framing
- [ ] `serve` runs foreground in CLI mode; no self-daemonization
- [ ] SIGTERM drains gracefully within `shutdown_timeout`; SIGHUP reloads config/certs without dropping sessions; an invalid reload keeps the old config running
- [ ] `--config-test` validates the config and exits 0 (valid) or 78 (invalid)
- [ ] Privileged ports use bind-then-drop; the daemon never runs steady-state as root
- [ ] IPv4+IPv6 listeners with IANA defaults, all configurable
- [ ] Sidecar is OFF by default; when enabled it binds loopback and matches the health and metrics contracts of "Health & Metrics Sidecar"
- [ ] Transaction logs use the protocol's standard format; console is silent in normal operation
- [ ] Interop smoke tests pass against real clients in Docker
