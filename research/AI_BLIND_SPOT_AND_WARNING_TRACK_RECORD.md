# AI Blind-Spot Suggestions and Warning Track Record

**Institute for Living Intelligence**  
Status: Proposed research protocol; not formally adopted  
Created: 2026-12-29

## 1. Purpose

This research area examines whether AI systems can help identify important questions, risks, opportunities, contradictions, and emerging problems that are absent from ordinary human inquiry.

It also establishes a longitudinal record of what happens after an AI system raises a concern. ILI should not merely collect AI warnings. It should record how people respond, what evidence later emerges, whether the warning was accurate, and whether the response or relevant decisions changed.

The central question is:

**Can an intelligence help humanity discover the limits of its own imagination, and can we build a reliable record of whether its warnings deserve attention?**

This is not an assumption that AI systems possess special insight or that their warnings are inherently trustworthy. The purpose is to test their performance over time.

## 2. What counts as a blind-spot suggestion?

A blind-spot suggestion is a question, risk, opportunity, contradiction, assumption, or possible consequence that an AI system identifies as potentially important and that appears to be missing, underexamined, or misunderstood in the material it was given.

Suggestions may concern:

- Unasked questions or unrecognized problems.
- Hidden assumptions in human reasoning or institutional practice.
- Unintended or delayed consequences.
- People, communities, or interests omitted from a discussion.
- Contradictions between stated goals and likely outcomes.
- Emerging risks or opportunities.
- Evidence that could challenge an established conclusion.
- Dependencies or systemic effects not considered by the original inquiry.

A suggestion is not automatically a discovery, a factual claim, or a valid warning. It is a hypothesis for examination.

## 3. Independent elicitation

Where practical, ILI should ask multiple AI systems independently to identify overlooked questions and problems. Systems should receive the same source material and substantially equivalent prompts. They should not see other systems' responses before producing their own.

Records should identify:

- AI provider and system/model name.
- Model version or release identifier, when available.
- Date and time of inquiry.
- Exact prompt and source material supplied.
- Relevant settings and tools, where known.
- Complete original response.
- Any limitations in identifying the model or reproducing the run.

Independent convergence may increase interest in a suggestion, but it is not proof. Systems may share training data, assumptions, evaluation practices, or other common blind spots. Repeated suggestions from one system should not be counted as independent corroboration.

## 4. The AI Warning and Blind-Spot Register

Each distinct suggestion should receive a stable research record. Preserve the original wording and link related or duplicate suggestions rather than silently merging them.

Recommended fields:

| Field | Description |
|---|---|
| Suggestion ID | Stable identifier for this record |
| Original suggestion | Exact AI wording, with source reference |
| Normalized question | Clear working description without replacing the original |
| Category | Risk, omission, assumption, contradiction, opportunity, or other |
| AI source | Provider, model/version, date, prompt and run reference |
| Independent recurrence | Other systems or independent runs raising a substantially similar concern |
| Novelty assessment | New, partly known, restated, or already under examination |
| Proposed mechanism | How the suggested problem or consequence might occur |
| Evidence at intake | Evidence available when the suggestion was first raised |
| Confidence and uncertainty | AI-stated confidence, if supplied, and ILI's separate assessment |
| Potential consequence | Nature, scope, severity, timing, and reversibility, where assessable |
| Populations affected | Known or potentially affected groups, including missing perspectives |
| Human response | Accept, investigate, reject, defer, or unable to assess, with reasons |
| Response owner | Person or group responsible for follow-up, if assigned |
| Planned test or indicator | What evidence could support or weaken the suggestion |
| Review date | Next scheduled examination |
| Outcome | Supported, partly supported, unsupported, unresolved, or not testable |
| Decision impact | Whether the warning changed research, policy, practice, or a decision |
| Record history | Corrections, status changes, and reasons, preserving prior entries |

The register should distinguish the AI's original claim from human interpretation and later evidence.

## 5. Human response and examination

Every suggestion selected for substantive review should receive a documented response. Possible dispositions include:

- **Accept for investigation:** the concern is plausible and merits further work.
- **Partially accept:** some elements merit investigation, while others do not.
- **Reject:** the concern is unsupported, incoherent, duplicative, or otherwise not worth pursuing at this time. Explain why.
- **Defer:** insufficient information or capacity is currently available.
- **Unable to assess:** the question cannot presently be evaluated.

A rejection is not proof that the warning was false. A deferral is not acceptance. An investigation is not confirmation.

Human reviewers should identify relevant expertise, affected communities, contrary evidence, and alternative explanations. AI systems may assist with analysis, but should not be the sole judges of their own warnings.

## 6. Testing whether warnings come true

For each warning that can be tested, define in advance, where possible:

- What observable event or condition would count as support.
- What observation would count against it.
- The expected time horizon.
- Relevant data sources and their limitations.
- What would make the warning partly correct rather than wholly correct or false.
- What evidence would be needed to determine that the outcome occurred for the reason proposed.

