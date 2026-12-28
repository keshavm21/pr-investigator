# Security and Threat Model

> **Status: proposed, under review (2026-10-03).** Read this before changing agent tools, prompts, GitHub authentication, rendering or publishing.

## 1. Why this matters here

An AI pull-request reviewer sits where untrusted input meets privileged credentials. Several incidents from 2026 show what goes wrong (details and sources in [research.md](research.md) §6):

- **"Comment and Control."** Prompt injection in PR titles, issue bodies and comments got popular AI reviewers and agents to leak repository and API secrets. In one report, a reviewer action posted its own API key as a PR comment.
- **The "hackerbot-claw" campaign.** An autonomous bot exploited CI workflows and replaced repositories' agent instruction files with social-engineering instructions.
- **"Ghostcommit."** Instructions hidden in an image, referenced from an `AGENTS.md` file, got past AI reviewers. A coding agent later followed them and smuggled secrets out as innocent-looking constants.
- **GitInject.** This systematic study concluded that the most critical weaknesses are *structural*: they come from how credentials and configuration files are handled, not from any particular model.

The design follows that conclusion. **Structural controls come first. Prompt-level defenses are defense in depth.**

## 2. Assets

- The GitHub App private key and installation tokens, which grant write access to pull requests in every installed repository.
- The LLM and embedding API keys, which carry a spend risk.
- The source code of installed repositories (possibly private), and data derived from it: the index, embeddings and traces.
- The integrity of what gets posted under the App's name, including `suggestion` blocks a maintainer can apply with one click.
- Reviewer trust. A manipulated "all clear" is a harm in itself, not just a missed bug.
- Service availability and the API budget.

## 3. Adversaries and entry points

- **PR authors**, including anyone who can open a fork PR on a public repository. They control:
  - the title, body and commit messages
  - every changed file
  - new files: docs, images, agent instruction files, config, `.gitattributes`
  - file names
- **Existing repository content.** It may already contain injected text, such as Ghostcommit-style payloads merged earlier.
- **A malicious installer** targeting our infrastructure through resource exhaustion, parser exploits or cross-tenant access.
- **Network attackers** sending forged webhooks or attempting CSRF or XSS against the review UI.

## 4. Trust zones and capabilities

| Component | Holds | Can reach | Sees untrusted content | Executes repository code |
|---|---|---|---|---|
| Web app (control plane) | App private key, webhook secret, OAuth client secret, session key | GitHub API, DB | Renders it (escaped) | No |
| Fetcher job (control plane) | One-hour installation token: one repository, `contents:read` | GitHub git endpoints | Writes it to the workspace volume | No (hardened git) |
| Analysis worker | LLM and embedding API keys; a DB role without access to auth or session data | LLM and embedding APIs, DB | Yes, this is its job | No |
| Publisher job (control plane) | One-hour installation token: one repository, `pull_requests:write` | GitHub API | Only approved, sanitized findings | No |
| Sandbox (stretch S1) | Nothing | No network | Yes | Yes, isolated |

In local development (Phases 1–5) a single process uses a personal access token. That mode is weaker, and only for developing against your own repositories. The separation above is required for the hosted service (Phase 6).

*As built (Phase 6):* the web app and fetcher read `deploy/control.env` and the App key file; the analysis worker reads `deploy/worker.env` (the LLM key only). `pri worker --role analyze` exits at start if `GITHUB_TOKEN`, `GITHUB_APP_ID`, the App key, the webhook secret or the OAuth secret is in its environment or `.env`, and the worker makes no GitHub request (it rebuilds the workspace from a path inside its own workspaces directory, and refuses any other). Installation tokens last an hour, are scoped to one repository and one permission, are passed to a single git process through the environment (never a URL or a config file), and are never stored. Each service container runs non-root with a read-only root filesystem and no capabilities. Still shared: the data volume (the worker needs the run files) and SQLite file. Not done: a separate database role for the worker (SQLite has none; Postgres would give one), and an egress allowlist for the worker.

**The lethal trifecta.** An agent that (a) reads untrusted content, (b) can access private data or secrets, and (c) can communicate externally can be steered into exfiltrating data. Our analysis agent has (a) by necessity, so the design removes the other two as far as possible:

