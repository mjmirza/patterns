# Family 17. AI and Agentic

Origin. Papers and vendor engineering, 2023 to 2026

66 entries, 503,668 words. Every entry carries all 18
dimensions from [the entry contract](../../docs/ENTRY-TEMPLATE.md).

## AI Agentic

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Advanced RAG](advanced-rag.md) | established | 9,381 | Naive RAG treats "find the k nearest vectors to this query's embedding" as if it were the same question as "find the passages that actually let the model answer this question ... |
| [Agent Skills](agent-skills.md) | established | 7,007 | A general-purpose agent can already read files, run commands, and call tools, and it still fails a task that depends on a local procedure nobody put in the prompt. |
| [Agentic RAG](agentic-rag.md) | emerging | 10,230 | Naive RAG performs exactly one retrieval and exactly one generation per user turn, embed the query, fetch the top-k nearest chunks from a single index, paste them into the prompt ... |
| [Chunking Strategies](chunking-strategies.md) | established | 7,105 | A large language model has a finite context limit, and even models with very large limits charge per token and lose retrieval accuracy on needles buried deep in a long context, a ... |
| [Code Execution as Tool](code-execution-as-tool.md) | established | 9,287 | An LLM agent that can only call tools one at a time, through a fixed function-calling schema, hits a specific wall as soon as a task needs more than a handful of steps chained ... |
| [Code Mode](code-mode.md) | emerging | 2,029 | Cloudflare's own text states the problem directly, contrasting it with standard tool calling. |
| [Contextual Retrieval](contextual-retrieval.md) | established | 9,350 | A retrieval-augmented generation system splits source documents into chunks because an embedding model has a token limit and because retrieval precision degrades when a chunk ... |
| [Corrective RAG](corrective-rag.md) | emerging | 8,145 | A support bot answers questions by retrieving from a company's help center index and handing the top few documents to a generator. |
| [Evaluation Suite](evaluation-suite.md) | established | 9,443 | A function built from deterministic code either compiles or it does not, and a passing unit test today keeps passing tomorrow unless the code under test changes. |
| [Filesystem-Based Agent State](filesystem-based-agent-state.md) | established | 2,500 | The chapter's own text, meaning Anthropic's own documentation, states the problem directly in one sentence. |
| [Golden Dataset](golden-dataset.md) | established | 9,541 | An engineer changes a system prompt, swaps a retrieval step, upgrades from one model version to another, or adjusts a temperature setting, and then has to answer one question ... |
| [GraphRAG](graphrag.md) | emerging | 7,851 | A team has a large private corpus, contracts, incident postmortems, research notes, support transcripts, and wants an LLM to answer questions grounded in that corpus. |
| [Hook-Based Safety Guard Rails](hook-based-safety-guard-rails.md) | established | 1,808 | The chapter's own text states the underlying problem directly, already quoted in dimension 1. |
| [Human in the Loop](human-in-the-loop.md) | established | 7,630 | An agent is given a goal and a set of tools, and it plans and executes a sequence of tool calls autonomously. |
| [Incident-to-Eval Synthesis](incident-to-eval-synthesis.md) | established | 2,163 | An eval suite built once, at project start, from imagined or synthetic inputs drifts away from what a system actually gets wrong in production, and a real failure a user or an ... |
| [Inference-Time Scaling](inference-time-scaling.md) | established | 1,597 | The paper's own text names the underlying inefficiency directly, already implied in dimension 1. |
| [Input Guardrails](input-guardrails.md) | established | 8,608 | An agent built on a large language model treats every token in its context window with roughly the same weight, whether that token came from the person operating the agent, from a ... |
| [LLM as Judge](llm-as-judge.md) | established | 7,749 | A team ships a feature whose output is open-ended text, a chat reply, a document summary, a retrieval-augmented answer, or an autonomous agent's final report. |
| [Language Agent Tree Search](language-agent-tree-search.md) | established | 1,925 | The paper's own text names the specific limitation of the prior baseline directly, ReAct. |
| [Late Chunking](late-chunking.md) | emerging | 8,211 | Picture a retrieval pipeline built over a long, single-narrative source, a Wikipedia article, a signed contract, a meeting transcript, a product manual. |
| [Memory Compaction](memory-compaction.md) | established | 8,958 | An agent that runs for a long time accumulates a conversation. |
| [PII Redaction](pii-redaction.md) | established | 8,589 | An agent pipeline routinely moves text through places where a human name, an email address, a card number, or a medical record number does not belong. |
| [Parallelization](parallelization.md) | established | 9,216 | An agentic pipeline built as a single sequential chain of LLM calls has one throughput limit, the wall-clock latency of the slowest single call multiplied by the number of calls ... |
| [Prompt Caching via Exact Prefix Preservation](prompt-caching-exact-prefix.md) | established | 2,344 | The chapter's own text, meaning Claude Code's own documentation, states the underlying problem directly. |
| [Prompt Injection Defense](prompt-injection-defense.md) | emerging | 7,020 | An LLM-integrated system is built around one structural weakness. |
| [RLAIF](rlaif.md) | established | 1,630 | The paper's own text states the underlying constraint directly, already implied in dimension 1, human preference labeling does not scale, it is slow and expensive to collect at ... |
| [Reranking](reranking.md) | canonical | 7,237 | A reader who has never heard the word reranking has still hit the problem it solves. |
| [Retrieval Augmented Generation](retrieval-augmented-generation.md) | canonical | 8,743 | A large language model's knowledge is frozen at the moment its training data was collected, and its parameters have a fixed, finite capacity that cannot hold every fact a user ... |
| [Self-Consistency](self-consistency.md) | established | 6,452 | A large language model generating a chain-of-thought answer with standard greedy decoding commits to one path through the reasoning space, token by token, and never reconsiders. |
| [Self-Discover](self-discover.md) | established | 1,847 | The paper's own text states directly what a fixed, one-size-fits-all prompting method misses, already implied in dimension 1, a single reasoning strategy applied uniformly is not ... |
| [Semantic Caching](semantic-caching.md) | established | 8,556 | A production system built on a hosted large language model pays for every call, in latency and in metered tokens, and a meaningful share of real traffic is not novel. |
| [Tool Result Caching](tool-result-caching.md) | established | 9,403 | An agent built on a tool-calling loop, the mechanism the Function Calling entry in this family describes, asks a model to decide, turn by turn, whether to answer directly or ... |

