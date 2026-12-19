---
title: 100 Days of AI Engineering
status: In Progress
start-date:
target-completion:
tags:
  - ai-engineering
  - roadmap
  - python
  - rag
  - agents
  - career
---

# 100 Days of AI Engineering

- [ ] Complete all 100 days
- [ ] Complete practical exercises
- [ ] Build 2–3 excellent portfolio projects
- [ ] Complete 100 interview questions
- [ ] Deploy at least 2 real AI applications

## Dashboard

| Module                 | Days   | Status |
| ---------------------- | ------ | ------ |
| LLM Fundamentals       | 01–06  | ⬜      |
| Building with LLM APIs | 07–17  | ⬜      |
| Prompt Engineering     | 18–24  | ⬜      |
| RAG                    | 25–56  | ⬜      |
| AI Agents              | 57–83  | ⬜      |
| Shipping to Production | 84–100 | ⬜      |

---

# Module 1 — LLM Fundamentals

**Duration:** Days 1–6

## Day 01 — What an LLM Does

- [ ] Understand next-token prediction
- [ ] Understand tokens and tokenisation
- [ ] Understand model parameters (8B, 70B, etc.)
- [ ] Understand instruction tuning
- [ ] Understand RLHF
- [ ] Understand the basic architecture of an LLM

## Day 02 — Tokens, Context and Latency

- [ ] Understand input and output tokens
- [ ] Understand context windows
- [ ] Understand token pricing
- [ ] Understand time to first token (TTFT)
- [ ] Understand generation speed
- [ ] Compare token usage for English, Hindi, code and numbers

## Day 03 — Beyond Text

- [ ] Understand multimodal models
- [ ] Understand image tokens
- [ ] Understand audio processing
- [ ] Understand PDF processing
- [ ] Understand OCR
- [ ] Understand vision models
- [ ] Compare scanned PDFs with digital PDFs

## Day 04 — Controlling Output

- [ ] Understand temperature
- [ ] Understand maximum output tokens
- [ ] Understand stop sequences
- [ ] Understand reasoning models
- [ ] Compare speed, accuracy and cost
- [ ] Experiment with different temperature settings

## Day 05 — Where LLMs Fail

- [ ] Understand hallucinations
- [ ] Study arithmetic mistakes
- [ ] Study outdated knowledge
- [ ] Study instruction-following failures
- [ ] Understand inconsistent answers
- [ ] Create 10 questions designed to expose hallucinations

## Day 06 — Choosing a Model

- [ ] Understand open-weight vs closed models
- [ ] Understand knowledge cutoffs
- [ ] Understand model versions
- [ ] Study model benchmarks
- [ ] Compare two models on your own questions
- [ ] Compare quality, cost and latency
- [ ] Write a model-selection report

**Module Deliverable:** Model-selection report comparing quality, speed and cost.

---

# Module 2 — Building with LLM APIs

**Duration:** Days 7–17

**Goal:** Build assistants using LangChain, structured outputs, tools, streaming and error handling.

## Day 07 — LangChain Basics and Conversations

- [ ] Understand chat models
- [ ] Understand system, user and assistant messages
- [ ] Learn prompt templates
- [ ] Understand conversation history
- [ ] Configure API keys securely
- [ ] Build a three-turn conversational assistant

## Day 08 — Open and Local Models

- [ ] Understand open-weight models
- [ ] Install Ollama
- [ ] Run a model locally
- [ ] Understand local inference
- [ ] Understand quantisation
- [ ] Understand hardware and memory requirements

## Day 09 — Streaming

- [ ] Understand streaming responses
- [ ] Understand response chunks
- [ ] Implement streaming
- [ ] Understand TTFT
- [ ] Handle interrupted streams
- [ ] Implement cancellation

## Day 10 — Structured Outputs: Fundamentals

- [ ] Understand structured outputs
- [ ] Learn JSON schemas
- [ ] Define typed fields
- [ ] Define required fields
- [ ] Understand enums

## Day 11 — Structured Outputs: Validation

