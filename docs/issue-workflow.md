# ChessRealms issue workflow

Open issues in the repository responsible for the work and check for an existing
issue first. The linked YAML files define the current fields and which ones are
required.

## Development forms

| Form | When to use it | Default issue type |
| --- | --- | --- |
| [Development task](../.github/ISSUE_TEMPLATE/development_task.yml) | Track scoped implementation, maintenance, or design work, including individual work items for an agreed feature. | Task |
| [Development feature](../.github/ISSUE_TEMPLATE/development_feature.yml) | Track an agreed feature the team plans to implement. | Feature |
| [Development bug](../.github/ISSUE_TEMPLATE/development_bug.yml) | Track the fix for a known defect when the team can describe the intended behavior and scope. | Bug |

## Community forms

| Form | When to use it | Default issue type |
| --- | --- | --- |
| [Bug report](../.github/ISSUE_TEMPLATE/bug_report.yml) | Report a reproducible problem for maintainers to investigate and triage. | Bug |
| [Feature request](../.github/ISSUE_TEMPLATE/feature_request.yml) | Propose a new capability or improvement for discussion and evaluation. | Feature |

When the team agrees to implement a requested feature, link the Feature request
from the Development feature issue. Link individual Development tasks to the
feature they support. When a bug report leads to a separate Development bug,
link the original report.

The [issue chooser configuration](../.github/ISSUE_TEMPLATE/config.yml) allows
blank issues. Use the [support guide](../SUPPORT.md) for usage questions and
the [security policy](../SECURITY.md) for private vulnerability reporting.

## Describe the scope

- In a development issue, use **Context** for the problem, affected area, and
  relevant background. Use **Expected outcome** to describe what should be
  different when the work is complete.
- Use **References and scope notes** for links to proposals, feature-map entries,
  and related issues. Record any boundaries that matter, including affected
  components and follow-up work outside the current issue.
- Add **Acceptance criteria** to a development task or feature when specific
  conditions will help verify completion. On a development bug, use
  **Reproduction and regression checks** for known reproduction steps and
  checks that will catch the defect if it returns.
- In a community report or request, put the affected behavior and context in
  the form's problem and outcome fields. Keep each issue focused on one problem
  or closely related change.

## Keep issue descriptions useful throughout delivery

Write the issue body so it remains useful during triage, implementation, and
review. An engineer should be able to read it at any of those stages and
understand why the work exists, what it covers, and how to verify completion.

- Use **Context** for the problem, affected users or components, and the
  behavior that motivates the work.
- Use **Expected outcome** for the result available when the issue is complete.
- For a task or feature, use **Acceptance criteria** for conditions a reviewer
  can verify. For a bug, use **Reproduction and regression checks** to describe
  how to reproduce the defect and verify the fix. Reference an agreed policy
  or contract for values and rules it already defines.
- Use **References and scope notes** for relevant sources, scope boundaries,
  and durable prerequisites. When another issue supplies a prerequisite,
  link it and state what it provides.

Use GitHub fields and issue relationships for priority, progress, and
dependency state. Record implementation and review updates in comments or
linked pull requests. For a feature that needs product decisions, use a
Development task to record the policy and its verification examples. Draft
the implementation criteria against that policy.

Revise the issue body when a factual correction or an agreed change to the
outcome or scope warrants it. Use linked issues for separate deliverables.

## Use GitHub fields during triage and delivery

- **Issue Type** describes the kind of work. The form sets the default shown
  above. Confirm the type during triage and update it if the issue's purpose
  changes.
- **Priority** records the urgency and relative importance of the work. Set it
  during triage using the configured Priority field and its available values.
  Leave it unset when priority is undecided.
- **Project Status** tracks progress on a GitHub Project. Use the project's
  existing **Status** options and update the item as work starts, moves through
  review, or completes.

Use the GitHub fields for classification, priority, and progress so the issue
body stays focused on context, scope, and outcomes.
