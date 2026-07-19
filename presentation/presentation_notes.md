
# Part 1 : Information gathering agent

# Explicit assumptions

- FNOL creates a claim in claims system with unique sc_nr
- The claims system and document store expose controlled APIs (or MCPs?)


Focus first release:
- High-volume, comparatively simple P&C claim types
- Any claim decisions remain with the existing deterministic system or a human.


Target architecture:
- FNOL creates claim
--------------------------------------------------------------------------------

# Speaker Notes — Information Acquisition before First Claims Handling

Target duration: approximately 15 minutes.

The notes are written as a speaking draft, not text that must be recited verbatim. The central thread is **divide and conquer**: isolate every probabilistic task, surround it with deterministic controls, and preserve an explainable intermediate result after every material step.

## Suggested timing

| Slide | Topic | Target |
|---|---|---:|
| 1 | Objective and assumptions | 1:00 |
| 2 | Target architecture | 2:00 |
| 3 | Claim classification | 1:45 |
| 4 | Requirements and gap analysis | 1:15 |
| 5 | Request and waiting state | 1:00 |
| 6 | Inbound processing and persistence | 1:45 |
| 7 | Reliability and control envelope | 2:00 |
| 8 | Knowledge preparation and retrieval | 1:30 |
| 9 | Business-logic preservation | 1:15 |
| 10 | Where AI belongs | 0:45 |
| 11 | First-year focus and conclusion | 0:45 |

## Slide 1 — From FNOL to a case-ready dossier

The objective is to make a claim materially more complete before a claims handler touches it for the first time. After FNOL, the system must decide what is still needed, request it, check the response, extract the relevant facts and persist validated results in the existing systems.

I make four assumptions. The claims and document systems already exist. FNOL creates a stable claim identifier. Existing communication channels can be reused. Most importantly, this system does not decide coverage, liability, fraud or payment. It prepares the evidence and information; the existing deterministic claims logic and the handler remain responsible for material claim decisions.

My design thesis is divide and conquer. I do not propose one autonomous agent with broad access. I break the process into small steps, use ordinary deterministic software wherever possible, and introduce a probabilistic model only where language or unstructured documents create genuine ambiguity. Every such step has a precise contract, a validated output and a defined failure path.

## Slide 2 — Target architecture

The upper band is the runtime workflow. A new claim triggers classification. The resulting type and facets select the applicable information rules. A gap analysis creates an Information Plan. The request is generated and sent, and the system records what is now pending. When a response arrives, the workflow resumes, processes and extracts the documents, validates the evidence and commits only accepted results.

I call the deterministic backbone the claim-information pipeline controller. It is not an agent. It is simply the code that records the current state, invokes the next permitted component, handles timeouts and failures, and branches to follow-up or human review.

The time gap between request and response is important. This should not remain as one continuously running process. After sending, the current state is stored and the execution ends. A portal upload, email or form submission later produces a new event and resumes the same case through the pending-information ledger.

The middle band is the control rail shared by all steps: state, versions, run identifiers, evidence, pending items and manual-review decisions.

The bottom band is independent preparation. Laws, AXA rules, guidance and historical claims are curated, approved, versioned and tested before becoming runtime taxonomies, rules, retrieval indexes, schemas or evaluation cases.

## Slide 3 — Classify the claim

Classification is the first stochastic candidate, but it should not be the first method used. I would start with information that already exists in structured FNOL fields. I would then apply deterministic rules or high-confidence markers. Only the remaining ambiguous cases require a classifier.

If sufficient labelled history exists, a supervised classifier may be cheaper and easier to calibrate. Otherwise, an LLM can classify against a controlled taxonomy. Retrieval can provide a small number of curated exemplars, but RAG is supporting evidence rather than the classifier itself.

I would represent the result hierarchically: a broad domain, a claim type and zero or more facets. For example, a motor collision may have vehicle damage, bodily injury and third-party involvement at the same time. This is more flexible than producing one enormous composite class.

The output is saved as a structured intermediate result containing taxonomy version, evidence spans, method, run ID and accepted or abstained status. If the result is uncertain or outside the supported first-year scope, it goes to manual review.

Raw accuracy is not a sufficient metric because common claim classes can dominate it. My primary safety metric is precision among automatically accepted classifications: when the system decides to continue without a human, how often is it correct? This must be paired with coverage or abstention rate, because 100% precision obtained by automating almost nothing has little value. I also track per-class recall and macro-F1 so rare classes are visible. For facets, I use per-facet precision and recall plus micro- and macro-F1. Calibration curves or a Brier score test whether the acceptance scores correspond to observed correctness.

## Slide 4 — Requirements and Information Plan