## AI Inference & Serving

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Speculative Decoding](speculative-decoding.md) | canonical | 3,410 | Autoregressive inference in Transformer-based language models proceeds token by token. |

## AI and Agentic

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Graph of Thoughts](graph-of-thoughts.md) | established | 9,449 | Chain-of-Thought and Tree of Thoughts both encode an assumption about the shape of reasoning that holds for some problems and actively fights others. |
| [Least to Most](least-to-most.md) | established | 8,944 | A single large language model call answers a question by producing one continuous span of tokens, and that span has to carry the entire reasoning chain the model needs to get the ... |
| [Tree of Thoughts](tree-of-thoughts.md) | established | 9,286 | A language model produces its answer as a single left-to-right token stream. |

## AI/Agentic

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Agent Memory](agent-memory.md) | established | 8,313 | An agent that runs a single request and returns an answer does not need this pattern. |
| [Token Budget](token-budget.md) | established | 8,926 | An agent loop calls a model repeatedly, and every call carries a system prompt, a set of tool definitions, some retrieved documents, and the conversation so far. |

## Agentic

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Agentic Blackboard](agentic-blackboard.md) | established | 8,255 | A single agent loop works when one actor, running one prompt at a time, can hold enough of the problem in its own context to make progress alone. |
| [Computer Use](computer-use.md) | emerging | 7,861 | Most of the software a person or a business depends on every day was never built with an API for an autonomous agent to call. |
| [Constitutional AI](constitutional-ai.md) | established | 8,203 | A team is aligning a language model so that it refuses genuinely harmful requests, stays honest about its own uncertainty, and avoids the kind of output that erodes trust in an ... |
| [Function Calling](function-calling.md) | canonical | 10,334 | A language model generates text by predicting the next token from everything that came before it in its context window. |
| [Model Context Protocol](model-context-protocol.md) | canonical | 8,185 | Before MCP, every combination of an AI application and an external system needed its own custom integration. |
| [Multi-Agent Supervisor](multi-agent-supervisor.md) | established | 8,170 | A single LLM-driven agent loop, one system prompt, one tool set, one context window, works well until the task genuinely needs more than one area of expertise or more than one ... |
| [Output Guardrails](output-guardrails.md) | established | 8,563 | An LLM call is a probabilistic sample, not a deterministic function evaluation. |
| [Plan and Execute](plan-execute.md) | canonical | 7,827 | A language model asked to solve a task that takes many steps, and that must call external tools along the way, faces a tension between two failure modes. |
| [ReAct](react-prompting.md) | canonical | 7,787 | A language model asked to answer a multi-hop factual question, or to complete a task that spans several tool calls, has two failure modes when it is prompted with only one of the ... |
| [Reflexion](reflexion.md) | emerging | 8,462 | An LLM agent that tries a task once and stops inherits every mistake in that one attempt permanently. |
| [Self-RAG](self-rag.md) | established | 10,544 | A retrieval-augmented language model that always retrieves, for every query, pays the same fixed cost whether the query needs an external source or not. |
| [Society of Mind](society-of-mind.md) | established | 8,430 | A single large language model call, however capable the underlying model, has a hard ceiling on what it can reliably do in one pass. |
| [Structured Output](structured-output.md) | canonical | 10,651 | A program that calls a large language model eventually has to do something with the words that come back. |

