# Adaptive value creation

*Collective adaptation when local capabilities change at different rates*

## The problem beyond engineering

Imagine that a product organization reduces the time required to implement a change from a week to an afternoon. Three changes are now ready for release before the first has produced interpretable evidence. They affect overlapping parts of onboarding, one relies on a recently invalidated assumption, and another is waiting for an assurance reviewer. All three teams are meeting their local delivery targets.

This is an illustrative failure mode, not a reported case. Faster implementation need not improve the speed or quality of decisions about what is worth doing.

[Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) addresses a related problem inside engineering: agents can complete tasks and satisfy tests while creating unnecessary complexity. Its concurrent execution, strategy and capability loops put technical reassessment and cumulative engineering judgment inside the engineering environment.

Adaptive value creation complements that work. It investigates the **interfaces between independently adaptive disciplines** rather than their internal methodologies. The proposed research contribution is to understand how unequal changes in capacity, autonomy and feedback time affect collective adaptation, and which coordination mechanisms improve it at an acceptable cost.

The question is not whether feedback loops are useful. It is whether the organization can still make coherent, evidence-informed decisions when its local learning loops operate at different speeds.

## 1. What counts as value?

By value, we mean a desirable change in outcomes for the people or institutions the organization serves, relative to the costs, alternatives and risks of achieving it. Outcomes may include customer benefit, reduced harm, public-service accessibility, financial sustainability, reliability or future capability. They need not be reducible to money or a single metric.

An accountable decision owner should make the intended outcome, affected groups, relevant trade-offs and binding constraints explicit. Security, legal obligations and other non-negotiable requirements cannot be traded away for a better conversion rate. A decision not to build may create value by avoiding waste or harm.

Collective adaptation means that credible evidence from one discipline can affect a decision in another, and that the resulting decisions remain accountable to shared outcomes and constraints. It is not synonymous with consensus, increased autonomy or more activity.

## 2. Two views of the same system

![A reference path through eight activities, and a network of independent discipline loops sharing intent, evidence and decision rights.](./value-creation-loop.svg)

**Problem → Hypothesis → Context → Agent Execution → Verification → Production → Observation → Learning → Problem**

The eight activities describe a common path for a software-mediated product hypothesis. They do not define eight teams, mandatory documents or a workflow engine. They are distinct from the concurrent learning loops of the participating disciplines.

| Activity | Contribution | Example evidence or output |
|---|---|---|
| Problem | Understand whose situation should improve and why. | User research, baseline, opportunity statement. |
| Hypothesis | Specify a testable expectation about an outcome. | Target population, expected effect, measures, constraints. |
| Context | Make relevant intent, knowledge and boundaries available. | Domain knowledge, prior experiments, contracts, architecture. |
| Agent Execution | Investigate and realize a candidate solution within authority. | Prototype or implementation, alternatives, decision trace. |
| Verification | Establish whether the candidate meets its requirements. | Independent checks, acceptance evidence, limitations. |
| Production | Expose and operate a change responsibly. | Release or exposure identity, monitoring, rollback conditions. |
| Observation | Establish what happened and how confidently we know. | Usage, qualitative feedback, operational signals, uncertainty. |
| Learning | Change beliefs, decisions or practices in light of evidence. | Retain, revise, reject, stop, or investigate further. |

Context is a continuing responsibility, not a package handed to engineering once. Learning happens throughout the path. A prototype or interview may resolve a hypothesis without production code; verification may change the design; an operational incident may trigger an immediate rollback. Several hypotheses may be in flight at once.

In the second view, discovery, engineering, delivery and observation are ongoing activities with their own feedback cycles. Product and domain experts own objectives and product decisions; engineering owns technical choices within delegated authority; operations and assurance own their applicable safety responsibilities; research and analytics own the quality of their observations and analyses. Accountability for acting on evidence stays with the relevant decision owner.

These are illustrative responsibilities, not an organizational prescription. One cross-functional team may cover all four activities, and specialist teams may contribute across them. Security, privacy and compliance are cross-cutting. Self-Steering Software Engineering remains independent: its execution, strategy and capability loops are not replaced by the larger value creation path.

## 3. What changes in an agentic environment?

None of the following failure modes requires AI. The hypothesis is that agents may change their frequency, cost or consequences in some settings.