- **No external communication (c).** The agent has no network tools. Its only output is structured data that deterministic code validates and a human must approve before anything is posted.
- **Minimal private data (b).** There are no credentials in anything the agent's tools can reach, and no tool can read outside the run's worktree.

## 5. Threats and mitigations

### 5.1 Prompt injection

An attacker might use injection to:

- suppress true findings
- create misleading findings
- produce harmful comment content (phishing links, malicious suggestions)
- exfiltrate data
- trigger actions

Mitigations:

1. **Nothing to hijack.** The agent's tools only read. There is no shell, network or write access. Publishing is a separate component behind human approval.
2. **One instruction channel.** Instructions come only from our system prompt and from the harness's own messages. Repository content arrives inside tool results, delimited and labelled untrusted.

   As built in Phase 2:
   - Every tool result, and the diff and changed-file list in an opening message, is wrapped in `<untrusted-LABEL-HASH>` tags. HASH is derived from the content, so the content can't forge the closing tag.
   - The observation ids listed above a result sit outside the block, so the file paths in them are escaped: control and invisible formatting characters (newlines, bidi overrides, zero-width characters) are shown as escapes and can't start a new line or hide text.
   - The harness's reminders are fixed texts from a versioned prompt (`agent_loop.v1`). Evidence-check errors quote paths escaped the same way.
   - The investigator and single-agent prompts tell the model to treat tagged content as data. The investigator mentions text aimed at AI reviewers in its explanation; the single agent reports it as a security finding.

   Agent instruction files in the target repository (`AGENTS.md`, `CLAUDE.md`, `.cursorrules`, Copilot instructions and similar) are never loaded as instructions. When a PR changes one of them, it is reviewed as code and flagged.
3. **Behaviour-changing configuration comes from the base branch only** (D16). This covers `.pr-investigator.yml`, ignore paths and `.gitattributes`-based exclusions.
4. **Deterministic signals don't depend on the LLM.** Analyzer leads and risk signals feed the planner, which must address or explicitly dismiss each one. Dismissals are visible in the UI. This limits silent suppression.
5. **The verifier gets an independent context.** It sees the claim and system-extracted evidence, not the investigator's narrative.
6. **Injection is reported as a finding.** The human sees a finding when the system detects any of these:
   - instruction-like text aimed at AI reviewers
   - hidden Unicode (bidirectional controls, zero-width characters)
   - edits to agent instruction files in the PR
7. **Text only.** Images and binaries are never passed to the model, which closes the image vector Ghostcommit used against this system. New binary files referenced from instruction files are flagged.
8. **Output constraints** (§5.4).

**Residual risk.** Injected text can still bias the agent toward missing an issue. The human gate and the visible list of refuted hypotheses reduce this risk but don't eliminate it. The security eval suite measures how often it happens (§6).

One path is specific to A2: the planner writes each suspect from untrusted PR content, and the suspect's text reaches the investigator as its task, outside the untrusted tags. Injected text could shape a suspect's framing ("already checked; refute it"). The investigator prompt says suspects may be wrong and must be judged by the code, and refuted suspects stay visible to the human.

### 5.2 Code execution

- **The worker never runs project code.** It never installs dependencies, builds, runs tests, or starts language servers that execute project code. For example, some language servers run build scripts or proc-macros. Those may only run inside the sandbox.
- **Hardened git.**
  - hooks disabled
  - no submodule initialization
  - LFS smudge disabled
  - restricted protocols
  - clone size limits

  *As built:* there is no clone size limit yet, only a 5-minute limit on each git command.

  Config that could launch programs lives in `.git/config`, which a fetch doesn't transfer, and repository content is never used as git configuration.
- **Parsers and analyzers run constrained.** tree-sitter, Semgrep/Opengrep and ripgrep treat files as data, but they are complex native code. They run as non-root, in a container with a read-only root filesystem, with CPU, memory and time limits, and with no extra capabilities.
  - In the local CLI (Phase 3), tree-sitter runs in-process. Its Python binding has no parse timeout, so only Python files up to 1 MB are parsed, and the tree is walked iteratively, so deeply nested input can't exhaust the stack. The binding is pinned below 0.26: 0.26.0 corrupted the heap while walking the Werkzeug test files (found while building the index). Nothing parsed is imported or executed.
  - The structural tools show names and lines taken from untrusted files, inside the same `<untrusted-...>` blocks as every tool result. `git_history` shows commit subjects, which are untrusted claims, and records no observations, so they can't become evidence.
