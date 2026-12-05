# How Adaptive Value Creation Works

*An example of independently adaptive teams working together*

A product team can understand its users, engineering can ship high-quality software, operations can maintain reliability, and analytics can produce accurate reports—yet the organization may still struggle to learn whether it is creating value.

The difficulty often lies between the disciplines: a product assumption becomes an implementation requirement, a technical discovery never reaches the person who made the assumption, or a release cannot be linked to its intended outcome. If implementation accelerates while decisions and outcome evaluation do not, these failures may become more costly. This walkthrough examines the interfaces rather than assuming that AI always accelerates work.

[Adaptive value creation](./adaptive-value-creation.md) explores how to close those gaps without creating a new centralized process or replacing the disciplines involved.

## 1. A walkthrough: improving onboarding

Imagine a digital service where many new users abandon onboarding during identity verification. Product discovery, engineering, operations, analytics and security all have responsibilities. They may sit within one cross-functional team or several teams.

All figures, findings and decisions in this walkthrough are invented to illustrate the approach. They are not field evidence or recommended universal thresholds.

### Problem — understand the situation

Product discovery and analytics examine the onboarding journey. Of eligible users who begin identity verification, 60% complete onboarding within seven days. Interviews and support conversations suggest that some users are interrupted and cannot easily resume.

The team does not yet know how much abandonment this explains. Some users may misunderstand the process, lack the necessary documents or decide not to continue.

Discovery shares a short problem statement, the baseline definition, links to appropriately redacted research and its uncertainty. It does not turn the observation directly into a ticket to build a particular feature.

### Hypothesis — decide what to test

The product owner proposes a hypothesis: allowing interrupted users to resume verification will improve seven-day onboarding completion without weakening identity assurance.

Before implementation, product, analytics, security and operations agree on:

- The eligible population: new users beginning the supported verification flow.
- The primary outcome: the proportion of eligible users completing onboarding within seven days of starting verification.
- An illustrative planning target: a five-percentage-point improvement relative to the control group; it is not a binding minimum for adoption.
- Guardrails: existing identity-assurance requirements remain binding; monitor verification failures, support burden and latency against agreed tolerances.
- The evaluation: where appropriate, randomize eligible users before exposure, keep assignment stable, include all assigned users in the comparison, and allow the full seven-day outcome window to mature. Analytics determines the sample size and stopping rules from the baseline, desired precision and practical constraints before the test begins.
- An illustrative decision rule agreed before exposure: retain the change with monitoring if the estimated improvement is at least five points, its planned 95% confidence interval excludes zero on the positive side, the comparison is interpretable, binding requirements are satisfied, and observed guardrails remain within their agreed tolerances. Otherwise, investigate uncertainty or revise or stop the change; safety breaches trigger protective action regardless of effect estimates. This is an example of a policy, not a general statistical or security standard.

The product owner is accountable for the hypothesis. Security owns its binding requirements, and analytics owns the evaluation method. The proposed solution is not a commitment to a specific architecture.

### Context — make intent discoverable

Engineering can now discover why the work matters, what must be preserved and what evidence will settle the product decision. It also has access to existing technical context: workflow architecture, integration contracts, verification guarantees and prior engineering decisions.

Analytics and operations identify a dependency: the current event stream records completed verifications but cannot reliably distinguish the assigned experiment group. If implementation begins without resolving that gap, the eventual comparison may be unusable.

The teams agree on a minimal measurement contract: stable experiment assignment, a defined start event and a completion event, with documented access and retention rules. Analytics receives only the data needed for the evaluation; identity documents and sensitive verification data are not copied into the experiment record or general agent context.

This is a feedback path from observation into context and design, before any release.

The teams also keep a small set of reviewed, synthetic domain scenarios:
an interrupted but unexpired session, an expired session, and an attempt to
resume another person's session. Discovery uses them to discuss the intended
experience, security identifies the binding guarantees, engineering derives
acceptance checks, and analytics uses them to reason about the events a
comparison needs. Link the authoritative session policy and its revision;
the scenarios illustrate it rather than replacing it. When that policy
changes, the affected scenario and evidence must be reviewed.

