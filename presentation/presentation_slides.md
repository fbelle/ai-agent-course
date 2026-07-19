---
marp: true
title: Information Acquisition before First Claims Handling
description: Solution design for a controlled information-acquisition system after FNOL
author: Fabian Belleflamme
theme: default
paginate: true
size: 16:9
html: true
style: |
  :root {
    --navy: #071b42;
    --blue: #1557b0;
    --sky: #eaf2fb;
    --red: #d22f43;
    --ink: #172033;
    --muted: #667085;
    --line: #d5deea;
    --green: #157a5b;
    --amber: #b66a00;
  }
  section {
    font-family: Aptos, Inter, Arial, sans-serif;
    color: var(--ink);
    padding: 48px 62px 44px;
    background: #ffffff;
    font-size: 27px;
  }
  h1 {
    color: var(--navy);
    font-size: 43px;
    letter-spacing: -0.7px;
    margin: 0 0 22px;
  }
  h2 {
    color: var(--navy);
    font-size: 30px;
    margin: 0 0 14px;
  }
  p, li { line-height: 1.25; }
  ul { margin: 8px 0 0 1.05em; }
  li { margin-bottom: 8px; }
  strong { color: var(--navy); }
  code { color: var(--blue); }
  section.title {
    color: white;
    background: linear-gradient(132deg, #061631 0%, #0a2e6a 72%, #123f83 100%);
  }
  section.title h1 { color: white; font-size: 55px; max-width: 980px; }
  section.title h2 { color: #dceaff; font-weight: 400; }
  section.title strong { color: white; }
  .accent-line { width: 92px; height: 7px; background: var(--red); margin: 22px 0; }
  .cols { display: grid; grid-template-columns: 1fr 1fr; gap: 34px; }
  .cols-55 { display: grid; grid-template-columns: 1.15fr 0.85fr; gap: 30px; }
  .panel {
    background: #f7f9fc;
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 20px 23px;
  }
  .panel h2 { font-size: 27px; }
  .callout {
    border-left: 6px solid var(--red);
    background: #fff5f6;
    padding: 14px 20px;
    margin-top: 20px;
    font-size: 25px;
  }
  .takeaway {
    position: absolute;
    left: 62px;
    right: 62px;
    bottom: 36px;
    padding: 12px 18px;
    border-radius: 10px;
    background: var(--navy);
    color: white;
    font-size: 23px;
  }
  .takeaway strong { color: white; }
  .small { font-size: 21px; color: var(--muted); }
  .tiny { font-size: 17px; color: var(--muted); }
  .tag {
    display: inline-block;
    background: var(--sky);
    color: var(--blue);
    border-radius: 999px;
    padding: 5px 11px;
    margin: 2px 3px;
    font-size: 18px;
    font-weight: 700;
  }
  .tag.red { color: #9d1c30; background: #fdebed; }
  .tag.green { color: var(--green); background: #e8f7f1; }
  .ribbon {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 8px;
    margin: -5px 0 24px;
  }
  .ribbon span {
    border: 1px solid var(--line);
    border-radius: 8px;
    padding: 8px 8px;
    text-align: center;
    color: var(--muted);
    background: #f7f9fc;
    font-size: 17px;
    font-weight: 700;
  }
  .ribbon span.active { color: white; background: var(--blue); border-color: var(--blue); }
  .ribbon span.support { color: var(--navy); background: var(--sky); border-color: #90b8e8; }
  .flow {
    display: flex;
    align-items: stretch;
    gap: 10px;
  }
  .flow .box {
    flex: 1;
    min-width: 0;
    border: 1px solid var(--line);
    border-radius: 12px;
    padding: 15px 12px;
    background: white;
    text-align: center;
    font-size: 19px;
  }
  .flow .box.ai { border: 2px solid var(--red); background: #fff7f8; }
  .flow .box.det { border: 2px solid var(--blue); background: #f4f8fd; }
  .flow .arrow { align-self: center; color: var(--blue); font-size: 30px; font-weight: 800; }
  .band {
    border-radius: 12px;
    padding: 13px 16px;
    margin-bottom: 12px;
  }
  .band.runtime { background: #f1f6fc; border: 1px solid #a9c6e8; }
  .band.control { background: #fff5f6; border: 1px solid #efb3bd; }
  .band.knowledge { background: #f1f8f5; border: 1px solid #a8d5c4; }
  .band-title { font-size: 18px; font-weight: 800; letter-spacing: 0.5px; text-transform: uppercase; margin-bottom: 8px; }
  .runtime .band-title { color: var(--blue); }
  .control .band-title { color: #a62437; }
  .knowledge .band-title { color: var(--green); }
  .mini-pipeline {
    display: grid;
    grid-template-columns: repeat(5, 1fr);
    gap: 9px;
  }
  .mini-pipeline div {
    padding: 12px 7px;
    border-radius: 9px;
    background: white;
    border: 1px solid #b8c9df;
    text-align: center;
    font-size: 17px;
    font-weight: 700;
  }
  .steps { display: grid; gap: 9px; }
  .step {
    display: grid;
    grid-template-columns: 35px 1fr;
    gap: 10px;
    align-items: center;
    border: 1px solid var(--line);
    border-radius: 10px;
    padding: 9px 13px;
    font-size: 20px;
  }
  .step .n {
    width: 31px; height: 31px; border-radius: 50%;
    display: grid; place-items: center;
    background: var(--blue); color: white; font-weight: 800;
  }
  table { width: 100%; border-collapse: collapse; font-size: 19px; }
  th { background: var(--navy); color: white; text-align: left; padding: 10px 12px; }
  td { padding: 9px 12px; border-bottom: 1px solid var(--line); vertical-align: top; }
  tr:nth-child(even) td { background: #f7f9fc; }
  .metric-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 9px; margin-top: 10px; }
  .metric {
    border: 1px solid var(--line); border-radius: 10px; padding: 10px 13px; background: white;
  }
  .metric b { display: block; color: var(--navy); font-size: 19px; }
  .metric span { color: var(--muted); font-size: 16px; }
  .source { position: absolute; right: 58px; bottom: 16px; font-size: 13px; color: #7b8494; }
---

<!-- _class: title -->

# From FNOL to a case-ready dossier

## Solution design for controlled information acquisition before first human handling

<div class="accent-line"></div>

<div class="cols">
<div>

**Objective**

- decide which information is still required;
- request it from the customer;
- check and extract incoming information;
- persist validated results in existing systems.

</div>
<div>

**Key assumptions**

- Core claims and document systems already exist.
- FNOL produces a stable claim identifier.
- Existing channels can be reused.
- No autonomous coverage, liability or payment decision.

</div>
</div>

<div class="takeaway"><strong>Design thesis:</strong> Divide and conquer — deterministic workflow, bounded stochastic components, explicit evidence at every hand-off.</div>

---

# Target architecture: one controlled case workflow

<div class="band runtime">
<div class="band-title">Runtime claim-information workflow</div>
<div class="mini-pipeline">
  <div>1<br/>Trigger & classify</div>
  <div>2<br/>Requirements & gap</div>
  <div>3<br/>Request & wait</div>
  <div>4<br/>Inbound & extract</div>
  <div>5<br/>Validate & commit</div>
</div>
</div>

<div class="band control">
<div class="band-title">Persistent control rail</div>
<div style="display:grid;grid-template-columns:repeat(6,1fr);gap:8px;font-size:17px;text-align:center">
  <div>Case state</div><div>Run IDs</div><div>Versions</div><div>Evidence</div><div>Pending items</div><div>Human review</div>
</div>
</div>

<div class="band knowledge">
<div class="band-title">Independent governed preparation</div>
<div style="display:grid;grid-template-columns:1.1fr 0.18fr 1.15fr 0.18fr 1.5fr;align-items:center;gap:7px;font-size:18px;text-align:center">
  <div>Law • AXA rules • guidance • curated claims</div><div>→</div>
  <div>Curate • approve • version • test</div><div>→</div>
  <div>Taxonomy • rules • retrieval index • schemas • gold set</div>
</div>
</div>

<div class="callout"><strong>The pipeline controller is ordinary software:</strong> it records state, chooses the next permitted step, stops while waiting, and resumes when a new event arrives.</div>

---

# 1. Classify the claim — AI only after simpler signals

<div class="ribbon"><span class="active">1 Classify</span><span>2 Requirements</span><span>3 Request</span><span>4 Inbound</span><span>5 Validate</span></div>

<div class="cols-55">
<div class="panel">
<h2>Classification cascade</h2>
<div class="steps">
  <div class="step"><div class="n">1</div><div>Reuse structured FNOL fields</div></div>
  <div class="step"><div class="n">2</div><div>Apply deterministic rules and high-confidence markers</div></div>
  <div class="step"><div class="n">3</div><div>Constrained classifier against the versioned taxonomy</div></div>
  <div class="step"><div class="n">4</div><div>Optional retrieval of curated exemplars</div></div>
  <div class="step"><div class="n">5</div><div>Accept or abstain — never force an uncertain class</div></div>
</div>
</div>

<div>
<div class="panel">
<h2>Persisted checkpoint</h2>
<p><code>claim_domain</code> + <code>claim_type</code></p>
<p><span class="tag">vehicle damage</span><span class="tag">bodily injury</span><span class="tag">third party</span></p>
<p class="small">Taxonomy version • evidence spans • method • run ID • accepted / abstained</p>
</div>

<div class="metric-grid">
  <div class="metric"><b>Accepted-case precision</b><span>How often automatic classifications are correct</span></div>
  <div class="metric"><b>Coverage / abstention</b><span>How much can safely be automated</span></div>
  <div class="metric"><b>Per-class recall</b><span>Rare types must not disappear</span></div>
  <div class="metric"><b>Macro-F1 + facet F1</b><span>Balanced type and multi-label performance</span></div>
</div>
</div>
</div>

<div class="takeaway"><strong>Safety strategy:</strong> maximise precision at the automatic-acceptance threshold; grow coverage only after measured evidence.</div>

---

# 2. Convert the classification into an Information Plan

<div class="ribbon"><span>1 Classify</span><span class="active">2 Requirements</span><span>3 Request</span><span>4 Inbound</span><span>5 Validate</span></div>

<div class="cols">
<div class="panel">
<h2>Deterministic decision path</h2>
<div class="flow" style="margin-top:22px">
  <div class="box">Type + facets<br/><span class="tiny">policy • loss date • jurisdiction</span></div>
  <div class="arrow">→</div>
  <div class="box det">Versioned<br/>decision rules</div>
  <div class="arrow">→</div>
  <div class="box">Gap against<br/>existing evidence</div>
</div>
<div class="callout"><strong>Output:</strong> one versioned Information Plan linked to the claim and classification.</div>
</div>

<div class="panel">
<h2>Each requested item records</h2>
<ul>
  <li>mandatory, recommended or optional status;</li>
  <li>rule or approved knowledge source;</li>
  <li>reason for the request;</li>
  <li>already available / missing status;</li>
  <li>accepted evidence and validation criteria.</li>
</ul>
<p><span class="tag red">Hard requirements</span> law, regulation and AXA rules</p>
<p><span class="tag green">Amelioration</span> SME-approved findings from successful historical cases</p>
</div>
</div>

<div class="takeaway"><strong>Business logic stays outside the model.</strong> Historical patterns may improve the plan; they cannot create mandatory requirements.</div>

---

# 3. Generate the request; keep delivery deterministic

<div class="ribbon"><span>1 Classify</span><span>2 Requirements</span><span class="active">3 Request</span><span>4 Inbound</span><span>5 Validate</span></div>

<div class="cols-55">
<div class="panel">
<h2>Bounded language generation</h2>
<div class="flow" style="margin-top:18px">
  <div class="box">Information Plan<br/><span class="tiny">item IDs and instructions</span></div>
  <div class="arrow">→</div>
  <div class="box ai">Message body<br/>generator</div>
  <div class="arrow">→</div>
  <div class="box det">Content<br/>validator</div>
</div>
<p class="small" style="margin-top:18px">The model sees only approved items, template, salutation and language — not the recipient address or broad customer record.</p>
</div>

<div>
<div class="panel">
<h2>Deterministic delivery</h2>
<ul>
  <li>verify every mandatory <code>item_id</code> is present;</li>
  <li>reject additions, contradictions and prohibited names;</li>
  <li>preserve mandatory legal wording;</li>
  <li>resolve the recipient and send through the existing channel.</li>
</ul>
</div>
<div class="panel" style="margin-top:12px">
<h2>Pending-information ledger</h2>
<p class="small">Request ID • item status • sent at • channel • received evidence • follow-up count</p>
</div>
</div>
</div>

<div class="takeaway">The pipeline stores its state and stops. A later customer response emits a new event and resumes the same case.</div>

---

# 4–5. Resume on arrival: extract, validate, then commit

<div class="ribbon"><span>1 Classify</span><span>2 Requirements</span><span>3 Request</span><span class="active">4 Inbound</span><span class="active">5 Validate</span></div>

<div class="cols-55">
<div class="panel">
<h2>Inbound processing</h2>
<div class="steps">
  <div class="step"><div class="n">1</div><div>Link deterministically through portal, token or thread</div></div>
  <div class="step"><div class="n">2</div><div>Scan and store the original document unchanged</div></div>
  <div class="step"><div class="n">3</div><div>Classify document type using markers, layout and model fallback</div></div>
  <div class="step"><div class="n">4</div><div>Extract proposed facts with exact source evidence</div></div>
  <div class="step"><div class="n">5</div><div>Match evidence against pending request items</div></div>
</div>
</div>

<div>
<div class="panel">
<h2>Evidence gate</h2>
<ul>
  <li>schema, type and mandatory-field checks;</li>
  <li>date, range and cross-field validation;</li>
  <li>comparison with FNOL and policy data;</li>
  <li>duplicate and document-specific checks;</li>
  <li>document → page → region → value provenance.</li>
</ul>
</div>
<div class="panel" style="margin-top:12px">
<p><span class="tag green">Complete</span><span class="tag">Follow-up</span><span class="tag red">Manual review</span><span class="tag red">Technical failure</span></p>
<p class="small"><strong>No model writes authoritative state.</strong> A deterministic adapter commits validated facts transactionally.</p>
</div>
</div>
</div>

<div class="takeaway">Documents remain untrusted data. Structural isolation—not prompt-injection detection—prevents document text from selecting tools or causing actions.</div>

---

# Every stochastic step runs inside the same control envelope

<div class="ribbon"><span class="support">1 Classify</span><span class="support">2 Requirements</span><span class="support">3 Request</span><span class="support">4 Inbound</span><span class="support">5 Validate</span></div>

<div class="flow" style="margin-top:20px">
  <div class="box det"><strong>Input contract</strong><br/><span class="tiny">state • version • evidence</span></div>
  <div class="arrow">→</div>
  <div class="box det"><strong>Scope gate</strong><br/><span class="tiny">identity • tools • permissions</span></div>
  <div class="arrow">→</div>
  <div class="box ai"><strong>Stochastic step</strong><br/><span class="tiny">isolated • no direct writes</span></div>
  <div class="arrow">→</div>
  <div class="box det"><strong>Validation</strong><br/><span class="tiny">schema • evidence • policy</span></div>
  <div class="arrow">→</div>
  <div class="box"><strong>Disposition</strong><br/><span class="tiny">accept • retry once • quarantine • review</span></div>
</div>

<div class="cols" style="margin-top:28px">
<div class="panel">
<h2>Operational governance</h2>
<ul>
  <li>component inventory: owner, purpose, risk and capabilities;</li>
  <li>run ID, input/output versions and validation decisions;</li>
  <li>business audit trail, technical trace and restricted replay package;</li>
  <li>quarantine and deterministic recovery.</li>
</ul>
</div>
<div class="panel">
<h2>Quality lifecycle</h2>
<ul>
  <li>golden claims, edge cases and adversarial inputs;</li>
  <li>offline evaluation and shadow mode;</li>
  <li>thresholded release and limited autonomy;</li>
  <li>drift, overrides, bias and guardrail activation monitoring.</li>
</ul>
</div>
</div>

<div class="takeaway"><strong>A guardrail is the emergency brake, not the steering system.</strong> Frequent interventions signal an upstream design problem.</div>
<div class="source">Aligned with FINMA Guidance 08/2024 and NIST AI RMF</div>

---

# Knowledge is prepared independently of live claims

<div class="ribbon"><span class="support">1 Classify</span><span class="support">2 Requirements</span><span class="support">3 Request</span><span class="support">4 Inbound</span><span class="support">5 Validate</span></div>

<div class="cols-55">
<div class="panel">
<h2>Governed preparation flow</h2>
<div class="flow" style="margin-top:18px">
  <div class="box">Sources<br/><span class="tiny">law • AXA • practice • claims</span></div>
  <div class="arrow">→</div>
  <div class="box det">Curate<br/><span class="tiny">owner • authority • validity</span></div>
  <div class="arrow">→</div>
  <div class="box">Publish<br/><span class="tiny">version • approve • test</span></div>
</div>
<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin-top:18px;text-align:center;font-size:19px">
  <div class="panel"><strong>Rules registry</strong><br/><span class="tiny">mandatory behaviour</span></div>
  <div class="panel"><strong>Knowledge index</strong><br/><span class="tiny">context and explanation</span></div>
  <div class="panel"><strong>Gold set</strong><br/><span class="tiny">evaluation and regression</span></div>
</div>
</div>

<div class="panel">
<h2>Retrieval when context is needed</h2>
<div class="steps">
  <div class="step"><div class="n">1</div><div>Filter by product, jurisdiction, language and effective date</div></div>
  <div class="step"><div class="n">2</div><div>Combine keyword/BM25 and semantic vector search</div></div>
  <div class="step"><div class="n">3</div><div>Fuse and rerank the candidate passages</div></div>
  <div class="step"><div class="n">4</div><div>Apply authority and relevance thresholds</div></div>
  <div class="step"><div class="n">5</div><div>Return cited context—or abstain</div></div>
</div>
</div>
</div>

<div class="takeaway">RAG makes approved knowledge findable. It does not turn retrieved text into executable business policy.</div>

---

# Preserve business logic by separating authority from assistance

<div class="ribbon"><span class="support">1 Classify</span><span class="support">2 Requirements</span><span class="support">3 Request</span><span class="support">4 Inbound</span><span class="support">5 Validate</span></div>

<table>
<thead><tr><th>Knowledge type</th><th>Runtime role</th><th>Control</th></tr></thead>
<tbody>
<tr><td><strong>Law, regulation, policy and AXA rules</strong></td><td>Determine mandatory behaviour</td><td>Versioned decision tables / rules-as-code</td></tr>
<tr><td><strong>Approved guidance and interpretations</strong></td><td>Explain and contextualise</td><td>Governed retrieval with citations</td></tr>
<tr><td><strong>Tacit practice and personal notes</strong></td><td>Generate improvement candidates</td><td>SME review and promotion workflow</td></tr>
<tr><td><strong>Historical resolved claims</strong></td><td>Examples, optional insights and evaluation</td><td>De-identification, quality filters and bias checks</td></tr>
</tbody>
</table>

<div class="cols" style="margin-top:20px">
<div class="panel">
<h2>Time-valid knowledge</h2>
<p>Use the policy, rule and interpretation applicable to the relevant loss and contract—not simply today's latest document.</p>
</div>
<div class="panel">
<h2>Traceable application</h2>
<p>Record rule version, retrieved sources, model/prompt version, evidence and validation outcome for every material result.</p>
</div>
</div>

<div class="takeaway"><strong>Prompts are not a policy repository.</strong> The model may interpret; approved rules determine what must happen.</div>

---

# Where AI belongs — summary

<table style="font-size:18px">
<thead><tr><th>Workflow task</th><th>Appropriate AI contribution</th><th>Deterministic control</th></tr></thead>
<tbody>
<tr><td><strong>Classify the FNOL</strong></td><td>Interpret ambiguous free text; propose type and facets</td><td>Structured fields, taxonomy, thresholds and abstention</td></tr>
<tr><td><strong>Decide required information</strong></td><td>Support interpretation where needed</td><td>Versioned rules select the actual requirements</td></tr>
<tr><td><strong>Send the request</strong></td><td>Produce clear multilingual wording</td><td>Information Plan, approved template and send adapter</td></tr>
<tr><td><strong>Check incoming information</strong></td><td>Classify documents and identify inconsistencies</td><td>Correlation, schemas, validators and escalation</td></tr>
<tr><td><strong>Extract and persist</strong></td><td>Extract proposed structured values with evidence</td><td>Evidence gate and transactional persistence adapter</td></tr>
<tr><td><strong>Final claim decision</strong></td><td>Prepare an evidence-linked summary</td><td>Existing claims logic and human claims handler</td></tr>
</tbody>
</table>

<div class="callout"><strong>The overall service is agentic; most internal components are not autonomous.</strong> Use probabilistic models only where language or unstructured evidence creates genuine ambiguity.</div>

---

# First year: complete one narrow loop end to end

<div class="cols">
<div class="panel" style="border-top:6px solid var(--green)">
<h2>Build now</h2>
<ul>
  <li>one high-volume, relatively simple claim family;</li>
  <li>complete classify → request → receive → validate loop;</li>
  <li>one bounded follow-up before escalation;</li>
  <li>component inventory, granular logs and quarantine;</li>
  <li>golden claims, shadow mode and handler feedback;</li>
  <li>limited automatic persistence for proven low-risk fields.</li>
</ul>
</div>

<div class="panel" style="border-top:6px solid var(--red)">
<h2>Deliberately not now</h2>
<ul>
  <li>complex exceptions and open-ended conversations;</li>
  <li>voice agents or new communication channels;</li>
  <li>direct model writes into authoritative systems;</li>
  <li>coverage, liability, fraud or payment decisions;</li>
  <li>self-learning production rules or unrestricted tools;</li>
  <li>all claim types, products and languages at once.</li>
</ul>
</div>
</div>

<div class="takeaway"><strong>Make one simple claim family work. Make every intermediate result explainable. Expand only when the evidence supports it.</strong></div>