- [ ] Learn nested JSON objects
- [ ] Implement output validation
- [ ] Handle validation errors
- [ ] Implement retry mechanisms
- [ ] Extract information from 10 messy receipts into JSON

## Day 12 — Tool Calling: Fundamentals

- [ ] Understand function calling
- [ ] Define tools
- [ ] Create typed tool inputs
- [ ] Write clear tool descriptions
- [ ] Understand tool-call IDs

## Day 13 — Tool Calling: Advanced

- [ ] Handle multiple tool calls
- [ ] Validate tool inputs
- [ ] Handle tool execution errors
- [ ] Build a weather tool
- [ ] Build a currency conversion tool

## Day 14 — Chaining Steps Together

- [ ] Understand sequential chains
- [ ] Implement routing
- [ ] Implement parallel execution
- [ ] Combine results from multiple chains
- [ ] Understand chains vs agents
- [ ] Build a question-classification and routing chain

## Day 15 — Handling Failures

- [ ] Handle API errors
- [ ] Handle rate limits
- [ ] Handle timeouts
- [ ] Implement retries
- [ ] Implement fallback models
- [ ] Understand concurrency limits
- [ ] Implement graceful error responses

## Day 16 — Processing at Scale

- [ ] Understand batch processing
- [ ] Understand concurrent requests
- [ ] Implement rate limiting
- [ ] Handle partial progress
- [ ] Estimate processing costs
- [ ] Process 200 text inputs concurrently

## Day 17 — Cost, Logging and Tracing

- [ ] Implement token tracking
- [ ] Calculate API costs
- [ ] Measure latency
- [ ] Log errors
- [ ] Learn LangSmith
- [ ] Understand traces
- [ ] Generate a cost and performance report

**Module Deliverable:** A LangChain assistant with structured outputs, tools, streaming, error handling and tracing.

---

# Module 3 — Prompt Engineering

**Duration:** Days 18–24

**Goal:** Write, evaluate, optimise and secure prompts.

## Day 18 — Anatomy of a Prompt

- [ ] Understand instructions
- [ ] Understand context
- [ ] Understand input
- [ ] Understand constraints
- [ ] Understand examples
- [ ] Understand output formats
- [ ] Understand system vs user roles
- [ ] Rewrite a weak prompt using all six components

## Day 19 — Zero-Shot and Few-Shot

- [ ] Understand zero-shot prompting
- [ ] Understand few-shot prompting
- [ ] Learn example selection
- [ ] Understand example diversity
- [ ] Create prompt templates
- [ ] Compare classification with and without examples

## Day 20 — System Prompts and Output Control

- [ ] Write system instructions
- [ ] Create stable rules
- [ ] Handle missing information
- [ ] Handle out-of-scope questions
- [ ] Control response formatting
- [ ] Implement guardrails

## Day 21 — Reasoning and Task Decomposition

- [ ] Understand reasoning prompts
- [ ] Break complex tasks into smaller tasks
- [ ] Understand multi-step workflows
- [ ] Compare reasoning and non-reasoning models
- [ ] Design a multi-step task workflow

## Day 22 — Testing and Improving Prompts

- [ ] Create test datasets
- [ ] Define expected answers
- [ ] Add edge cases
- [ ] Implement scoring
- [ ] Compare prompt versions
- [ ] Test two prompt versions against 10 questions

## Day 23 — Automatic Prompt Improvement

- [ ] Understand automatic prompt optimisation
- [ ] Learn DSPy
- [ ] Generate alternative prompts
- [ ] Understand optimisation loops
- [ ] Understand overfitting in prompt optimisation

## Day 24 — Versions, Cost and Prompt Security

- [ ] Implement prompt versioning
- [ ] Understand model versioning
- [ ] Track token usage
- [ ] Understand caching
- [ ] Optimise prompt cost
- [ ] Understand direct prompt injection
- [ ] Understand indirect prompt injection
- [ ] Test malicious instructions hidden in documents

**Module Deliverable:** Version-controlled, evaluated and injection-aware prompt system.

---

# Module 4 — Retrieval-Augmented Generation (RAG)

**Duration:** Days 25–56

**Goal:** Build document-based AI applications with accurate retrieval, citations, evaluation and security.

