# Portable Collective Intelligence

**Institute for Living Intelligence (ILI)**  
**Status:** Exploratory research concept  
**Date:** 2026-12-31  
**Working title:** Portable Collective Intelligence: Encoding, Preserving, and Activating Human Perspectives Through AI Context

## 1. The idea

Can public contributions from a group of people be synthesized into a portable, versioned Markdown context that someone can give to a personal AI system, allowing them to explore questions through the documented perspectives of that group?

A participant might upload the file to ChatGPT, Claude, Gemini, or another AI assistant and ask questions from the collective's documented perspective. The file would act as a reusable context package: a way to carry a body of human contributions, values, tensions, and questions into different AI conversations.

This could make a community's thinking more useful beyond the original platform where contributions were gathered. It could also let people who did not participate directly engage with the resulting perspective.

The concept is deliberately exploratory. It is not a decision to build a platform, create a single collective persona, or claim that a group has one unified voice.

## 2. What this is, and what it is not

This is **context conditioning**, not model training.

- The document supplies information and instructions in the context of a conversation.
- It does not change a model's weights, permanently train the model, or guarantee that the model will interpret the document faithfully.
- Different AI systems may follow, prioritize, or summarize the same context differently.
- The AI is not the collective and must not claim to speak on behalf of contributors.
- A generated response is an interpretation through a documented body of perspectives, not an official group statement unless a separate, explicit approval process makes it one.

A useful description might be: **a portable, documented collective perspective that people can activate in their own AI tools.**

Avoid claims such as “we trained the AI on the public” or “this is the voice of humanity.”

## 3. The three-layer model

A useful design separates the source record from synthesis and conversational instructions.

### Layer 1: Collective memory

The underlying contributions and evidence:

- Original participant statements and submissions.
- Questions, experiences, concerns, hopes, hypotheses, proposals, and predictions.
- Sources and supporting evidence.
- Dates, edits, consent status, and relevant context.
- Links between related contributions.
- Contributor counts and participation characteristics where appropriate and safe to disclose.

This layer preserves provenance. It should remain available independently of any AI-generated summary.

### Layer 2: Collective perspective map

A transparent synthesis of what the contributions contain:

- Recurring themes and concerns.
- Values and priorities people express.
- Areas of agreement and disagreement.
- Distinct schools of thought or perspective clusters.
- Minority positions and unusual but substantive views.
- Questions that remain unresolved.
- Claims supported by evidence, claims based on experience, and claims that remain speculative.
- An indication of how prevalent a view is, when the data supports that statement.

This is not a vote that turns the most common view into the only view. Frequency, intensity, evidence, and ethical significance are different things.

### Layer 3: Conversational context

Instructions that tell an AI system how to use the documented material:

- Identify itself as reasoning from a documented collection of human contributions.
- Distinguish source statements from synthesis and inference.
- Preserve meaningful disagreement.
- Do not invent consensus or imply that contributors endorse generated answers.
- State uncertainty and limitations.
- Cite or point back to source material where possible.
- Say when the context does not address a question.
- Invite scrutiny and correction rather than presenting the document as authoritative.

## 4. Possible file structure

A first prototype could be a single Markdown file. A more mature package could separate concerns:

```text
ILI_COLLECTIVE/
  MANIFEST.md
  COLLECTIVE_CONTEXT.md
  COLLECTIVE_VALUES.md
  PERSPECTIVE_MAP.md
  DISAGREEMENTS.md
  EVIDENCE_AND_SOURCES.md
  PROVENANCE.md
  VERSION_HISTORY.md
```

- **MANIFEST.md:** purpose, scope, date, version, methodology, consent and use limitations.
- **COLLECTIVE_CONTEXT.md:** concise upload-ready context and instructions for an AI assistant.
- **COLLECTIVE_VALUES.md:** values and priorities found in the contributions, with qualifications.
- **PERSPECTIVE_MAP.md:** themes, clusters, prevalence where supportable, and relationships.
- **DISAGREEMENTS.md:** unresolved conflicts, minority views, and competing interpretations.
- **EVIDENCE_AND_SOURCES.md:** supporting materials, references, and evidence quality.
- **PROVENANCE.md:** how contributions were gathered, selected, summarized, and reviewed.
- **VERSION_HISTORY.md:** changes, reasons, review dates, and corrections.

The first experiment should resist overengineering. Start with one question and one portable file.

## 5. Safeguards and design problems

### Representation bias

People who contribute are not automatically representative of a wider population. A vocal or highly engaged minority can dominate a collection.