Once the classification is accepted, the requirements path is deterministic. The service selects the rules applicable to the claim type, facets, product, policy version, loss date and jurisdiction, and compares those requirements with information already available.

The output is one versioned Information Plan. Each item has a stable item identifier, priority, reason code, already-available status, accepted evidence and validation criteria. This intermediate result explains exactly why the customer is being asked for something.

The distinction between hard requirements and improvement is central. Laws, regulatory expectations, policy conditions and approved AXA rules define mandatory items. Historical claims can reveal information that tends to reduce follow-up or handler effort, but correlations in processing time are not enough to create a requirement. Such findings first become improvement candidates and need business approval before being included as recommended or optional items.

The model can help interpret ambiguous inputs, but it cannot append a requirement to the plan.

## Slide 5 — Request and waiting state

The language model receives a very small package: the approved Information Plan items, their approved instructions, the template, the customer's preferred language and an approved salutation. It generates only the message body.

It does not need the recipient's email address, broad policy information or write access. A deterministic validator checks that all mandatory item identifiers are represented, no unapproved items or prohibited names were added, and mandatory legal wording remains intact. A communication adapter then resolves the recipient and sends the message through an existing channel.

The pending-information ledger records what was requested, when it was sent, which channel was used, which evidence later arrives and how many follow-ups have occurred. That ledger is what connects the outbound and inbound halves of the process.

## Slide 6 — Inbound processing, validation and persistence

Incoming information should first be linked deterministically to the claim. An authenticated portal, claim-specific upload token, structured form slot or existing message thread is far safer than allowing a model to guess the customer or claim. Uncertain correlation requires manual review because a wrong match creates both operational and privacy risk.

The original document is malware-scanned and stored unchanged with a content hash. A customer-supplied document type is treated only as a hint. Known markers, required fields and layout are checked first; a document model is used where necessary. Extraction then produces proposed facts, each linked to its exact document, page and text or image region.

Documents are untrusted data. I would not rely on perfectly detecting prompt injection. Instead, the extraction component has no send, payment or persistence tools, and document text can never modify system instructions or choose actions.

The evidence gate applies schema, range, date, cross-field, duplicate and document-specific validation. It then returns one of four controlled outcomes: complete, follow-up required, manual review or technical failure.

No model writes into an authoritative system. A deterministic persistence adapter transactionally commits validated low-risk facts. Everything else remains a proposed fact for review. In the first release, I would permit one simple follow-up before escalating more complex correspondence.

## Slide 7 — Reliability and control envelope

Reliability is a property of the complete system, not of the model alone. Every stochastic component therefore runs inside the same execution envelope.

First, an input contract defines the permitted claim state, input and knowledge versions, evidence and schema. A scope gate checks the component identity, allowed data and any available capabilities. The stochastic call then runs without authoritative write access. Its output is checked for schema validity, evidence, policy compatibility and task-specific quality. Only then is it accepted, retried once for a mechanical formatting error, quarantined or sent to human review.

I would maintain a component inventory containing purpose, owner, environment, risk level, tools, data fields and output schema. Each execution receives a run ID and records model and prompt versions, retrieved sources, validators and final disposition.

Logging needs three layers. The business audit trail records what happened and why. The technical trace records timing, versions and failures. A restricted replay package retains exact sensitive inputs when reproducibility is necessary. Raw documents and personal data should not simply be copied into ordinary operational logs.

Quality starts with a growing golden portfolio of representative claims, rare cases, poor scans, contradictions and adversarial inputs. Components are tested offline, then in shadow mode, and only receive limited autonomy when defined thresholds are met. Production monitoring includes drift, handler overrides, bias, abstention and guardrail activation.

A guardrail is the emergency brake, not the steering system. If it fires frequently, the input contract, prompt or capability design needs to be improved upstream.

## Slide 8 — Independent knowledge preparation and RAG

Knowledge preparation is separate from live claim processing. The first task is to classify sources by authority, owner, scope and effective date. They are then curated, approved, versioned and tested before publication.

This produces different assets for different purposes. Binding requirements become decision rules. Approved explanatory guidance becomes a retrieval corpus. Curated historical claims become examples, evaluation cases or improvement hypotheses.

For retrieval, I would first filter by product, jurisdiction, language and effective date. This prevents a semantically similar but inapplicable document from entering the context. Within the filtered population, hybrid retrieval combines keyword or BM25 search with semantic vector search. Results can be fused and reranked before applying relevance and authority thresholds. The result supplied to a model always contains source citations; otherwise the system abstains.

Retrieval quality is evaluated separately from claim classification. Relevant measures include Precision@k, Recall@k and ranking metrics such as nDCG or mean reciprocal rank. More retrieved context is not automatically better: low precision introduces distracting or conflicting material, while low recall produces incomplete answers.

