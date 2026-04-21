# Iteration 0 (preparation phase)

## Task management
**Description**: Choose right tool to manage tasks within team<br>
**Options**:<br>
| Option | Pros | Cons|
| :--- | :---: | :---: |
| GitHub issues list| • small overhead <br> • simple to handle | • no custom fields <br> • improvised sprint planning |
| GitHub Projects| • custom fields <br> • easy sprint planning <br> • atomisation | • bigger setup overhead <br> • maintenance |

**Final Decision**: GitHub Projects<br>
**Who**: @mxleann <br>
**Reasoning**: GitHub Project might have more overhead when setting up, but will give good insights and overviews over project. Plus automations will hopefully prevent us from making useless manual mistakes.

## Test Environment
**Description**: Describe what decision had to be made <br>
**Options**:<br>
| Option | Pros | Cons|
| :--- | :---: | :---: |
| Option A| upsides of option | downsides of option |

**Final Decision**: What did we choose in the end?<br>
**Who**: Who made the decision?<br>
**Reasoning**: Why did we decide on this?

## PR Structure & Branching Strategy

**Description**: We had to decide on a strategy for submitting our code changes to the upstream Open Source repository. Since we are developing a larger feature consisting of multiple logical layers, we had to choose between submitting one massive Pull Request (PR) at the end or several small, interdependent PRs (Stacked PRs).

**Options**:

| Option | Pros | Cons |
| :--- | :--- | :--- |
| **Option A: Giant Feature Branch** | • Simple Git handling (no complex rebase stacking required). <br> • Full context of the feature is available in a single location. | • Huge review effort for maintainers. <br> • High risk of fundamental structural criticism late in the process. <br> • Higher likelihood of bugs being overlooked due to "review fatigue." |
| **Option B: Stacked Pull Requests** | • Small, digestible code increments for reviewers. <br> • Enables early feedback on core logic . <br> • Increases the probability of quick acceptance and faster merges. | • High Git complexity (managing the rebase chain when changes occur). <br> • Requires strict discipline in separating tasks. <br> • Increased administrative overhead for PR management. |

**Final Decision**: Stacked Pull Requests

**Who**: @mxleann

**Reasoning**: Since we are contributing to an Open Source project, the maintainers' time is our most valuable resource. A 1000-line PR is often ignored or only superficially reviewed. By using Stacked PRs, we demonstrate professionalism and respect for the reviewers. Furthermore, this approach forces us into a clean, modular architecture, as each layer must be self-contained and logical.
(short description of workflow: https://www.stacking.dev)

# Template:

## Decision header
**Description**: Describe what decision had to be made <br>
**Options**:<br>
| Option | Pros | Cons|
| :--- | :---: | :---: |
| Option A| upsides of option | downsides of option |

**Final Decision**: What did we choose in the end?<br>
**Who**: Who made the decision?<br>
**Reasoning**: Why did we decide on this?


Offene Themen/Themen die noch dokumentiert werden müssen:
* * Arbeit im Project (also so halb Scrum aber nicht wirklich)
* * Rollenverteilung
* * PR Workflow & Handling von feature branches (wer muss wann reviewen, Benennung von branches)
* * Template für Feature Issues (User Story, ...)

