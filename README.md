# Adaptive Value Creation

A team can ship working software faster while the organization becomes slower at deciding what is worth building. When implementation accelerates but discovery, assurance or outcome evaluation does not, changes may accumulate faster than the evidence needed to guide them.

**Adaptive value creation** investigates collective adaptation when the capabilities and feedback times of different disciplines change unevenly, particularly as AI agents gain speed, concurrency and delegated autonomy. It is about the interfaces between independently adaptive teams, not a new methodology for each team.

The central research question is: **Under what conditions can independently adaptive teams turn local improvements in capability into better shared outcomes?**

## The value creation loop

![Eight activities from problem to learning, alongside independent discovery, engineering, delivery and observation loops connected by intent, evidence and decision rights.](./value-creation-loop.svg)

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

Context and learning are continuous as well as named activities. The upper part of the diagram is a reference path for a software-mediated product hypothesis; the lower part shows a different view of the same system: independent disciplines exchanging evidence and decisions as needed, at their own rates.

## Complementary disciplines

The starting point is to connect existing approaches rather than invent a single methodology that replaces them.

- **Discovery and hypothesis formation:** continuous discovery, user research and hypothesis-driven product development.
- **Engineering:** [Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) explores bounded technical judgment, independent verification and cumulative engineering capability. [Adaptive Agentic Software Engineering](https://github.com/grove/adaptive-agentic-software-engineering) (AASE) offers a complementary reference methodology for delivering, verifying, recovering and adapting authorized engineering outcomes.
- **Delivery and operations:** continuous delivery, DevOps and site reliability engineering.
- **Observation and learning:** product analytics, qualitative research, experimentation and organizational learning.

Both engineering approaches remain independent. This project explores the interfaces between them and the other disciplines: how product intent and evidence reach engineering, how engineering discoveries inform product decisions, and how changes to those decisions reach active work. Engineering acceptance, authorized exposure and evidence of improved user outcomes are distinct. AVC does not prescribe the local engineering workflow.

The [interface adoption exercise](./how-it-works.md#try-one-interface-improvement) uses AASE's project-native adoption approach to test one small improvement on ordinary work. It is an optional experiment, not a requirement to install or adopt another methodology.

[Compounding Engineering](https://github.com/grove/compounding-engineering) is a complementary collection about the economics of developing capabilities: which recurring work or dependencies can disappear, and whether earlier investments make different capabilities easier to develop. It already addresses many of the organizational questions raised here. We draw on that work rather than recreate its methods; our narrower concern is what happens at the interfaces between disciplines.

The optional [shared vocabulary](https://grove.github.io/compounding-engineering/start/compounding-organizations.html#shared-vocabulary)
distinguishes engineering, value, capability and human learning outcomes.
The research question here remains the interfaces and shared
outcomes, not a universal engineering workflow.

## What is the research contribution?

Closing the customer feedback loop and organizing around value are established ideas, not inventions of this project. [HYPEX](https://doi.org/10.1007/978-3-319-11283-1_13) and [RIGHT](https://doi.org/10.1016/j.jss.2016.03.034) are especially close predecessors in continuous experimentation. [Evidence-Based Management](https://www.scrum.org/resources/online-evidence-based-management-guide) and [Team Topologies](https://teamtopologies.com/key-concepts-content/team-interaction-modeling-with-team-topologies) provide complementary perspectives on outcomes and team interaction.

Our proposed focus is the **coordination of asynchronous learning loops under uneven acceleration**. Four candidate mechanisms are:

- Discoverable intent with a way to identify consequential changes and stale assumptions.
- Explicit local decision authority, escalation and acknowledgment of material evidence.
- Traceability from hypotheses to outcomes, with independent standards of evidence.
- Regulation of work in progress when verification, exposure or learning capacity becomes a constraint; redesign or remove a recurring dependency where doing so is safer or more economical.

An additional research question is whether capability investments in one discipline can make a different capability easier to develop in another. Reuse and accumulated knowledge are valuable but do not, by themselves, establish compounding. See the [foundational essay's discussion of capability inheritance](./adaptive-value-creation.md#capability-inheritance-across-disciplines).

These mechanisms are hypotheses to test, not requirements to impose. The [foundational essay](./adaptive-value-creation.md) explains the prior work, mechanisms, expected costs and ways to test them.

## Principles

- Shared outcomes, locally owned decisions.
- Explicit, discoverable intent, constraints and evidence rather than task-only handoffs.
- Feedback as early as it is useful, not only after release; consequential evidence reaches someone authorized to act.
- Human accountability for objectives, binding constraints and consequential decisions.
- Learning within each discipline and across their interfaces; question whether recurring coordination is necessary before optimizing it.
- Evidence over activity metrics; mechanisms should earn their maintenance cost.

## Read more

[**How Adaptive Value Creation Works**](./how-it-works.md) follows a hypothetical onboarding initiative through the full loop and into a subsequent capability investment, showing how teams exchange evidence, revise decisions and test what earlier work makes possible.

[**Adaptive value creation — collective adaptation when local capabilities change at different rates**](./adaptive-value-creation.md) is the foundational essay. It describes the responsibilities, interfaces, coordination mechanisms and empirical research agenda.

## Status

This is an early research direction, not a validated methodology, organizational blueprint or software platform. AI does not uniformly accelerate engineering; whether uneven acceleration makes these coordination mechanisms more valuable is an empirical question. Criticism, alternative models and field experience are welcome in [GitHub Issues](https://github.com/grove/adaptive-value-creation/issues).

## License

[Apache License 2.0](./LICENSE).
