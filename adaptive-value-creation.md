# Adaptive value creation

*From faster execution to faster learning*

## The problem beyond engineering

Suppose a team can implement in an afternoon a change that previously took a week. The change passes every test, reaches production and is used by customers. Yet nobody can tell whether the original problem has become less severe: the success criteria were unclear, the relevant events were not recorded, and the evidence that motivated the work is disconnected from the implementation.

This is a hypothetical example, but it illustrates a distinction. Faster implementation is useful only insofar as it contributes to better outcomes at an acceptable cost and risk. A team can improve one part of the process while the larger system continues to produce poorly understood results.

[Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) addresses a related problem inside engineering: agents can follow a technical plan and keep the build green while creating unnecessary complexity. It proposes concurrent execution, strategy and capability feedback loops that make technical reassessment and accumulated engineering judgment part of the engineering environment.

Adaptive value creation asks a complementary question. What happens around engineering, and how do independently adaptive disciplines coordinate their decisions when execution becomes substantially cheaper or faster?

Our working hypothesis is that, in at least some contexts, the relative cost of discovering worthwhile problems, formulating testable hypotheses, exchanging context and interpreting outcomes will rise as implementation costs fall. That is not a claim that engineering ceases to be difficult, nor that the same bottleneck exists everywhere. The organization needs to locate its actual constraint rather than presume where it is.

## The loop

![The adaptive value creation loop](./value-creation-loop.svg)

**Problem → Hypothesis → Context → Agent Execution → Verification → Production → Observation → Learning → Problem**

The eight activities give us a common vocabulary for discussing value creation through software. They are not eight departments, eight mandatory documents or eight steps of a workflow engine. Work is concurrent, evidence can arrive at any point, and several loops can run at once.

| Activity | What it contributes | Example evidence or output |
|---|---|---|
| Problem | An understanding of whose situation should improve and why it matters. | User research, observed friction, baseline, opportunity statement. |
| Hypothesis | A falsifiable expectation about the effect of a proposed change. | Target population, expected outcome, measures, guardrails, uncertainties. |
| Context | The information and boundaries needed to decide and act. | Domain knowledge, prior experiments, contracts, architecture, constraints. |
| Agent Execution | Investigation and realization of a candidate solution, with bounded technical discretion. | Implementation or prototype, alternatives considered, decision trace. |
| Verification | Evidence that the candidate satisfies the relevant requirements and is safe enough to proceed. | Independent checks, acceptance evidence, known limitations, residual risk. |
| Production | Safe exposure of a change to the intended environment or population. | Release or experiment identity, exposure policy, monitoring and rollback plan. |
| Observation | Collection and interpretation of what happened, including unintended effects. | Usage, qualitative feedback, outcome metrics, operational signals, data quality. |
| Learning | Decisions informed by evidence and changes to the understanding or practices of participating teams. | Hypothesis retained, revised or rejected; new questions; validated local improvements. |

This is the main path for a software-mediated product experiment, not the only way to learn. Interviews, prototypes, offline tests or existing data may resolve a hypothesis without production code. Verification can send work back into execution; an engineering discovery can invalidate a product assumption; operational evidence can trigger an immediate rollback without waiting for a formal learning activity.

## Independent responsibilities, shared outcomes

The distinction between disciplines matters more than any particular organizational chart.

Product discovery and management own the understanding of customer needs, prioritization and the choice of outcomes worth pursuing. They are accountable for the product hypothesis, not for dictating every implementation detail. A technical feasibility finding or unexpected observation should be able to change their judgment.

Engineering owns the technical realization of that intent. Within agreed authority, it can question implementation plans, compare alternatives, reuse existing capabilities and avoid building what is unnecessary. Engineering needs access to the product rationale, and discovery needs access to engineering evidence. The existing self-steering framework already addresses the execution, strategy and capability loops of engineering; this project does not redefine them.

Delivery and operations own safe exposure, reliability and operational readiness within the organization's allocation of responsibility. Continuous delivery and site reliability practices already provide mature ideas for doing this. The team building the software may also be the team operating it; a platform team may provide capabilities without owning every release.

Product intelligence brings together quantitative and qualitative evidence about outcomes. Product, research, analytics and operations may contribute different observations. Learning is not delegated to analysts alone: the relevant decision owner interprets the evidence, records uncertainty and decides what should change.

Security, privacy, compliance and other assurance responsibilities cut across the loop rather than belong to a single stage. High-impact decisions remain with accountable humans under the applicable governance model.

These are illustrative responsibilities, not a recommendation to reorganize teams. A single cross-functional team can cover much of the loop; larger organizations may distribute it. The question is whether responsibility and feedback are clear, not whether the org chart matches the diagram.

## The interfaces are the opportunity

Specialization creates useful expertise. It also creates opportunities for intent and evidence to get lost. A work item that says only "add a notification" may travel quickly through engineering while leaving unanswered which behavior it is supposed to change, what side effects are acceptable, and how success will be assessed.

The aim is not a new layer of centralized orchestration. It is to make the smallest useful set of information discoverable at the point of decision.

Four interfaces deserve particular attention:

- **Discovery ↔ engineering:** share problem evidence, target outcomes, hypotheses, assumptions, relevant constraints and the expected means of learning. Return feasibility findings, simpler alternatives and invalidated assumptions, not just estimates and completion status.
- **Engineering ↔ delivery and operations:** share the change, verification evidence, compatibility implications, exposure requirements, known risks and rollback conditions. Return operational constraints, incidents and production behavior early enough to affect design.
- **Delivery ↔ observation:** link an exposure or release to the hypothesis and its measurement plan. Make it possible to distinguish who encountered the change, when and under what conditions, while respecting privacy and access controls.
- **Observation ↔ decision owners:** communicate outcomes, uncertainty, unintended consequences and limits of attribution. Feed relevant evidence back into discovery, engineering or operations, with a recorded decision about what happens next.

These exchanges are bidirectional. A short decision record in an existing issue, experiment registry, release record or research repository may be enough. Useful information need not be replicated into a single repository, and sensitive information should not be placed in an agent's context merely because it exists.

One lightweight experiment record might connect a problem, a hypothesis, its owner, success and guardrail measures, the relevant change and exposure, the evidence collected and the resulting decision. The identifiers matter more than the storage format: they allow a reader to follow why the work happened and what was learned.

## Different kinds of evidence and learning

A successful build, a safe rollout and an improvement in user outcomes establish different things. Passing functional tests does not establish customer value. A favorable product metric does not prove architectural soundness. The absence of incidents during a small rollout does not prove a change is universally safe.

Product learning updates beliefs about needs, opportunities and solutions. Engineering learning updates technical strategy and the engineering environment. Operational learning updates how software is delivered and operated. Organizational learning updates how decisions, knowledge and responsibilities are coordinated across disciplines.

Each discipline can have its own internal feedback loops and evidence standards. For instance, Self-Steering Software Engineering proposes testing changes to repository instructions or discovery mechanisms on unfamiliar tasks before treating them as a capability improvement. The larger value creation loop does not replace that evaluation with product metrics.

Cross-disciplinary improvements need evaluation too. If a new handoff template appears to reduce ambiguity but increases lead time and makes no difference to outcomes, it may be procedural debt rather than an improvement. Retain coordination mechanisms only while their benefit justifies their cost.

## A worked example: a stalled onboarding journey

Imagine a product where many new users abandon onboarding before completing a verification step. The following is illustrative, not reported evidence.

Discovery investigates which users are affected, why they struggle, and whether the step is necessary. The product team hypothesizes that allowing users to resume interrupted verification will increase completion without weakening identity assurance. It specifies a target cohort, a baseline, an outcome measure and guardrails for security, support burden and latency.

Engineering receives this intent and the relevant domain constraints. It finds that an existing resumable workflow can meet the requirement without a new subsystem. Under its delegated authority, it investigates the alternative and verifies it against independently derived acceptance and security checks. If the existing mechanism cannot preserve identity guarantees, it escalates rather than weakening them.

Delivery and operations expose the change to an appropriately selected cohort, with a plan for monitoring and reversal. Observation includes completion, exposure quality, verification failures, support feedback and operational behavior. Where feasible and ethical, a controlled experiment helps distinguish the effect of the change from background variation; a comparison of before and after alone is weaker evidence.

Suppose completion improves, but support reports reveal that users still misunderstand the purpose of verification. The product decision may be to retain the change while investigating a new hypothesis about communication. Engineering may separately conclude that the existing workflow should be easier to discover. Operations may identify an improvement to release monitoring. None of these decisions follows automatically from the others.

The outcome is not simply a delivered feature. It is a better-informed next decision, with engineering and operational learning retained where they belong.

## How to investigate the idea

A small field study would be a more useful next step than building an all-encompassing platform.

Choose a real cross-functional product initiative with an observable outcome and trace the current flow of intent and evidence. Establish a baseline for the time from problem identification to an informed decision, the quality of evidence, avoidable rework, and total effort. Map where decisions stall, assumptions are lost or measurements are unavailable.

Introduce one narrowly scoped improvement at a time: for example, linking a product hypothesis and its guardrails to the engineering task, or making experiment exposure traceable to production observations. Compare similar initiatives or historical baselines where reasonable. Record differences in task difficulty, model capability, team composition and other confounders. Track adverse effects as well as improvement.

Possible measures include:

- Time from a problem being identified to a decision informed by credible evidence, including decisions not to build.
- Proportion of changes for which intended outcomes and guardrails can actually be evaluated.
- Rework caused by missing context or unresolved cross-team assumptions.
- Product outcomes and operational guardrails, alongside engineering complexity and quality.
- Total effort and cost, including research, investigation, compute, coordination and maintenance.

These are candidate diagnostic measures, not a universal scorecard. They should not become quotas: a team could game evidence coverage by choosing trivial hypotheses or shorten learning time by ignoring slower outcomes.

## Open questions

- Under what conditions does faster engineering shift the limiting constraint elsewhere, and how can teams detect the shift?
- Which interfaces benefit most from making intent and evidence accessible to agents? Which need human conversation?
- How can teams share context across boundaries without copying sensitive information or treating uncertain findings as facts?
- How do local optimization, competing objectives and external dependencies affect shared outcomes?
- What is the smallest amount of coordination that preserves autonomy, safety and useful feedback?
- How can organizations demonstrate that lessons transfer to new initiatives rather than simply accumulating process rules?

Adaptive value creation is a research direction. Existing disciplines and frameworks provide substantial starting points; this proposal needs field experience and counterexamples, not just a persuasive diagram.

The aim is not one self-steering system that owns everything. It is an organization in which teams can exercise judgment within their responsibilities, exchange evidence without unnecessary friction, and collectively change course when experience warrants it.