## Slide 9 — Preserve and enforce business logic

The core separation is between authority and assistance.

Law, regulation, policy conditions and approved internal rules determine mandatory behaviour through versioned decision tables or rules-as-code. Approved guidance can be retrieved to explain or contextualise those decisions, but it cannot override them. Personal notes and tacit practice are valuable discovery inputs, yet they require SME review and formal promotion before production use. Historical claims provide examples and evaluation data, not normative truth.

Knowledge must also be time-valid. The workflow selects the rule, policy and interpretation applicable to the relevant loss and contract, rather than blindly using the latest document available today.

For every material output, the system records the rule version, retrieved sources, model and prompt version, source evidence and validation result. This means a handler, auditor or model owner can reconstruct both what happened and why.

The short version is: prompts are not a policy repository. Models interpret; approved rules determine what must happen.

## Slide 10 — Where AI belongs

This table summarises the architecture after walking through it in detail.

AI is used for ambiguous FNOL language, clear multilingual communication, document classification, extraction and evidence-linked summaries. Deterministic software remains responsible for taxonomy validation, mandatory information, permissions, recipient resolution, correlation, evidence gates, persistence and final claim decisions.

The important point is that the overall service can still be described as an information-acquisition agent, while most internal components are deliberately not autonomous. A model is used only where its probabilistic capabilities add something that ordinary software cannot provide as effectively.

## Slide 11 — First-year focus

In the first year, I would select one high-volume and relatively simple claim family. That creates immediate value by reducing repetitive work and provides sufficient historical volume for evaluation. I would nevertheless implement the full end-to-end skeleton: classification, Information Plan, request, waiting state, inbound processing, validation, one simple follow-up and controlled persistence.

At least as much attention should go into the reusable control foundation: component inventory, structured intermediate results, granular audit trails, golden claims, shadow mode, quarantine and recovery. These capabilities become more valuable as later workflows become more complex.

I would deliberately exclude complex exceptions, open-ended customer conversations, voice agents, final claim decisions, direct model writes, self-modifying production rules and a big-bang rollout across every product and language.

The closing principle is straightforward: make one simple claim family work end to end, make every intermediate result explainable, and expand only when measured evidence supports additional autonomy.

## Classification-metric reference for questions

Use these if the interview panel asks how classification quality would be measured in practice.

### Primary release metrics

- **Accepted-case precision:** correct automatically accepted classifications divided by all automatically accepted classifications. This is the primary safety measure.
- **Automation coverage:** automatically accepted cases divided by all eligible cases.
- **Abstention rate:** cases deliberately sent to review divided by all eligible cases.
- **Per-class recall:** especially important for rare or consequential claim types.
- **Macro-F1:** gives every class equal weight and exposes poor performance on minority classes.
- **Weighted or micro-F1:** useful for total operational throughput, but can hide minority-class problems.

### Hierarchical and multi-label outputs

- report domain accuracy and claim-type accuracy separately;
- calculate precision, recall and F1 for every facet;
- report micro-F1 for aggregate facet performance and macro-F1 for balance;
- optionally use exact-match ratio for the complete facet set, while recognising that it is intentionally strict;
- use a cost-weighted confusion matrix where different misclassifications have different consequences.

### Confidence and monitoring

- use reliability diagrams and a Brier score or expected calibration error;
- select the automatic-acceptance threshold on an untouched test population;
- measure precision and coverage together at that threshold;
- monitor class distribution, abstention, overrides and delayed ground-truth performance over time;
- segment results by channel, language, product and document quality to detect hidden weaknesses.

### Retrieval metrics

Do not mix these with claim-classification metrics:

- Precision@k: proportion of retrieved passages that are relevant;
- Recall@k: proportion of all relevant passages retrieved in the top k;
- MRR: how early the first relevant result appears;
- nDCG: whether the most useful results are ranked highest;
- citation correctness and completeness in the generated result.

## Reference material

- FINMA Guidance 08/2024, *Governance and risk management when using artificial intelligence*: https://www.finma.ch/en/~/media/finma/dokumente/dokumentencenter/myfinma/4dokumentation/finma-aufsichtsmitteilungen/20241218-finma-aufsichtsmitteilung-08-2024.pdf
- Swiss FDPIC, *AI and data protection*: https://www.edoeb.admin.ch/en/ai-and-data-protection
- NIST, *AI Risk Management Framework*: https://www.nist.gov/itl/ai-risk-management-framework
- EIOPA, *Opinion on Artificial Intelligence governance and risk management*: https://www.eiopa.europa.eu/document/download/88342342-a17f-4f88-842f-bf62c93012d6_en