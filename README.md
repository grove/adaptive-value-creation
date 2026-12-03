# Adaptive Value Creation

AI agents can shorten the time it takes to implement a software change. That does not necessarily shorten the time it takes to discover whether the change was worth making.

**Adaptive value creation** explores how the disciplines involved in software-enabled value creation can work together, learn from outcomes, and adapt without surrendering their own responsibilities or decision-making authority.

The central question is: **How can independently adaptive teams collectively become an adaptive organization?**

## The value creation loop

![The adaptive value creation loop. Eight connected activities with shared intent and evidence, from problem through learning and back to problem.](./value-creation-loop.svg)

| Activity | Guiding question | Primary responsibility (illustrative) |
|---|---|---|
| Problem | What outcome needs to change, and for whom? | Product discovery and domain experts |
| Hypothesis | What change might produce that outcome, and how would we know? | Product management and discovery |
| Context | What does the team or agent need to know to act responsibly? | Engineering, product and domain experts |
| Agent Execution | How can we realize the hypothesis effectively? | Software engineering |
| Verification | What evidence shows that the change meets its requirements? | Engineering and relevant assurance partners |
| Production | How can we expose and operate the change safely? | Engineering, platform and operations |
| Observation | What actually happened to users, the system and the business? | Product analytics, research and operations |
| Learning | What should we change about our understanding, decisions or practices? | All participating disciplines |

The loop is a reference model, not a sequence of departments or mandatory gates. Activities overlap, discoveries can send work back to earlier decisions, and a hypothesis can be tested without writing or deploying software. Ownership depends on the organization; a cross-functional product team may hold several responsibilities.

## Complementary disciplines

The starting point is to connect existing approaches rather than invent a single methodology that replaces them.

- **Discovery and hypothesis formation:** continuous discovery, user research and hypothesis-driven product development.
- **Engineering:** [Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering), which explores bounded technical judgment, independent verification and cumulative engineering capability.
- **Delivery and operations:** continuous delivery, DevOps and site reliability engineering.
- **Observation and learning:** product analytics, qualitative research, experimentation and organizational learning.

Self-Steering Software Engineering remains an independent framework. This project explores the interfaces between it and the other disciplines, including how product intent and evidence reach engineering and how engineering discoveries inform product decisions.

## Principles

- Shared outcomes, locally owned decisions.
- Explicit, discoverable intent, constraints and evidence rather than task-only handoffs.
- Feedback as early as it is useful, not only after release.
- Human accountability for objectives, binding constraints and consequential decisions.
- Learning within each discipline and across their interfaces.
- Evidence over activity metrics; mechanisms should earn their maintenance cost.

## Read more

[**How Adaptive Value Creation Works**](./how-it-works.md) follows a hypothetical onboarding initiative through the full loop, showing how teams exchange intent and evidence, revise decisions and connect existing artifacts without central orchestration.

[**Adaptive value creation — from faster execution to faster learning**](./adaptive-value-creation.md) is the foundational essay. It describes the responsibilities, interfaces, decision boundaries, a worked example and an initial empirical research agenda.

## Status

This is an early research direction, not a validated methodology, organizational blueprint or software platform. The premise that agentic engineering changes the economics and bottlenecks of the wider value creation loop needs empirical testing. Criticism, alternative models and field experience are welcome in [GitHub Issues](https://github.com/grove/adaptive-value-creation/issues).

## License

[Apache License 2.0](./LICENSE).
