# Whack-a-Mole Resolution

A reusable workflow for open problems where removing one difficulty keeps recreating another. Use it to select and stop research routes. For a live proof, use the separate [Pro math playbook](PRO_MATH_RESEARCH_PROMPTING.md) for discovery, hostile audit and repair. Start a new project with sections 1 and 2. Run section 6 at every decision. Copy section 8 into discovery assignments.

**Central question.** What would be easier to prove about the exact original problem if this idea were true? Let researchers use any representation. Require the lead to translate their answers into the same decision and check that the benefit survives the translation.

## 1. Fix a decision that settles the problem

Write the original hypotheses, quantifiers, admissible class, positive and negative verdicts, and the proof of equivalence. State separately which inputs may vary together. Freeze this specification. Choose an objective only if it captures the whole decision.

For uniqueness, a useful example is
$$
 D^*=\sup_{A,B\in\mathcal F}\mathcal D(A,B),\qquad \mathcal D\ge0.
$$
Assume existence and prove that zero discrepancy identifies the requested object. Then zero optimum means uniqueness, and positive optimum means a distinct admissible pair. Claim an optimizer only with an attainment argument. A fixed-input counterexample need not refute a theorem quantified over sufficiently small parameters.

In calibrated Heston LSV the discrepancy can be the integral of the squared difference of conditional square roots at matching dates and stock prices. Use the common calibrated price law as weight. Keep both full joint equations and the same deterministic start. A difference of two averages can vanish while the integral of squares is positive.

Distinguish the exact feasible set, an outer relaxation, and the current proof requirements. A theorem true of every feasible pair leaves the exact set unchanged. It may eliminate unknowns, cut spurious relaxed witnesses, supply a certificate, or give a direct proof without improving solver runtime. Count all four possibilities.

## 2. Start with a cumulative map

Before asking for new ideas, the lead and one or two proof agents do the following.

1. Convert established results into implications for the decision. Keep necessary conditions, sufficient conditions, equivalences and heuristics separate.
2. Draw dependencies from original inputs to the decision. For every arrow record hypotheses, constants, norms, boundary terms and what is lost on passage to a limit.
3. Compose compatible arrows on the **same** histories, parameter ranges and scales. An inequality about a different optimizer or a differently normalized limit needs a transfer proof.
4. Keep the strongest current reduction and the best known example defeating each weaker proposal. Record exactly which original constraints that example violates.
5. Declare the first unproved implication that would change the verdict. If several independent gaps remain, list them. Do not call one the last step until every other implication is justified.

## 3. Give each team one job

| Role | Responsibility |
|---|---|
| Lead | Maintain the map, select the active route and decide what evidence would change its status. |
| Four discovery perspectives | Independently propose mechanisms through intuition, philosophical reframing, pure mathematics and physics. All receive the same problem or the same single gap. |
| One or two proof agents with the lead | Derive the first decisive implication. Test the best older counterexample and the strongest combination with the library. Separate a proof from a plausible sketch. |
| Independent strategist | Every 15–20 minutes and at a blockage, spend 3–5 minutes comparing the dependency structure before and after. Decide continue, redirect or close. Proof verification belongs to the proof team. |
| Independent saturation reviewer | Before a campaign-wide stop, check the cycle record, challenge redundancy and identify any missed combination or representation. Use a fresh reviewer outside the proposing team. |

Discovery has three modes. At the outset, or after **all** live routes and their credible rescues close, generate whole routes from first principles. When a promising proof stalls, give all four perspectives its *same* exact middle step. While proofs advance without an identified blockage, pause discovery. An isolated failure does not restart the whole search.

## 4. Keep discovery broad and evaluation strict

In a fresh round give the definitions, decision, strongest reliable facts and a short list of forbidden shortcuts. Keep long archival names and preferred machinery out of the first pass. The lead then checks proposals against the archive. In a rescue round include the exact residual, sharpest failure and permissible inputs from the outset.

