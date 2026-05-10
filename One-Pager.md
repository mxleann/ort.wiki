# Problem space
## General Change Request
Goal: The objective is to augment the ORT Advisor module with Code Health assessment capabilities. This extension enables the module to retrieve and process quality-related metrics alongside its current security and defect-scanning functions.

Value: This extension provides a more holistic view of dependency quality by consolidating security and code health insights into a single, automated workflow. It enables more informed package selection and reduces maintenance risks by providing a unified "single source of truth" within the existing ORT reports.

## Requirements
| ID | Requirement | Priority|
| :--- | :---: | :---: |
| 1 | The submodule must be able to evaluate a projects code health | must have |
| 1a | Functional suitability | ? |
| 1b | Performance Efficiency | ? |
| 1c | Compatibility | ? |
| 1d | Interaction Capability | ? |
| 1e | Reliability | ? |
| 1f | Security | ? |
| 1g | Maintainability | ? |
| 1h | Flexibility | ? |
| 1i | Safety | ? |
| 2 | The user should be allowed to define different project specific guidelines/rules/requirements | should have |
| 3 | The user should be allowed to choose the tools used to evaluate the project | should have |
| 4 | The superior module must include the sub modules findings in it's output file | must have |
| 5 | The tool must include the sub modules findings in the final report | must have |

# Solution space

## General Solutions
| ID | Solution | additional info |
| :--- | :---: | :---: |
| 1 | The code health will be determined by using external APIs and Libraries. The sub modules that calls the APIs and summarises the responses will be added to the advisor module | advisor/src/main/kotlin/Advisor.kt |
| 1a | <details><summary>Functional suitability</summary>capability of a product to provide functions that meet stated and implied needs of intended users when it is used under specified conditions <br> Note 1 to entry: Functional suitability is concerned with whether the functions meet not only stated and implied needs, but also the functional specification</details>| ? |
| 1b | <details><summary>Performance Efficiency</summary>capability of a product to perform its functions within specified time and throughput parameters andbe efficient in the use of resources under specified conditions<br>Note 1 to entry: Resources can be CPU, memory, storage, and network devices.<br>Note 2 to entry: Resources can include other software products, the software and hardware configuration of the system, energy, and materials (e.g. print paper, storage media)</details>| ? |
| 1c | <details><summary> Compatibility</summary>capability of a product to exchange information with other products, and/or to perform its required functions while sharing the same common environment and resources</details>| ? |
| 1d | <details><summary>Interaction Capability</summary>capability of a product to be interacted with by specified users to exchange information between a user and a system via the user interface to complete the intended task<br>Note 1 to entry: Interaction capability in the product quality model and its subcharacteristics focus on a set of attributes that enable interaction by users (or operators) to complete specific tasks in a variety of contexts of use. On the other hand, usability as defined in the quality-in-use model (ISO/IEC 25019) comprehensively focuses on outcomes of use to determine whether tasks are achieved by users with effectiveness, efficiency and satisfaction in a specific context of use.<br> Note 2 to entry: Interaction capability is a prerequisite for usability.<br>Note 3 to entry: Interaction itself is defined in ISO TR 25060 as “exchange of information between a user and an interactive system via the user interface”</details>| ? |
| 1e | <details><summary>Reliability</summary>capability of a product to perform specified functions under specified conditions for a specified period of time without interruptions and failures <br>Note 1 to entry: Wear does not occur in software. Limitations in reliability are due to results from faults in requirements, design and implementation, or from contextual changes.<br> Note 2 to entry: Dependability is often used as a synonym for reliability. However, dependability has a larger scope in that it includes security (6), performance efficiency (2), and continuing support and others in addition to the subcharacteristics of reliability</details>| ? |
| 1f | <details><summary>Security</summary>capability of a product to protect information and data so that persons or other products have the degree of data access appropriate to their types and levels of authorization, and to defend against attack patterns by malicious actors<br>Note 1 to entry: As well as data stored in or by a product or system, security also applies to data in transmission</details>| |
| 1g | <details><summary> Maintainability </summary>capability of a product to be modified by the intended maintainers with effectiveness and efficiency<br>Note 1 to entry: Modifications can include corrections, improvements or adaptation of the product to changes in environment, and in requirements and functional specifications. Modifications include those carried out by specialized support staff, and those carried out by business or operational staff, or end users.<br>Note 2 to entry: Maintainability includes installation of updates and upgrades.<br>Note 3 to entry: Maintainability can be interpreted as either an inherent capability of the product to facilitate maintenance activities, or the quality-in-use experienced by the maintainers for the goal of maintaining the product</details>| ? |
| 1h | <details><summary>Flexibility</summary>capability of a product to be adapted to changes in its requirements, contexts of use, or system<br>Note 1 to entry: Flexibility to context of use should consider two distinguished aspects, i.e. technical and non-technical. The technical aspect is related with the execution environment of products, such as software, hardware and communication facility; and the non-technical aspect is related with the social environment, such as user and task, and the physical environment, such as climate and nature</details>| ? |
| 1i | <details><summary>Safety</summary>capability of a product under defined conditions to avoid a state in which human life, health, property, or the environment is endangered<br>Note 1 to entry: In this document, safety is defined to describe capability of product to be able to avoid exposures which is not tolerable. Then, the definition is different from the other standards relating to safety that define safety as freedom from unacceptable risks</details>| ? |
| 2 | The definition of project specific guidelines can be done in a config file equivalent to other modules. The config file of the advisor should be extend for this. | model/src/main/kotlin/config/RepositoryConfiguration.kt (extend deserialization model) |
| 3 | The tools that should be used, can be defined using command arguments when running the module | plugins/commands/advisor/src/main/kotlin/AdviseCommand.kt |
| 4 | The summary of the superior module needs to be extended to include the sub modules output| plugins/commands/advisor/src/main/kotlin/AdviseCommand.kt |
| 5 | The tools report needs to be extended to include the sub modules output | plugins/reporters (all of the templates need to be extended) |

