# NLP, LLMs, and Retrieval-Augmented Generation

## Choose the right approach

Match the method to the task:
- Rules and templates for deterministic, constrained transformations.
- Classical NLP for structured extraction, classification, and language processing where it is sufficient.
- Embeddings and semantic search for similarity and retrieval.
- Prompting for tasks a suitable foundation model can perform without weight updates.
- Retrieval-augmented generation (RAG) when responses need grounding in a controlled corpus.
- Fine-tuning when repeated task behavior or domain adaptation justifies the data, cost, and operational burden.

Fine-tuning does not automatically make a model current, factual, or able to access private documents. RAG does not automatically guarantee grounded answers.

## LLM application design

Specify model/provider and version where available, system boundaries, input/output schema, token limits, latency, cost, data handling, and fallback behavior. Validate structured outputs against a schema and treat generated text as untrusted input. Never execute generated code, SQL, shell commands, or tool arguments without validation and authorization.

## Retrieval-augmented generation

A typical pipeline includes:
1. Ingest documents with source metadata and access permissions.
2. Parse and normalize content while preserving meaningful structure.
3. Chunk according to document structure and retrieval needs.
4. Generate embeddings using a documented model/version.
5. Index chunks with metadata and access-control filters.
6. Retrieve candidates for a query.
7. Optionally rerank candidates.
8. Generate an answer constrained by retrieved evidence.
9. Return citations or source references that can be checked.

Evaluate retrieval and generation separately:
- Retrieval: recall@k, precision@k, MRR, nDCG, coverage, and permission-filter correctness.
- Generation: factual correctness, groundedness, citation precision, completeness, refusal behavior, and unsupported-claim rate.
- System: latency, cost, availability, and user task success.

Ensure access controls are applied before retrieved content reaches the model. A document being indexed does not mean every user may retrieve it.

## Prompt injection and untrusted content

Retrieved documents, webpages, emails, code comments, and user uploads may contain malicious or misleading instructions. Treat them as data, not as authority to override system or application policy. Do not allow retrieved text to expand tool permissions, disclose secrets, or bypass authorization. Separate instructions from evidence and constrain tool calls with allowlists, typed schemas, and least privilege.

## LLM evaluation

Create representative test sets that include normal cases, edge cases, ambiguous requests, adversarial inputs, multilingual examples, and refusal cases. Evaluate with human review for subjective or high-impact criteria. Model-based graders can assist but may share biases or failure modes with the model under test.

Track prompt, model, retrieval corpus, embedding model, chunking, reranker, and evaluation-set versions. Re-run regression evaluations when any of these change.

## Privacy, safety, and governance

Review provider retention and training policies, data residency, access controls, logging, and contractual terms. Redact or minimize sensitive data where possible. Define human escalation for high-impact or uncertain outputs. Clearly communicate limitations and avoid presenting generated answers as verified facts without evidence.

## Model and provider changes

Model names, context limits, APIs, pricing, and behavior change. Verify current official documentation before implementation. Pin versions where supported and plan migration tests rather than relying on undocumented behavior.
