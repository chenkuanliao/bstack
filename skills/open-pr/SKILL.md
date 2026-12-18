---
name: open-pr
description: "Use only when the user explicitly invokes open-pr. Carry an agreed idea or existing branch through implementation, verification, council review when needed, and publication of a new or updated pull request. Record decisions and leave the PR unmerged."
disable-model-invocation: true
---

# Open PR

Take ownership of the work remaining between the discussion and an open pull request. An explicit invocation authorizes ordinary task-scoped branch creation, commits, pushes and PR publication, subject to the user's limits and applicable repository and harness rules. Never merge, enable auto-merge, request reviewers or post separate comments unless explicitly asked.

Accept natural language and skill references in any order. Read the current request for overrides. Earlier discussion supplies the goal and prior work, so a past council request alone does not trigger a fresh review.

| Example | Behavior |
| --- | --- |
| `/open-pr` | Finish the agreed work and reuse a current implementation review or run one. |
| `/open-pr into release` | Target the specified base branch. |
| `/open-pr without council` | Skip council and still verify the work. |
| `/open-pr $council` | Request a fresh feedback round. |
| `/open-pr $council 9 max 5 rounds $pr-ready` | Run fresh iterative review after implementation, then use the named PR skill. |

## 1. Establish scope and inspect existing work

- Recover the goal, constraints, settled decisions, non-goals and acceptance criteria from the task, conversation and relevant branch notes. Inspect the actual work even if `dev` was used. Continue from what is complete.
- Read repository instructions, contribution guidance and PR templates. Resolve any explicitly requested publishing skill early so you can meet its prerequisites. Use the harness's skill lookup or read the installed skill instructions. If a requested skill is unavailable, report it and ask how to proceed before substituting another workflow.
- Check remotes, branch, working tree, existing PR and full proposed diff. Honor the requested base, otherwise use the matching PR's base, known branch lineage or repository default. Clarify ambiguous stacked branches or conflicting PR targets. Use a suitable task branch. Protect unrelated work, including staged files and commits. Never publish unrelated changes, secrets or private notes.
- Decide routine trade-offs independently. Ask only for a consequential unresolved choice, genuinely missing authorization or a blocker you cannot resolve. Keep progressing on independent work.

## 2. Implement and verify

- Complete the agreed scope. Preserve working changes and avoid unrelated cleanup. Track meaningful decisions with the alternative, reason and downside in the conversation or an existing private branch note. Distinguish agreed choices from your own assumptions.
- Add appropriate tests and update affected documentation. Run relevant builds, tests and repository checks. For performance claims, measure against a comparable baseline and record the setup, results and limitations.
- Inspect the complete change against the base, including pending work intended for the PR. Fix defects, check edge cases and rerun affected checks. Make focused commits following local conventions. Ensure reviewers can see the full intended change.

## 3. Decide whether council is needed

Apply the first matching rule after implementation and initial verification.

1. **Explicit skip** — do not run council.
2. **Fresh review requested** — an explicit council request in this invocation takes precedence over prior reviews. Pass through the user's target and round cap. A cap alone does not supply a target.
3. **Current review available** — reuse a completed council review of this implementation, including one from `dev`. Check the conversation or private branch notes for the reviewed scope, revision, findings and outcome. Compare the reviewed content with the proposed PR, including any then-uncommitted changes. Trivial cleanup or committing identical content does not invalidate a review. Carry forward unresolved findings and respect the prior round cap.
4. **Otherwise** — automatically run council once. This includes plan-only reviews, incomplete reviews, uncertain coverage and material changes to behavior, scope or risk since the last review.

When running council, follow the installed `council` skill for roster, delegation, scoring, overrides and stopping conditions. Provide the goal, full diff, constraints, decisions and verification evidence. Use one read-only feedback round unless the user supplied a target score. A target enables council's iterative mode. Never invent a score target or silently skip an unavailable review.

After council finishes, assess findings independently, fix legitimate issues and retest. Keep feedback-only review itself read-only. Do not restart the loop for routine fixes or to chase a score after the cap. Recheck significant later changes and disclose anything outside the reviewed scope. Keep scores, overrides and internal review discussion in chat.

## 4. Prepare and publish once

- If the user named a PR preparation or publishing skill, follow it at this stage in place of the built-in process. Convey the existing authorization and decisions. Respect mandatory approval requirements. If it publishes, verify that PR and do not publish again. Otherwise finish publication below.
- By default, follow repository style and templates. When unspecified, use a concise title such as `fix(parser): handle empty input`. Open with the problem and outcome. Include only useful sections for changes, decisions and trade-offs, results and limitations. Always summarize verification, including failed or skipped checks and reasons. Show a concrete example for an API change or comparable numbers for a performance claim.
- Before any push or publication, check the final diff, base, destination and test results against the actual revision. Retest changes made during preparation. Prefer a ready PR when verified. Use a draft for unresolved serious defects or failing or incomplete required local checks, explaining what remains. Minor disagreements or a missed score alone need not block publication. Honor explicit draft preferences and repository requirements.
- Use the host's available PR tools or authenticated CLI. Push the task branch and create or update the matching PR. Preserve relevant human-written content. Verify the URL, base, head and draft status. If publication is blocked, report what succeeded, the exact blocker and what remains.

## 5. Hand back

Lead with the PR link, base, head and status. Summarize the implementation, important decisions and reasons, test and benchmark evidence, gaps and remaining risks. Say whether council ran, was reused or was skipped, with the actual outcome and any justified overrides. Keep the report short enough to read on a phone.