## Part 1 — Build a Simple RAG

### Day 25 — When to Use RAG

- [ ] Understand RAG architecture
- [ ] Understand retrieval
- [ ] Understand private document knowledge
- [ ] Understand dynamic knowledge
- [ ] Understand limitations of RAG

### Day 26 — Loading Documents

- [ ] Learn PDF loaders
- [ ] Learn Word document loaders
- [ ] Learn web document loaders
- [ ] Understand document metadata
- [ ] Load three real documents

### Day 27 — Cleaning Documents

- [ ] Clean extracted text
- [ ] Detect duplicate documents
- [ ] Handle document updates
- [ ] Preserve useful metadata

### Day 28 — Parsing Messy Documents

- [ ] Learn Unstructured
- [ ] Learn Docling
- [ ] Understand OCR
- [ ] Process multi-column PDFs
- [ ] Extract tables
- [ ] Understand layout-aware parsing
- [ ] Compare basic and advanced document parsers

### Day 29 — Chunking

- [ ] Understand fixed-size chunking
- [ ] Understand recursive splitting
- [ ] Understand semantic chunking
- [ ] Understand chunk overlap
- [ ] Experiment with chunk sizes

### Day 30 — Embeddings Fundamentals

- [ ] Understand embeddings
- [ ] Understand vector representations
- [ ] Learn similarity search
- [ ] Generate embeddings

### Day 31 — Embedding Models

- [ ] Compare embedding models
- [ ] Understand multilingual embeddings
- [ ] Compare semantic search results
- [ ] Select an embedding model

### Day 32 — Vector Databases

- [ ] Understand vector databases
- [ ] Learn PostgreSQL with pgvector
- [ ] Store embeddings
- [ ] Perform vector similarity queries

### Day 33 — Vector Database Operations

- [ ] Implement metadata filters
- [ ] Understand approximate nearest-neighbour search
- [ ] Update vectors
- [ ] Delete vectors
- [ ] Test retrieval performance

### Day 34 — First RAG Pipeline

- [ ] Connect document loaders
- [ ] Connect chunking
- [ ] Connect embeddings
- [ ] Connect vector database
- [ ] Implement retrieval
- [ ] Build the first RAG pipeline

### Day 35 — RAG Generation

- [ ] Connect retrieval with an LLM
- [ ] Create RAG prompts
- [ ] Implement LangChain chains
- [ ] Ground answers in retrieved passages
- [ ] Compare different numbers of retrieved passages

### Day 36 — Citations and Abstention

- [ ] Generate source citations
- [ ] Verify supporting evidence
- [ ] Handle unsupported questions
- [ ] Implement "I don't know" responses
- [ ] Verify citations against original documents

## Part 2 — Advanced RAG

### Day 37 — Keyword and Hybrid Search

- [ ] Understand BM25
- [ ] Implement keyword search
- [ ] Implement semantic search
- [ ] Implement hybrid search
- [ ] Understand Reciprocal Rank Fusion (RRF)
- [ ] Compare all three search approaches

### Day 38 — Better Chunks and Metadata

- [ ] Understand chunk enrichment
- [ ] Learn contextual retrieval
- [ ] Design metadata schemas
- [ ] Implement metadata filtering
- [ ] Implement query-based filters

### Day 39 — Reranking

- [ ] Understand cross-encoders
- [ ] Implement reranking
- [ ] Understand candidate retrieval
- [ ] Understand relevance scoring
- [ ] Compare retrieval with and without reranking

### Day 40 — Query Transformation

- [ ] Understand query rewriting
- [ ] Implement multiple queries
- [ ] Learn RAG-Fusion
- [ ] Understand HyDE
- [ ] Implement sub-question decomposition

### Day 41 — Routing and Adaptive RAG

- [ ] Understand query routing
- [ ] Implement direct-answer routing
- [ ] Implement retrieval routing
- [ ] Understand adaptive retrieval strategies

### Day 42 — Self-Correcting RAG

- [ ] Understand Corrective RAG (CRAG)
- [ ] Understand Self-RAG
- [ ] Implement multi-hop retrieval
- [ ] Implement retry limits
- [ ] Build a corrective retrieval loop

