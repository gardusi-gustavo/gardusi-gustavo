# Gustavo Gardusi

Systems software engineer specializing in backend architecture, distributed systems, containerization, and repository governance.

---

## Architecture Portfolio

One section per local folder. Repositories are alphabetical inside each section.

### 1. `data-science/`

1. [`devops`](https://github.com/gardusi-gustavo/devops) — Async operations ingestor and dashboard for health, workflows, PR quotas, and backups.
2. [`lottery`](https://github.com/gardusi-gustavo/lottery) — Async lottery ingestor and statistical visualizer.
3. [`news`](https://github.com/gardusi-gustavo/news) — Async news ingestor and reader.
4. [`stocks`](https://github.com/gardusi-gustavo/stocks) — Async B3 market ingestor and visualizer.
5. [`wiki`](https://github.com/gardusi-gustavo/wiki) — Async wiki/media ingestor and static knowledge visualizer.

### 2. `games/`

1. [`crosswords`](https://github.com/gardusi-gustavo/crosswords) — Play-and-forget crossword app: full static UI, no accounts, no progress storage.
2. [`logic-grid`](https://github.com/gardusi-gustavo/logic-grid) — Play-and-forget logic-grid app: full static UI, no accounts, no progress storage.
3. [`sudoku`](https://github.com/gardusi-gustavo/sudoku) — Play-and-forget Sudoku app: generator, solver, no accounts, no progress storage.

### 3. `languages/`

1. [`assembly`](https://github.com/gardusi-gustavo/assembly) — Reference x86-64 GNU assembly package with a small build-and-run harness.
2. [`c`](https://github.com/gardusi-gustavo/c) — Reference C17 package with a Makefile, strict warnings, and tests.
3. [`cpp`](https://github.com/gardusi-gustavo/cpp) — Reference C++20 package for algorithms, headers, CMake, and low-latency utilities.
4. [`csharp`](https://github.com/gardusi-gustavo/csharp) — Reference C#/.NET package with a library, ASP.NET example, tests, and NuGet notes.
5. [`css`](https://github.com/gardusi-gustavo/css) — Reference CSS package with tokens, reset, layout, utilities, and components.
6. [`docker`](https://github.com/gardusi-gustavo/docker) — Reference Docker package with multi-stage build and runtime patterns.
7. [`go`](https://github.com/gardusi-gustavo/go) — Reference Go package with concurrent patterns, tests, and an HTTP example.
8. [`graphql`](https://github.com/gardusi-gustavo/graphql) — Contract registry for GraphQL SDL queries, mutations, and shared types.
9. [`haskell`](https://github.com/gardusi-gustavo/haskell) — Reference GHC package with a small library, executable, and assertion tests.
10. [`html`](https://github.com/gardusi-gustavo/html) — Reference HTML package with structural partials for dashboards and documents.
11. [`java`](https://github.com/gardusi-gustavo/java) — Reference Java/JVM package with Maven XML and Gradle build options.
12. [`json`](https://github.com/gardusi-gustavo/json) — Contract registry for JSON Schema, OpenAPI 3.1, and account governance.
13. [`kotlin`](https://github.com/gardusi-gustavo/kotlin) — Reference Kotlin/JVM package that reuses Java code and adds JVM interop.
14. [`lua`](https://github.com/gardusi-gustavo/lua) — Reference Lua package with dependency-free helpers for embedded automation.
15. [`markdown`](https://github.com/gardusi-gustavo/markdown) — Reference Markdown package with templates, standards, and community files.
16. [`prolog`](https://github.com/gardusi-gustavo/prolog) — Reference SWI-Prolog package with facts, rules, and PLUnit tests.
17. [`protobuf`](https://github.com/gardusi-gustavo/protobuf) — Contract registry for Protobuf envelopes, events, and gRPC services.
18. [`python`](https://github.com/gardusi-gustavo/python) — Reference Python package with ETL pipelines, utilities, and tests.
19. [`ruby`](https://github.com/gardusi-gustavo/ruby) — Reference Ruby package with a gem, CLI example, and Minitest.
20. [`rust`](https://github.com/gardusi-gustavo/rust) — Reference Rust package with a crate, CLI example, and tests.
21. [`shell`](https://github.com/gardusi-gustavo/shell) — Reference shell package with portable automation, hooks, and agent tooling.
22. [`sql`](https://github.com/gardusi-gustavo/sql) — Contract registry for relational DDL, migrations, and query patterns.
23. [`swift`](https://github.com/gardusi-gustavo/swift) — Reference Swift package with library and Apple runtime examples.
24. [`terraform`](https://github.com/gardusi-gustavo/terraform) — Reference Terraform package with modules, HCL, and Kubernetes examples.
25. [`typescript`](https://github.com/gardusi-gustavo/typescript) — Reference TypeScript package with npm utilities and DOM helpers.
26. [`wat`](https://github.com/gardusi-gustavo/wat) — Reference WebAssembly Text package with source and a runtime harness.
27. [`wit`](https://github.com/gardusi-gustavo/wit) — Contract registry for WebAssembly Component Model interfaces and worlds.
28. [`yaml`](https://github.com/gardusi-gustavo/yaml) — Reference YAML package with reusable Actions workflows, callers, and sync tooling.
29. [`zig`](https://github.com/gardusi-gustavo/zig) — Reference Zig package with memory, C-interop, and cross-compilation examples.

### 4. `meta/`

1. [`gardusi-gustavo`](https://github.com/gardusi-gustavo/gardusi-gustavo) — Account profile: taxonomy, operating model, and repository map.

### 5. `private/`

1. `private` *(Private)* — operator-only vault backups, raw notes, and drafts

## GitHub metadata

The repositories above are mirrored locally as `github/<domain>/<repo>` — one
directory per repository domain. Git runs over SSH; workflows use the built-in
`GITHUB_TOKEN` inside each repository.

| Domain | Local folder | Repos |
| :--- | :--- | ---: |
| Data science | `data-science/` | 5 |
| Games | `games/` | 3 |
| Languages and formats | `languages/` | 29 |
| Meta | `meta/` | 1 |
| Private | `private/` | 1 |

Public total: **38** after deleting `package-ui`. It is currently 39 because
that repository still exists.

Workflow logic lives in `yaml`. The former `workflow-*`, `database-*`,
`package-*`, and `dashboard-*` repositories are retired; no consumer repository
carries a scheduled workflow.

No personal access tokens and no GitHub Apps. The operator uses an SSH key; each workflow declares its own `GITHUB_TOKEN` permissions. Administration is never granted, so automation cannot delete a repository. The private repository is operator-only via SSH.

- [Workspace manifest](https://github.com/gardusi-gustavo/json/blob/main/governance/workspace.json)
- [Local workspace runbook](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/local-workspace.md)

## Setup

Local workspace: `github/<prefix>/<repo>`, SSH for the operator, and no local copy of `private`.

Prerequisites: git, python3, opencode, and an SSH key registered with GitHub.

1. `mkdir -p ~/github/{data-science,games,languages,meta,private}`
2. `ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519_github`
3. Add the public key under Settings, SSH and GPG keys
4. `git clone git@github.com:gardusi-gustavo/yaml.git ~/github/languages/yaml`
5. Clone the rest with their SSH URLs; `opencode` for ongoing work

Every consumer repository runs three imported workflows: `event-pull-request.yml`, `event-release.yml`, and `agent.yml`. The agent is invoked by a comment.

- [Workspace manifest](https://github.com/gardusi-gustavo/json/blob/main/governance/workspace.json)
- [Local workspace runbook](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/local-workspace.md)

## Portable setup

Runs on any arm64 Android 12+ device: Termux, an Alpine container, and opencode. No root, no GPU, about 30 minutes.

Minimum: 8 GB RAM and 128 GB storage. Day to day the device is only a terminal and a review screen; CI and the agents run in GitHub Actions.

- [Portable setup runbook](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/portable-setup.md)

## Operating model

Think in chat; one conversation is one parent issue. Convert it to an issue in this profile, or to a comment, then delete the chat. Each issue fans out into one child per repository and outcome, becomes a short readable spec, and only then does an agent draft a small PR. Humans review slowly and merge.

Budgets are bands, not targets:

| Resource per day | Floor | Roof | Target |
| :--- | ---: | ---: | ---: |
| AI spend | $0.50 | $1.50 | $1.00 |
| Review | 60 min | 180 min | 120 min |
| Chat and thinking | 30 min | 90 min | 45 min |
| Inbox triage | 15 min | 45 min | 30 min |
| Merged PRs | 5 | 15 | 10 |
| New issues | 5 | 15 | 10 |

A PR should take about 12 minutes to review: 4 files, 250 lines, 5 commits.

Caps are per repository, never global: the inbox holds up to 100 open issues, each repository up to 20, with one ready PR and two drafts at a time. Work is chosen by priority, one repository at a time, until that repository's queue clears; a low-value repository may wait indefinitely.

Hardest first: review and merge at the start of the day, triage the inbox at the end. Empty is not the goal; flow is. Daily review, weekly triage, monthly restore drill.

Agents add issues, comments, labels, and pull requests. They never create or delete repositories, never change settings, and never edit or delete issues or pull requests.

- [Operating model](https://github.com/gardusi-gustavo/json/blob/main/docs/runbooks/operating-model.md)
- [Operating budgets](https://github.com/gardusi-gustavo/json/blob/main/governance/operating.json)

## Daily workflow

1. **Generate** — comment `/agent code` on an issue. opencode plus the repository's `GITHUB_TOKEN` produce a **draft** pull request. No CI yet.
2. **Adjust** — comment `/agent adjust <text>` on the pull request when the draft needs work.
3. **Warm up** — each morning, open the drafts you intend to review and mark them **ready for review**. CI runs only on ready pull requests.
4. **Review** — read the diff carefully, check the evidence and the tests, then approve with the main account. One approval is required; the bot never approves.
5. **Merge** — merge once CI and approval pass.
6. **Release** — publish a GitHub Release. `event-release.yml` builds and attaches the assets.

Drafts are the waiting queue. No personal access token, no scheduled workflow, no empty commits.

## Roadmap

| Phase | Focus | Exit criteria |
| :--- | :--- | :--- |
| Now | Manual loop: write issues, generate with opencode, review and merge. Local workspace with SSH and the built-in token. | Zero live Gitea references; one ready PR per repo |
| Next | Full automation: orchestrator picks issues, generator opens drafts, advisory AI review, daily budget ledger and state backups. | No repo selection or dispatch by hand |
| Later | Cloud runtime only where state is unavoidable: game progress API, datasets on object storage, Pages stays the UI. | One game keeps progress across devices |