## Agentic Workflow

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Prompt Chaining](prompt-chaining.md) | established | 7,685 | A task is handed to a single LLM call, and the call is asked to do everything at once, understand a long or ambiguous instruction, apply several unrelated rules, transform the ... |

## Multi-Agent Coordination

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Agent Handoff](agent-handoff.md) | established | 8,444 | A team building an LLM-driven assistant for a domain with more than one kind of request quickly runs into a shape problem. |
| [Hierarchical Agents](hierarchical-agents.md) | established | 9,786 | A single agent with a tool belt and a large context window handles a surprising amount of real work, and the correct starting point for almost any agentic system is exactly that ... |
| [Orchestrator-Worker](orchestrator-worker.md) | established | 10,106 | A task arrives whose internal shape cannot be known until the model has already looked at it. |
| [Sub-Agent Isolation](sub-agent-isolation.md) | established | 9,810 | An agent delegates a subtask to another agent, and the subtask involves work whose intermediate output the delegating agent will never need again. |

## Observability

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Agent Tracing](agent-tracing.md) | emerging | 9,819 | An agent that calls a model, receives a decision to call a tool, calls that tool, feeds the result back to the model, and repeats until it produces an answer, fails in ways a ... |

## Reasoning

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Chain of Thought](chain-of-thought.md) | canonical | 8,817 | A large language model predicts its next token from everything that came before it in the same context. |

## Reliability

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Cost Guard](cost-guard.md) | established | 8,740 | A call to a hosted large language model is metered and billed per token, and an agentic system does not make one call, it makes an unbounded and data-dependent number of calls. |
| [Fallback Chain](fallback-chain.md) | established | 8,459 | A system calls a large language model as part of serving a real request. |
| [LLM Circuit Breaker](llm-circuit-breaker.md) | established | 9,672 | A team ships an agent or a chat feature that calls out to a large language model. |

## Retrieval

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [HyDE (Hypothetical Document Embeddings)](hyde.md) | established | 7,944 | Dense retrieval works by embedding a query into the same vector space as a corpus of documents and finding the nearest neighbors by cosine similarity or inner product. |
| [Hybrid Search](hybrid-search.md) | established | 7,235 | A retrieval-augmented generation system, an internal document search box, or an agent's memory lookup all face the same underlying failure. |

## Workflow

| Pattern | Maturity | Words | Intent |
|---|---|---|---|
| [Agent Debate](agent-debate.md) | established | 6,751 | A single model call, even a large capable one, has three structural weaknesses that a reader can observe directly. |
| [Evaluator-Optimizer](evaluator-optimizer.md) | established | 9,075 | A single LLM call is a single roll of the dice against a task that has more than one way to go wrong. |
| [Routing](routing.md) | canonical | 8,170 | A single LLM call, driven by one prompt, is asked to handle every shape of input a system receives. |

## Reading order

Entries are independent. Each one names the patterns it composes with and
the patterns it conflicts with in dimension 13, so following those links
gives a better path than reading top to bottom.

Generated by `tools/gen-indexes.py`. Do not edit by hand.
