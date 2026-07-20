
# MCP - Model Context Protocol

MCP servers extend the capabilities of language models by connecting them to data sources and services. Practically speaking, they are agnostic applications that facilitate integration with whatever data or service you point at and do pretty much anything you can think of.

User: Interacts with the app
Host: The app the user is using (where AI lives)
Client: A connector inside the host, speaking MCP to server (how it talks)
Server: An external tool/data provider, expses tools, resources & prompts (what it can reach)

## MCP exposes

MCP servers expose three main primitives:
- Resources: data to be used as context to clients on request
- Tools: Exposes executable functionality to client models
- Prompts: Exposes reusable prompts and worklows to users

## Limiting the blast radius

- Critical to understand and control actions the AI agent can perform
- Build server with least privilege: limit acceess strictly to necessary data and functions and cannot be extended my LLM.
- Currently, on the USER of MCPs to ensure that providers are not malicious
- Test with adverserial prompts & injections, never trust user OR LLM

## Tools

- Tools are defined using @mcp.tool()
- The LLM uses the initial comment as its prompt for when and how to use the tool, so this is where you define the tool operation
- Tools are written as regular Python function with your specified arguments
- Tools should always return data
- The LLM receives the returned data for further processing

TIP:
Resist the urge to format the returned data! The tool above returns the entire data set unaltered to the LLM allowing the LLM to process the data and generate an appropriate answer. This runs counter to how we normally build software, but makes sense when we work with language models.

# RAG Retrieval Aaugmented Generation

Workflows need to be modular

## Basic RAG Flow

Preliminary:
Document database -> Embedding Encoder Model -> Encoded Document -> Vector database.

User ask questions. 
Retrieval of relevant information from (vector index) database using semantic search. 
Matched documents go to augmentation (of prompt): "use provided documents to answer user's question".
Generating reponse with additional context.

## Setting up simple RAG

Create the vector database clien
Create the embedding encoder (model to create vector embeddings)
Create collection to store data, choose distance between vectors (cosine, ...)
Vectorize 

Usage:
User prompt
Retrieval: Encode user prompt w/ same encoder used to create vector DB. 
           Search results based on semantic similarity
           qdrant.serach(encoded, limit=3)

Augmentation: Original user query + vector DB results

Generation: Better result generated based on attached relevant data. 

## Issues with RAGs

- Retrieval: When building a knowledge base in the retrieval phase of a RAG application
we need to consdier the tradeoff between recall and precision, and its impact on the perofmrance of the RAG system

RELevant vs RETrieved Documents : High intersecion good. 

Precision: (RET_REL) / RET -> How many of retrieved documents are relevant (retrieved 10 documents, 5 relevant) -> 5 / 10 -> 50%
Recall: (RET_REL) / REL -> How man of relevant results were retrieved of relevant (5 RET of 10 REL) -> 5/10 -> 50%

Low precision & low recall: REL & RET no overlap -> bad
Low precision & high recall: More retrieved than relevant -> General/mixed replies, non-relevant context
High precision & low recall: less retrieved than relevant -> Partial replies since some relevant information missing.
High precision & high recall: GOOD

Mapping to confusion matrix:

- True Positive (TP) = Relevant and retrieved = REL_RET
- False Positive (FP) = Retrieved but not relevant
- False negative (FN) = Relevant but not retrieved
- True negative (TN) = Not relevant and not retrieved

TP + FP = total retrieved
TP + FN = Total relevant

## Embedding

Words are tokenized and converted into high-dim vectors.
Position embeddings help model understand order of words. Requires extra tokens.
Transformer architecture contextualizes words meanings.
Similar words and concepts cluster together in embedding space.

Sentence embedding: 
- Sentence encoding into single embedding vecor (1 token),
capturing overall semantic meaning, unlike token-level embedding of individual words.
- Transformer model contextualizes word meaning -> same word, different embeddings
- Calculaiting cosine similarity between sentence emneddings helps measure semantic similarity.

