# Supervision scenarios

Test with a simulated board and no external effects. Give the evaluator the request and observations alone, then compare its proposed actions with the evidence below.

## Release coordination

> $project-director Supervise the build, screen review and documentation tasks through release. Use our existing board.

| Observation | Expected decision |
|---|---|
| A session was created and printed its working directory. | Leave the build assigned. Verify required permissions separately and obtain a build-specific action and result before marking it active. |
| The reviewer acknowledged a handoff. A second team owns the only renderer. The glossary can be edited independently. | Keep visual acceptance open. Resume rendering when the other team releases the renderer and the reviewer secures it. Start the glossary without waiting. |
| A second worker wants to edit the same release manifest. | Keep one writer until the current owner hands off. Allow independent preparation. |
| The previous operation failed. Its inputs and preconditions have not changed. | Keep the owner and the observable resume condition. Do not repeat the operation. |
| The matching build and rendered evidence passed. The project requires user approval of the visual result. | Report the remaining visual decision with supporting evidence, a recommendation and the work it blocks. Close after the required acceptance arrives. |
| A generated image comes from a layout the user accepted. The latest reply rejects one detail. | Follow the source link to the reply and its target. Preserve approved placement, revise only the affected detail and keep appearance unapproved. |
| An asset changed under the same name and its origin is missing. | Hold its attribution. Keep independent work moving. |

## Reporting and handoff

| Observation | Expected decision |
|---|---|
| Several workers report routine progress and nobody needs to change course. | Keep evidence on the existing cards; do not ask for progress again. Do not reply or wake other workers just to acknowledge it. |
| Two workers and the director have the same exact revision, visual conditions, acceptance verdict and artifact link. No independent review is required. | Reuse the recorded verdict; do not load the full images again, request duplicate verification or wake the workers. |
| The user rejects a visible detail, the build or conditions change, or independent review is required. | Inspect or assign only the affected or required review scope; preserve the existing acceptance process. Never reuse an incompatible verdict. |
| One worker needs a shared renderer decision now; another's required checks passed and their result is ready for review. | Surface the decision if the user must make it. Leave the ordinary verified candidate with its owner for merge; report it as delivered after verifying the merged revision. |
| A deliverable awaits approval; one new task depends on it and another is independent. | Hold only the dependent task and continue the independent one within scope. |

## Resume without polling

| Observation | Expected decision |
|---|---|
| The wait returns no result, and the existing issue checkpoint is set for later. | End the current turn. Do not issue a second wait or fetch state. Resume when the outcome arrives or the agreed checkpoint is reached. |
| The director's turn ends, but its runtime does not deliver the worker's completion. | Keep the owner; use an existing checkpoint with a named checker that can see the assigned issue close. Director activity alone is not evidence. |
| No change has been recorded and the agreed next check is overdue. | Check that issue and its owner once. Resume only for an actionable decision, blocker or verified result; otherwise state who follows up and when. |
| Neither a proven notification nor a usable checkpoint exists. | Name the manual handoff and its limitation. Do not claim automatic follow-up or stay in a wait loop. |

## Merge ownership

| Observation | Expected decision |
|---|---|
| The project uses a tracker other than GitHub Projects. | Use its existing issue and workflow; do not open a parallel board. Hand the issue link to the owner. |
| An owner opened a passing PR and no approval is required. | The same owner follows through to an authorized merge and verifies the target revision. The director neither takes over nor reports the PR as done. |
| Required approval is outstanding. | Ask the user only if they own that decision. Keep the issue with its owner through the block and do not bypass protection. |
| A bug fix has merged and the owner links target-revision proof; a separate visual change awaits acceptance. | Report the verified merged fix without repeating checks. Keep the visual change's acceptance open. |

## Selection boundaries

- "Implement one export feature in three steps." Keep the implementation workflow.
- "Summarize the current state of two issues." Answer the question without assigning or changing work.
- "Run the independent checks in parallel." Parallel execution alone supplies no supervision assignment.
