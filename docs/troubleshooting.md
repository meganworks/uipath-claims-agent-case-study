# Troubleshooting: Input Argument Not Reaching the Agent

## Symptom

- The agent ran successfully, but returned "the claim attachment reference could not be found" and no decision.
- The execution trace showed a single LLM call; the **Analyze Files** tool was never invoked.
- Health analyzer: `claimFile is not available` (error) and `Input argument 'claimFile' is unused` (warning).
- In the user prompt, the reference appeared as a red/pink pill with a text ("Tt") icon.

## Isolation steps

| # | Hypothesis | Test | Result |
|---|---|---|---|
| 1 | The pill was created before the input argument existed | Recreated the input argument, re-inserted the reference | Still red |
| 2 | Stale type information in the editor | Renamed the argument (`claimFile` → `claimPdf`) and re-pasted | Still red |
| 3 | Debug input bound to the old argument name | Re-uploaded the file under the new name | File present, still not passed |
| 4 | File type is the problem | Switched to a String input (`claimText`) | Still red: not type-specific |
| 5 | Reference format | Used `{{input.claimText}}` | **Resolved**: no issues, correct decision |

## Root cause

The reference had to be written as `{{input.<argumentName>}}`. The plain `{{<argumentName>}}` form was not resolved in this environment, and typing `@` to open the argument picker did not trigger.

## Lesson

Start from observable evidence (trace, health analyzer), change one variable at a time, and timebox. Switching to text input kept the delivery on schedule while preserving the business logic for later re-testing.