| Failure mode | Why unequal acceleration or autonomy may matter | Observable signal |
|---|---|---|
| Context drift | Concurrent agent tasks continue from assumptions or constraints that have changed since they began. | Work proceeding against superseded intent; rework or invalid releases. |
| Decision latency | Agents generate alternatives, findings or exceptions faster than an authorized human or team can decide. | Age of unresolved consequential findings; work blocked or proceeding without authority. |
| Verification or learning backlog | More candidates are produced than can be independently checked, safely exposed or meaningfully evaluated. | Growing queues; older unresolved hypotheses; weak or missing outcome evidence. |
| Interference | Concurrent changes affect the same users or dependencies before earlier effects are understood. | Contaminated comparisons, ambiguous attribution or conflicting deployments. |
| Local optimization | Teams or agents are rewarded for throughput while shared outcomes, risk or maintenance costs deteriorate. | Rising output alongside stagnant outcomes, increased cost or degraded guardrails. |

Uneven acceleration does not mean every discipline must run at the same speed. A reliability signal may need action in seconds, whereas a change to long-term user behavior may take months to evaluate. Faster learning in one area can be valuable without waiting for every other area. The problem is unmanaged dependencies between loops, not the existence of different timescales.

Consider a deliberately simple capacity example: engineering can prepare two comparable candidate changes per week, and outcome evaluation can resolve four. If engineering capacity rises to ten while evaluation stays at four, admitting ten changes a week into evaluation would add six unresolved changes each week, assuming comparable independent work and no other exits. If instead four are admitted and six are discarded, deferred or investigated through cheaper means, the queue need not grow. Real work differs in size, duration and dependence, so this is not a throughput forecast or a reason to stop unrelated useful work.

Autonomy adds another concern. An agent that makes a legitimate technical pivot may invalidate a product assumption or measurement plan outside its authority. Local permission to change an implementation does not confer permission to change the outcome, safety constraints or evaluation criteria.

