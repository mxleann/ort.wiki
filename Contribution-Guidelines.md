# Team Agreement - Software Engineering Project

## Branch Naming Convention
Branches must follow the pattern: `type/issue-id-description`
- Types: `feature`, `fix`, `docs`, `refactor`, `chore`, `release`
- Example: `feature/42-auth-controller`
- Release Branches: branches that aggregate all changes intended for a final Pull Request to the upstream (original) repository must use the prefix release/

## Pull Request Policy
- **Small Slices:** We prefer small, incremental PRs (Stacked PRs).
- **Reviews:** At least one peer review is required for every merge.
- **QA Check:** The QA lead ensures that tests are included and passing.
- **PO Check:** The Product Owner verifies that the Acceptance Criteria are met.

## Issue Policy
### General Principles
- **Traceability:** No code shall be written without a corresponding Issue. Every Pull Request (PR) must be linked to at least one Issue.
- **Atomic Tasks:** Issues must be broken down into small units that can be completed within a few days. If an Issue is too large, it must be converted into a Parent Issue (Epic).

### Hierarchy & Sub-issues
- **Parent/Feature Rule:** Any feature that requires implementation across multiple branches or multiple Stacked PRs **must** be managed via a Parent Issue.
- **Sub-issue Creation:** - Use the GitHub "Sub-issue" feature to break down the main feature into technical units (e.g., API, Logic, UI, Documentation).
    - Each Sub-issue must have a clear, singular focus.
- **Dependency Rule:** A Parent Issue (Epic) **must not** be moved to "Done" until every single associated Sub-issue is verified and set to "Done."

### Definition of Ready (DoR)
An Issue is only ready for implementation ("In Progress") if:
- It has a clear **Description** using the team's standard template.
- It contains a checklist of specific **Acceptance Criteria**.
- It is assigned to the **GitHub Project**, and an **Estimate** is provided.
- At least one **Team Member** is assigned to the task (Assignee).

### Closure Policy
- **Sub-issues:** Are closed as soon as their specific PR is merged and verified.
- **Parent Issues (Epics):** Are closed during the **Sprint Review** after the Product Owner (PO) confirms that the entire feature meets the stakeholder requirements.

## Definition of Done (DoD)
A task is only "Done" if:
1. Code is reviewed and approved.
2. All automated tests pass.
3. Documentation (inline and/or Wiki) is updated.
4. The Product Owner has verified the functionality.
5. PR is linked to the issue
6. 'actual spent time' is assigned to the ticket