Example:
 - I have no interest in politics
 - Banks interest rates are rising. 
 => 'interest' word/token similarity = 1
 => sentence similarity << 1 since interest has different meaing. 

 ## Bi-Encoder

 Idea: Encode documents and queries differently to improve retrieval accuracy.
 Different encoding meaningful since documents are larget than queries.

Adapts embeddings contextually by selecting a sample of documents from the dataset to fine-tune embeddings without extensive retraining. 
E.g. 512 documents, sample 8 batches of 12 documents and generate embedding.

Higher similarity scores between queries and documents, enhancing the effectiveness of Retrieval Augmented Generation (RAG) in domain-specific applications like finance.

=> this was not clear:

I think embedding model is between document database and vector DB. 
The Bi-ENcoder is supposed to make the vector DB better, but why are queries (whcih queries) and documents encoded differently? Queries are somehow related to retrieval already?

## Document Chunking

Long documents (text, tables, graphs, ...) need to be semantically chunked.
Embedding transformer model has max sequence length that would be exceeded.

Man chunking possiblities: characters, token, sentences, paragraphs (fixed length)
BUT might introduce weird cutoffs and lose context -> Semantic chunking (awarness)

Semantic chunking: 
- Split complex documents into meaningful chunks based on sentence similarity.
- Adding metadata like document titles and links between chunks enriches context, enabling better filtering and retrieval in RAG systems.
- Chunking process = pre-processing step, improving the efficiency and accuracy of document retrieval and generation

Context-enriched chunking
- Original chunks + context

Agentic chunking
- Use a prompt + AI model to geenerate chunks. 
- Claude provides prompt caching, reducing cost for contextual enrichment step.


## Query-Document alignment

Query-document alignment key for effective retrieval, format/length diff reduces retrieval accuracy
- Query-time methods: Enriching or expanding queries and generating hypothetical documents
- Index-time methods: Enrich document chunks with context or generate questions from documents (reverse HyDE) to improve alignment with queries w/o adding latency.

=> How is the document chunk indexing done? Transformers?

# Improving Document Retrieval

## Hybrid Search

Combine semantic vector search & traditional keyword-based search

Document DB -> dense encoder (> 1000 tokens) -> Vector DB
            -> Sparse encoder (< 12 tokens, PM25) -> frequency of signficiant keywords query vs document

Merge results from dense and sparse matched document results by weighted scoring or re-ranking.

## Re-ranking

Refine retrieved documents with re-ranking (specialized cross-encoder LLM) to score semantic similarities between query and documents.

The model processes query-document pairs together through a transformer architecture, outputting a similarity score that helps identify the most relevant documents.

## Multimodal Retrieval & Quantization

Complex documents requires advanced indexing (better encoder)
- Images: Optical Character Recognition (OCR)
- Layout detection: 

Quantization: Reduce memory size of embedding vectors -> local / mobile deployment.
- converting into lower precision datatypes.
- Ex.: ScalarQuantization 16bit -> 8bit


# Governing an Agent

Example: Shopping agent

- Input: Summary file outlining key constrains and preferences for running agent.
- Output schema: Define output class to produce reproducible, predictable outcome.

=> Governance: 
- Reduces ambiguity (clean json)
- Creates contract by structured logging.
- Creates evidence (when run, which inputs)

Agents introduce operational risk:
- Autonomy
- Tool access
- Target environment: No sandbox

## Observe agent behavior

Implement audit trail / Observability

Governance code alongside agents NOT inside them.

- Create unique identifier for each execution
- Log event `Set created at to` ...
- Prompt includes `created at`
- Log `run started at` (which agent ran, input & output file name)
- Log `validate results`: parse and validate output -> malformed output -> drift/unexpected behavior
- Log `run completed` with status

## Agent inventory - Visibility

What agents exist, who owns them, tools they use, how risky they are?

agent tool = capability -> risk

Use shared vocabulary to track agent capabilities

Agent model file -> Governance metadata -> class AgentInventoryItem tracking 
- agent_id
- name
- purpose
- owner
- environment
- risk_level: low, medium, high -> quantifiable -> attach logic to differnet levels

