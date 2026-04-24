# AI System Evaluation on Databricks

Comprehensive guides for evaluating AI agents — from single conversational agents to complex multi-agent workflow systems — using MLflow 3.0+ on Databricks.

## Guides

### 1. Agent Evaluation (Single-Agent)

**[Read the Guide](https://sarbaniai.github.io/AI-system-evaluation/agent-evaluation/)**

The complete agent evaluation lifecycle — tracing, scorers, production monitoring, human feedback, and the optimization loop.

- MLflow Tracing as the foundation
- Built-in scorers, Guidelines judges, custom LLM judges, code-based scorers
- Offline evaluation during development
- Online production monitoring (scorer registration, sampling)
- Human feedback collection (thumbs up/down, expert Review App, labeling sessions)
- Building evaluation datasets from production traces
- The complete feedback loop (8-step cycle)
- Cost optimization strategies

### 2. Multi-Agent Workflow Evaluation

**[Read the Guide](https://sarbaniai.github.io/AI-system-evaluation/multiagent-evaluation/)**

A 4-layer evaluation framework for multi-agent systems with 14 specialized scorers.

- Why multi-agent eval ≠ chatbot eval (comparison table)
- System architecture with MLflow trace span types
- 4-layer framework: Orchestrator → Sub-Agent → Workflow → Safety
- 14 scorers with full code (11 free code-based + 3 LLM judges)
- Evaluation results analysis and root-cause investigation
- Production monitoring with tiered sampling strategy
- Eval dataset design for workflow agents
- Cost optimization (~$10/day for 10K traces)

## References

- [MLflow 3 for GenAI Docs](https://docs.databricks.com/aws/en/mlflow3/genai)
- [MLflow 3.0 Blog](https://www.databricks.com/blog/mlflow-30-unified-ai-experimentation-observability-and-governance)
- [What is Agent Evaluation](https://www.databricks.com/blog/what-is-agent-evaluation)

## Author

**Sarbani Maiti** — Solutions Architect, Databricks