Rotate these questions across perspectives. None is a premise.

- **Strict convexity.** Can one construct a single functional on an appropriate domain and prove *every* admissible solution minimizes it? A unique regularized or selected minimizer alone is insufficient.
- **Rigidity.** Can any disagreement be made to contradict a fixed observation, symmetry, boundary condition or consistency requirement?
- **Hidden conservation.** Can one signed or nonnegative cumulative identity force the variables to move together? Test whether averaging destroys the information needed for equality.
- **Exact reconstruction.** Can the observed data and the initial state recover the unknowns recursively? Prove there is no free input at a singular boundary or at infinite resolution.

Also allow any other mechanism, including a construction against the conjecture. For external analogues, identify the actual solved problem, the decisive step, how the hypotheses translate and the first point at which they fail here. Cite primary sources for mathematical claims.

## 5. Enforce the no-lateral-moves rule

A new arrow $R_k\le C_k R_{k+1}$ enters the active proof only after substitution back to the decision. Compare all live residuals, including any newly created ones. Record the old and new values on each applicable axis.

| Axis | Evidence of a strict drop | Hidden cost to check |
|---|---|---|
| Derivative order | A highest derivative disappears in the required norm. | Derivatives have moved onto a coefficient, boundary trace or test. |
| Effective dimension | A variable, function or scale is eliminated with a justified recovery or dismissal. | A one-variable operator still requires the unknown joint law to evaluate. |
| Net coefficient | An available small factor survives the full substitution uniformly in the intended regime. | An inverse power, number of cells or singular weight offsets the gain. |
| Loop closure | A return to a controlled quantity gives a strict contraction after every edge is multiplied and every branch summed. | A positive additive remainder survives, or the gain tends to one where uniformity is required. |

A complete direct proof, an admissible counterexample, or a reduction to an applicable solved theorem passes immediately once verified. A finite certificate needs a proof that it decides the original input, including unresolved scales.

**Reject a lateral replacement immediately as a standalone proof step.** Before shelving it, test whether an existing lemma closes its new residual. A short bundle may pass as a unit if it has a specified exit test and a demonstrated net drop. Do not activate any intermediate trade while that test is open.

A drop on one axis is necessary for a residual substitution and can be insufficient. For example, derivative order and dimension can alternate between $(2,1)$ and $(1,2)$ forever. Require no compensating loss, or predeclare a well-founded ranking of the whole unresolved problem and prove it falls. For an infinite contraction argument prove the product tends to zero against the remaining bound, with all errors accounted for. Even a zeroth-order unknown can still be the original problem.

**Combination example.** If $D^*\le C R$ and $R\le bD^*+E$, then $(1-Cb)D^*\le CE$. With $Cb<1$ this proves zero only if E vanishes or has a justified vanishing limit with sufficient control of the gap. For example, a factor of 2 followed by 0.4 closes a zero-error loop. The same factor followed by 0.6 does not. A smaller bound with fixed positive E can still be useful for a separately proved threshold theorem. For multiple nonnegative finite residuals $r\le Ar$ with a nonnegative matrix A, a positive weight vector w with $Aw\le q w,\ q<1$ closes the entire system by the weighted maximum. Check the matrix on one common domain.

## 6. Run the decision loop and record every residual before archiving

1. Select a route or name a proven blockage under section 3. State a decisive prediction and the expected next obstruction before spending proof time.
2. Have the proof team test the proposed mechanism against both the exact problem and the smallest known failure case. If a relaxed witness survives, ask which original equation would reject it.
3. Substitute the candidate into the full chain. Test complementary lemmas and apply section 5. A proved falsification can close a route even if it does not lower the optimum.
4. Have the strategist decide whether the problem changed, what would justify another cycle and which previously paid cost might have returned.
5. **Mandatory residual check before shelving any mechanism.** Fill in the record below. Replace a generic “uncontrolled term” with an expression, missing implication, operator domain or quantified existence claim. Never invent a numerical bound if none was proved.
6. Give the next rescue round one exact target from that record. Close a route only after testing the best materially distinct rescue or identifying a decisive obstruction. Reopen it only when evidence addresses the recorded defect. If no routes remain, apply section 7 before fresh discovery.

