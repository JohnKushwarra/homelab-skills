# Choosing the team

Start with the owner's instructions, available providers and evidence from comparable runs. Model lists change. Check what the current session can actually delegate to.

| Role | Selection rule |
| --- | --- |
| Author | Match the difficulty of the design decision. Keep a repetitive, bounded edit with a worker that has handled similar changes reliably. |
| Test writer | Choose someone who can work from the public contract and independent examples. Use a different model family from the author when possible. |
| Reviewer | Give a fresh agent the request and final diff. Check the underlying model family, since two providers can serve the same model. |
| Challenger | Pick an agent that has found reproducible boundary failures. Give it a narrow target, such as interrupted writes. |
| Auditor | On a large run, choose someone independent of the main authors to compare the integrated result with the original request. |

## What to learn from each run

Keep a private row per role with the task type, model family, effort, first check result, confirmed defects, repair count and evidence for the next choice. Separate quota or tool failures from implementation errors. A reviewer with no findings can still have done excellent work.

A single run is a clue. Prefer patterns that repeat on similar tasks. Respect explicit model choices and report unavailable providers before changing the plan.