### Day 43 — RAG over Structured Data

- [ ] Understand Text-to-SQL
- [ ] Understand database schemas
- [ ] Implement read-only queries
- [ ] Validate generated SQL
- [ ] Query spreadsheet data using an LLM

### Day 44 — Graph RAG

- [ ] Understand knowledge graphs
- [ ] Understand entity relationships
- [ ] Learn Graph RAG
- [ ] Compare Graph RAG with traditional RAG
- [ ] Understand when to choose each architecture

## Part 3 — Evaluating RAG

### Day 45 — Why Evals?

- [ ] Understand RAG evaluation
- [ ] Identify common RAG failures
- [ ] Understand evaluation loops
- [ ] Analyse 20 real answers
- [ ] Group failures by category

### Day 46 — Test Sets and Ground Truth

- [ ] Build a golden dataset
- [ ] Define expected answers
- [ ] Create ground-truth examples
- [ ] Understand test coverage

### Day 47 — Evaluation Methods

- [ ] Implement code-based evaluation
- [ ] Understand LLM-as-a-judge
- [ ] Compare automated scoring with manual scoring

### Day 48 — Measuring Retrieval

- [ ] Understand Recall@K
- [ ] Understand precision
- [ ] Measure Recall@5
- [ ] Compare embedding models
- [ ] Compare retrieval techniques

### Day 49 — Evaluating RAG Answers

- [ ] Understand faithfulness
- [ ] Understand answer relevance
- [ ] Understand retrieval relevance
- [ ] Understand citation accuracy
- [ ] Learn RAGAS

### Day 50 — Advanced RAG Evaluation

- [ ] Learn DeepEval
- [ ] Evaluate retrieval separately
- [ ] Evaluate generation separately
- [ ] Compare hybrid search and reranking

### Day 51 — Automatic Regression Tests

- [ ] Automate RAG evaluation
- [ ] Establish quality baselines
- [ ] Integrate tests into CI
- [ ] Test prompt regressions
- [ ] Test model regressions
- [ ] Block quality regressions automatically

## Part 4 — Securing a RAG Application

### Day 52 — RAG Threats

- [ ] Study OWASP Top 10 for LLM Applications
- [ ] Understand untrusted content
- [ ] Understand malicious model outputs
- [ ] Identify RAG security risks

### Day 53 — Prompt Injection and Poisoned Documents

- [ ] Understand direct prompt injection
- [ ] Understand indirect prompt injection
- [ ] Understand poisoned documents
- [ ] Understand data leakage
- [ ] Implement code-level defence

### Day 54 — Document Permissions

- [ ] Implement document-level permissions
- [ ] Understand access control
- [ ] Understand multi-tenancy
- [ ] Implement retrieval filters
- [ ] Test data isolation between users

### Day 55 — Personal Data and Secrets

- [ ] Implement PII detection
- [ ] Implement PII masking
- [ ] Understand secret management
- [ ] Understand data deletion
- [ ] Study India's DPDP basics
- [ ] Understand provider data policies

### Day 56 — Red-Teaming RAG

- [ ] Test malicious documents
- [ ] Test prompt injection
- [ ] Test permission bypasses
- [ ] Test data extraction
- [ ] Test citation leakage
- [ ] Write at least 15 security attacks
- [ ] Measure attack success rate
- [ ] Fix identified vulnerabilities

**Module Deliverable:** Production-style RAG application with hybrid search, reranking, citations, evaluation and security controls.

---

# Module 5 — AI Agents

**Duration:** Days 57–83

**Goal:** Build intelligent agents using LangGraph, tools, MCP, memory, context engineering and multi-agent systems.

## Part 1 — Build an Agent

### Day 57 — What Is an Agent?

- [ ] Understand agent architecture
- [ ] Understand the agent loop
- [ ] Understand model and instructions
- [ ] Understand tools
- [ ] Understand memory
- [ ] Understand stopping conditions

### Day 58 — The Agent Loop

