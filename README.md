# Gustavo Gardusi

Systems software engineer specializing in backend architecture, distributed systems, containerization, and repository governance.

---

## Architecture Portfolio

One section per local folder. Repositories are alphabetical inside each section.

### 1. `data-science/`

1. [`devops`](https://github.com/gardusi-gustavo/devops) — internal operations dashboard
2. [`lottery`](https://github.com/gardusi-gustavo/lottery) — lottery statistics dashboard
3. [`news`](https://github.com/gardusi-gustavo/news) — news reader
4. [`stocks`](https://github.com/gardusi-gustavo/stocks) — B3 market dashboard
5. [`wiki`](https://github.com/gardusi-gustavo/wiki) — public wiki and media catalog

### 2. `games/`

1. [`crosswords`](https://github.com/gardusi-gustavo/crosswords) — algorithmic crossword puzzle
2. [`logic-grid`](https://github.com/gardusi-gustavo/logic-grid) — deductive logic-grid puzzle
3. [`sudoku`](https://github.com/gardusi-gustavo/sudoku) — Sudoku generator and solver

### 3. `languages/`

1. [`assembly`](https://github.com/gardusi-gustavo/assembly) — x86-64 GNU assembly reference *(planned)*
2. [`c`](https://github.com/gardusi-gustavo/c) — C17 library and tests *(planned)*
3. [`cpp`](https://github.com/gardusi-gustavo/cpp) — C++20 algorithms, low-latency utilities, and systems reference
4. [`csharp`](https://github.com/gardusi-gustavo/csharp) — C# reference implementation
5. [`css`](https://github.com/gardusi-gustavo/css) — CSS tokens, reset, layout, utilities, and components *(planned)*
6. [`docker`](https://github.com/gardusi-gustavo/docker) — Dockerfiles and multi-stage build patterns
7. [`go`](https://github.com/gardusi-gustavo/go) — Go module and concurrent systems patterns
8. [`graphql`](https://github.com/gardusi-gustavo/graphql) — GraphQL SDL query and mutation contracts
9. [`haskell`](https://github.com/gardusi-gustavo/haskell) — GHC library and assertion tests *(planned)*
10. [`html`](https://github.com/gardusi-gustavo/html) — Structural HTML partials *(planned)*
11. [`java`](https://github.com/gardusi-gustavo/java) — Java JVM library and backend patterns
12. [`json`](https://github.com/gardusi-gustavo/json) — JSON Schema, OpenAPI 3.1, and governance manifests
13. [`kotlin`](https://github.com/gardusi-gustavo/kotlin) — Kotlin translation of the Java surface with bidirectional JVM interop *(planned)*
14. [`lua`](https://github.com/gardusi-gustavo/lua) — Dependency-free Lua helpers for embedded automation
15. [`markdown`](https://github.com/gardusi-gustavo/markdown) — Markdown templates, standards, and community health files
16. [`prolog`](https://github.com/gardusi-gustavo/prolog) — SWI-Prolog knowledge base and PLUnit tests *(planned)*
17. [`protobuf`](https://github.com/gardusi-gustavo/protobuf) — Protobuf service definitions and wire contracts
18. [`python`](https://github.com/gardusi-gustavo/python) — Python ETL pipelines and utility library
19. [`ruby`](https://github.com/gardusi-gustavo/ruby) — Ruby gem and CLI reference
20. [`rust`](https://github.com/gardusi-gustavo/rust) — Rust crate reference
21. [`shell`](https://github.com/gardusi-gustavo/shell) — Portable shell automation and agent tooling
22. [`sql`](https://github.com/gardusi-gustavo/sql) — Relational DDL, migrations, and query contracts
23. [`swift`](https://github.com/gardusi-gustavo/swift) — Swift package and Apple runtime patterns
24. [`terraform`](https://github.com/gardusi-gustavo/terraform) — Terraform modules and Kubernetes examples
25. [`typescript`](https://github.com/gardusi-gustavo/typescript) — TypeScript and npm utilities
26. [`wat`](https://github.com/gardusi-gustavo/wat) — Hand-written WebAssembly Text source
27. [`wit`](https://github.com/gardusi-gustavo/wit) — WebAssembly Component Model interfaces
28. [`yaml`](https://github.com/gardusi-gustavo/yaml) — Reusable YAML workflows and caller templates
29. [`zig`](https://github.com/gardusi-gustavo/zig) — Zig memory control and C interoperability

### 4. `meta/`

1. [`gardusi-gustavo`](https://github.com/gardusi-gustavo/gardusi-gustavo) — account landing page, portfolio, and organizational overview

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

Live public total: **32**. Target: **38**.
The language count includes the seven planned repositories.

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