---
name: build-research-chronicle
description: Build evidence-grounded research chronicles from scholarly literature by diagnosing the user's real purpose, broadening and clarifying the field boundary, searching surveys and representative papers, and organizing them into motivation-driven lineages, technical turning points, limitations, and future directions. Use for 文献编年史, 技术演化路线, survey planning, literature landscapes, related-work positioning, research-gap discovery, learning roadmaps, or explaining how a research field changed over time in any discipline.
---

# Build Research Chronicle

Turn a literature collection into an explanation of how a field's questions, assumptions, and technical solutions evolved. Do not reduce the result to a paper list ordered by publication year.

Read [references/research-and-output-protocol.md](references/research-and-output-protocol.md) before searching or drafting. Follow its evidence rules and output templates.

## Core behavior

- Work in the user's language and match their requested level of technical detail.
- Use a conversational, checkpointed workflow by default. First diagnose the purpose, then present the literature pool, then build the chronicle after the user can correct the pool.
- If the user explicitly requests a one-shot result, complete all phases without pausing while preserving the phase boundaries in the response.
- Browse for current literature. State the search cutoff date and provide direct links to primary sources.
- Present useful conclusions and scope rationale, but do not expose private chain-of-thought. Label evidence, interpretation, and inference clearly.
- Treat the user's initial keywords as a starting hypothesis, not a fixed boundary. Add missing parent fields, adjacent lines, or disciplinary perspectives when they materially change the story.
- Distinguish an explicit paper-to-paper dependency from an inferred intellectual relationship.

## Phase 0: Diagnose why the chronicle is needed

Begin conversationally with the single most important unanswered question. Do not present a long intake form. If the user already explained the topic or purpose, acknowledge it and ask only what remains consequential.

Identify one or more modes:

- **Learning mode:** reveal the conceptual and technical evolution of a field.
- **Work-positioning mode:** locate the user's work, nearest predecessors, contribution delta, and motivation.
- **Survey mode:** define scope, validate a taxonomy, identify organizing claims, and expose structural gaps.
- **Exploration mode:** discover promising research questions and future directions.

Before searching, provide a concise **需求诊断** containing:

1. the user's stated goal;
2. the underlying decision or deliverable;
3. likely blind spots in the initial framing;
4. the proposed field boundary and important adjacent views;
5. how the final chronicle will adapt to the selected mode.

Show this diagnostic as a reasoned synthesis, not as hidden reasoning. Ask for confirmation only when a boundary choice would materially change the literature pool. For work-positioning mode, request the abstract, method summary, or draft only if it is not already available.

## Phase 1: Define the retrieval frame

Translate the topic into:

- central research object;
- included and excluded tasks;
- time range and search cutoff;
- terminology and historical aliases;
- relevant disciplines and venue families;
- evidence needed for the user's intended output.

Do not hard-code one field's venues. For mainstream AI topics, examine venues such as NeurIPS, ICML, ICLR, AAAI, ACL-family venues, and The Web Conference as relevant. Add domain-specific venues and journals. For interdisciplinary topics, search every contributing discipline—for example ACM CHI/CSCW for HCI, PubMed-indexed clinical and psychology journals for mental health, and relevant Nature Portfolio journals—rather than treating computer-science venues as sufficient.

## Phase 2: Search and deliver the literature pool

Search in this order:

1. recent surveys, systematic reviews, and meta-analyses;
2. canonical or field-defining papers;
3. representative papers from relevant peer-reviewed venues;
4. influential arXiv work without a verified formal publication;
5. the newest papers needed to capture the current frontier;
6. cross-disciplinary evidence needed to correct the field's blind spots.

Verify titles, dates, authors, venue status, and technical claims from primary sources whenever possible. Deduplicate arXiv, workshop, conference, and journal versions of the same work. Never call a paper “unpublished” merely because an arXiv page was found; report publication status as unverified when it cannot be established. Treat citation counts as dated, source-dependent signals rather than ground truth.

Deliver the paper pool before writing the full chronicle. Organize it into **surveys**, **historical anchors**, **technical spine**, **important branches**, **recent frontier**, and **cross-disciplinary correctives**. Include each paper's role and inclusion reason, not only bibliographic metadata. End with a coverage audit and invite additions, exclusions, or scope corrections. Pause here unless the user asked for one-shot execution.

## Phase 3: Select and read the structural papers

Do not give every retrieved paper equal weight. Select:

- a small **technical spine** that explains the main evolution;
- **branch papers** that represent alternative assumptions or solutions;
- **turning-point papers** that changed the research question or evaluation standard;
- **corrective papers** that reveal limitations ignored by the dominant line.

For every structural paper, extract its motivation, inherited assumptions, technical mechanism, evidence, limitations, and relationship to earlier work. Read the full paper when making detailed algorithmic or experimental claims. Use surveys for navigation, but verify central claims against the cited primary papers.

## Phase 4: Build the research chronicle

Organize the chronicle by research regimes or problem shifts, not mechanically by year. A new era requires a meaningful change in at least one of these:

- the object being modeled;
- the bottleneck researchers consider central;
- the available technical capability;
- the supervision or evaluation signal;
- deployment conditions, risks, or stakeholder expectations.

For each era or turning point, explain:

1. what researchers were trying to achieve;
2. why the previous approach became insufficient;
3. which papers responded and how they relate;
4. what the key technical innovation actually does;
5. what empirical evidence made the shift credible;
6. what remained unresolved and pushed the field forward.

Deeply explain genuine technical innovations. Use a running example, algorithm steps, and equations when they materially clarify the mechanism. Avoid spending equal space on papers that merely apply an existing technique.

Reclassify the Phase 2 paper pool under the final eras and tag each paper's role. When a relationship is inferred rather than stated by the authors, say so explicitly and explain the shared bottleneck or changed assumption supporting the inference.

## Phase 5: Derive limitations and future directions

Run two analyses in parallel:

- **Author-stated track:** synthesize limitations and future work explicitly stated in the papers.
- **Independent track:** reason across the entire lineage to find structural omissions, incompatible assumptions, missing evaluation, untested populations or settings, scaling constraints, and new opportunities created by later capabilities.

Do not produce generic directions such as “use more data” or “improve safety.” Express each important direction as:

`observed gap → underlying cause → newly possible change → research question → plausible method/evaluation → risk`

Prioritize directions by importance, feasibility, evidence gap, and expected scientific value. Mark speculation honestly.

## Phase 6: Adapt the final synthesis to the user's purpose

- For **learning**, add prerequisites, a compact reading order, and the conceptual changes to remember.
- For **work positioning**, identify the nearest lineage, the precise contribution delta, the strongest motivation, competing framings, and experiments needed to substantiate the claimed gap.
- For a **survey**, test whether the user's taxonomy reflects the literature, revise it when necessary, identify the survey's central narrative claim, and propose section boundaries without forcing papers into a preconceived structure.
- For **exploration**, turn the highest-priority gaps into testable research questions rather than a loose idea list.

Finish with a traceable bibliography. Preserve uncertainty where evidence is incomplete; a coherent story must not come at the cost of invented causality.
