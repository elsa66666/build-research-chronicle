# Research and Output Protocol

Use this reference to execute the research workflow consistently across domains.

## Contents

1. Evidence standard
2. Search expansion
3. Paper-pool template
4. Structural reading record
5. Chronicle template
6. Gap and future-direction template
7. Mode-specific additions
8. Quality checks

## 1. Evidence standard

Use the following evidence labels internally and expose them when ambiguity matters:

| Label | Meaning |
| --- | --- |
| Verified fact | Confirmed by the paper or an official proceedings/publisher page |
| Author claim | Interpretation or conclusion explicitly made by the paper's authors |
| Cross-paper synthesis | Pattern supported by several papers but not necessarily stated by any one paper |
| Inference | A plausible relationship or explanation derived from the evidence |
| Speculation | A forward-looking proposal with limited direct evidence |

Prefer primary sources in this order:

1. official proceedings or publisher page;
2. author-hosted or repository full paper;
3. arXiv record and PDF;
4. scholarly index for discovery or citation signals;
5. secondary reporting only when primary material is unavailable.

For current claims, record the exact search cutoff date. Do not mix the arXiv submission date, conference year, online-first date, and journal issue year without explanation.

## 2. Search expansion

Build a term grid before searching:

| Dimension | Examples |
| --- | --- |
| Research object | agent memory, psychotherapy dialogue, temporal action segmentation |
| Historical names | dialogue manager, external memory, behavior-change intervention |
| Mechanism | retrieval, reinforcement learning, state tracking, planning |
| Goal | personalization, long-horizon performance, therapeutic alliance |
| Evaluation | benchmark, process measure, clinical outcome, robustness |
| Review terms | survey, review, systematic review, meta-analysis, roadmap |

Search both the user's current vocabulary and older terminology. A field often appears to begin late only because its earlier work used different names.

Adapt the venue map to the topic:

- machine learning and AI: NeurIPS, ICML, ICLR, AAAI, IJCAI;
- NLP and language agents: ACL, EMNLP, NAACL, COLING, Findings;
- web and social computing: The Web Conference, ICWSM, WSDM;
- HCI: CHI, CSCW, UIST, DIS;
- medical and psychological work: PubMed-indexed journals, clinical informatics, psychology and psychiatry venues;
- interdisciplinary high-impact work: relevant Nature Portfolio, Science family, and field-specific journals.

These are examples, not a mandatory checklist. Exclude venue families that do not contribute to the actual question, and state why important adjacent families were included.

## 3. Paper-pool template

Start with a short search note:

- scope and exclusions;
- databases, venue families, and query concepts;
- time range and cutoff date;
- how “influential,” “recent,” and “unpublished” were operationalized;
- important retrieval limitations.

Use one table per role group when the pool is large:

| Year | Paper | Venue/status | Problem addressed | Key contribution | Role in chronicle | Why included | Source |
| --- | --- | --- | --- | --- | --- | --- | --- |

Required role groups:

1. recent surveys and systematic reviews;
2. historical anchors;
3. technical spine;
4. important competing branches;
5. recent frontier and influential non-peer-reviewed work;
6. cross-disciplinary correctives.

Close the pool with a coverage audit:

- well-covered subproblems;
- weakly covered subproblems;
- disciplines or populations that may be missing;
- ambiguous inclusion decisions;
- proposed papers to deep-read first.

## 4. Structural reading record

For each spine, turning-point, or corrective paper, capture:

| Field | Question |
| --- | --- |
| Context | What capability and assumptions already existed? |
| Motivation | What specific failure made a new method necessary? |
| Mechanism | What are the actual steps, representations, objectives, or system components? |
| Delta | What changes relative to the closest predecessor? |
| Evidence | Which experiment supports the claimed change? |
| Limitations | What does the paper fail to establish? |
| Relationship | Explicit extension, competing branch, shared bottleneck, or inferred transition? |
| Chronicle role | Anchor, consolidation, turning point, branch, bridge, or corrective? |

Do not infer an algorithm from the abstract when the full method is available. Do not use citation count as a substitute for intellectual importance.

## 5. Chronicle template

### Scope and central question

State what the chronicle explains and what lies outside its boundary.

### One-paragraph overview

Preview the field's major problem shifts. This paragraph should express causal structure, not enumerate papers.

### Era or turning point

For every era, use this order:

1. **Dominant question:** what the community was optimizing for.
2. **Inherited approach:** what the previous regime assumed and did.
3. **Breaking point:** evidence or capability change that exposed the bottleneck.
4. **Technical response:** representative papers and the mechanism of change.
5. **Branching:** competing solutions or alternative assumptions.
6. **Evidence:** results that support or weaken the shift.
7. **Residual gap:** why the story continues.

Add a compact era summary table:

| Period | Dominant question | Main bottleneck | Technical response | Representative papers | Residual gap |
| --- | --- | --- | --- | --- | --- |

Add a relationship table when causality is central:

| Earlier work | Later work | Relationship | Evidence status | What changed |
| --- | --- | --- | --- | --- |

Use a diagram only when branching or feedback is materially clearer visually. Keep it smaller than the prose explanation.

### Reclassified literature pool

Place every included paper in an era and give it a role tag:

- **A:** historical anchor;
- **S:** technical spine;
- **T:** turning point;
- **B:** competing branch;
- **C:** corrective or cross-disciplinary evidence;
- **F:** recent frontier.

## 6. Gap and future-direction template

First separate the two evidence streams:

| Gap | Evidence across the literature | Author-stated or independent | Confidence |
| --- | --- | --- | --- |

Then turn high-value gaps into directions:

| Priority | Gap and cause | New opportunity | Testable research question | Plausible method | Required evaluation | Main risk |
| --- | --- | --- | --- | --- | --- | --- |

Rank directions using:

- scientific importance;
- degree of unmet evidence;
- feasibility with current methods or data;
- ability to produce a falsifiable result;
- ethical, clinical, social, or deployment risk.

## 7. Mode-specific additions

### Learning mode

Add:

- prerequisite concepts;
- “read first / read next / read for depth” groups;
- the misconception each era corrects;
- a short self-check question for each major transition.

### Work-positioning mode

Add:

- nearest-neighbor papers;
- inherited assumptions;
- precise difference in problem, mechanism, supervision, or evaluation;
- strongest and weakest novelty framing;
- evidence still needed to support the positioning.

### Survey mode

Add:

- inclusion and exclusion logic;
- taxonomy candidates derived from the literature;
- papers that do not fit the candidate taxonomy and why;
- central narrative thesis;
- proposed top-level sections;
- underrepresented threads that deserve explicit treatment.

### Exploration mode

Add:

- research questions rather than slogans;
- minimal experiments capable of falsifying each idea;
- dependencies on unavailable data, stakeholders, or infrastructure;
- short-term opportunities versus long-horizon bets.

## 8. Quality checks

Before delivery, verify:

- The result explains why the field changed, not only when papers appeared.
- Every central technical claim has a primary source.
- Publication status and year are not guessed.
- arXiv and published versions are deduplicated.
- Survey claims are checked against representative primary papers.
- Recent work is not treated as superior merely because it is recent.
- Citation count is dated and sourced if reported.
- Inferred relationships are labeled as inference.
- Competing or negative evidence is not hidden to preserve a neat story.
- Technical innovations receive more detail than routine applications.
- The limitations section identifies structural causes, not only paper-level caveats.
- Future directions are testable and prioritized.
- The final adaptation directly serves the user's original purpose.
