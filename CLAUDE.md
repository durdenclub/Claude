# PM Automation — Cyclops Inc

## Critical: Monday.com Boards to Scan (ALL required every run)

Pipeline 1 (Monday → Jira) **must** fetch items from ALL three boards on every run.
Missing any board is a critical failure.

| Board Name | Board ID |
|---|---|
| Feature Requests (Anton Vibes) | `18409375185` |
| Shift4 Feature Request | `18392698949` |
| Paynote Feature Request | `18410753687` |

**Never run Pipeline 1 against a single board. Always loop through all three.**

## Connected Systems

- Monday.com workspace: Anton Iribozov Vibes (ID: 15112163)
- Jira site: cyclops-inc.atlassian.net
- Jira Cloud ID: `3fc25093-99c5-4d4a-999f-9be1afca7e0b`
- Jira project: CPS — Cyclops Software Development

## Pipeline 1 — Monday → Jira (checklist)

For each board above, in order:
1. Fetch all items with column values
2. For each item, fetch its updates/comments
3. If any comment contains "CPS-" → skip (already processed)
4. If no "CPS-" comment → create Jira Story in CPS + post Monday comment with ticket link
5. Note source board in the Jira story (Shift4, Paynote, or Anton Vibes)

## Pipeline 2 — Jira → Monday (checklist)

For every Monday item across all three boards that has a "CPS-" comment:
1. Fetch Jira issue using `getJiraIssue` with fields: `["summary", "status", "comment", "updated", "duedate"]`
2. Compare Jira `updated` timestamp to timestamp of last Monday post
3. If `updated` is newer → re-fetch comments and status before deciding on action
4. Post client-safe update only if: status changed OR a comment mentions an ETA/delivery date
5. Never post internal engineering discussions, assignee names, sprint details, or complaints

## Client-Safe Status Translations

| Jira Status | Monday message |
|---|---|
| To Do | "Your request has been logged and is in our backlog" |
| In Progress | "Work on this feature has started" |
| Done | "This feature has been completed and is being prepared for release" |
| Rejected | "After internal review, this feature will not move forward in the current roadmap cycle" |
| ETA mentioned | "Our team is targeting [date/period] for this" |

## Monday Group / Status Sync Rules

- Jira comment added → move Feature Status to **In Discovery**
- Jira status → In Progress → move Feature Status to **In Development** + move item to **Active** group
- ETA mentioned in Jira → move item to **Planned** group + post comment
- Jira status → Done/Released → move item to **Released to Prod** group
