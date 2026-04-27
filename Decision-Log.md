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

## Development Environment
### IDE
**Description**: Choose the IDE that the software will be developed inside <br>
**Options**:<br>
| Option | Pros | Cons|
| :--- | :---: | :---: |
| VSCode| • very popular and well supported <br> • huge extension ecosystem <br> • highly customizable <br> • open source and free to use <br> • very familiar to some of us | • only partial Kotlin support (no debugging!) <br> |
| IntelliJ IDEA| • full Kotlin and Gradle support <br> | • proprietary <br> • limited free version (sufficient though) <br> |

**Final Decision**: IntelliJ IDEA<br>
**Who**: @andrewille <br>
**Reasoning**: IntelliJ offers full Kotlin support including a debugger which is essential for our development.

### Running and debugging
**Description**: Determine how to run/debug the software <br>
**Options**:<br>
| Option | Pros | Cons|
| :--- | :---: | :---: |
| Containerized (Docker/Podman)| • guarantees same environment for everybody <br> | • (much) more build time / overhead <br> • complicated to set up debugging <br> • our code would only be tested in Linux environment (but must run on any OS!)|
| Direct run in Gradle| • used anyways in the project <br> • sets up JDK 21 automatically <br> • can be run and debugged directly within IntelliJ <br> | • not suited for production deployment|

**Final Decision**: Gradle / No containerization<br>
**Who**: @andrewille <br>
**Reasoning**: For development it is the easiest to just use Gradle inside IntelliJ IDEA. A container would add too much complexity and overhead. Gradle sets up its own JDK 21 anyways so the environment will be pretty similar for all of us. We will not touch OS-specific functions and our code must run on any OS anyways.

## PR Structure & Branching Strategy

**Description**: We had to decide on a strategy for submitting our code changes to the upstream Open Source repository. Since we are developing a larger feature consisting of multiple logical layers, we had to choose between submitting one massive Pull Request (PR) at the end or several small, interdependent PRs (Stacked PRs).

**Options**:

| Option | Pros | Cons |
| :--- | :--- | :--- |
| Single PR | • Simple Git handling (no complex rebase stacking required). <br> • Full context of the feature is available in a single location. | • Huge review effort for maintainers. <br> • High risk of fundamental structural criticism late in the process. <br> • Higher likelihood of bugs being overlooked due to "review fatigue." |
| Stacked Pull Requests | • Small, digestible code increments for reviewers. <br> • Enables early feedback on core logic . <br> • Increases the probability of quick acceptance and faster merges. | • High Git complexity (managing the rebase chain when changes occur). <br> • Requires strict discipline in separating tasks. <br> • Increased administrative overhead for PR management. |

**Final Decision**: Stacked Pull Requests

**Who**: @mxleann

**Reasoning**: Since we are contributing to an Open Source project, the maintainers' time is our most valuable resource. A 1000-line PR is often ignored or only superficially reviewed. By using Stacked PRs, we demonstrate professionalism and respect for the reviewers. Furthermore, this approach forces us into a clean, modular architecture, as each layer must be self-contained and logical.
(short description of workflow: https://www.stacking.dev)


## Branch Governance Implementation

**Description**: We had to choose the technical mechanism to enforce our branch policies (reviews, status checks, and push restrictions). Since we are using a "Stacked PR" workflow, we needed a solution that provides high security for the release branches while allowing the necessary flexibility (like force-pushing for rebasing) on feature branches.

**Options**:

| Option | Pros | Cons |
| :--- | :--- | :--- |
| **Classic Branch Protection Rules** | • Simple and well-known interface. <br> • Standardized across most GitHub projects. | • Rigid configuration; difficult to apply different rules to different branch patterns. <br> • Often blocks force-pushes globally, which breaks the rebase-heavy "Stacked PR" workflow. |
| **Branch Rulesets** | • High granularity (can target `main` and `feat/*` differently). <br> • Specifically allows "Force Push" only for rebasing purposes. <br> • Supports bypasses for specific roles (e.g., Admins) more elegantly. | • Slightly more complex initial setup. <br> • Requires understanding of overlapping rule logic. |

**Final Decision**: Branch Rulesets**

**Who**:@lmusterer

**Reasoning**: We chose Branch Rulesets because they are the only way to technically support our "Stacked PR" strategy. Unlike classic protection, Rulesets allow us to protect the `main` branch with a "No Force Push" policy while simultaneously allowing force-pushes on `feat/*` branches. This is essential for our rebasing workflow. Additionally, Rulesets provide better visibility into which rules apply to which branch, enhancing our "Project Operations" transparency.


**Final Decision**: Option B (Modern Branch Rulesets)

# Template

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
* Arbeit im Project (also so halb Scrum aber nicht wirklich)
* Rollenverteilung
* PR Workflow & Handling von feature branches (wer muss wann reviewen, Benennung von branches, branch protection rules)
* Template für Feature Issues (User Story, ...)