AI productivity itself must be measured rather than assumed. [DORA's 2025 research](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) describes AI as amplifying existing organizational capabilities and weaknesses. Conversely, a [2025 randomized study of experienced open-source developers](https://arxiv.org/abs/2507.09089) reported longer completion times with the AI tools tested in its particular setting. Neither establishes that implementation is now universally faster or that the mechanisms proposed here work.

## 4. Candidate coordination mechanisms

A feedback loop is not closed merely because information was sent. Consequential evidence must reach someone authorized to interpret it and decide what to do, including deciding not to act. The decision and its reason should be discoverable where they affect other work.

The following mechanisms are proposed interventions, not mandatory artifacts. Start with the cheapest existing tool or conversation that solves an observed problem.

| Mechanism | Minimum useful behavior | Cost or failure risk |
|---|---|---|
| Discoverable, current intent | Link a hypothesis, constraints and their authoritative owner or version to work that depends on them. Surface material changes to affected active work. | More context, stale copies, excessive notifications, sensitive-data exposure. |
| Distributed decision rights | Define who may continue, revise, halt or escalate; route a consequential finding to an accountable owner and record disposition. | Approval queues, ambiguous authority, unnecessary escalation. |
| Hypothesis-to-outcome traceability | Connect intent, verification, exposure, outcome evidence and decision using existing artifact identifiers. Preserve revisions and uncertainty. | Documentation overhead, false certainty, duplicate records. |
| Flow regulation | Inspect queues and overlapping exposures; limit or sequence dependent work when credible evaluation or assurance becomes the constraint. | Unnecessary throttling, idle capacity, gaming limits, delaying urgent fixes. |

The interfaces are bidirectional. Product shares the problem and intended outcome; engineering returns feasibility and technical discoveries. Operations shares exposure constraints, incident evidence and rollback decisions. Analytics shares measurement limitations before implementation as well as outcome evidence afterward. Relevant decision owners respond to findings rather than simply acknowledging that a report exists.

For active agent tasks, a useful starting point is a reference to current intent and constraints, checked before consequential actions. If a governing assumption is superseded, the affected task can pause, revalidate or escalate according to its authority. Version identifiers and notifications alone do not guarantee discovery or compliance. Hard security and release boundaries still need enforceable controls, not only prompt instructions.

Flow regulation does not mean a global cap on all work. A team can perform research, improve infrastructure, address safety defects or pursue independent hypotheses while an experiment matures. The relevant limit concerns work that depends on the same scarce capability, unresolved assumption or interacting exposure. Use the local decision owner to resolve ordinary scheduling choices and escalate only genuine cross-boundary conflicts.

No central orchestrator is assumed. Existing issues, research summaries, decision records, PRs, releases and experiment registries can serve as the connections. Access to a reference does not authorize access to its contents. A conversation may be the right interface for ambiguous, high-stakes or novel decisions; only the consequential outcome needs a durable record.

### Recover work without recovering stale assumptions

An engineering worker may recover its task, branch and tests perfectly while
the hypothesis that authorized the work has changed. [Adaptive Agentic Software
Engineering](https://github.com/grove/adaptive-agentic-software-engineering/blob/d8e299f8330038265158f4f85b9cdfc9a0df5773/methodology/README.md)
(AASE) develops the local discipline of recoverable outcomes and bounded
adaptation. Across a disciplinary boundary, the useful connection is the
authoritative intent and constraints, the affected work, the decision owner
and the outstanding evidence, not a copy of the engineering plan in another
team's tracker.

When a consequential finding changes a commitment, record the revised intent
and its applicability, route the change to the owners of affected work, and
establish which earlier evidence remains valid. A worker returning after an
interruption should reconcile its state against the current commitment before
resuming dependent work. If applicability or authority cannot be established,
hold the affected decision or action, not all unrelated work. A notification
does not prove that the receiver has reconciled the change. For material
decisions, look for a disposition or an observed change to the dependent work.
Use existing permissions and records rather than distributing restricted
customer or operational data to every agent.

Product owns the decision to revise its hypothesis or abandon the investment;
security, operations and other owners retain their binding constraints and
authority. Engineering can independently choose a better technical path
inside its mandate. Where a finding challenges the mandate itself, engineering
returns the evidence, alternatives and decision needed rather than silently
changing acceptance. A justified decision not to build can be a useful
outcome of the value loop without being misreported as completed implementation.

### Spend decision capacity on differences that matter

Cheap candidate implementations can help discovery learn before making a
commitment. They can also create more consequential decisions than the
organization can examine. [Engineering by selection](https://grove.github.io/reimagining-software-engineering/essays/engineering-by-selection.html)
and [Managing abundant execution and scarce judgment](https://grove.github.io/reimagining-software-engineering/essays/managing-abundant-execution-and-scarce-judgment.html)
examine that organizational trade-off.

Before authorizing several alternatives, agree which decision they inform,
whose judgment and independent evidence the comparison needs, and how much
of that capacity is available. A technical comparison may eliminate a
candidate without requiring a full product experiment. Alternatives that
embody different commitments or user trade-offs still need a decision from
their accountable owners. Include the option of no change; stop exploration
when another candidate would not materially inform the decision.

Regulate the intake of dependent work against actual review and evaluation
capacity, rather than a universal concurrency limit. Count delayed decisions,
rejected alternatives and the opportunity cost of attention. An improvement
in candidate generation is not evidence that the organization selects better
outcomes. Keep the ability of the relevant people to interpret unfamiliar
evidence and challenge the comparison; fewer approvals are not necessarily
better judgment.

### Does the dependency still need to exist?

Better coordination is not always the right intervention. [Compounding Engineering](https://grove.github.io/compounding-engineering/foundations.html) distinguishes making existing work faster, automating a repeated procedure, and transforming work by removing the need for that procedure. This distinction applies directly to cross-disciplinary interfaces.

| Recurring dependency | Improve the interaction | Automate routine coordination | Redesign the dependency |
|---|---|---|---|
| Product waits for analytics to prepare a standard experiment result. | Clarify requests and evaluation definitions. | Prepare a reviewed, standardized report automatically. | Enable product to evaluate eligible experiments independently within an assured analysis capability. |
| Delivery waits for a specialist to approve each exposure. | Make relevant evidence available earlier. | Check shared eligibility and exposure constraints automatically. | Delegate standing exposure rights for a demonstrably safe class of changes, with enforceable limits. |

These are alternatives to compare, not stages of maturity. Identify what the interaction protects: a genuine decision, information, an obligation, a shared resource or a safety invariant. A simple shared check may be cheaper and more robust than distributing authority. Delegation cannot create capacity that does not exist, remove real causal interference between experiments or waive assurance obligations. New dependencies and failures of the automated mechanism need explicit handling.

Removing a handoff is valuable only if the receiving team can perform the relevant work reliably at the required quality and total cost, without merely shifting hidden work or risk elsewhere. Assess demand served and not served, exceptional cases, oversight, maintenance and the effort of all affected teams. Compounding Engineering's [proposed coordination experiment](https://grove.github.io/compounding-engineering/adoption/experiments.html#coordination-experiment) provides a more developed comparison of existing practice, automated coordination and redesigned boundaries. Begin in shadow mode where delegated authority or shared safety constraints are at stake.

## 5. Related work and the research boundary

The underlying principles have substantial prior art. The following is a selective starting point, not a systematic literature review or a claim of novelty.

| Work | What it already addresses | Relationship to this research |
|---|---|---|
| [HYPEX — Holmström Olsson & Bosch (2014)](https://doi.org/10.1007/978-3-319-11283-1_13) | Shorter customer feedback through feature experiments and data-informed product development. | Direct predecessor to the hypothesis-to-observation path. |
| [RIGHT — Fagerholm et al. (2017)](https://doi.org/10.1016/j.jss.2016.03.034) | Continuous experimentation linked to business strategy, software development, instrumentation and decisions; informed by two startup cases. | Close overlap with the end-to-end model and its infrastructure. |
| [Evidence-Based Management Guide (2024)](https://www.scrum.org/resources/online-evidence-based-management-guide) | Outcome-oriented goals, experiments and adaptation at multiple levels. | Established approach to outcome and investment decisions. |
| [Team Topologies — team interaction modeling](https://teamtopologies.com/key-concepts-content/team-interaction-modeling-with-team-topologies) | Team boundaries and different forms of interaction to support flow. | Complementary lens for choosing collaboration rather than adding permanent coordination. |
| [DORA 2025 State of AI-assisted Software Development](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) | Evidence relating AI use to organizational capabilities and performance. | Motivation for testing the system-level effects of AI, not validation of this model. |
| [Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) | Bounded technical reassessment, independent verification and cumulative engineering capability. | A complementary model within engineering, not a framework to extend here. |
| [Adaptive Agentic Software Engineering](https://github.com/grove/adaptive-agentic-software-engineering) | Authorized outcomes, recoverable ownership, independent assurance and project-native adoption. | A complementary operating method inside engineering; this research investigates how its commitments and evidence meet other disciplines' decisions. |
| [Compounding Engineering](https://github.com/grove/compounding-engineering) | Capability investment, workflow transformation, coordination avoidance, learning and compounding. | Direct overlap with dependency redesign and capability economics; we borrow its distinctions and evaluation methods, focusing on inheritance and decisions across disciplines. |

Continuous discovery, Lean Startup, DevOps, site reliability engineering, organizational learning, systems thinking and flow management provide further relevant foundations. The distinction being investigated is the interaction between uneven changes in local capability and cross-disciplinary coordination. We do not claim that these predecessors lack feedback, autonomy, interfaces or flow controls.

A worthwhile result might be a narrower extension to existing continuous experimentation practices rather than a new named framework. If established practices already address the observed failures at lower cost, they should be preferred.

## 6. Different evidence, different learning

A verified implementation, a safe release and an improved user outcome establish different things. Passing tests does not establish value. A favorable product measure does not establish maintainability. No observed incident does not establish universal safety.

Product learning updates beliefs about needs and solutions. Engineering learning updates technical plans and the engineering environment. Operational learning improves safe delivery and service behavior. Cross-disciplinary learning changes how intent, evidence and authority move between these responsibilities.

The latter is the object of this research. For example, if analytics repeatedly cannot attribute outcomes to a release, investigate the interface between exposure and observation rather than mandate a new reporting process across the organization. Evaluate whether a small improvement to exposure traceability helps in future initiatives without adding disproportionate overhead.

### Capability inheritance across disciplines

An iteration may produce a better outcome and leave behind something useful for future work. These are separate returns. The distinctions in [Compounding Engineering's foundations](https://grove.github.io/compounding-engineering/foundations.html) help avoid treating all accumulated learning as compounding:

| Effect | What would count |
|---|---|
| Accumulation | Knowledge, code, checks or decisions are retained. |
| Recurring return | An investment continues to save effort on eligible work. |
| Complementarity | Two investments are more useful together. |
| Composition | Existing capabilities are combined to perform a new kind of work. |
| Compounding | Earlier investments reduce the cost or improve the quality of developing a different capability, after adaptation and upkeep are counted. |

Our cross-disciplinary question is whether an investment made to solve a problem in one discipline enables a different capability to be developed more effectively in another. For example, engineering's verified assignment and outcome instrumentation might help analytics develop a reusable evaluation capability. That capability might later contribute to discovery developing an independent way to test a bounded class of hypotheses. None of these connections is automatic.

The receiving discipline needs appropriate access, understanding, authority, resources and a way to recognize when the inherited capability does not apply. A copied report or interface specification is not proof of transfer. Test whether someone other than the original author can use the capability appropriately on unfamiliar work and escalate exceptions. Retire knowledge and tooling when their assumptions no longer hold.

To evaluate an investment, distinguish its immediate return, recurring returns, any time or funding subsequently reinvested, and the contribution of inherited capabilities to a later investment. Reinvestment can be valuable without compounding in the stricter sense. Compare against a credible alternative for developing the later capability to the same quality standard, accounting for adaptation, support, maintenance and any work shifted to others. Do not infer compounding merely from reuse or from adding together unrelated local productivity gains.

The [Compounding Engineering investment canvas](https://grove.github.io/compounding-engineering/adoption/investment-canvas.html) already provides a practical way to reason about the constrained outcome, investment costs, ownership, expected inheritance and stopping conditions. Use it where useful rather than introduce a new mandatory template. This project investigates the cross-disciplinary connection, not a separate theory of capability investment.

See [How Adaptive Value Creation Works](./how-it-works.md) for a hypothetical onboarding initiative, an example of how competing changes and stale assumptions disrupt the feedback loop, and a follow-on capability investment.

## 7. Testable propositions

These propositions turn the research direction into questions that can be supported, contradicted or narrowed by evidence. None is a proven causal claim.

| Proposition | Suggested comparison and outcome | Evidence against or boundary condition |
|---|---|---|
| P1: Uneven acceleration increases unresolved work at a dependent constraint when intake is unchanged. | Track actual implementation capacity, queue age and work in progress before and after adoption; compare changes with different dependencies. | No persistent queue or loss of decision quality despite measured acceleration and unchanged intake; spare capacity or reduced demand may explain it. |
| P2: Current, discoverable intent reduces cross-boundary rework on delegated tasks. | Compare comparable tasks with existing practice versus authoritative intent links and material-change notifications; track stale-assumption incidents and total effort. | No meaningful decrease, or interruptions and context costs offset the benefit. |
| P3: Explicit authority and disposition of material findings reduce decision latency. | Introduce bounded escalation and record when findings reach an owner, receive a decision and are acted on; track unnecessary escalations. | Decisions are no faster or become worse; added approval work offsets gains. |
| P4: Linked hypothesis and exposure records increase the fraction of initiatives with credible outcome-informed decisions. | Compare comparable initiatives with and without minimal links; independently assess evidence quality and resulting decisions, including no-build outcomes. | More links and reporting but no improvement in credible evidence or decision quality. |
| P5: Selective limits on dependent work improve learning flow when evaluation is constrained. | Compare similar exposure groups or time periods using existing controls versus explicit queue or interference limits; track time to decision, outcomes, safety and total cost. | Limits slow useful independent work, reduce valuable experiments or fail to improve interpretation. |
| P6: For recurring, sufficiently understood interactions, redesigning the dependency can improve shared outcomes more economically than coordinating it repeatedly. | Compare capable existing practice, inexpensive automated coordination and bounded independent action for the same eligible class of work. Include refused and unfinished requests, exceptions, risk, evidence quality and total cost across teams. | A shared check is cheaper; independent action loses coverage or assurance; maintenance or work shifted to other teams offsets the gains. |
| P7: A capability developed in one discipline can reduce the cost or improve the quality of developing a different capability in another. | Identify a later worthwhile capability and document what it inherits. Compare its development effort and results against a credible alternative without that inheritance, including adaptation, support and ongoing costs. Test independent use and limits on representative unfamiliar work. | Reuse only saves effort on existing tasks; the later investment requires as much work or achieves no better quality; costs or dependencies erase the benefit. |

## 8. How to investigate the idea

Begin with a real initiative and a known failure at one interface, not a wholesale reorganization. Establish the current path from intent to decision; include initiatives that never reach production. Identify where evidence or authority was missing, where queues formed, and what it cost.

Select one intervention with an accountable owner and agree in advance on what improvement would justify its cost, which guardrails must hold, and when to stop or remove it. Compare similar work or use a staggered introduction where feasible. Record changes in models, task mix, staffing, demand and infrastructure; a before-and-after comparison alone cannot isolate causality. Stronger designs should be used when the question and context justify them.

For a stale-intent or handoff problem, compare the smallest change to the
receiving workflow with existing practice. A fresh worker given an ordinary
task should be able to discover the current hypothesis, identify the relevant
authority and reconcile an in-flight change without being told what to look
for. Include a routine task with no change to intent, a consequential change
made while work is paused, and a case requiring a legitimate decision from
another discipline. Assess whether stale work is avoided, relevant evidence
reaches its owner, unaffected work continues and required assurance is
preserved. Count false alerts, waiting and review effort. If the client
cannot exercise resumption or independent use, report that boundary.

[AASE's research protocol](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/research/README.md)
provides controls for local practice comparisons; the proposed
[second-capability pilot](https://grove.github.io/engineering-that-compounds/research/second-capability.html)
provides a comparison for later capability development. Test the interface
effect separately from local engineering improvement. A faster implementation
or a successful recovery may support a local claim but does not establish a
better shared outcome. Follow the relevant product, operational or business
decision and its evidence, including no-build outcomes, before making that
larger claim. The comparison is a proposed research design, not a reported
result.

Candidate measures are:

- Time from identified problem to an evidence-informed decision (including decisions not to build).
- Age and volume of work awaiting verification, exposure, evidence or decision; distinguish waiting time from active work.
- Frequency and cost of rework attributable to stale or missing cross-team information.
- Share of initiatives with interpretable outcome and guardrail evidence; quality of decisions assessed independently where practical.
- Shared outcomes, risk, total human and compute effort, and coordination or maintenance overhead.
- For dependency redesign: the eligible needs served, refused or escalated; required human interventions; assurance, ownership and upkeep.
- For capability inheritance: a distinct later capability, its alternative development path, inherited resources and knowledge, adaptation and support cost, achieved quality, and any separate reinvestment of recovered capacity.

Measures are diagnostic, not universal targets. Shorter decision time is not better if important evidence is ignored. Less escalation is not better if unauthorized decisions increase. An intervention should be retained only where its benefits justify its cost and relevant risks remain acceptable.

Small, tightly integrated teams with rich shared context may already have effective interfaces. Where there is little delegated autonomy, no meaningful bottleneck or no overlapping dependency, the added mechanisms may be unnecessary. A capability can earn its keep by providing a recurring return even if it never compounds. Do not add mechanisms for maturity points or invest in speculative reuse at the expense of a valuable current outcome.

## Open questions

- Which forms of uneven acceleration and autonomy actually create measurable coordination failures?
- Which evidence must propagate immediately, and which can wait for a planned decision?
- How should decision owners resolve competing objectives when no single shared metric captures the trade-off?
- How can organizations maintain credible evidence when several agents or experiments affect the same context?
- Which improvements transfer across initiatives, and which are expensive local fixes?
- When is a shared decision or check preferable to redesigning a dependency?
- What evidence distinguishes cross-disciplinary capability inheritance from reuse, reinvestment and ordinary learning?
- When are existing continuous experimentation and team-interaction practices sufficient without modification?

Adaptive value creation is an early research direction. Its value will depend on field experience, comparison with prior work and counterexamples—not the number of mechanisms proposed.

The aim is not one self-steering system that owns everything. It is to discover when independent learning systems can turn local capability improvements into better collective outcomes.
