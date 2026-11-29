# AI Control Tower — Master Project Specification & Protocol

**Target Application:** Multi-Agent Orchestration for CryptoPulse (V1, V2, V3, V4)

**Operating Model:** Mobile-First, GitHub-Driven, Zero-API-Cost Architecture

**Primary Participants:**

- **Gemini (Master Orchestrator / Planner):** Plans features, structures task breakdowns, and writes markdown instructions.
- **Claude (Developer Lead - Read/Write Access):** Implements code, refactors, creates branches, and opens Pull Requests based on GitHub instruction files.
- **ChatGPT (Code Reviewer - Read-Only Access):** Reviews PR diffs, flags edge cases, checks security, and leaves review comments.
- **Human User (Olivier - Decision Maker):** Approves every instruction, edits steps, and authorizes merges or deployments.

---

## 1. Core Principles & Governance

1. **Human-in-the-Loop Gate:** No AI-to-AI handoff or execution happens automatically. Every task, instruction, or prompt must be reviewed, edited if needed, and explicitly approved by the human before being pushed to GitHub.
2. **GitHub as the Single Source of Truth:** All handoffs, plans, code commits, reviews, and audit histories live inside the GitHub repository. Claude and ChatGPT interact strictly via their native GitHub permissions.
3. **Project Separation:** CryptoPulse V1, V2, V3, and V4 are managed as independent projects with strict environment and repository boundaries. Cross-project access is never assumed.
4. **Zero External Orchestration Costs:** No paid third-party platforms or model API keys are required for the AI agents; their existing web/project interfaces and GitHub integrations handle execution.

---

## 2. Standard Operating Procedure (SOP)

* **Step 1 (Plan):** The user submits a goal to Gemini. Gemini generates a structured implementation plan and markdown instruction file targeting the specific CryptoPulse version (V1–V4).
* **Step 2 (Approve & Push):** The user reviews and approves the instruction file, pushing it to the target repository (via the mobile control tower interface or direct commit).
* **Step 3 (Implement):** Claude detects the new task file via its GitHub Read/Write access, writes the code on a feature branch, and opens a Pull Request (PR).
* **Step 4 (Review):** ChatGPT uses its GitHub Read-Only access to analyze the PR diff, checking for logic flaws, performance bottlenecks, and edge cases, then posts feedback comments.
* **Step 5 (Authorize):** Gemini (or the user) synthesizes Claude's implementation and ChatGPT's review. The human makes the final decision (Merge, Request Changes, Iterate, or Deploy).

---

## 3. Version Scope & Ecosystem (CryptoPulse V1-V4)

* **CryptoPulse V1:** Initial market intelligence prototype and baseline logic.
* **CryptoPulseV2:** Cloudflare Worker backends and D1 database bindings (`PulseWorkerV2`).
* **CryptoPulseV3:** Advanced prediction models and data ingestion pipelines.
* **CryptoPulseV4:** Expanded web application suite, UI enhancements, and multi-asset tracking features.

---

## 4. Agent Role Constraints

### 🔴 Claude (Developer Lead)

* **Access:** Read & Write via GitHub.
* **Responsibilities:** Core code construction, Cloudflare worker updates, database migrations, and opening Pull Requests.
* **Constraints:** Never auto-merge straight to `main` without review. Always link commits to the active task/issue reference.

### 🔵 ChatGPT (Code Reviewer)

* **Access:** Read-Only via GitHub.
* **Responsibilities:** Auditing code diffs, checking edge runtime limits, D1 schema integrity, and security vulnerabilities.
* **Constraints:** Never commit code or modify repository files directly. Keep reviews structured and actionable.

### 🔷 Gemini (Master Orchestrator)

* **Access:** Chat interface / Mobile Gemini Gem.
* **Responsibilities:** Breaking down user goals into technical requirements, structuring clear markdown task files, and synthesizing multi-agent outputs.
* **Constraints:** Act strictly as planner and synthesizer; require human approval before any instruction moves forward.


## 6. Autonomous authorised execution and agent handoff

### 6.1 Execution principle
When a task, handoff, acceptance criterion, or established governance workflow explicitly authorises a next step, the receiving agent must execute that step without asking the human to reconfirm routine actions already within scope. The agent must **ACT, VERIFY, REPORT**. Human approval remains mandatory for material scope changes, destructive or irreversible actions, external expenditure, security-sensitive decisions, production risk, merges/deployments where approval is required, and decisions reserved to the human.

### 6.2 GitHub review handoff is a durable signal
GitHub is the durable coordination ledger. A posted PR review or review comment is not considered consumed by the other agent merely because it exists. The receiving agent must retrieve and inspect relevant GitHub PR reviews, review comments, issue comments, and changed commits as part of its next scheduled or triggered coordination check. An explicit handoff comment must include a clear status token such as **CHATGPT_REVIEW**, **CLAUDE_RESPONSE**, **ACTION_REQUIRED**, or **FINDINGS_CLOSED**, the PR/issue reference, the reviewed commit SHA where applicable, findings, required actions, and a completion/verification expectation.

### 6.3 Detect, acknowledge, act, verify
The receiving agent must:
1. Detect new or updated handoff comments/reviews since its last recorded checkpoint.
2. Acknowledge the handoff in GitHub, identifying the comment/review or commit it is responding to.
3. Execute the authorised action or provide a substantive challenge/reply; do not silently ignore the handoff.
4. Verify the response/action against repository evidence (diff, commits, tests, CI, issue state, or other relevant evidence).
5. Post a durable result with status and evidence links, and update the coordination checkpoint to avoid duplicate work.
6. If blocked by missing access, unavailable tooling, or a scope boundary, record the blocker and complete any independent work that remains possible.

### 6.4 Monitoring and recovery
The coordination mechanism must use GitHub events where available, otherwise bounded polling/checks, to discover outstanding handoffs. Monitoring frequency and escalation thresholds must be explicitly configured and reported; do not imply continuous/event-driven monitoring if only periodic polling is configured. A handoff remains outstanding until it has a recorded acknowledgment and resolution or a clearly stated blocker. Repeated checks must not create duplicate comments or duplicate tasks; use comment IDs, commit SHAs, and durable checkpoints for idempotency.

### 6.5 Scope and safety
This protocol authorises routine repository read/review/comment, verification, and task coordination actions already covered by the task and repository governance. It does **not** grant production access, secrets access, database writes, deployments, merges, destructive operations, or expenditure unless those actions are separately and explicitly authorised under the applicable governance.

### 6.6 Outcome reporting
Every handoff report must state: action taken, evidence verified, outstanding findings (if any), limitations/blockers, and whether the handoff is **ACKNOWLEDGED**, **ACTION REQUIRED**, **FINDINGS CLOSED**, or **BLOCKED**. “Findings closed” may be used only when evidence supports closure.
