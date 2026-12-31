# {PROJECT_NAME} BLOOD APPLICATION Specification - 0.0.202612310909

## Blood Platform Status

Blood is pre-alpha and its APIs may change before 1.0. When researched (2026-12) Blood had no default crypto or TLS backend. An application provides `crypto.awslc` and `tls.awslc` (AWS-LC through FFI, `allow_ffi: true`, Argon2 included), or `tls.Disabled` when it serves no TLS. The pure-Blood `*.Unaudited` packages and `std.crypto` are unaudited and are used in tests only; no release ships them, and nothing claims an audit the project does not have. Blood source uses package namespaces
and dot paths, with no Rust-style imports, `::` paths, or semicolons. Use Blood's
documented task services for concurrency; do not prescribe Rust `async`/`await`
or Tokio APIs. Use only compiler, library, and package features documented by
the selected Blood version.

Current upstream references: [Blood README](https://github.com/anomalyco/blood),
[language guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/language.md),
[packages guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/packages.md),
[testing guide](https://github.com/anomalyco/blood/blob/dev/docs/guide/testing.md), and
[target guide](https://github.com/anomalyco/blood/blob/dev/docs/targets.md). Check
these sources against the pinned compiler because Blood is pre-alpha.

## Blood Capability Research

**Blood is pre-alpha and changes often, so a missing capability is never assumed.** Before writing that Blood cannot do something, and again before working around it, research the current state: the upstream release and its guides, `blood pkg search`, `blood map` and the build image's compiler. A statement below of what was not found is a dated observation (2026-12), not a rule: when the research finds the capability, use it in place of the workaround and record what was found in SPEC.md. Never invent a package, flag or API.

## Blood Example Status

Blood source syntax is distinct from Rust. In this specification, `text` code
blocks are behavioral examples or pseudocode inherited from the source
specification; they are not compilable Blood. `package.blood` examples marked
`blood` use Blood manifest syntax. Translate each behavioral example into Blood
before implementation and verify it against the selected compiler. Source files
use `.blood`; test files use `*_tests.blood`. Command examples are executable
only where their Blood CLI form is documented in the toolchain section.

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
- It MUST state which app surfaces exist: GUI, TUI, CLI, or a subset — and whether the project is an RFC protocol daemon (PART 14) or a local client/server (IPC) split (PART 2 → "Local Client/Server (IPC) Mode")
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
- Every ordered sequence, checklist item and MUST/NEVER rule in this spec with observable behavior has a test that fails when it is violated. Example: the spec orders the settings migration before the UI reads settings; a start that reads first fails the test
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
for its selected target and record any required runtime libraries and external
assets. Do not promise static linkage where the Blood target guide does not
support it.

Linkage and runtime library requirements follow Blood's current target rules. Windows is
experimental and macOS x64 is cross-compile only in the current upstream target
matrix. Only advertise and publish targets that CI has actually built and
smoke-tested.

Releases use `tls.awslc` and `crypto.awslc`; unaudited packages are for tests only ("Blood Package Stack").

## ⚠️ CRITICAL: Runtime Assets

Keep source assets in the project and use a Blood-supported asset mechanism
only after confirming it against the selected compiler. Rust asset macros and
packages do not apply to Blood. Use compile-time asset inclusion only when the selected Blood compiler documents it; otherwise ship runtime assets explicitly. If the compiler cannot embed a required asset, install or serve it as a
separate file and update the product's packaging and runtime requirements.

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
| Asset handling | Confirm embedded assets use a documented Blood mechanism; confirm runtime assets are packaged at their documented paths and work without the source tree |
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

**Distribution model:** one Blood executable per supported target. Package every runtime asset explicitly; use embedded assets only through a Blood mechanism verified for the selected compiler. The executable may also require runtime files or libraries.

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
├── assets/                    # source assets; use verified Blood embedding when available, otherwise package runtime files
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
linkage and shipped assets are target-specific capabilities, not global
assumptions. Verify each artifact and document any runtime libraries or external
assets that its target needs.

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
- `WAYLAND_DISPLAY` — Wayland session (MUST be supported by the app on Linux/BSD)
- `DISPLAY` — X11 / XWayland session (MUST be supported by the app on Linux/BSD)
- a local Windows desktop session
- a local macOS Aqua/session launch

**Backend selection on Linux/BSD when both signals are present:**
- Prefer Wayland when `WAYLAND_DISPLAY` is set; if connecting to that Wayland socket fails at runtime, fall back to X11 instead of erroring out
- Fall back to X11 (`DISPLAY`) when `WAYLAND_DISPLAY` is unset or the user/config explicitly requests X11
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

```text
pub enum UiMode {
    Gui,
    Tui,
    Cli,
}

pub fn detect_ui_mode(env: &Env, caps: &Capabilities) -> UiMode {
    if let Some(forced) = env.forced_ui_mode() {
        return forced;
    }

    let remote_shell = env.has_any(&[
        "SSH_CONNECTION",
        "SSH_CLIENT",
        "SSH_TTY",
        "MOSH_IP",
        "MOSH_KEY",
    ]);

    let display_available = env.has("WAYLAND_DISPLAY")
        || env.has("DISPLAY")
        || caps.local_windows_session
        || caps.local_macos_session;

    if caps.gui_supported && !env.is("TERM", "dumb") && !remote_shell && display_available && caps.interactive_launch {
        return UiMode::Gui;
    }

    let plain_or_noninteractive = !caps.stdin_tty
        || !caps.stdout_tty
        || env.is("TERM", "dumb")
        || env.truthy("CI")
        || (env.non_empty("NO_COLOR") && caps.tui_requires_formatting)
        || caps.machine_output_requested;

    if caps.tui_supported && !plain_or_noninteractive {
        return UiMode::Tui;
    }

    UiMode::Cli
}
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

In code: `std::fs::metadata` with `is_dir()`, `is_file()` or `file_type()`, which follow links; for "nothing", `std::fs::symlink_metadata` returning `NotFound`.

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

Blood projects use the compiler version pinned by `toolchain` in `package.blood`
or `workspace.blood`. The build image is `casjaysdev/blood:latest`. Blood source
uses `.blood` files, package metadata uses `package.blood`, and resolved package
contents are recorded in `package.lock`.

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

## Target Matrix

Linux x64 and Linux arm64 are the required release targets. The current Blood
target guide also documents macOS arm64, macOS x64 cross-compilation, Windows
x64 and arm64 (experimental), WebAssembly, mobile Apple targets, and Linux musl
cross-builds. Add optional targets only when the selected image can build them
and CI has smoke-tested the artifact. Do not carry Rust target lists or promise
unsupported platforms.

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

# PART 6: VERSION, SITE, AND BUILD METADATA

## Version Source

Keep the application version in the project's release metadata and match release tags to it. Do not assume `package.blood` has a version field. Do not
use Cargo metadata, Rust build scripts, unverified compile-time environment macros.

Blood does not document a Rust-style compile-time environment macro. Expose a
runtime version, commit ID, build epoch, or site value only through a Blood
mechanism verified against the selected compiler. Otherwise keep those values
in release metadata and do not claim they are embedded in the executable.

## Official Site

Read an official site value only from an explicit project variable or the
existing `site.txt` convention. Never invent a URL. Keep Docker OCI metadata
separate from values embedded in the application.

## Build Image

All Blood package checks and builds use `casjaysdev/blood:latest`. CI and local
Makefile targets must agree on the image and declared target names.

# PART 7: RUNTIME DETECTION, CONFIGURATION, AND OUTPUT

## Runtime Detection Rules

All machine-dependent settings MUST be detected at runtime on the target machine, never copied from the developer machine.

| Setting | Detection Method | NEVER Do |
|---------|------------------|----------|
| OS / architecture | `std::env::consts`, target info | hardcode dev machine values |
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
- **No migrations:** there is no legacy key name, renamed-file upgrade or schema conversion, and none is added until the user declares that migrations start at a named specification version. The application records the `%Y%m%d%H%M` of this specification's title line as `template_version` in its config file; only when `SPEC.md` sets `app_reset` (below) does step 0 of startup act, and then only when the recorded value is missing or older than the cutoff in force (the reset cutoff `202612310843`, or a later `reset_cutoff` of `SPEC.md`): it deletes everything in the application's config, data, cache, log and backup directories except, when they exist, its `ssl/`, `tor/` and `i2p/` directories and the audit log (never following a symbolic link), and never outside the directories the application owns: a configured path elsewhere is left untouched and named in one WARN); the audit log and backup directories count only where the application has them, and an updater's copy of the previous binary beside the installed one is not install data and stays with one WARN naming both versions, after which startup runs as an ordinary first run
- **Existing migrations are removed:** a project that carries migration code deletes all of it (migration files, tools and commands, data conversions, legacy key, path and format handling, schema rebuilds, and their tests and documentation); every schema is written in its final form
- **The reset is destructive and asks for no confirmation.** When `SPEC.md` turns it on, it overrides the confirmation rules for destructive actions. The project's README and documentation say so plainly: what is deleted, what is kept, and that there is no backup to restore afterwards.
- **The reset is off unless `SPEC.md` turns it on (NON-NEGOTIABLE).** These rules delete data, so they apply to a project only when its `SPEC.md` holds this override, and never otherwise:

  ```markdown
  ## App reset

  app_reset: true
  reset_cutoff: 202601311200
  ```

  - **Only this, only there.** The line `app_reset:` stands under the heading `## App reset` of `SPEC.md`, outside code blocks and comments, with a truthy value ("Boolean Handling"). No file, an absent section or line, a falsey, empty or unrecognized value, or two lines that disagree all mean off. `AI.md` (the example above included), `IDEA.md`, `TODO.AI.md`, a configuration key, an environment variable, a CLI flag and an API call can never turn it on.
  - **The AI sets and removes it, for two reasons only.** The temporary rule below, and the user asking to turn the reset on or off or to force one; where the two differ the user's word wins. The AI has no other ground to write these lines and never proposes a reset as a fix; the check of `SPEC.md` after a newer cutoff leaves it as it is.
  - **Decided at build time.** The binary carries one constant, `AppReset`, set from `SPEC.md` when it is built and `false` by default. With `false`, step 0 changes nothing: it only reads the record to give the one WARN below, and drops and deletes nothing. A test fails when the constant and `SPEC.md` disagree.
  - **Off and behind the cutoff:** nothing is deleted; one WARN says the install is older than the cutoff and `app_reset` is not set, and startup continues.
  - **On:** an install is still reset only when its record is older than the cutoff, so a restart never resets it twice.
  - **`reset_cutoff` (optional).** A `%Y%m%d%H%M` under the same heading, read only while `app_reset` is truthy. The cutoff in force is the later of it and this specification's, and the value recorded at first run is the later of it and the title line's timestamp, so one value resets an install exactly once. To force another reset, the AI sets a newer value (the current time, `date +%Y%m%d%H%M`) when the user asks. A value that is not twelve digits or lies in the future fails the build. It is set at build time as the constant `AppResetCutoff`.
  - **Turning it off:** `app_reset: false`, or removing the section once the temporary rule below is gone; the project is then built again, and no reset code runs.
- **Temporary, while migrations are off: the AI turns the reset on.** In every project the AI adds the override to `SPEC.md` (creating the file when there is none) when it next works on the project, with the extra line `set_by: specification` under the same heading. It adds nothing when `SPEC.md` already has an `app_reset` line, and never changes a line the user decided, `app_reset: false` included. When this specification no longer holds this paragraph, the AI removes every `## App reset` section marked `set_by: specification`, and the next build carries no reset.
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
- **No escalation** — `--help` and `--version` must never be gated behind privilege checks; never call `nix::unistd::getuid()` or any capability check before help/version output.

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
| **Shared helpers** | One implementation: `format::duration()` / `format::size()` / `format::count()` in the shared/common formatting module — never per-surface ad-hoc formatting |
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

```text
/// Return true if color output should be used
pub fn color_enabled(force_color: Option<bool>) -> bool {
    // A non-empty NO_COLOR disables all color; nothing overrides it.
    if std::env::var("NO_COLOR").map(|v| !v.is_empty()).unwrap_or(false) {
        return false;
    }
    if force_color == Some(false) {
        return false;
    }
    // TERM=dumb blocks configured and automatic color; an explicit --color=on is the sole override.
    if std::env::var("TERM").map(|v| v == "dumb").unwrap_or(false) {
        return force_color == Some(true);
    }
    if let Some(forced) = force_color {
        return forced;
    }
    if let Some(cfg) = get_config() {
        if cfg.terminal.color_set {
            return cfg.terminal.color;
        }
    }
    if std::env::var("NO_COLOR").map(|v| !v.is_empty()).unwrap_or(false) {
        return false;
    }
    atty::is(atty::Stream::Stdout)
}
```

CLI and TUI output MUST gate on `color_enabled(force_color)`, where
`force_color` is the parsed `--color=on|off` override or `None` for `auto` —
never a separate ad hoc `NO_COLOR` check. `Blood TUI package`/`crossterm` do NOT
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

```text
// TerminalPalette holds ANSI 16-color indices (0-15) for TUI/CLI.
// tui::style::Color::Indexed() and the ESC[38;5;{n}m escape both
// accept these indices directly.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct TerminalPalette {
    pub foreground: String,
    pub muted: String,
    pub subtle: String,
    pub disabled: String,
    pub on_accent: String,
    pub primary: String,
    pub success: String,
    pub warning: String,
    pub error: String,
    pub info: String,
    pub border: String,
}

pub fn terminal_palette_dark() -> TerminalPalette {
    TerminalPalette {
        foreground: "15".into(), muted: "7".into(), subtle: "8".into(),
        disabled: "8".into(), on_accent: "0".into(), primary: "13".into(),
        success: "10".into(), warning: "11".into(), error: "9".into(),
        info: "12".into(), border: "13".into(),
    }
}

pub fn terminal_palette_light() -> TerminalPalette {
    TerminalPalette {
        foreground: "0".into(), muted: "8".into(), subtle: "8".into(),
        disabled: "8".into(), on_accent: "15".into(), primary: "4".into(),
        success: "2".into(), warning: "3".into(), error: "1".into(),
        info: "4".into(), border: "4".into(),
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

- **TUI/CLI:** always style through the existing `Theme` (true-color) or `TerminalPalette` struct (16-color/CLI) and its semantic fields (`foreground`, `muted`, `subtle`, `disabled`, `on_accent`, `primary`, `success`, `warning`, `error`, `info`, `border`) and the existing `terminal_palette_dark()`/`terminal_palette_light()` functions — never a new hardcoded ANSI index or a second palette struct. New TUI/CLI output reuses `Blood TUI package::style::Color::Indexed()` built from the palette; a genuinely new style still derives from a `TerminalPalette` field, never a literal color value.
- **GUI:** never invent a custom color palette or a literal hex value at a widget call site: read the `Theme` passed down the UI tree (hex values live only in the `Theme` built from the design tokens, see Theme System above). A genuinely new semantic color is added to the token-built `Theme`, not inlined.

```text
// CORRECT — new TUI element styled from the existing palette, no new
// hardcoded ANSI index or duplicate palette struct
let style = Style::default().fg(Color::Indexed(palette.warning.parse().unwrap()));
```

```text
// WRONG — hardcodes a new ANSI index instead of reusing the existing
// TerminalPalette.warning field
let style = Style::default().fg(Color::Indexed(11));
```

This rule governs the entire spec — it is not restricted to the Color Palette section, and it is not restricted to whatever the reader might assume is the "main" UI surface (TUI vs. GUI vs. CLI). Every section describing a function, variable, or UI surface inherits this rule automatically; sections do not need to restate it.

---

# PART 8: TESTING AND DEVELOPMENT

## Required Checks

Run the Blood toolchain inside `casjaysdev/blood:latest`. The baseline gate is:

1. `blood check`
2. `blood lint`
3. `blood test`

Blood tests are written in `.blood` source files with `test` blocks and are
organized in `*_tests.blood` batches. Use Blood's test services to replace
filesystem, clock, random, network, and output dependencies where available.
Do not use Rust `#[cfg(test)]` modules, Cargo test profiles, or Rust coverage
tools.

## Functional Test Requirements

Test observable behavior, not only compilation. Cover normal and invalid
inputs, authorization boundaries, error responses, state changes, protocol
limits, and cleanup behavior. Every declared HTTP route has tests for its
successful response and relevant failure and access-control cases. Test the
same request through the actual Blood HTTP package or an isolated loopback
service when the package's documented test interface supports it.

The current Blood documentation does not define a line-functional test results or
threshold flag. Do not claim numeric line coverage. Keep a route and behavior
inventory so reviewers can see which requirements have explicit tests.

Timestamp and Unix-time conversion tests MUST use 64-bit values and cover epoch
seconds `2147483647`, `2147483648`, `2208988800`, and `253402207200`; verify
parsing, formatting, and serialization preserve each value. These unit tests run
in the normal `blood test` gate.

## Integration and Binary Checks

Run Blood checks and tests in Docker. Run any produced executable inside the
same container or in the project's isolated system-test environment. A project
may use Incus or a VM for service-manager, operating-system, browser, or network
integration tests when that isolation is part of the test. Do not execute Blood
binaries directly on the host.

Use `blood build <entry> --dev -o <path>` for a development artifact. Verify
`--help`, `--version`, startup, and shutdown behavior by running the produced
binary in the selected container or VM. Keep all artifacts and test output in
the project-scoped temp directory. When IDEA.md declares an agent, build its
separate entry as `{project_name}-agent` for every supported target; do not
create a `{project_name}-cli` entry because CLI is a surface of the primary
application entry. Help and version output use the executable's actual name
after a user renames it.

## Test Data and Failures

Generate disposable test data at runtime in a project-scoped temp directory.
Never commit credentials, production data, generated binaries, compiler
stores, or test output. Keep each test deterministic and report the failing
case and relevant sanitized diagnostic. Do not add retries or sleeps to hide a
failure.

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
- Use Blood cryptography and documented Blood platform interfaces for secret generation and protected storage. If the selected Blood version has no supported OS keyring interface, record that gap instead of naming an unverified binding.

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

# PART 10: CI/CD WORKFLOWS

## Provider Layout

Provide the project's workflows for the provider hosting the repository. Use
`.github/workflows/` for GitHub, `.gitea/workflows/` for Gitea,
`.forgejo/workflows/` for Forgejo, `.gitlab-ci.yml` for GitLab, or `Jenkinsfile`
for Jenkins. Keep provider configuration native and use the provider's standard
release and artifact mechanisms.

**Run history cleanup:** After a successful run, the AI has standing permission to delete every older completed failed run and its logs for the same workflow and ref, without asking. If no successful run exists for that workflow/ref, retain failures for diagnosis. Preserve running and successful runs, tags, releases and published artifacts. The provider is the one `git remote get-url origin` names (GitHub, Gitea, Forgejo, GitLab and so on); use existing authenticated access to it only; never add credentials, secrets or permissions. Artifact retention remains separate.

**Container-written files:** A CI step or script that mounts a host directory into a container leaves it removable by the user that cleans it: the container runs as that user (`--user "$(id -u):$(id -g)"`), or, when it must run as root or the service account, it removes or `chown`s the files back from inside a container before it exits (in the cleanup trap). A cleanup that cannot delete is a defect, never hidden with `|| true`.

**Scripts CI calls:** A script that both a developer and CI run starts a toolchain container only when it is not already in one: inside a container (`/.dockerenv`, `/run/.containerenv` or `$container`) that has the tool on `PATH` it runs the tool directly, because a job container has no Docker client or daemon. A tool found on a bare host or runner never counts. A job that must start containers (image build, image scan, database compatibility) runs on the host runner with no `container:`.

## Build Inputs

No flag that injects values at build time was found (researched 2026-12; check again first). Before `blood build`, the Makefile and CI generate `src/gen/build_info.blood` with the constants `VERSION`, `COMMIT_ID`, `BUILD_EPOCH` and `OFFICIAL_SITE`, resolved by the version rules of this specification, and `AppReset` and `AppResetCutoff` from `SPEC.md`. Nothing under `src/gen/` is committed.

Release binaries are static: build `x86_64-unknown-linux-musl` and `aarch64-unknown-linux-musl` with `--release --target`, and check that each artifact has no dynamic dependency. macOS and Windows artifacts are built when the project declares them and can test them. Windows support was experimental and no FreeBSD target was listed when researched (2026-12): read the current target guide and add every target it supports that the project declares.

The SBOM is generated from `package.lock`, which pins every package: one component per locked package with its source, revision and license.

No code-coverage tool was found (researched 2026-12; check again before each release of the project). The 60% coverage gate applies as soon as one exists; until then every rule and every error path has a test, and `blood test` passing is the gate.

## Blood Build Jobs

**Workflow shell context safety:** In GitHub Actions, Gitea Actions and Forgejo Actions, pass every `github.*` value used by a `run:` script through that step's `env:` map and use the shell variable. Never interpolate a context expression directly into shell text. Provider expressions in YAML fields such as `if:`, `with:` and `env:` remain valid.

Build, lint, test, and release jobs run in `casjaysdev/blood:latest`. Do not
install Rust or use a Rust setup action. The project pins its Blood compiler in
`package.blood` or `workspace.blood` and pins dependencies in `package.lock`.

The required checks are:

1. `blood check`
2. `blood lint`
3. `blood test`
4. `blood build <entry> --release --target <declared-target> -o <artifact-path>`

Build each declared release target separately and publish only artifacts that
were built and smoke-tested. Use the same package entry and target names as the
project manifest and README. Keep build output in the CI workspace or the
project-scoped temp directory; never commit it.

## Security and Dependency Checks

Run provider-native secret scanning and workflow policy checks. The workflow
policy covers full commit-SHA action references and every pulled image in
provider workflow `image` declarations, services, Jenkins `docker.image(...)`,
`docker://` actions and Dockerfile `FROM` lines; image references use
`name@sha256:` plus 64 hexadecimal digits. The only mutable image exception is
`casjaysdev/blood:latest` in the Blood toolchain jobs required by this
specification. A `docker://` action follows the digest rule rather than the
commit-SHA rule; local build tags and published output tags are not pulled
images. Run container image scanning when the project ships a container image.
`blood pkg lock
--offline` validates the pinned package graph; it is not a dependency
vulnerability or license scanner. Do not add Cargo Audit, Cargo Deny, Tarpaulin,
`Rust cargo-llvm-cov tool`, Cargo SBOM tooling, Rust target setup, or invented Blood
commands. Add a separately verified external scanner only when the project
explicitly documents and provides it in its CI environment.

Releases use `tls.awslc` and `crypto.awslc`; unaudited packages are for tests only ("Blood Package Stack").

## Releases

A release workflow validates the tag, runs the Blood checks, builds every
project-declared target in casjaysdev/blood:latest, and publishes the exact
outputs with checksums to the hosting provider's release page. Jenkins
publishes to that same provider release API; keeping artifacts only in Jenkins
is not a release. Generate an SBOM or artifact attestation only with a verified
external tool or provider feature; never claim an artifact that was not
produced. After a push, inspect the provider's actual CI run and resolve
failures before reporting completion.

| Provider | Credential | Minimum permission |
|----------|------------|--------------------|
| GitHub Actions | GITHUB_TOKEN supplied to the job | contents: write only on the release job; add id-token: write and attestations: write only for GitHub artifact attestation |
| Gitea Actions | Repository secret `GITEA_RELEASE_TOKEN` | Use a repository-scoped token with the minimum release write permission supported by the instance; a built-in job token is acceptable only when the instance grants it release API write access |
| Forgejo Actions | Repository secret FORGEJO_RELEASE_TOKEN | A token limited to the one repository with write:repository scope; do not use the job token for release API writes |
| GitLab CI | CI_JOB_TOKEN with the native release: job keyword | No separately stored release token; when a job calls the Releases API directly, use a project access token with api scope |
| Jenkins | Secret-text credential selected by `JENKINS_RELEASE_CREDENTIAL_ID`: `github-release-token`, `gitea-release-token`, `forgejo-release-token` or `gitlab-release-token` | The credential matches the hosting provider and has only the permission listed for that provider. Package publishing and an optional external registry each use separate `JENKINS_PACKAGE_CREDENTIAL_ID` and `JENKINS_EXTERNAL_REGISTRY_CREDENTIAL_ID` selectors; `DOCKER_TOKEN` is a bound secret environment variable, never a credential ID. |

No release credential grants write permission to pull-request jobs. Jenkins uses its
provider credential only in the tag-gated Release stage and uploads the same
assets the provider-native workflow publishes. Publish checksums and any
generated SBOM with the release. Provenance is attached only when the CI
identity can produce a verifiable provider-native or Sigstore attestation; use
the CI identity/OIDC permission for attestation, never the release-upload
token. If the provider or Jenkins identity has no supported attestation path,
publish the release without claiming provenance.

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

- **CLI**: `--licenses` (alias: `--credits`) prints the full `LICENSE.md` from a verified embedded resource or the documented packaged runtime asset to stdout
- **TUI**: a "Licenses" / "Credits" entry in the help / about screen, scrollable
- **GUI**: an "About → Open Source Licenses" entry that opens a scrollable view of the full text

All three surfaces read the same `LICENSE.md` content, embedded only through a verified Blood asset mechanism or loaded from the documented packaged runtime asset (PART 0 → "Runtime Assets"). The version, commit ID, and build date (derived from `BUILD_EPOCH` via `build_date()`, PART 6) are shown alongside.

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
- [ ] `docker/Dockerfile.build` does not exist — Blood projects always use `casjaysdev/blood:latest` directly; no custom toolchain image is ever needed
- [ ] If IDEA.md documents a `*-sys` exception requiring system dev libs at build time, only the minimum set needed by that package is added to the image — by default the image carries no GUI-stack C dev libs (PART 0 → "Blood-Only Application")
- [ ] If GUI is in scope, X11 and Wayland forwarding sample commands are documented and work against real Xorg/XWayland and Wayland sessions
- [ ] `Blood toolchain pin in package.blood` pins the toolchain; `documented Blood release flags` remaps paths and sets the documented release flags for each supported target; do not assume static linkage
- [ ] build uses only release options documented for the selected Blood version
- [ ] Repo has `assets/` (build-time source) and a Blood-supported asset handling (verified embedding when supported or explicit runtime assets) wiring it into the binary
- [ ] No source files in any language other than Blood contribute to the binary (small Docker shell helpers excepted)
- [ ] `Makefile` exists with exactly the targets `build`, `release`, `docker`, `test`, `clean`, `help`
- [ ] `LICENSE.md` contains the manually reviewed third-party attribution section
- [ ] no scanner or SBOM generator is assumed to be pre-installed in the build image
- [ ] `package.blood` follows the current Blood manifest schema; repository and license metadata are recorded in repository files
- [ ] `LICENSE.md` records source and binary licenses, upstream notices, shipped asset notices, and reviewed dependency attributions

## Implementation Checklist

- [ ] `ci.yml` and `release.yml` use `container: image: casjaysdev/blood:latest` — no `ensure-build-image` pre-flight, no `build-toolchain.yml`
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
- [ ] All required runtime assets are packaged for offline use; embed them only through a Blood mechanism verified for the selected compiler
- [ ] Dependencies are pure Blood where a viable pure-Blood package exists (PART 5 → "Pure-Blood Library Stack"); native FFI boundaries are justified in IDEA.md and reviewed
- [ ] `blood pkg info <package>` was reviewed — no surprise transitive `*-sys` dependencies
- [ ] Every AGPL code dependency has the required license review and scoped exception; `distribution_license` reflects the actual application distribution license only when that license changes (PART 11 → "License Compliance")
- [ ] Each declared interactive surface exposes licenses: CLI `--licenses`, TUI "Licenses" entry, GUI "About → Open Source Licenses" — all reading the same `LICENSE.md` content through verified embedding or its documented packaged runtime path
- [ ] App runs end-to-end without network access or first-run downloads, with every required runtime asset packaged for the target
- [ ] No plugin or runtime extension loading from disk unless IDEA.md defines a hardened plugin contract
- [ ] `release.txt` / `site.txt` precedence is preserved
- [ ] Docs and examples use blood/Blood terminology — wrapped in Docker invocations
- [ ] No build/test/run instructions tell the user to invoke blood on the host
- [ ] If IDEA.md declares an RFC protocol daemon: the PART 14 daemon checklist passes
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

- [ ] No migration code exists: no migration files, tools, conversions, backfills or legacy key handling ("No Migrations")
- [ ] Every table is written in its final form; no `ADD COLUMN` older than the reset cutoff
- [ ] The version is recorded at first run as `template_version`
- [ ] The reset exists only when `SPEC.md` sets `app_reset` truthy; `AppReset` and `AppResetCutoff` are build-time constants and a test fails when they disagree with `SPEC.md`
- [ ] A database is SQLite in `{data_dir}/db/`

## Release Checklist

- [ ] CI version comes from the pushed tag (a leading `v` or `V` stripped); only the Makefile reads `release.txt`
- [ ] Official site comes from `site.txt` when present
- [ ] Release notes match actual changes
- [ ] Aggregate `sha256.txt` and `sha512.txt` manifests are published as release assets, covering every other artifact and excluding both manifests from their lists
- [ ] Each release includes the Blood executable and every required runtime asset or library documented for its target
- [ ] When IDEA.md declares an agent, each supported target includes the separate `{project_name}-agent` executable; no separate CLI executable is published
- [ ] Target dependencies and required runtime assets were inspected with tools supported by the selected Blood target guide
- [ ] `LICENSE.md` regenerated and committed if `package.lock` changed; CI license-drift check is green
- [ ] Release materials accurately identify the project license and separately licensed components; required copyleft, source, relinking, replacement, and notice obligations are met
- [ ] Artifact filenames identify the project and exact documented target without stripping ABI or vendor information
- [ ] Artifacts cover the supported target matrix declared in IDEA.md (default: `{project_name}-linux-{amd64,arm64}`; publish other documented targets only when CI builds and smoke-tests them)
- [ ] Publish an SBOM only when CI is configured with a verified external generator; do not claim an SBOM otherwise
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
- runs end-to-end without network access or first-run downloads, with every required runtime asset packaged for the target
- supports both X11 and Wayland on Linux/BSD when GUI is in scope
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
- GUI requires X11 or Wayland on Linux/BSD (PART 0 → "X11 AND Wayland Are Both Required")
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
- POSIX-style filesystem operations; if the selected Blood version supports NTFS symlinks, use its documented filesystem APIs. Creating them requires Developer Mode or elevated privileges; junctions are a separate mechanism.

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