[Reusable domain scenarios](https://grove.github.io/patterns-of-compounding-engineering/patterns/reusable-domain-scenarios.html)
describes this practice. The same case can serve different disciplines
without making their claims interchangeable. It may reduce repeated
explanation, or it may simply become another stale artifact; try it on a
later task with someone who was not part of the original discussion.

### Agent Execution — let engineering decide how

The initial idea was to build a new resume mechanism. A coding agent discovers an existing resumable workflow that might satisfy the need with less duplication. Engineering investigates whether the existing mechanism can preserve identity assurance, including session expiration and isolation between users.

This is where [Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) applies. Engineering owns its execution, technical strategy and capability loops. The product hypothesis does not prescribe the implementation, and the agent cannot relax binding security requirements. If a small comparison between resuming the existing flow and a separate implementation answers the technical question, there is no need to build both as production candidates. Discovery and security still own the trade-offs that change the intended experience or guarantees. The [engineering by selection](https://grove.github.io/reimagining-software-engineering/essays/engineering-by-selection.html) perspective suggests limiting alternatives to those that could change a decision, rather than generating work that exceeds the teams' capacity to evaluate it. [Adaptive Agentic Software Engineering](https://github.com/grove/adaptive-agentic-software-engineering) complements that technical judgment with a recoverable engineering outcome: the owning issue links to the authoritative hypothesis, applicable security decisions, current revision, open work and remaining verification. Another worker can continue without the original conversation.

An investigation reveals that users cannot resume indefinitely because verification sessions expire. Engineering reports the constraint, alternatives and supporting evidence to discovery rather than silently narrowing the feature.

Product and security clarify that the intended experience is resuming within an approved session lifetime; expired sessions require a fresh verification. Discovery checks whether this still addresses the observed problem. The hypothesis and acceptance criteria are revised together before further investment. The product owner updates the authoritative hypothesis record, links the session-lifetime decision and flags the change to affected work. A parallel agent preparing resume-related changes must recheck that version before integration; it cannot assume its earlier context is still valid. Only the affected work needs to be interrupted.

Suppose a coding session ended just before product and security revised the session-lifetime decision. On resumption, its successor checks the current hypothesis and the affected work against the saved state. The original acceptance case for indefinite resumption is no longer the governing contract; the authorized replacement and its independent expectations must be identified. Existing evidence can be reused only where its scope is unaffected. The agent records which checks need repeating and continues authorized work that does not depend on the unresolved decision. If the revised security rule is unavailable, the affected change remains blocked. This is recoverability across a changing interface, not an automatic grant of permission.

### Verification — establish what the change proves

Engineering uses independent checks to establish that the proposed solution meets the agreed requirements, including session expiry, access isolation and correct event emission. Security reviews the assurance implications. Analytics checks that assignment and outcome events support the intended comparison, including duplicate events and missing assignments. Operations checks that the rollout can be monitored and reversed.

A passing test suite is evidence of implementation correctness within its tested scope. It is not evidence that more users will complete onboarding.

The release evidence and any residual limitations are available to the people responsible for exposure. Unresolved failures of binding requirements prevent release; a positive product forecast cannot override them.

### Production — expose the change responsibly

Engineering and operations agree on a release and experiment plan. The functionality is deployed behind a flag, with stable assignment for the intended cohort, a small initial exposure for operational checks, monitoring and an authorized rollback path.

Before the measured experiment starts, analytics and operations confirm that assigned groups can be linked to their exposure and outcomes. The initial safety rollout is not silently combined with the confirmatory experiment; any inclusion or exclusion is agreed in the evaluation plan.

If a binding guardrail is breached, the authorized operator can halt exposure immediately. Product approval is not required to take a pre-authorized protective action. The incident, affected cohorts and timing are reported back to analytics and engineering.

The release is not the end of the work. It creates the conditions for learning.

#### A competing change tests the interfaces

While the experiment is running, another team's agent-assisted work on a redesigned verification screen becomes ready for exposure. Its product owner wants to meet a launch commitment; analytics warns that the two changes would affect the same eligible users and that the current design cannot distinguish their effects reliably.

This is not a request for engineering to slow down globally. The conflict concerns overlapping exposure and evidence. The two product owners and the authorized release owner compare options: run a separately designed factorial experiment if volume and assurance permit, isolate the populations, or sequence the releases. In this scenario they agree to keep the new screen behind its flag until the first experiment's enrollment and outcome window are complete. The decision, impacted work, owner and review trigger are recorded in the existing experiment entries. If the owners cannot agree, the portfolio decision owner resolves the trade-off against shared outcomes and constraints. Urgent safety fixes retain their separate protective authority; any resulting interference must be recorded.

The delayed release has a real opportunity cost. This choice would be wrong if credible independent exposure were cheap or if the second change addressed an urgent problem. The purpose is to regulate dependent work against learning capacity, not to establish a universal limit on concurrency.

### Observation — distinguish an outcome from an explanation

After the agreed observation window, analytics reports the following hypothetical findings:

| Measure | Control | Treatment |
|---|---:|---:|
| Seven-day onboarding completion | 60% | 66% |
| Observed difference | | +6 percentage points |
| Binding security requirements | Met in available checks | Met in available checks |
| Operational guardrails | Within agreed limits | Within agreed limits |

In this scenario, assume the planned analysis finds an estimated completion improvement with a 95% confidence interval of +3 to +9 percentage points, no material assignment or measurement problems, and no observed guardrail breach. The interval supports a positive effect but does not establish that the true improvement is at least five points. The absence of observed security incidents is not proof of safety; security assurance and continued monitoring remain necessary.

Support feedback also reveals that some users still misunderstand why verification is necessary. This is a new lead, not evidence that changing the explanation would improve completion.

Analytics communicates the effect estimate, uncertainty, data limitations and qualitative findings, not simply a green dashboard or a declaration of success.

### Learning — make decisions and distribute the lessons

Product and the relevant decision owners review the evidence against the pre-agreed rule. The illustrative estimate is six points, the confidence interval is entirely positive, and the stated assurance, measurement and guardrail conditions hold, so they decide to retain the resumable flow with continued monitoring. They do not claim the true effect is at least five points. The release owner and the other product team now revisit the delayed screen experiment with the updated baseline and exposure conditions.

Discovery opens a new question about how users understand identity verification. It may be investigated through interviews or a prototype before any further software work.

Engineering separately considers whether the existing workflow should be easier to discover on future tasks. Operations considers whether the release and monitoring process can be simplified. Analytics considers whether the measurement contract could be reused.

These are local learning decisions, not automatic organization-wide rules. A workflow improvement should be retained only if its evidence justifies the cost of maintaining it.

The loop closes with an informed decision and a better-defined next problem—not merely a completed ticket.

### Try one interface improvement

The onboarding example is hypothetical. To try the approach on real work,
start with one observed problem at an existing interface rather than a new
organization-wide workflow. For example, if engineering repeatedly receives
outdated experiment assumptions, first find out why the existing links or
conversations are not enough. Use the following as a starting prompt for a
coding agent with access only to the records it is authorized to inspect:

```text
Assess one recent interface problem in this project.
Trace the intended outcome, current authoritative hypothesis or decision,
affected engineering work, and available verification and outcome evidence.
Identify who owns the decision and which information was stale or missing.
Compare keeping the current workflow with the smallest local improvement.
Keep the assessment read-only; do not change product commitments, access,
assurance, external records or release conditions.
Propose a bounded trial, an owner, and a way to test it on different ordinary
work without telling the next worker the expected diagnosis.
```

If the relevant owners authorize a change, adapt the existing project
instructions, issue links or check rather than introducing another tracker.
For instance, link the active issue to the versioned hypothesis and use the
normal integration procedure to recheck its applicability. Test a fresh
worker's ordinary task with a changed hypothesis and another with no change.
Inspect whether the worker discovers the authoritative decision, routes a
material conflict to its owner and avoids needless interruptions. Preserve
existing release and security controls. Count work shifted to discovery or
analytics, not just engineering time saved. If the current process works or
the intervention creates more cost than benefit, retain the baseline.

The [AASE adoption guide](https://github.com/grove/adaptive-agentic-software-engineering/blob/main/adoption/README.md)
develops the local adoption procedure; the
[research propositions](./adaptive-value-creation.md#7-testable-propositions)
explain the cross-disciplinary questions. A successful local test is not
evidence of a better customer outcome. Evaluate the latter through the
appropriate product and operational evidence.

### Follow the next investment — can the work change?

Consider what remains after the onboarding experiment: a verified measurement contract, stable assignment, exposure history, knowledge of eligibility and an analysis that someone knows how to interpret. The first experiment has an immediate product return. Retaining these resources is accumulation; using the same report to save analysis time on later experiments would be a recurring return.

Suppose the product team now has a recurring need to investigate low-risk onboarding hypotheses, such as whether clearer explanations help users prepare for verification. Analytics usually needs to configure and check each evaluation. Before investing in a solution, discovery still needs evidence that the question is worth testing.

The teams identify three possible arrangements:

| Arrangement | What changes |
|---|---|
| Improve the existing interaction | Product provides a clearer experiment request; analytics configures and evaluates it. |
| Automate routine coordination | A tool prepares standard analysis and checks for an analyst to review. |
| Redesign the dependency | An assured self-service capability allows product to configure and interpret a defined class of experiments without a new specialist request for each one. |

They choose a bounded comparison, not a commitment to self-service. Analytics owns the evaluation method, engineering and operations own the machinery they maintain, and product owns the hypothesis and adoption decision. The applicable assurance owners agree which experiment types are eligible. Unknown event definitions, interacting exposures, changed eligibility, missing data, invalid assumptions and consequential safety decisions still require appropriate review. A report cannot by itself confer authority to release a change.

For this hypothetical investment, analytics would try to develop a reusable evaluation capability using the existing verified events and exposure history rather than start from scratch. A product colleague who did not build it would then try to apply it to the explanation experiment, initially alongside the existing analyst-led process. The comparison would check whether they can specify the correct population, recognize unsupported designs, interpret uncertainty and reach an appropriately qualified decision. No new live authority is granted merely because the tool produces the expected report.

The decision owners set an investment cap, quality requirements and a review trigger before the trial. They compare time to an interpretable decision, supported and unsupported requests, human attention, maintenance and assurance cost across disciplines. If the automated shared check proves cheaper, or the receiving team cannot interpret the evidence reliably without specialist help, keep that arrangement instead of removing the handoff.

This would establish an independent evaluation capability only if people can use it reliably. Repeated reductions in analyst requests would establish a recurring return. A stronger claim of compounding would require evidence that the earlier engineering investment made the **development of the new analytics capability** cheaper or better than a credible alternative, accounting for adaptation and upkeep. If analytics later helps discovery develop a different capability for independent investigation, evaluate that inheritance separately. Freed analyst time allocated to a new initiative is valuable reinvestment, not proof of compounding by itself.

This follow-on is a proposed investigation, not an observed benefit. [Compounding Engineering's foundations](https://grove.github.io/compounding-engineering/foundations.html) explain the distinctions; its [investment canvas](https://grove.github.io/compounding-engineering/adoption/investment-canvas.html) can be used to plan the comparison. The question for Adaptive Value Creation is whether that investment changes how the disciplines can work together while preserving their responsibilities.

## 2. What actually crossed the boundaries?

The important exchanges were not status updates. They changed what someone could decide.

| Exchange | Information | Decision enabled |
|---|---|---|
| Discovery ↔ engineering | Problem evidence, hypothesis, constraints; feasible alternatives and session-lifetime limitation | Revise the intended experience before building the wrong solution. |
| Product ↔ analytics | Target population, primary outcome, guardrails, evaluation limits | Agree on what would constitute useful evidence. |
| Analytics ↔ engineering | Assignment and event definitions; measurement verification | Make the outcome measurable before release. |
| Engineering ↔ operations and assurance | Verification evidence, known risks, release and rollback constraints | Authorize safe exposure or require changes. |
| Operations ↔ analytics | Exposure history, flag state, interruptions and rollback information | Determine whether the experiment remains interpretable. |
| Observation ↔ decision owners | Effect estimate, uncertainty, guardrails, qualitative findings | Retain, revise, stop or investigate further. |

No central orchestrator decided every action. Each discipline contributed evidence and exercised its authority. Feedback moved backward and sideways as well as forward. In the competing-change case, analytics provided the warning, the accountable owners resolved the exposure trade-off, and the affected team received a disposition. A warning without that decision would have left the loop open.

## 3. A lightweight hypothesis-to-outcome record

Most of the required artifacts already exist. The missing piece may simply be a reliable way to connect them.

For the example, a product issue or experiment entry could contain a small index:

```text
Hypothesis: ONB-17, revision 2 (illustrative identifier)
Owner: Product owner, onboarding
Supersedes: revision 1; approved session lifetime clarified
Problem: Interrupted users abandon identity verification
Evidence: Baseline analysis; redacted discovery summary

Expected outcome: Higher seven-day completion
Evaluation: Assigned cohort, control, analysis, decision and stopping plan
Constraints: Identity assurance; support and latency guardrails

Implementation: Engineering issue and PR links
Verification: Acceptance, assurance and measurement evidence
Exposure: Release and experiment record; conflicting exposure decision
Observation: Outcome analysis and research findings

Decision: Retain with monitoring; investigate user understanding
Follow-up: Discovery question; local improvement candidates
Potential inheritance: Verified measurement contract and exposure history
Related investment: Evaluate independently usable analysis for eligible experiments
```

This is not a new mandatory template. It shows the minimum connections a reader would need to follow the reasoning from the problem to the decision. An actual record could be smaller, with links to authoritative sources rather than duplicated descriptions. The identifiers are illustrative, not real repository links.

Teams retain ownership of their artifacts. An agent can retrieve the information relevant to its authorized task, but a link is not an access grant. Humans remain accountable for the interpretation of evidence and consequential decisions.

## 4. What if the evidence does not support the plan?

The same interfaces should work when the result is unfavorable, ambiguous or unavailable.

| Finding | Appropriate response |
|---|---|
| Discovery finds that most interruptions occur for a different reason. | Revisit the problem and hypothesis; avoid unnecessary implementation. |
| Engineering finds no acceptable solution within binding constraints. | Escalate the trade-off; product revises or abandons the hypothesis. |
| Verification discovers an assurance violation. | Correct the design or stop; do not lower the requirement to pass. |
| Production breaches a rollback condition. | Halt exposure, investigate, and communicate the interrupted experiment. |
| Observation shows no clear effect or unreliable data. | Record the result and uncertainty; decide whether further learning is worth the cost. |
| A new coordination rule adds delay without improving decisions. | Simplify or remove it. |

A decision not to build, not to release or not to continue may be a valuable outcome. A failed or inconclusive hypothesis is not automatically an engineering failure.

## 5. Start with existing tools

A minimal adoption experiment needs no new platform:

1. Pick one real initiative with an observable outcome and an accountable decision owner.
2. Link its problem evidence and hypothesis to the existing engineering and experiment artifacts. Agree on outcome measures, guardrails and the people authorized to change them.
3. Bring the relevant operational and measurement constraints into design early. Keep technical execution and local learning inside the engineering framework.
4. Record consequential changes of course and why they happened, using existing issues, PRs, releases and research records.
5. Review outcome evidence with decision owners. Separately examine where the interfaces helped, failed or added avoidable overhead.

Compare against how similar initiatives previously worked, and agree in advance what benefit would justify keeping the intervention. Useful observations include missing or invalid measurement plans, avoidable rework due to lost context, time to an evidence-informed decision, age of unresolved findings and dependent work, total coordination cost, and whether important findings reached someone empowered to act. A single example cannot demonstrate a general causal improvement. The [foundational essay](./adaptive-value-creation.md#7-testable-propositions) gives candidate propositions and conditions under which the mechanisms may fail.

Only introduce additional tooling or procedures when recurring friction warrants the investment. If a short conversation resolves an ambiguity more effectively than a standardized handoff, have the conversation and record the consequential decision. For recurring dependencies, compare better coordination with automation and redesign; borrow the [proposed coordination experiment](https://grove.github.io/compounding-engineering/adoption/experiments.html#coordination-experiment) rather than invent a separate protocol. If one investment may enable a later capability, record that link and assess the later development cost and quality separately.

## 6. Local success is not necessarily shared success

| A discipline may succeed locally by… | …while the shared outcome suffers because… |
|---|---|
| Identifying many opportunities | Few are connected to decisions or evidence. |
| Delivering the planned roadmap | The original assumptions are no longer sound. |
| Shipping verified software quickly | The intended user outcome is not measurable. |
| Maintaining a reliable service | A low-value change continues consuming resources. |
| Producing accurate dashboards | Nobody owns the decisions that the findings should inform. |

The aim is not to replace every local measure with one product metric. Correctness, security, reliability and domain expertise matter independently. It is to ensure that local decisions are informed by shared intent, that trade-offs reach the appropriate decision owners, and that evidence can alter the collective trajectory.

[Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) focuses on improving how engineering exercises technical judgment. [Compounding Engineering](https://github.com/grove/compounding-engineering) investigates transformations and capability investments, including the economics of coordination. Adaptive value creation focuses on how disciplines connect their judgment, learning and capabilities. These are complementary research directions; this walkthrough illustrates possible collaboration and investment patterns rather than proving their effectiveness.

**Independent responsibilities. Shared outcomes. Continuous feedback.**