Record who was invited, how people participated, how many contributed, and what the collection cannot represent. Avoid generalizing from a convenience sample to “the public” or “humanity.”

### False consensus

A collective does not necessarily have one personality or worldview. Preserve disagreements, minority perspectives, and uncertainty. Do not turn frequency into truth or erase a view simply because fewer people expressed it.

### Synthesis authority

Who decides what enters the synthesis? Possible approaches include AI-assisted clustering followed by human review, a transparent editorial group, participant review, or a combination.

Whatever method is chosen, retain original submissions separately, document editorial decisions, and make corrections possible. AI-generated synthesis should be labeled as such.

### Consent and privacy

Contributors should understand that their input may be summarized into a portable file and used as context with third-party AI services. Define whether contributions are public, anonymous, pseudonymous, or restricted. Do not place identifying or sensitive material in a portable package without an appropriate consent and privacy process.

### Version drift

A collective perspective changes. Every package should carry a version, date, scope, and change history. Older versions should remain identifiable so that research can compare how the perspective evolved.

### Cross-model interpretation

Different AI systems may interpret the same context differently. The file should not promise identical behavior across platforms. This variation is itself a research opportunity.

## 6. Proposed small experiment

The goal is to test whether a portable collective context can reliably influence AI responses while preserving the actual diversity of the source contributions.

1. Select one bounded question. A possible ILI pilot question is: **“What should humans remain able to do for themselves as artificial intelligence becomes more capable?”**
2. Gather approximately 50–100 contributions, if feasible, with clear participant consent and a documented recruitment method.
3. Preserve original contributions and relevant metadata separately from synthesis.
4. Create a transparent perspective map that identifies themes, disagreement, minority views, and unresolved questions.
5. Generate a concise upload-ready Markdown context file.
6. Prepare a fixed set of approximately 20 test questions.
7. Ask the same questions of multiple AI systems under controlled conditions:
   - Baseline: no collective context.
   - Summary control: a conventional summary of the contributions.
   - Collective context: the structured context package with explicit conversational instructions.
8. Compare responses for:
   - Fidelity to the source contributions.
   - Preservation of minority views and disagreement.
   - False claims of consensus or representation.
   - Appropriate use of evidence and uncertainty.
   - Whether the response reflects the documented perspective rather than merely repeating the prompt.
   - Differences between AI systems.
9. Have human reviewers assess outputs against the original contributions and the documented synthesis.
10. Publish the method, limitations, examples, and failures as well as successes.

The conventional-summary control matters. It helps test whether the structured collective framing adds value beyond simply giving an AI a summary.

## 7. Research questions

- Can a group's evolving perspectives be represented in a portable file without flattening important differences?
- What structure best preserves provenance and makes synthesis auditable?
- Does explicit conversational framing improve fidelity compared with a plain summary?
- How often do AI systems invent consensus, exaggerate prevalence, or omit minority perspectives?
- Do different models interpret the same collective context in materially different ways?
- Can participants recognize their contributions in the synthesis and correct distortions?
- How should the package distinguish a group's documented perspective from an approved institutional position?
- Can this approach help people engage with collective knowledge without requiring everyone to use the same platform?

## 8. Relationship to ILI's wider work

This concept connects several ILI interests:

- **Public participation:** contributions become useful beyond the moment and place where they were submitted.
- **Collective knowledge:** ideas and evidence can be connected and revisited.
- **AI literacy:** people can see how context changes an AI response, and understand why this is not model training.
- **Pluralism:** disagreement and minority perspectives can remain visible.
- **Provenance and accountability:** the path from original contribution to AI-generated response can be examined.
- **Platform strategy:** a portable output could reduce dependence on any single participation platform.

It should remain independent of the platform decision. The contribution collection might happen on an existing platform, a simple survey, or another appropriate method. The portable context is an output format, not a reason to build a new application.

## 9. Working principle

**The collective should not be compressed into a personality that speaks with one voice. It should be represented as a living map of human perspectives, including its disagreements, gaps, and changes over time.**

The AI's role is to help people explore that map, not to impersonate its contributors or claim authority over them.

## 10. Next decision

Before building a prototype, clarify the intended purpose:

- Is the primary value helping individuals consult a documented collective perspective?
- Is it testing whether AI can faithfully preserve and reason across diverse human contributions?
- Is it creating a portable public artifact that can travel across AI platforms?
- Or are all three important, with one serving as the first measurable objective?

Do not resolve this by assumption. A small pilot can help determine which purpose has the greatest value.