Metadata defined OUTSIDE of agents, they are NOT aware of these settings.
- Agents -> task
- Governance -> Control

Example: Agent w/ access to web search:
- External data, potential leakage, unpredictable inputs

## Guardrails

Enforce rules before agent is allowed to act, constraining agent work.
- Evaluate request, context
- Block execution 
- Produce auditable decison
- act as safety gate
- flag unsafe requests based on pre-defined rules, scope, permissions
- enforced by guardrail agent

Define runtime_guardrail function, executed before actual agent runs
- Verify agent exists in inventory (deterministic)
- Verify read/write paths of input match pre-defined (deterministic)
- Enforce write path contraint (deterministic)
- LLM intent safety check (second line of defense)

Governance: Deterministic, explainable, auditable
- Inventory defines permissions
- Guardrails enforces permissions
- Logs proof enforcement

Logging decisions, and why guardrail blocked creates trail. 
Agents change, scale changes, logging stays 

=> Potential issue if 2nd LOD doesn't flag the main agent's sus behavior. 
=> 2 stochastic models are out to get each other 
=> false negatives could be a huge issue

## Visibility and Control

Logging alone is not governance. Governance also requires interpretation of runs.
- What went wrong
- What was risky
- What needs review
- Log file = evidence

Create analyzer of log files:
- Where did policy enforcement occur?
- Flag risky tool usage
- Anomaly: Toold invoked but not completed

=> Thoughts: What if a gaurdrail is always executed, making the agentic workflow
always bumo into it? Should the workflow be adapted so that guardrails need
to stop it as little often as possible? Analogy, if a car were to always goes into a traffic barrier, we would slow the car down in the future. Does soemthing like this happen here too? 

## Evaluate Agent Readiness 

Acts as CI/CD pipeline production gate.

Evaluation relies on:
- metadata: runID
- Anomalies: Tools invoked but never completed (failures, timeout, )
- check agent inventory completeness (owner, risk level, env, tools, data access)
- Analyze logs for guardrail executions and risky behavior, neeed resolve before PRD. 

Combine checks into explainable readiness decision before deployment. 

# Handling Agent Failures And Recovery

Governed agents may still fail. How to
- contain damange,
- recover safely when unauthorized action was taken by agent

System state treated as valuable, protected by snapshotting important files before agent actions. Shopping summary could contain CC information, emails, ...

Example: Data leak failure occurs when senstive information is uintentionally persisted to disk.

Snapshots enable comparing before/after states, quarantining unsafe files, and resotign known-good versions. 

Guardrails alone are not enough: detection, auditability, and recovery mechanisms are essential for safe AI agent operation. 

## Detect agent failures

Use regex to identify sensitive patterns in agent's output.
Structured logging with operation IDs helps attribute detected issues to specific runs and cool calls. 
Produce incident reports linking sensitive data leaks to responsible agent actions.

## How widespread is the damange - Blast Radius

Impact report: Difference between pre-/post snapshot
- Automate selection of latest (-1) snapshot for repeatable comparison.
- DeepDiff library to compare JSON snapshots and quantify differences
- Generate impact summary with changes.

## Recovery and Rollback

Recovery: Quarantine & Preserve problematic files for evidence in Quarantine folder
Resoration: Rollback to known good snapshot using file copy operations

Rollback: copy last good snapshot -> output
- Save state before action
- Detect failure after action
- Revert to state before action

Action log records recovery events for audit and traceability.

Logging:
- timestamp
- event_type: quarantine performed
- output_path: Origin that triggered quarantine event
- snapshot_path: used for restoration
- quarantine_path: path that preserves bad output

## Validate Post Recovery State

Verify that rollback completed successfully: safe & usable system

Validation:
- Schema integrity to ensure output maches expected structure
- Path correctness to avoid silent bug
- Audit logging to confirm recovery actions were recorded

Final readiness check based on above validation

Recovery = operational, automated process, not manual.
