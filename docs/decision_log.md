# Decision Log

Key decisions made while building the demo, with the reasoning behind each.

## 1. Use case: first-pass review of insurance claims

- **Options considered**: (A) P&C claims first-pass review, (B) automating my own job-search workflow.
- **Decision**: A.
- **Why**: Claims review is a realistic, rule-heavy financial-services process where AI judgment and human approval must coexist. It also connects directly to my prior work specifying insurance policy and premium rules for SAP for Insurance.

## 2. Product selection based on UiPath's current focus

- Public signals (earnings commentary, FUSION 2026 announcements, and Tokyo job postings) point to three focus areas: **agentic automation and orchestration**, **Test Cloud**, and **Cartographer / Map of Work**.
- Checked what the Community plan actually provides before planning:
  - Agent Builder, Maestro, Action Center, Document Understanding, IXP: available.
  - Cartographer: available as a desktop app (installed on an Apple Silicon Mac).
  - Test Manager: not provisionable on Community; the Test Cloud trial now requires a business email.
- **Decision**: Build the agent first (core of the demo), then extend with Maestro, Action Center, Cartographer, and Agent Evaluations.

## 3. Human-in-the-loop by design

- The agent never issues a final denial. Anything that *might* be excluded (drunk driving, illness, high value, duplicate claims, ambiguity) is returned as **Needs Review** with a cited article and a reason.
- **Why**: In regulated insurance operations, an AI denial without human review creates compliance and customer-trust risk. The agent's job is to sort and explain, so reviewers spend time only where judgment is needed.

## 4. Rule order inside the prompt

- Check document completeness first (Art. 7), then exclusions and coverage (Arts. 1, 5, 6, 10), duplicates (Art. 9), payout calculation (Arts. 2–4), and finally the high-value threshold (Art. 8).
- **Why**: Mirrors how a human examiner works. Incomplete claims are returned immediately without wasted evaluation.

## 5. Switching from PDF input to text input

- The first version used a **File** input with the built-in **Analyze Files** tool.
- The prompt reference to the file argument never resolved, so the file was not passed to the model (see `troubleshooting.md`).
- **Decision**: Timebox debugging, then switch to a **String** input so the end-to-end logic could be tested the same day. The rule logic and output schema are unchanged.
- **Next**: Re-test the PDF version using the reference format that turned out to work (`{{input.<argumentName>}}`).

## 6. Fictional data only

- Fictional insurer ("Harukaze"), fictional names, and a 10-article fictional accident policy. No real customer data, internal information, or personal information.