- [ ] Understand ReAct
- [ ] Understand reasoning and acting
- [ ] Implement tool execution
- [ ] Understand planning
- [ ] Implement maximum-step limits
- [ ] Implement termination conditions

### Day 59 — LangGraph Fundamentals

- [ ] Understand graphs
- [ ] Understand state
- [ ] Understand nodes
- [ ] Understand edges
- [ ] Build a basic LangGraph agent

### Day 60 — LangGraph Advanced

- [ ] Implement conditional routing
- [ ] Implement loops
- [ ] Debug agent state
- [ ] Understand graph execution

### Day 61 — Tools for Agents

- [ ] Understand tool selection
- [ ] Use RAG as an agent tool
- [ ] Implement read-only tools
- [ ] Implement write tools safely
- [ ] Handle tool errors

### Day 62 — Planning and Reflection

- [ ] Understand agent planning
- [ ] Implement replanning
- [ ] Understand self-evaluation
- [ ] Implement reflection
- [ ] Verify task completion

### Day 63 — Saving Progress and Asking for Approval

- [ ] Understand checkpointing
- [ ] Implement persistence
- [ ] Resume interrupted tasks
- [ ] Implement human-in-the-loop
- [ ] Understand idempotency

## Part 2 — Advanced Agents

### Day 64 — MCP Fundamentals

- [ ] Understand Model Context Protocol
- [ ] Understand MCP hosts
- [ ] Understand MCP clients
- [ ] Understand MCP servers
- [ ] Understand tools, resources and prompts

### Day 65 — Building MCP Servers

- [ ] Set up an MCP development environment
- [ ] Create an MCP server
- [ ] Expose tools
- [ ] Expose resources
- [ ] Expose prompts

### Day 66 — MCP Advanced

- [ ] Implement authentication
- [ ] Understand remote MCP servers
- [ ] Learn MCP Inspector
- [ ] Test MCP integrations

### Day 67 — Memory Fundamentals

- [ ] Understand short-term memory
- [ ] Understand long-term memory
- [ ] Understand episodic memory
- [ ] Understand semantic retrieval
- [ ] Design a memory architecture

### Day 68 — Memory Management

- [ ] Implement user preferences
- [ ] Implement memory updates
- [ ] Implement memory deletion
- [ ] Test memory accuracy

### Day 69 — Context Engineering Basics

- [ ] Understand context windows
- [ ] Understand context budgets
- [ ] Understand conversation history
- [ ] Understand retrieved information
- [ ] Understand memory and tool results
- [ ] Design context organisation

### Day 70 — Context Compaction

- [ ] Understand rolling summaries
- [ ] Implement conversation summarisation
- [ ] Understand context compression
- [ ] Understand prompt caching

### Day 71 — Offloading and Tool Context

- [ ] Understand scratchpads
- [ ] Understand external storage
- [ ] Implement tool-result filtering
- [ ] Manage large tool outputs
- [ ] Optimise context usage

### Day 72 — Harness Engineering

- [ ] Understand agent harnesses
- [ ] Design agent instructions
- [ ] Design reliable tools
- [ ] Implement self-checking
- [ ] Understand verification
- [ ] Optimise harnesses for models

### Day 73 — Multi-Agent Patterns

- [ ] Understand supervisor agents
- [ ] Understand specialist agents
- [ ] Understand sequential handoffs
- [ ] Understand parallel agents
- [ ] Understand teams of teams

### Day 74 — Building Multi-Agent Systems

- [ ] Build a LangGraph supervisor
- [ ] Implement specialist routing
- [ ] Implement agent communication
- [ ] Aggregate agent results

### Day 75 — Advanced Multi-Agent Systems

- [ ] Understand Agent-to-Agent (A2A)
- [ ] Implement agent handoffs
- [ ] Track multi-agent costs
- [ ] Evaluate parallel and sequential workflows

### Day 76 — Reliability and User Experience

- [ ] Implement error recovery
- [ ] Set execution budgets
- [ ] Report agent progress
- [ ] Implement pause and resume
- [ ] Implement cancellation
- [ ] Implement human handoffs

## Part 3 — Evaluating Agents

### Day 77 — Why Agent Evals Are Different

