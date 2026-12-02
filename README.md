# Insurance Claims First-Review Agent on UiPath

[日本語版はこちら](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/README.ja.md)

An AI agent built with **UiPath Agent Builder** (Studio Web) that performs a first-pass review of accident insurance claims against a fictional 10-article policy, and routes anything that needs judgment to a human reviewer.

> All data in this repository is fictional. The insurer, policy, people, and claims were created for this demo.

## The problem

In P&C claims operations, examiners spend much of their time on routine checks: Is the paperwork complete? Is the accident inside the policy period? How much is payable? Meanwhile, the cases that genuinely need judgment, such as possible exclusions, high-value claims, or duplicates, compete for the same attention.

## What the agent does

For each claim, the agent reads the claim form and medical certificate and returns a structured first-pass decision:

| Decision | Meaning | Next step |
|---|---|---|
| **支払対象** (Payable) | All requirements met | Examiner confirms the payout |
| **要確認** (Needs Review) | Possible exclusion, illness, high value, duplicate, or ambiguity | Examiner decides |
| **書類不備** (Incomplete) | Required certificate fields are missing | Return to claimant |

Every decision includes the **estimated payout, cited policy articles, and a short rationale**, so the examiner can verify it quickly.

**Human-in-the-loop by design:** the agent never issues a denial. Anything that might not be payable is sent to a human with the reason.

## Results

Tested on 2026-12-02 with four fictional claims. **All four produced the expected decision.**

| Case | Scenario | Agent decision |
|---|---|---|
| C001 | 8 outpatient days | Payable, ¥24,000 |
| C004 | Injury while drunk driving | Needs Review (Art. 6: exclusion) |
| C005 | Influenza (illness) | Needs Review (Art. 10: illness) |
| C006 | Certificate fields missing | Incomplete; 4 missing fields identified |

Raw outputs and known issues: [results/test_results.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/results/test_results.md)

## How it is built

- **Platform**: UiPath Automation Cloud (Community plan), Studio Web, Autonomous agent
- **Rules**: 10-article fictional accident policy defined in the system prompt ([agent/system_prompt.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/agent/system_prompt.md))
- **Input / Output**: [agent/io_schema.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/agent/io_schema.md)
- **Test data**: [data/](https://github.com/meganworks/uipath-claims-agent-case-study/tree/main/data) (claim PDFs, text versions, expected results)

## What I learned

- **Rule order matters.** The agent checks completeness first, then exclusions and coverage, then calculates the payout, mirroring how an examiner works. See [docs/decision_log.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/docs/decision_log.md).
- **Debug from evidence and timebox.** A prompt-reference issue blocked the PDF input. I isolated it one variable at a time and switched to text input to keep the timeline. See [docs/troubleshooting.md](https://github.com/meganworks/uipath-claims-agent-case-study/blob/main/docs/troubleshooting.md).

## Roadmap

- [ ] Re-enable PDF input (Analyze Files / IXP)
- [ ] Fix decision labels with an output enum
- [ ] Create Action Center tasks for "Needs Review" cases
- [ ] Orchestrate intake → agent → human approval → notification with Maestro
- [ ] Document the as-is review process with Cartographer
- [ ] Add an evaluation set covering all six test claims

## About

Built by meganworks as a portfolio project (non-commercial).