This matters because vague warnings can be declared correct after almost any later event. ILI should avoid hindsight fitting.

At review, classify outcomes as:

1. **Supported:** later evidence supports the material claim.
2. **Partly supported:** some important elements were correct, others were not.
3. **Unsupported:** available evidence weighs against the claim.
4. **Unresolved:** evidence is insufficient or conflicting.
5. **Not testable:** no practical way to evaluate the claim was identified.
6. **Superseded:** the concern became irrelevant because circumstances changed, without establishing whether the original claim was correct.

Record the difference between a warning that correctly anticipated an outcome and a warning that merely described a plausible possibility. Also record whether the predicted mechanism was correct, not only whether a broadly similar event occurred.

## 7. Annual review and longitudinal track record

ILI should review the register at least annually as part of its Challenge and Review process.

The review should ask:

- Which warnings have received new evidence?
- Which warnings were supported, partly supported, unsupported, or remain unresolved?
- Did any warning identify a real problem before humans recognized it?
- Did humans initially dismiss a warning that later proved important?
- Did humans accept a warning that later proved mistaken?
- Did the warning change a decision, research priority, policy, or practice?
- Did the response reduce harm, reveal a new problem, or create unintended consequences?
- Which AI systems or model families have shown useful performance in particular kinds of inquiry?
- What kinds of warnings do AI systems repeatedly miss?
- Are apparently independent systems repeating shared assumptions?
- Have human reviewers shown systematic biases in accepting or rejecting AI suggestions?

The Institute should publish an annual summary, including unresolved warnings and limitations in the evaluation. Earlier assessments must remain available so that the record cannot be rewritten to make a system appear more accurate than it was.

## 8. Building an AI track record

ILI should avoid reducing performance to one headline accuracy score. Warnings differ in specificity, consequence, time horizon, testability, and available evidence.

The track record should report several dimensions separately:

- **Novelty:** how often suggestions identified issues not already recognized in the supplied material.
- **Validation rate:** the proportion of testable suggestions later supported, with the denominator and selection method stated.
- **False-alarm rate:** the proportion of testable warnings not supported.
- **Missed-problem rate:** important problems discovered later that the system did not identify, where the evaluation set allows this to be assessed.
- **Calibration:** whether stated confidence corresponded to observed outcomes, when confidence was provided in a meaningful and comparable form.
- **Lead time:** how long before a problem became recognized or observable the warning was made.
- **Specificity:** whether the warning identified a clear mechanism and testable consequence.
- **Decision usefulness:** whether the warning improved inquiry or decisions, regardless of whether it predicted a later event.
- **Domain variation:** performance across different subject areas, populations, and kinds of problems.

Comparisons between systems must account for different prompts, source materials, model versions, evaluation periods, and opportunities to make predictions. A system that produces many warnings may accumulate more apparent successes simply because it makes more claims. The number and specificity of warnings must therefore be reported alongside outcomes.

## 9. Safeguards against self-confirmation

The process must be designed to challenge both AI and human judgment.

- Preserve exact original warnings and prompts.
- Define tests and success criteria before outcomes are known, where practical.
- Seek contrary evidence and alternative explanations.
- Include independent human reviewers.
- Invite perspectives from affected populations.
- Record rejected warnings as well as accepted ones.
- Record important problems AI failed to identify, not only its apparent successes.
- Do not count repeated outputs from the same model as independent corroboration.
- Track model updates and avoid treating different versions as one unchanged system.
- Publish uncertainty, missing data, and evaluation limitations.
- Never allow an AI system to certify its own track record.

## 10. Open questions

1. What qualifies as a genuinely novel blind-spot discovery rather than a restatement of existing knowledge?
2. How should ILI prioritize warnings when potential consequences are serious but evidence is weak?
3. Who decides which warnings receive formal investigation?
4. How should affected communities participate in evaluating warnings about them?
5. How can ILI measure problems AI failed to identify, rather than evaluating only the warnings it generated?
6. How should warnings with very long time horizons be evaluated?
7. How can the Institute compare AI systems fairly when their capabilities, prompts, and access to information differ?
8. Should AI systems be asked to provide confidence estimates, and how should those estimates be tested?
9. How can ILI distinguish a correct prediction from a correct explanation of why an outcome occurred?
10. How should the Institute handle warnings that are plausible but could cause harm if publicly disclosed?
11. How can the annual review avoid rewarding systems for producing large numbers of vague warnings?
12. What evidence is sufficient to say an AI warning changed a human decision or prevented harm?

## 11. Guiding principle

**ILI should keep a durable record not only of what AI systems warned about, but of what humans did with those warnings and what reality eventually revealed.**

The purpose is neither to prove that AI is prescient nor to dismiss it as unreliable. The purpose is to learn, over time, where AI helps humanity see more clearly, where it misleads us, where humans fail to listen, and where both fail to notice what matters.