## Implementation Steps
### Extension of advisor
- Which tools should be used?
[Ecosyste.ms](https://resolve.ecosyste.ms/)
[ScoreCard](https://github.com/ossf/criticality_score)
[CrOSSD](https://health.crossd.tech/)
- How can the outputs of different tools be generalised?

### Extension of config
- What should be configurable?
- What should be the syntax of guidelines/rule?

### Extension of command args
- How should the used APIs be called? By their name? By their use (e.g. safety)?

### Extension of advisor output
- What should be included in the output?
- How should be the syntax of the output?

### Extension of Reports
- Do we need to adjust the general file templates?

```mermaid
graph TD
    %% 1. Input Section
    subgraph Input ["1. Input & Configuration"]
        Start([User starts ORT Advisor])
        CLI[CLI: additional args for code health options]
        Config[additional config options for code health]
        
        Start --> CLI
        CLI --> Config
    end

    %% 2. Processing Section
    subgraph Processing ["2. Advisor Module Processing"]
        Config --> ProviderInit[Initialize Code Health Providers]
        ProviderInit --> Fetch[Request External APIs]
        
        subgraph Transformation ["Data Mapping"]
            Fetch --> RawData[Raw API Responses]
            RawData --> Mapper[Generic Data Mapper]
            Mapper --> GenericModel[Generic Code Health Model]
        end
    end

    %% 3. Integration Section
    subgraph Result ["3. Data Integration"]
        GenericModel --> AdvResult[Update AdvisorResult Object]
        AdvResult --> Merge[Merge with Security Results]
    end

    %% 4. Reporting Section
    subgraph Output ["4. Final Reporting"]
        Merge --> Reporter[ORT Reporter Module]
        Reporter --> FinalReport{Final Report}
        FinalReport --> Web[HTML Report with Health Metrics]
        FinalReport --> JSON[JSON/YAML Data with Health Metrics]
    end

    %% Styling
    style Transformation fill:#f9f9f9,stroke:#333,stroke-dasharray: 5 5
    style GenericModel fill:#d1e7dd,stroke:#0f5132,stroke-width:2px
```