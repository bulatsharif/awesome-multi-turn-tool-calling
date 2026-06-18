# Contributing

Thanks for improving this list.

## Paper Additions

Add a row to the main table in `README.md` with:

- Year.
- Paper title linked to a primary source.
- Main idea / what they did.
- Code / dataset availability.

Keep summaries concrete. Good summaries describe the artifact or experiment, for example:

> Generates verified multi-turn trajectories from task blueprints, then trains function-calling models on them.

Avoid vague summaries such as:

> Improves tool use for agents.

## Inclusion Criteria

Good fits include:

- Multi-turn function calling.
- Stateful tool-use evaluation.
- Agent RL or DPO for tool-use behavior.
- Tool-use datasets, simulators, or executable environments.
- Benchmarks with API calls, code execution, browser actions, mobile actions, memory, or mutating state.

Lower-priority fits:

- Single-turn function calling with no agentic or training angle.
- General chatbot multi-turn conversation without tools.
- Agent framework blog posts without a paper, dataset, or reproducible artifact.

## Link Policy

Prefer primary sources in this order:

1. Publisher or preprint page.
2. Official project page.
3. Official GitHub repository.
4. Official Hugging Face dataset/model.
5. Lab blog post.

Mark missing releases as `Not found` rather than guessing.