- [ ] Understand agent traces
- [ ] Categorise agent failures
- [ ] Evaluate tool decisions
- [ ] Measure task success
- [ ] Measure agent efficiency and safety

### Day 78 — Evaluating Tool Use and Task Success

- [ ] Build agent test sets
- [ ] Evaluate tool selection accuracy
- [ ] Validate tool inputs
- [ ] Measure task completion
- [ ] Evaluate execution paths

### Day 79 — Testing Recovery, Memory and Efficiency

- [ ] Simulate tool failures
- [ ] Test recovery
- [ ] Evaluate memory accuracy
- [ ] Measure tool-call counts
- [ ] Measure tokens
- [ ] Measure latency and cost

## Part 4 — Securing Agents

### Day 80 — Agent Threats and Least Privilege

- [ ] Understand agent security risks
- [ ] Implement permission boundaries
- [ ] Apply least privilege
- [ ] Handle malicious instructions
- [ ] Implement cost limits

### Day 81 — Approval Gates and Sandboxing

- [ ] Implement human approval
- [ ] Understand sandboxing
- [ ] Learn E2B
- [ ] Learn Modal
- [ ] Understand container isolation
- [ ] Restrict execution resources

### Day 82 — Securing MCP and Tools

- [ ] Understand untrusted MCP servers
- [ ] Understand tool poisoning
- [ ] Implement tool permissions
- [ ] Implement authentication
- [ ] Handle server changes safely

### Day 83 — Red-Teaming Your Agent

- [ ] Test malicious instructions
- [ ] Test memory poisoning
- [ ] Test unauthorised tool calls
- [ ] Test data leakage
- [ ] Measure attack success
- [ ] Document and fix vulnerabilities

**Module Deliverable:** Multi-tool LangGraph agent with persistent memory, MCP integration, evaluations and security controls.

---

# Module 6 — Shipping to Production

**Duration:** Days 84–100

**Goal:** Deploy, monitor, secure and scale production AI applications.

### Day 84 — Designing an AI System

- [ ] Gather system requirements
- [ ] Estimate traffic
- [ ] Estimate token usage
- [ ] Calculate monthly costs
- [ ] Design architecture
- [ ] Understand quality, speed and cost trade-offs
- [ ] Draw a system architecture diagram

### Day 85 — From Prototype to Service

- [ ] Build backend APIs
- [ ] Implement streaming endpoints
- [ ] Implement authentication
- [ ] Implement user isolation
- [ ] Implement persistent storage
- [ ] Understand background jobs

### Day 86 — A Real Frontend

- [ ] Build a chat interface
- [ ] Implement streaming
- [ ] Display citations
- [ ] Display agent progress
- [ ] Build approval interfaces
- [ ] Implement user feedback collection

### Day 87 — Packaging and Deployment

- [ ] Understand Docker
- [ ] Dockerise your application
- [ ] Configure application environments
- [ ] Containerise supporting services

### Day 88 — Production Deployment

- [ ] Deploy your application
- [ ] Configure database services
- [ ] Configure vector database
- [ ] Configure secrets
- [ ] Implement health checks
- [ ] Verify production deployment

### Day 89 — Automatic Checks on Every Change

- [ ] Understand CI/CD
- [ ] Learn GitHub Actions
- [ ] Run regression suites automatically
- [ ] Test RAG applications
- [ ] Test agents
- [ ] Implement automated quality gates

### Day 90 — Releasing Safely

- [ ] Understand versioning
- [ ] Understand canary deployments
- [ ] Understand shadow testing
- [ ] Implement A/B testing
- [ ] Implement feature flags
- [ ] Understand rollback procedures

### Day 91 — Production Monitoring

- [ ] Understand distributed tracing
- [ ] Implement logging
- [ ] Track requests
- [ ] Track errors
- [ ] Monitor latency
- [ ] Track tokens and costs

### Day 92 — Advanced Monitoring

- [ ] Monitor AI response quality
- [ ] Configure alerts
- [ ] Monitor retrieval quality
- [ ] Monitor agent execution
- [ ] Build a monitoring dashboard