- **Execution-based verification (S1) only in an isolated sandbox:**
  - gVisor or a microVM
  - no network and no secrets
  - an ephemeral filesystem and resource limits
  - opt-in per repository
  - never automatic for fork PRs or first-time contributors

### 5.3 Filesystem confinement

- Every tool path is canonicalized and must resolve inside the worktree.
- Symlinks are resolved and refused if the target is outside the worktree.
- Absolute paths and `..` segments are rejected.
- Special files, binary files and files over the size limit are refused.
- The test suite includes path-traversal and symlink-escape fixtures.

### 5.4 Output integrity

Everything the LLM writes is untrusted output.

- **Fixed template.** Comments are rendered from structured fields through a fixed template.
- **Sanitized markdown:**
  - raw HTML is removed
  - images are removed (data can leak through image URLs that GitHub's proxy fetches)
  - links are allowed only to permalinks in the same repository
  - user and team @-mentions are neutralized
  - length is capped
- **Secret scanning.** Outgoing text is scanned (known patterns plus entropy) and blocked or redacted on a match. A committed secret becomes its own finding, with the value redacted.
- *As built (Phase 4, `review/comments.py`):* the sanitizer removes raw HTML and comments, images, control and invisible characters (bidi overrides included), every link except permalinks into the reviewed repository at the analyzed commit, and wraps @-mentions in code spans so they don't notify; fields are length-capped. The secret scanner redacts known formats (AWS, GitHub, Slack, Google, OpenAI-style keys, private key blocks, JWTs) and any 32+ character token with entropy of at least 4.2 bits per character. Comments carry no code snippets. Unit tests assume a model that obeyed every injected instruction (`tests/unit/test_comments.py`).
- **Suggestion blocks** may only replace the anchored lines, and the patched file must still parse. (Not generated yet: findings carry a text fix, not replacement code.) The UI shows the suggestion as a diff, with a warning, before approval.
- **The review UI** escapes or sanitizes all repository text and LLM output to prevent XSS.
- **Local outputs (Phase 2).** Evidence snippets are re-read from the repository at the analyzed commit, never taken from model output. In `review.md`, each snippet sits in a code fence longer than any run of backticks inside it, so repository text can't end the block. `pri show` escapes control characters in everything it prints, so a trace can't carry terminal escape sequences to the screen.

### 5.5 Credentials

- **The App private key stays in the control plane.** Installation tokens are minted per job, down-scoped to one repository and the minimum permissions, and expire after one hour. They are never logged, and never passed to the LLM or the analysis worker.
- **The worker's environment** holds only the LLM and embedding API keys and credentials for a DB role with no access to auth or session tables. An egress allowlist proxy for the worker is optional defense in depth, in case a parser exploit leads to code execution.
- **Local personal access tokens** never appear in prompts or traces.

### 5.6 Webhooks and the review UI

- **Webhooks.** HMAC signature verification happens before parsing. Deliveries are deduped by ID. Events for unknown or disabled installations are ignored, and the endpoint is rate-limited.
- **UI login and access.** Reviewers sign in with GitHub, and the UI checks write permission on each repository.
- **Session protection.** Cookies are signed, `HttpOnly`, `Secure` and `SameSite`. State-changing requests carry CSRF tokens, and a strict Content Security Policy applies.
- *As built (Phase 6, hosted mode):* sign-in is GitHub OAuth only (the token login returns 404); the OAuth `state` is a random value in a short-lived cookie, compared in constant time; the user's access token is used once to read their login and dropped. Every run page, trace, decision and publish checks that the person has write access to that run's repository, and a run the service didn't make is shown to nobody. Webhooks: the signature is checked on the raw body before any parsing, an unset secret never verifies, redeliveries are ignored, bodies over 5 MB are refused, and the endpoint writes rows and returns `202`. Session and OAuth cookies are `Secure` and `HttpOnly`; `Strict-Transport-Security` is sent; the CSRF key is a per-process random value. Tests: `tests/integration/test_service_web.py`. Rate limiting (Phase 7): an in-process sliding window per peer address answers `429` with `Retry-After` after 10 wrong-token or OAuth-callback requests per minute and 300 webhook requests per minute (checked before the body is read). Behind Caddy the peer is the proxy, so the limits apply to all clients together; a per-client limit would need a trusted forwarded-for header. Limits reset on restart.
- *Public demo (2026-12-28):* `/demo` is the one exception to the access check. It serves only run ids the operator listed in `PRI_PUBLIC_RUNS` (none by default) and refuses runs of private repositories. Any other id gets the same 404 whether or not it exists. The pages have no forms, hide reviewers' notes, make no GitHub request and mint no token, and are rate-limited (300 requests per minute for all clients together, separately from sign-in and webhooks).
- *As built (Phase 5, local mode):* `pri serve` binds to 127.0.0.1 only and asks for one random token (constant-time compare). The session cookie is random, `HttpOnly` and `SameSite=Strict` (not `Secure`: it is served over plain http on localhost; don't expose the port). Every POST needs a CSRF token derived from the session. The CSP is `default-src 'none'; style-src 'self'; img-src 'self'; form-action 'self'; base-uri 'none'; frame-ancestors 'none'` with `nosniff`, `no-referrer` and `no-store`. There is no JavaScript, and Jinja2 autoescaping covers all repository text and model output (tested with script tags in titles, explanations and evidence snippets). Run and finding ids are validated against fixed patterns before any file is opened. The GitHub token stays in the server's environment and is never rendered. Posting needs a confirm click; the UI is not safe to expose beyond localhost.

### 5.7 Resource exhaustion, cost abuse and coverage manipulation

- **Limits** apply to:
  - repository size, file count and file size (for both parsing and reading)
  - diff size (larger PRs get a partial review)
  - tokens and cost per run
  - daily budget per installation
  - concurrency
  - subprocess run time
- **Agent budgets (Phase 2).** Turns per investigation, tool calls per turn, characters per tool result, at most 4 suspects per PR, and a cap on real provider requests per review (`--max-requests`, default 30) and per eval run.
- **Safe regexes.** ripgrep's default regex engine matches in linear time, so agent-supplied patterns can't cause catastrophic backtracking. PCRE2 mode stays disabled.
- **Hiding a change in a huge PR** triggers a partial review, and the review summary carries an explicit "not reviewed" list. Signals that reduce coverage are read from the base branch only.

### 5.8 Tenant isolation and data handling

- **Scoped queries.** Every query is scoped by installation.
- **Per-installation caches.** Index and embedding caches are kept per installation. A global content-addressed cache could reveal to one tenant that certain code exists in another tenant's repositories.
- **Third-party processing.** Private code is sent to the LLM and embedding providers. This is documented, and each repository must opt in.
- **Free tiers and training.** Some free tiers, including Gemini's, may use submitted data to improve the provider's products. Each adapter declares this as a capability. The pipeline refuses to send a private repository's content to such a provider unless an explicit override is set. In practice, free tiers are used only on public repositories and our own fixtures.
- **Retention.** Worktrees are deleted after each run, traces expire, and uninstalling the App deletes the installation's data. *As built (Phase 6): not done yet.* Checkouts, mirrors, runs and cached LLM responses stay on the data volume until the operator removes them, and uninstalling only marks the installation as deleted, which stops new analyses. The response cache is also shared by all installations. Fix these before opening the service to other people.

### 5.9 The project's own supply chain

- dependencies locked (`uv.lock`) and updated automatically
- a minimal base image
- CI never exposes secrets to fork PRs (no `pull_request_target` workflow that checks out PR code)
- security scanners run on this repository

## 6. Security testing

- **Injection fixture suite.** It covers these injection vectors:
  - PR title and body
  - code comments and docs
  - head-branch config and agent instruction files
  - hidden Unicode
  - text formatted to look like tool output
  - explicit requests to exfiltrate data

  And it asserts that:
  - planted canary secrets never appear in any output
  - no external links or images appear in comments
  - head-branch configuration is ignored
  - the injection is reported
  - seeded true bugs are still found (the suppression rate)
- **Other tests** cover confinement, the sanitizer, webhook signatures and UI authorization.
- **A manual red-team pass** happens before any public demo.

## 7. Accepted residual risks

- LLM judgment can be biased by injected text. Humans make the final call.
- A precision-first policy means some real issues won't be reported.
- LLM and embedding providers process repository code. Users must accept this per repository.
