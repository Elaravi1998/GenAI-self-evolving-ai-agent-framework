# Self-Evolving AI Agent Framework

An offline-first, object-oriented prototype of a feedback-driven AI agent framework that improves strategy selection over time using evaluation signals, memory, and bounded adaptation.

## Repository Name

`self-evolving-ai-agent-framework`

## Overview

This project demonstrates a self-evolving AI agent improvement loop:

**Task → Strategy Selection → Execution → Evaluation → Feedback → Adaptation**

The agent records task outcomes and feedback, adjusts strategy preferences, maintains task memory, and generates an inspectable learning report.

## Features

- Object-oriented architecture
- Strategy library: Structured, Concise, and Exploratory
- Task and feedback data models
- Agent memory and task history
- Category-level performance statistics
- Transparent heuristic evaluator
- Adaptive strategy selector
- Bounded strategy-weight updates
- Versioned adaptation events
- Strategy-weight visualization
- JSON learning report export
- Offline-first demonstration
- No API key required

## Architecture

| Component | Responsibility |
|---|---|
| Task / Feedback | Define tasks and feedback signals |
| Strategy / StrategyLibrary | Manage problem-solving strategies |
| AgentMemory | Store history, scores, and feedback |
| Evaluator | Evaluate responses |
| StrategySelector | Select strategies and update weights |
| EvolvingAgent | Orchestrate execution and adaptation |

## Workflow

1. Initialize the framework.
2. Create tasks.
3. Select an appropriate strategy.
4. Execute the task.
5. Evaluate the result.
6. Collect feedback.
7. Update strategy weights.
8. Store learning history.
9. Inspect the agent's adaptation report.

## Getting Started

### Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/self-evolving-ai-agent-framework.git
cd self-evolving-ai-agent-framework
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter

```bash
jupyter notebook
```

Open:

`self_evolving_ai_agent_framework.ipynb`

Run the notebook cells sequentially.

## Project Structure

```text
self-evolving-ai-agent-framework/
│
├── self_evolving_ai_agent_framework.ipynb
├── README.md
└── requirements.txt
```

## Adaptation Mechanism

The framework uses a simple bounded feedback update:

```python
delta = learning_rate * (score - 0.5)

new_weight = max(
    0.1,
    min(3.0, old_weight + delta)
)
```

Positive feedback increases the strategy preference, while negative feedback decreases it.

This is an illustrative adaptation mechanism, not a validated reinforcement-learning algorithm.

## Safety and Scope

This prototype adapts strategy weights and memory only.

It does not:

- Rewrite its source code
- Execute AI-generated code
- Autonomously expand its tool permissions
- Make external API calls
- Perform real-world actions

The response generator is template-based, evaluation is heuristic, and feedback is illustrative.

## Future Improvements

- Integrate real LLM providers
- Collect user feedback
- Add task-specific evaluation rubrics
- Implement retrieval-based agent memory
- Add memory consolidation and retention policies
- Compare baseline and adapted agents
- Add regression testing
- Implement strategy versioning and rollback
- Add tool permission policies
- Add human approval gates
- Implement token, cost, latency, and reliability monitoring

## License

MIT License is suggested. Add a LICENSE file before publishing if you choose this license.