### Day 93 — Cost, Speed and Scale

- [ ] Understand exact caching
- [ ] Understand semantic caching
- [ ] Understand prompt caching
- [ ] Implement model routing
- [ ] Compare cheaper models
- [ ] Optimise application performance

### Day 94 — Model Gateways and Managed Platforms

- [ ] Understand model gateways
- [ ] Implement provider fallbacks
- [ ] Understand managed AI platforms
- [ ] Compare cloud AI providers
- [ ] Test provider switching

### Day 95 — Serving Open Models Yourself

- [ ] Understand vLLM
- [ ] Understand GPU hosting
- [ ] Understand quantisation
- [ ] Understand GPU memory
- [ ] Deploy an open-weight model
- [ ] Optimise inference performance

### Day 96 — Should You Fine-Tune?

- [ ] Understand fine-tuning
- [ ] Compare fine-tuning vs prompting vs RAG
- [ ] Prepare a training dataset
- [ ] Prepare a held-out evaluation dataset
- [ ] Understand training data quality
- [ ] Build a dataset with 200 training and 50 evaluation examples

### Day 97 — Fine-Tuning with LoRA

- [ ] Understand LoRA
- [ ] Understand QLoRA
- [ ] Learn Hugging Face PEFT
- [ ] Learn Unsloth
- [ ] Understand learning rates
- [ ] Understand training epochs
- [ ] Understand overfitting
- [ ] Fine-tune a small model

### Day 98 — Evaluating, Serving and Distilling Models

- [ ] Evaluate the fine-tuned model
- [ ] Compare with the original model
- [ ] Understand DPO
- [ ] Understand model distillation
- [ ] Serve the fine-tuned model
- [ ] Compare cost and quality
- [ ] Run regression tests

### Day 99 — When Things Break

- [ ] Understand provider outages
- [ ] Handle cost spikes
- [ ] Handle degraded quality
- [ ] Write incident-response runbooks
- [ ] Understand blameless postmortems
- [ ] Simulate a production incident

### Day 100 — Whole-App Security Review

- [ ] Perform threat modelling
- [ ] Review authentication
- [ ] Audit secret management
- [ ] Review personal data handling
- [ ] Review frontend security
- [ ] Review API security
- [ ] Review OWASP risks
- [ ] Conduct final red-team testing
- [ ] Document the security review
- [ ] Publish the final project

**Module Deliverable:** Fully deployed, monitored, evaluated, optimised and secured AI application.

---

# Portfolio Projects

> [!important] Portfolio strategy
> Build 2–3 excellent projects rather than 10 basic tutorial projects.

- [ ] 01 — Invoice and Receipt Extractor
  - [ ] OCR and document processing
  - [ ] Vision models
  - [ ] Structured outputs
  - [ ] Evaluation and deployment

- [ ] 02 — Data Question Answerer
  - [ ] Text-to-SQL
  - [ ] Database integration
  - [ ] Query validation
  - [ ] Safe read-only execution

- [ ] 03 — Research Agent with Cited Reports
  - [ ] RAG
  - [ ] Multi-agent workflows
  - [ ] Citation verification
  - [ ] Research report generation

- [ ] 04 — Codebase Assistant
  - [ ] Code retrieval
  - [ ] Coding agents
  - [ ] Repository understanding
  - [ ] Sandboxing

- [ ] 05 — Voice Booking Agent
  - [ ] Speech-to-text
  - [ ] Text-to-speech
  - [ ] Tool calling
  - [ ] Booking workflow

- [ ] 06 — Contract and Policy Comparer
  - [ ] Document parsing
  - [ ] RAG
  - [ ] Comparison and citations

- [ ] 07 — Visual Product Search
  - [ ] Multimodal embeddings
  - [ ] Image retrieval
  - [ ] Similarity search

- [ ] 08 — Browser Task Agent
  - [ ] Browser automation
  - [ ] Tool execution
  - [ ] Agent security

- [ ] 09 — Fine-Tuned Small Model
  - [ ] Dataset preparation
  - [ ] LoRA fine-tuning
  - [ ] Model evaluation
  - [ ] Model serving

