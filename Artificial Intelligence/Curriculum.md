## **_PHASE 0 - FOUNDATIONS (Math + Engineering Base)_**

- **COURSERA**:
  - [ ] Mathematics for Machine Learning:
    - [ ] [linear-algebra-machine-learning](https://www.coursera.org/learn/linear-algebra-machine-learning)
    - [ ] [multivariate-calculus](https://www.coursera.org/learn/multivariate-calculus-machine-learning)
    - [ ] [probability-and-statistics](https://www.coursera.org/learn/machine-learning-probability-and-statistics)
  - [ ] 3Blue1Brown Playlists:
    - [ ] [Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
    - [ ] [Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr)
  - [ ] Databases and SQL for Data Science (IBM)
  - [ ] Docker/Kubernetes/CI-CD fundamentals (any one Coursera course titled "Docker" or "DevOps" + GitHub Actions docs)
- **FREE RESOURCES**:
  - [ ] [Anthropic Academy – Claude 101 & AI Fluency](https://anthropic.skilljar.com/)
  - [ ] [OpenAI Academy – AI Foundations → Applied AI Foundations → Agents and Workflows](https://academy.openai.com/)
  - [ ] [Hugging Face LLM Course (Part 1)](https://huggingface.co/learn/llm-course)
  - [ ] Git/Linux: [Pro Git book](https://git-scm.com/book), [Missing Semester (MIT)](https://missing.csail.mit.edu/)
- **BOOKS**
  - [ ] [[Mathematics For Machine Learning]]
  - [ ] **Designing Data-Intensive Applications** — Martin Kleppmann (read Ch. 1–9 over the whole roadmap)
- **ASSIGNMENTS:**
  - [ ] **Linear Algebra**: Matrix Operations, Eigenvalue Operations, SVD
  - [ ] **Calculus**: Derive gradients for simple multivariable functions; implement finite-difference gradient checks.
  - [ ] **Probability**: Compute PMFs/CDFs manually; implement sampling in Python and compare empirical vs theoretical.
  - [ ] **Engineering**: Ship a small FastAPI service with tests, Dockerfile, structured logging and a GitHub Actions CI pipeline.
- **MANDATORY OUTPUTS**:
  - [ ] GitHub Repository
  - [ ] Mathematics Notebook
  - [ ] Containerised, CI-tested API service
- **POST-PHASE READINGS:**
  - [ ] [Fundamentals: Theory to Practice](https://arxiv.org/pdf/2410.19849)

## **_PHASE 1 - Data, Statistics & Experimentation_**
- **COURSERA**:
  - [ ] Introduction to Data Science:
        [**https://www.coursera.org/learn/python-data-analysis**](https://www.coursera.org/learn/python-data-analysis)
  - [ ] Applied Plotting, Charting:
        [**https://www.coursera.org/specializations/data-science-python**](https://www.coursera.org/specializations/data-science-python)
  - [ ] Statistics with Python:
        [**statistics-with-python**](https://www.coursera.org/specializations/statistics-with-python)
- **ADDED TOPICS**: A/B testing, bootstrap, multiple-testing correction, causal inference basics, data contracts, data quality/lineage
- **ASSIGNMENTS**:
  - [ ] EDA + data-quality report on a messy real dataset
  - [ ] Design and analyse an A/B test (power analysis, CI, bootstrap)
  - [ ] Build an ingest → validate → store pipeline with schema checks (Pydantic / Great Expectations)
- **MANDATORY OUTPUTS**:
  - [ ] EDA + experiment report in GitHub

## **_PHASE 2 - Applied Machine Learning_**
- **COURSERA**:
  - [ ] Machine Learning Specialization (Andrew Ng) – Coursera
        [Machine Learning Specialisation](https://www.coursera.org/specializations/machine-learning)
  - [ ] Applied Machine Learning in Python – Coursera
        [Applied Machine Learning](https://www.coursera.org/learn/applied-machine-learning-in-python)
  - [ ] **🔺Machine Learning - Stanford (CS229)** – lectures + notes only, skip heavy proofs
        [Stanford Course Playlist](https://www.youtube.com/playlist?list=PLoROMvodv4rMiGQp3WXShtMGgzqpfVfbU)
        [Stanford Notes Pdf](http://cs229.stanford.edu/main_notes.pdf)
- **BOOKS**:
  - [ ] **Designing Machine Learning Systems** — Chip Huyen
  - [ ] **Building Machine Learning Powered Applications** — Emmanuel Ameisen (moved from old Phase 5)
  - [ ] _Reference only (don't read cover to cover)_: Elements of Statistical Learning, Understanding Machine Learning, PRML
- **ASSIGNMENTS**:
  - [ ] **Algorithm Implementation**:
    - [ ] Linear Regression
    - [ ] Logistic Regression
    - [ ] Decision Tree
    - [ ] Gradient Boosting (use XGBoost/LightGBM in practice)
  - [ ] **Evaluation Pipeline**:
    - [ ] Cross-Validation framework with leakage checks
    - [ ] ROC/PR curves + calibration curves
    - [ ] Confidence Intervals on Metrics
  - [ ] **Statistical Tests**:
    - [ ] Paired Significance Testing (t-Test)
    - [ ] Paired Significance Testing (Bootstrap)
  - [ ] **ML in Production (new)**: training/serving skew, drift detection (Evidently), batch vs online inference
- **MANDATORY OUTPUTS**:
  - [ ] GitHub Repository - Implementations
  - [ ] Benchmark Reports with Statistical Comparisons
  - [ ] Case Study: end-to-end tabular ML system with reproducible pipeline, drift monitoring, rollback plan

## **_PHASE 3 - Deep Learning & Transformers (for LLM engineers)_**
- **COURSERA**:
  - [ ] Deep Learning Specialization
        [Deep Learning Specialisation](https://www.coursera.org/specializations/deep-learning)
  - [ ] Natural Language Processing Specialization (DeepLearning.AI)
        [NLP Specialization](https://www.coursera.org/specializations/natural-language-processing)
  - [ ] MIT Introduction to Deep Learning
        [Introduction To DeepLearning](https://introtodeeplearning.com/2025/index.html)
- **FREE RESOURCES**:
  - [ ] [Karpathy – Neural Networks: Zero to Hero (build GPT from scratch)](https://karpathy.ai/zero-to-hero.html)
  - [ ] [Stanford CS224N – NLP with Deep Learning](https://web.stanford.edu/class/cs224n/)
  - [ ] [Stanford CS336 – Language Modeling from Scratch (selected lectures: tokenization, attention, scaling, inference, alignment)](https://stanford-cs336.github.io/spring2025/)
  - [ ] [3Blue1Brown – Neural Networks / Transformers chapters](https://www.3blue1brown.com/topics/neural-networks)
  - [ ] [Hugging Face LLM Course (full)](https://huggingface.co/learn/llm-course)
- **BOOKS:**
  - [ ] [Deep Learning - GoodFellow](https://www.deeplearningbook.org/) (reference)
  - [ ] [Mathematical Introduction to Deep Learning](https://arxiv.org/pdf/2310.20360) (reference)
  - [ ] **AI Engineering** — Chip Huyen (O'Reilly) ← core book for the rest of this roadmap
- **ASSIGNMENTS:**
  - [ ] **Backpropagation Mastery**: Derive Backpropagation for **MLP** (CNN derivation optional)
  - [ ] **Architectures Implementation**: Transformer (nanoGPT-style) from scratch; CNN/RNN only as light exercises
  - [ ] **Optimisation Variants** Case Study (SGD vs Adam vs AdamW; LR schedules)
  - [ ] **Tokenization**: train a BPE tokenizer; study how it affects cost and context
  - [ ] **Inference mechanics**: implement KV cache; measure memory vs sequence length
- **MANDATORY OUTPUTS**:
  - [ ] Working mini-GPT repo + write-up
- **POST-PHASE READINGS**:
  - [ ] [Attention is All You Need](https://arxiv.org/pdf/1706.03762)
  - [ ] [FlashAttention](https://arxiv.org/abs/2205.14135)
  - [ ] [Adam Convergence](https://arxiv.org/pdf/1904.09237)
  - [ ] [The Gradient](https://thegradient.pub/)
  - [ ] [Lilian Weng's blog](https://lilianweng.github.io/)

## **_PHASE 4 - LLM Engineering_**
- **COURSERA**:
  - [ ] Generative AI with Large Language Models (DeepLearning.AI + AWS)
        [generative-ai-with-llms](https://www.coursera.org/learn/generative-ai-with-llms)
- **FREE RESOURCES**:
  - [ ] [Anthropic Academy – Building with the Claude API](https://anthropic.skilljar.com/) (streaming, tool use, vision, prompt caching)
  - [ ] [Anthropic Academy – Tool use with the Messages API](https://academy.claude.com/collections/build-with-claude)
  - [ ] [OpenAI Academy – API pathway: Scope AI Solutions → Evaluate AI Applications → Optimize AI Application Performance](https://academy.openai.com/)
  - [ ] [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) (pick: Fine-tuning, Quantization, Pretraining LLMs, Structured Outputs)
  - [ ] [Anthropic prompt engineering docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview)
- **TOPICS**: structured outputs/JSON schema, function calling, prompt caching, model routing & fallbacks, LoRA/QLoRA/PEFT, quantization, distillation, vLLM serving, open-weight vs frontier model trade-offs, multimodal (documents, vision, voice)
- **ASSIGNMENTS**:
  - [ ] Domain-specific LLM app with schema-validated outputs, caching, model router, prompt versioning
  - [ ] Fine-tune a small open model with QLoRA; serve with vLLM; compare quality/latency/cost vs an API model
  - [ ] Document-extraction pipeline (PDF/image → validated JSON)
- **MANDATORY OUTPUTS**:
  - [ ] Fine-tune vs API comparison report (quality, latency, throughput, memory, $ per 1k requests)
- **PAPERS**:
  - [ ] [LoRA](https://arxiv.org/abs/2106.09685)
  - [ ] [QLoRA](https://arxiv.org/abs/2305.14314)
  - [ ] [InstructGPT / RLHF](https://arxiv.org/abs/2203.02155)
  - [ ] [DPO](https://arxiv.org/abs/2305.18290)
  - [ ] [Constitutional AI](https://arxiv.org/abs/2212.08073)
  - [ ] [vLLM / PagedAttention](https://arxiv.org/abs/2309.06180)

## **_PHASE 5 - Context Engineering_**
- **FREE RESOURCES**:
  - [ ] [Anthropic – Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
  - [ ] [OpenAI Agents guide (context management section)](https://developers.openai.com/api/docs/guides/agents)
  - [ ] [Anthropic Academy – prompt engineering, context & evals material](https://academy.claude.com/collections/build-with-claude)
- **TOPICS**: token budgeting, context selection/dedup/recency/authority, short-term vs long-term memory, summarization & compaction, prompt caching, tool-result truncation, multi-agent context isolation, failure modes (lost-in-the-middle, context poisoning, stale/contradictory context)
- **ASSIGNMENTS**:
  - [ ] Build a long-running assistant that persists task state across sessions, retrieves only relevant evidence, compacts history, and cites every factual claim
  - [ ] Ablation study: measure answer quality vs context size, ordering, and compaction strategy
- **MANDATORY OUTPUTS**:
  - [ ] Context-engineering ablation report
- **PAPERS**:
  - [ ] [Lost in the Middle](https://arxiv.org/abs/2307.03172)

## **_PHASE 6 - Tools, MCP & Agent Skills_**
- **FREE RESOURCES** (do in this order):
  - [ ] [Anthropic Academy – Introduction to Model Context Protocol](https://anthropic.skilljar.com/)
  - [ ] [Anthropic Academy – Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/)
  - [ ] [Anthropic Academy – Introduction to Agent Skills](https://anthropic.skilljar.com/introduction-to-agent-skills)
  - [ ] [Anthropic Academy – Claude Code 101 → Claude Code in Action → Subagents](https://anthropic.skilljar.com/)
  - [ ] [MCP official docs & spec](https://modelcontextprotocol.io)
  - [ ] [MCP Agent Skills extension](https://modelcontextprotocol.io/extensions/skills/overview)
  - [ ] [Hugging Face MCP Course](https://huggingface.co/learn/mcp-course)
  - [ ] [Anthropic – Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)
  - [ ] [A2A protocol](https://a2a-protocol.org)
  - [ ] [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- **COURSERA** (optional, lower signal than the above; Coursera lists many third-party titles):
  - [ ] Hands-on Agentic AI: Building Intelligent Agents (MCP, A2A/ACP, LangGraph)
        [Specialization](https://www.coursera.org/specializations/hands-on-agentic-ai-building-intelligent-agents)
- **TOPICS**: typed tool design, idempotency, retries/timeouts, error contracts, MCP tools/resources/prompts, transports, OAuth & scoped tokens, least privilege, approval gates, sandboxing, audit logs, prompt-injection-resistant tool design
- **ASSIGNMENTS**:
  - [ ] Build an MCP server over a realistic system (tickets DB / CRM / internal API)
  - [ ] Add OAuth, read-only defaults, rate limits, audit logging
  - [ ] Write 2–3 Agent Skills for a recurring workflow
  - [ ] Red-team your own server with prompt-injection attempts
- **MANDATORY OUTPUTS**:
  - [ ] Public, documented MCP server repo + threat model

## **_PHASE 7 - Agentic AI Engineering_**:
- **COURSERA**:
  - [ ] IBM RAG and Agentic AI Professional Certificate
        [Certificate](https://www.coursera.org/professional-certificates/ibm-rag-and-agentic-ai)
- **FREE RESOURCES**:
  - [ ] [Anthropic – Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (READ FIRST)
  - [ ] [DeepLearning.AI – Agentic AI (Andrew Ng)](https://www.deeplearning.ai/)
  - [ ] [Hugging Face Agents Course](https://huggingface.co/learn/agents-course)
  - [ ] [OpenAI Academy – Design and Build Agentic Systems](https://academy.openai.com/)
  - [ ] [OpenAI – Agents guide](https://developers.openai.com/api/docs/guides/agents)
  - [ ] [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview)
  - [ ] [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/)
  - [ ] [LangChain Academy – LangGraph](https://academy.langchain.com/)
  - [ ] [Google ADK docs](https://google.github.io/adk-docs/)
- **RULE**: build one agent loop with raw API calls BEFORE touching any framework.
- **TOPICS**: agent anatomy (goal/state/tools/memory/verifier/termination), workflow vs agent, graphs & checkpoints, planning/reflection/replanning, supervisor-worker, handoffs, human-in-the-loop, idempotent & reversible actions, recovery from partial failure, cost-per-successful-task
- **ASSIGNMENTS**:
  - [ ] Raw-API agent loop (no framework)
  - [ ] Same agent in LangGraph and one vendor SDK; compare reliability, debuggability, cost
  - [ ] Multi-step business agent (support resolution / research-to-action / ops automation) with checkpoints, approvals, guardrails, full tracing
- **MANDATORY OUTPUTS**:
  - [ ] Agent repo with trajectory traces + failure analysis
- **PAPERS**:
  - [ ] [ReAct](https://arxiv.org/abs/2210.03629)
  - [ ] [Reflexion](https://arxiv.org/abs/2303.11366)
  - [ ] [Toolformer](https://arxiv.org/abs/2302.04761)

## **_PHASE 8 - Retrieval, RAG & Agentic RAG_**
- **COURSERA**:
  - [ ] Embeddings Creation, Vector Search and RAG with BigQuery
  - [ ] Retrieval Augmented Generation
        [Retrieval Augmented Generation](https://www.coursera.org/learn/retrieval-augmented-generation-rag)
  - [ ] RAG with Embeddings and Vector Database
        [Embeddings and Vector Database](https://www.coursera.org/learn/learn-embeddings-and-vector-databases)
  - [ ] Advanced RAG with Databases and Retrievers
        [Databases and Retrievers](https://www.coursera.org/learn/advanced-rag-with-vector-databases-and-retrievers)
- **FREE RESOURCES**:
  - [ ] [OpenAI Academy – Build with Retrieval-Augmented Generation](https://academy.openai.com/)
  - [ ] [DeepLearning.AI Short Courses – Advanced Retrieval, Knowledge Graphs for RAG, Agentic RAG](https://www.deeplearning.ai/short-courses/)
  - [ ] [RAGAS docs (evaluation)](https://docs.ragas.io)
  - [ ] [Eugene Yan – applied LLM/RAG writing](https://eugeneyan.com)
- **TOPICS**: parsing/OCR/chunking/metadata, hybrid (BM25 + dense) search, reranking, query rewriting/HyDE, parent-child & graph retrieval, retrieval-as-a-tool, row-level permissions & tenant isolation, freshness & deletion, citations, abstention, nDCG/MRR/recall@k, faithfulness
- **ASSIGNMENTS**:
  - [ ] Embeddings & ANN (FAISS/HNSW; measure recall vs latency)
  - [ ] RAG Pipeline → hybrid + reranker → agentic loop (iterative search, source selection)
  - [ ] Permission-aware enterprise RAG with citations, freshness controls, automated retrieval + answer evals
- **MANDATORY OUTPUTS**:
  - [ ] RAG system with eval dashboard (retrieval metrics + groundedness)
- **PAPERS** (replaces blog-style sources):
  - [ ] [RAG (Lewis et al.)](https://arxiv.org/abs/2005.11401)
  - [ ] [Self-RAG](https://arxiv.org/abs/2310.11511)

## **_PHASE 9 - Evaluation, Safety & Governance_**
- **FREE RESOURCES**:
  - [ ] [Hamel Husain – Your AI product needs evals](https://hamel.dev/blog/posts/evals/)
  - [ ] [OpenAI – Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
  - [ ] [Anthropic Academy – evals course (model selection by accuracy then cost)](https://academy.claude.com/all?type=course)
  - [ ] [OWASP Top 10 for LLM Apps](https://genai.owasp.org/llm-top-10/)
  - [ ] [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- **COURSERA**:
  - [ ] Generative AI: Impact, Considerations, and Ethical Issues (IBM) – search title
- **TOPICS**: golden sets, adversarial/regression sets, deterministic asserts, LLM-as-judge (and its biases), pairwise comparison, human review sampling, trajectory scoring, tool-call accuracy, canary/shadow/A-B, guardrails, red-teaming, PII, model cards, EU AI Act basics
- **ASSIGNMENTS**:
  - [ ] Evaluation harness: versioned datasets, CI gate, regression detection, judge-vs-human agreement check
  - [ ] Red-team report on your agent + fixes
- **MANDATORY OUTPUTS**:
  - [ ] Eval platform repo wired into CI
- **PAPERS**:
  - [ ] [LLM-as-a-Judge / MT-Bench](https://arxiv.org/abs/2306.05685)

## **_PHASE 10 - Production AI: MLOps, LLMOps & AIOps_**
- **COURSERA**:
  - [ ] MLOps Specialization (Duke) – [MLOps Duke](https://www.coursera.org/specializations/mlops-machine-learning-duke)
  - [ ] MLOps on Google Cloud (optional if you pick GCP) – search title
- **FREE RESOURCES**:
  - [ ] [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
  - [ ] [Langfuse docs – tracing, evals, prompt mgmt](https://langfuse.com/docs)
  - [ ] [MLflow docs](https://mlflow.org/docs/latest/index.html)
  - [ ] [vLLM docs](https://docs.vllm.ai)
  - [ ] [OpenAI cookbook – optimizing agents for cost and quality](https://developers.openai.com/cookbook/examples/agent_optimization/optimizing_agents_for_cost_and_quality)
  - [ ] [Google SRE Book (free)](https://sre.google/sre-book/table-of-contents/)
  - [ ] [Anthropic Academy – Claude with Amazon Bedrock / Claude on Google Cloud](https://anthropic.skilljar.com/)
- **TOPICS**: tracing, token/latency/error metrics, SLOs & error budgets, circuit breakers, fallback models, semantic caching, gateway controls, cost per successful task, blue/green & canary, model registry, drift & retraining policy, AIOps (anomaly detection, log correlation, incident summarisation, runbook automation), incident postmortems
- **ASSIGNMENTS**:
  - [ ] Deploy your agent/RAG on cloud (Cloud Run / ECS / Lambda) with autoscaling
  - [ ] OpenTelemetry traces + dashboards + alerts
  - [ ] Cost controls and budget alerts
  - [ ] Simulate an incident; write runbook and post-incident review
  - [ ] Build a small AIOps tool (log anomaly detection → LLM incident summary)
- **MANDATORY OUTPUTS**:
  - [ ] One AI product operated end to end (dashboards, alerts, runbook, eval gates)

## **_PHASE 11 - CLOUD EXAMS & CREDENTIALS_**
_All prices are USD list prices before tax, as of Dec 2026. Verify on the official page when booking._
- **TIER 1 – Highest hiring signal (take these):**
  - [ ] **AWS Certified Machine Learning Engineer – Associate (MLA-C02)** — ~$150 at GA (beta was $75); GA Jan 14 2027; MLA-C01 retired in English Sep 28 2026. Covers GenAI, RAG, agents, deployment, monitoring.
        [AWS page](https://aws.amazon.com/certification/certified-machine-learning-engineer-associate/)
  - [ ] **AWS Certified Generative AI Developer – Professional (AIP-C01)** — $300, long scenario format (~3.5 hrs), covers taking foundation models and agents to production.
        [AWS page](https://aws.amazon.com/certification/certified-generative-ai-developer-professional/)
- **TIER 2 – Pick ONE based on the employers you target:**
  - [ ] **Microsoft Azure AI Apps and Agents Developer Associate (AI-103)** — $165, 120 min, pass 700, free yearly renewal. Replaced AI-102.
        [Microsoft Learn](https://learn.microsoft.com/credentials/certifications/exams/ai-103/)
  - [ ] **Google Cloud Professional Machine Learning Engineer** — $200, 2 hrs, includes GenAI/Vertex AI Agent Builder.
        [Google Cloud](https://cloud.google.com/learn/certification/machine-learning-engineer)
- **TIER 3 – Vendor-neutral / cheap extra signals:**
  - [ ] **NVIDIA NCA-GENL (Generative AI LLMs, Associate)** — $125, 1 hr, 50–60 MCQs.
        [NVIDIA](https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-associate/)
  - [ ] **NVIDIA NCP-AAI (Agentic AI, Professional)** — $200, 120 min; NVIDIA lists 1–2 years of production agentic experience as prerequisite and one page still says "coming soon" → check availability.
        [NVIDIA](https://nvidia.com/en-us/learn/certification/agentic-ai-professional)
  - [ ] **NVIDIA NCP-GENL (LLMs, Professional)** — $200; relevant if you specialise in training/inference.
        [NVIDIA](https://www.nvidia.com/en-us/learn/certification/generative-ai-llm-professional/)
- **CLAUDE CERTIFICATIONS (partner-gated; take if you join a Claude Partner Network employer):**
  - [ ] Claude Certified Associate (CCAO-F) — $99
  - [ ] Claude Certified Developer – Foundations (CCDV-F) — $125
  - [ ] Claude Certified Architect – Foundations (CCAR-F) — $125 (120 min, 720/1000 to pass, 12-month validity, free on-time renewal)
  - [ ] Claude Certified Architect – Professional (CCAR-P) — $175
        [Anthropic Partner Academy FAQ](https://anthropic-partners.skilljar.com/page/faq-certifications)
  - [ ] Meanwhile: complete ALL free Anthropic Academy developer courses and list the certificates on LinkedIn.
- **OPTIONAL / LOW PRIORITY:**
  - [ ] AWS Certified AI Practitioner (AIF-C01) — ~$100; skip if you take MLA-C02
  - [ ] Kubernetes CKA — only if targeting AI infrastructure (price ~$445, verify)
- **FREE BADGES (not proctored certifications):**
  - [ ] OpenAI Academy Foundations pathway + API pathway certificates (pass assessments at 80%+)
  - [ ] DeepLearning.AI course certificates
- **SUGGESTED SEQUENCE & BUDGET:**
  - [ ] Core: MLA-C02 → AIP-C01 = **~$450**
  - [ ] - AI-103 or PMLE = **~$615–650**
  - [ ] - NCA-GENL = **~$740–775**
  - [ ] Don't stack more than 3–4. Certificates open interviews; projects win them.

## **_PHASE 12 - SPECIALIZATION & FLAGSHIP CAPSTONE_**

- **FLAGSHIP: "Enterprise Operations Copilot"** (one serious product, not ten notebooks)
  - [ ] Connects to documents, tickets, DBs and internal APIs via your own MCP servers
  - [ ] Agentic RAG with permission-aware retrieval, citations, freshness controls
  - [ ] Multi-step workflows: tool calls, verification, retries, human approval for writes
  - [ ] Context engineering: memory, compaction, token budgets, prompt caching
  - [ ] Eval suites: retrieval, answer quality, tool use, trajectory, safety, cost
  - [ ] OpenTelemetry traces + dashboards (latency, errors, tokens, cache hits, cost per successful task)
  - [ ] RBAC, audit logs, guardrails, runbooks, CI/CD deployment
  - [ ] README with architecture diagram, eval results, failure analysis, known limitations
- **CHOOSE ONE SPECIALIZATION:**
  - [ ] Agentic AI engineer → deepen Phases 6–7, NCP-AAI
  - [ ] LLM/RAG engineer → deepen Phases 5, 8, 9
  - [ ] Applied AI engineer → product discovery + workflow automation + ML/LLM hybrids
  - [ ] AI infrastructure engineer → vLLM/TensorRT-LLM, GPUs, K8s, NCP-GENL/CKA
  - [ ] AI safety/governance engineer → red teaming, policy enforcement, audit
  - [ ] Multimodal engineer → vision/speech/documents (+ Phase 13)
- **JOB-SEARCH OUTPUTS:**
  - [ ] 2–3 public repos (capstone, MCP server, eval harness) with strong READMEs
  - [ ] One technical write-up per phase (blog/post)
  - [ ] Start applying after Phase 8; update projects as you finish Phases 9–10
  - [ ] Interview prep: system design for LLM apps, eval design, cost/latency trade-offs, failure postmortems

## **_PHASE 13 - OPTIONAL: Generative Models_**
- **COURSERA**:
  - [ ] Build a Diffusion Model
        [Diffusion Model](https://www.coursera.org/learn/build-diffusion-model-introduction)
        [Diffusion Model Project](https://www.coursera.org/projects/how-diffusion-models-work-project)
- **LECTURES**:
  - [ ] [MIT Flow Matching & Diffusion – Lecture 1](https://www.youtube.com/watch?v=KxWkA3KBdRI)
  - [ ] [MIT Flow Matching & Diffusion – Lecture 2](https://www.youtube.com/watch?v=yFD-JSSG-D0)
  - [ ] [MIT Deep Generative Modeling (6.S191)](https://www.youtube.com/watch?v=Dmm4UG-6jxA)
  - [ ] [Stanford CS236](https://www.youtube.com/watch?v=VsllsC2JMGY)
- **PAPERS**:
  - [ ] [Flow Based Model](https://arxiv.org/pdf/1807.03039)
  - [ ] [Unifying Deep Generative Models](https://arxiv.org/pdf/1706.00550)
  - [ ] [Generative AI in Depth](https://arxiv.org/pdf/2510.21887)
- **ASSIGNMENTS:**
  - [ ] VAE Implementation
  - [ ] Diffusion Model
  - [ ] GAN (optional)
  - [ ] Comparative Study of Models
