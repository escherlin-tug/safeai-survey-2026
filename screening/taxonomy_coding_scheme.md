# Taxonomy Coding Scheme

## Coding Categories

### Mechanism_Primary
The primary architectural safety mechanism addressed in the paper.

- runtime_monitor — a dedicated monitor sits between AI output and actuator, triggering fallback on violation
- simplex — verified baseline controller + AI advanced controller + decision logic that switches between them
- safety_envelope — system state is bounded within a formally defined safe region (includes Control Barrier Functions)
- mixed_criticality — resources are partitioned spatially or temporally according to SIL/DAL levels
- formal_verification — safety properties are established through mathematical proof or model checking
- assurance_case — a structured argument (typically GSN or CAE) that the system meets its safety requirements
- regulatory_framework — paper focuses on translating standards into compliance methodology rather than proposing a runtime mechanism
- hybrid — paper combines two or more of the above within one architecture

### Medical_Relevance
How applicable is the mechanism to physically-actuating medical devices?

- high — directly usable in a medical mechatronic context (e.g., paper targets surgical robots, or mechanism maps 1:1 onto IEC 62304 Class C decomposition)
- medium — transferable with non-trivial domain adaptation (e.g., automotive safety envelope that could protect a robotic arm, but regulatory mapping is missing)
- low — significant barriers exist (e.g., domain-locked to aviation certification with no clear medical transfer path)

### Validation_Type
What kind of empirical or formal evidence does the paper provide?

- formal_proof — mathematical proof or model-checking result
- simulation — software-in-the-loop or hardware-in-the-loop experiment
- case_study — evaluation on a real or realistic system
- theoretical — conceptual contribution without empirical evaluation
- none — no validation reported at all

## Coding Process

- Single researcher coded all 135 papers based on full-text PDF analysis
- The coding scheme (this document) was defined before coding began
- A 20% random sample was re-examined after initial coding to check for drift
- When a paper's mechanism was ambiguous (e.g., a runtime monitor embedded in a simplex loop), it was assigned to the more general or dominant category