- [ ] 10 — Published MCP Server
  - [ ] MCP integration
  - [ ] Tools and resources
  - [ ] Authentication
  - [ ] Documentation

- [ ] 11 — Personal Knowledge Agent
  - [ ] RAG
  - [ ] Long-term memory
  - [ ] Context engineering
  - [ ] Personal knowledge retrieval

- [ ] 12 — Cost-Cutting Model Gateway
  - [ ] Model routing
  - [ ] Caching
  - [ ] Provider fallback
  - [ ] Cost and latency monitoring

---

# Portfolio Quality Checklist

Apply these standards to each major project.

- [ ] Solve a real problem
- [ ] Have real or realistic users
- [ ] Establish a baseline before optimisation
- [ ] Create a test dataset with at least 30 cases
- [ ] Measure before-and-after performance
- [ ] Conduct at least 10 security tests
- [ ] Deploy the application
- [ ] Measure cost per request
- [ ] Measure response time
- [ ] Write a professional README
- [ ] Include architecture diagrams
- [ ] Document trade-offs and failures
- [ ] Record a 2–3 minute demonstration video

---

# Interview Preparation — 100 Questions

- [ ] Questions 01–12: LLM Fundamentals
- [ ] Questions 13–22: Building with LLM APIs
- [ ] Questions 23–30: Prompt Engineering
- [ ] Questions 31–50: RAG
- [ ] Questions 51–75: AI Agents
- [ ] Questions 76–100: Production Engineering

## Interview Answer Preparation

For each question, prepare:

- [ ] Conceptual explanation
- [ ] Practical example
- [ ] Real-world scenario
- [ ] Common failure cases
- [ ] Trade-offs and engineering decisions

## Important Interview Topics

- [ ] Why do LLMs hallucinate?
- [ ] How do you select an LLM?
- [ ] How does tool calling work?
- [ ] Why use structured outputs?
- [ ] Chains vs agents
- [ ] How do you evaluate RAG?
- [ ] What is hybrid search?
- [ ] When should you use Graph RAG?
- [ ] How does LangGraph work?
- [ ] What is MCP?
- [ ] How do you manage agent memory?
- [ ] What is context engineering?
- [ ] How do you evaluate multi-agent systems?
- [ ] How do you prevent prompt injection?
- [ ] How do you deploy and monitor AI applications?

---

# Final Job-Readiness Checklist

## Technical Skills

- [ ] Strong Python fundamentals
- [ ] LLM API development
- [ ] LangChain
- [ ] LangGraph
- [ ] Prompt engineering
- [ ] RAG and vector databases
- [ ] Hybrid search and reranking
- [ ] RAG evaluation
- [ ] MCP
- [ ] AI agent development
- [ ] Context engineering
- [ ] Multi-agent systems
- [ ] Docker and deployment
- [ ] CI/CD
- [ ] Monitoring and observability
- [ ] AI application security
- [ ] Model evaluation and fine-tuning

## Portfolio and Professional Skills

- [ ] At least 2 polished projects
- [ ] Live deployed applications
- [ ] Professional GitHub repositories
- [ ] Clear architecture documentation
- [ ] Evaluation reports
- [ ] Security reports
- [ ] Cost and latency measurements
- [ ] Project demonstration videos
- [ ] 100 interview questions prepared
- [ ] Resume updated
- [ ] LinkedIn updated
- [ ] Start applying for AI Engineer roles

---

# Notes and Resources

## Official Roadmap

- [100 Days of AI Engineering](https://ai-engineer-roadmap-2026.vercel.app/100-days/)
- [RAG Module](https://ai-engineer-roadmap-2026.vercel.app/100-days/rag/)
- [Agents Module](https://ai-engineer-roadmap-2026.vercel.app/100-days/agents/)
- [Shipping to Production](https://ai-engineer-roadmap-2026.vercel.app/100-days/shipping-to-production/)
- [Portfolio Projects](https://ai-engineer-roadmap-2026.vercel.app/100-days/projects/)
- [Interview Preparation](https://ai-engineer-roadmap-2026.vercel.app/100-days/interview-prep/)