~~~text
Stable ID / date / source commit / assumptions / decision / proof status
Proposed implication and exact result actually obtained
Residual Obstruction — formula, sign, norm, measure, domain and quantifiers
Required bound, coefficient threshold, uniformity and allowed inputs
Full substitution — all remaining costs and which old defects recur
Countertest — constraints preserved, constraints violated, why it matters
Closest prior lemma / compatible partner / combination tested / outcome
Before → after complexity / strategist verdict / reason
Exact next question or evidence required to reopen
~~~

Example of a Heston rescue packet. In the [calibration identity W184](https://github.com/Harman6139/sharp-wrong-sign-bounds/blob/8dcb31452a0be3598ab07b2018a4f572f98c6da2/research/heston-calibration-theory/uniqueness-reopen/traffic/entrance/72-calibration.md), suppose a separating pair gives a compact target T with $\int YT\,d\nu>0$. The two payments in the identity are
$$
 (1-\theta)\int Y A u_\theta\,d\nu,\qquad
 2\int\Delta q[R_\theta]\,d\nu .
$$
Ask for admissible tests along $\theta\uparrow1$ making both payments vanish, **or** a bound ruling out their required negative sum. Send the precise definitions, boundary conditions and known failed sign tests. Assuming the desired inverse exists merely restates the gap. This example illustrates how to record an open target, not an instruction to reopen it.

## 7. Stop the right activity

Choose a diagnostic window for A before starting, normally 16 distinct tested mechanisms. Keep each completed discovery round as evidence of the proposals, archive comparisons, proof probes, combination tests and strategy decisions. Trigger C depends on the ideas themselves. No number of rounds, elapsed time or list of failures establishes saturation.

**A. Obstruction cycling.** When the window reduces to the same two or three defects, or fewer, show the mathematical correspondence between them. Stop the current representation. Inventory the information it discarded. Give a new representation the specific task of retaining that information. A change of notation does not constitute a new source of information.

**B. Persistent positive relaxed witness.** Stop routine uniqueness work on that formulation and prioritize the witness. Check objective direction, certified feasibility, numerical tolerances, common inputs, refinement dependence and the actual constraints. Try both to promote it to a full admissible pair and to identify the missing condition that rejects it. If rejected, add the valid constraint and resume. A finite plateau of outer bounds is inconclusive. A rigorous positive lower bound for the *exact* optimum, a valid positive pair, or a proved positive limit of a proved exact convergent hierarchy is decisive. [W74–75](https://github.com/Harman6139/sharp-wrong-sign-bounds/blob/8dcb31452a0be3598ab07b2018a4f572f98c6da2/research/heston-calibration-theory/uniqueness-reopen/traffic/entrance/36-global-linear.md) illustrate why even a unique input can have positive values at every finite stage.

**C. Independently confirmed conceptual saturation.** Group candidate routes by the information they use and the decisive implication they need, even when different fields describe them differently. Show which depend on one another, exactly how each attractive route fails after the strongest available combination, and what new fact would reopen it. A live representation, a concrete rescue or a positive witness under investigation keeps the campaign open. An unresolved technical step is not automatically an obstruction.

Before proposing C, ask the discovery perspectives to try a genuinely different source of information, allowing fundamental invariance, rigidity, reconstruction, hidden conservation, or a construction against the conjecture. Require a fresh reviewer outside the proposing team to reconstruct the strongest rejected idea, challenge the map of equivalent failures, seek a missed combination and actively look for an untested base-level idea. Demand an explicit derivation, a valid certificate with correct signs, a falsifying example for the proposed implication or a demonstrated failure of the drop check. “Looks similar” is insufficient. If anything survives, state one decisive probe and pursue it. Stop for C only when independent review confirms saturation of the available concepts and no live route or independent witness remains. State its scope. It is neither an impossibility theorem nor a verdict on a model's general abilities. Freeze the strongest verified result with its limits and leave the wider problem open. Do not initiate submission automatically.

**Resource stop.** Honor time, token, compute and user limits independently. Record observable remaining usage if available. A reserve such as 40% is an operating preference, never a mathematical or model-capability verdict. If the window was not completed, label the stop resource-limited. Do not fabricate usage measurements, infer model incapacity or keep generating variants to fill a quota.

The owning chat records substantive outcomes once in the authorized project record and follows any applicable checkpoint rules. Preserve assumptions, failed attempts and immutable evidence. Do not mix excluded finance work into a mathematics inventory. Include recording duties in research handoffs. Workflow maintenance alone is not a new mathematical result.

## 8. Copyable prompt for the four discovery perspectives

Use one perspective per independent chat. Replace the brackets. Give the same scoped input to all four. Keep the results independent until the first proposals arrive.

~~~text
Mode [whole-route discovery / rescue of one middle step]
Perspective [intuitive / philosophical / pure mathematics / physics]
Exact problem, hypotheses and scope [pinned packet]
Decision and why it is equivalent [D*, or another exact criterion]
Current strongest chain, if in rescue mode [formulas and dependencies]
Residual Obstruction, if in rescue mode [exact expression, domain and target]
Known failure case and what it preserves or loses [example]
Resources and deadline [limits]

Your role is to supply a mechanism. You may leave the optimization
formulation entirely. Show how success would decide the original question
or strictly simplify the proof of its verdict. A direct proof is welcome.

Whole-route mode. Start from first principles. Ask what the observations
force collectively and what a competing solution must violate. Seek an
alternative representation, a hidden principle or an admissible witness.
Do not start by tuning an existing estimate.

Rescue mode. Work only on the specified gap. Identify which fact of the
full system is missing from the closest countertest. Use it to propose a
way through. Do not propose a new global route in this mode.

Use your perspective independently. For intuition, explain the source of
the ambiguity. For philosophy, challenge what information is essential and
which apparent choices are forced. For mathematics or physics, look for a
solved analogue with the same obstruction and translate its decisive step.
Verify external attributions against primary sources where used.

Return one strongest mechanism. State its exact proposed implication, one
worked mathematical test, and how the full decision changes after
substitution. Identify a compatible older lemma if relevant. Name the
predicted failure and the cheapest decisive falsification. If an obstacle
survives, write it as a formula or a quantified missing implication.
Separate proof, hypothesis and evidence. A negative result is welcome.
Do not assume regularity, a finite cutoff, convergence, or a compatible
choice of optimizers. If nothing survives, say why and pause.

Return evidence to the owner for one record under the project's applicable
checkpoint rules. Do not initiate manuscripts, submissions or compute
outside the authorized scope.
~~~

**Prompt to the lead and proof agents**

~~~text
Reconstruct the proposed implication on the original hypotheses. Check
the hardest admissible regime and the closest relaxed counterexample.
Try the two most relevant compatible prior results. Substitute the whole
chain into the decision with constants, signs and error terms visible.
Report a proved gain, a demonstrated failure, or the exact unproved step.
Send the owner the section 6 record, including the evidence and remaining
uncertainty. Do not label an untested idea impossible.
~~~

**Prompt to the independent strategist**

~~~text
Spend 3–5 minutes on strategy. Do not audit algebra. Compare the old and
new full dependencies. Which unknown was eliminated? What cost returned
elsewhere? Would the strongest old counterexample still pass? Has a
combination been missed? Choose continue, redirect or close, with one
precise reason and the single result that would change your verdict.
Flag A, B or provisional C when supported by the record. Refer C to a
fresh independent reviewer before ending the campaign.
~~~
