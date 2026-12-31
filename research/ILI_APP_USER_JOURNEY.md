# ILI App User Journey
## A Story-Led Walkthrough and Provisional Interaction Model

**Status:** Exploratory product concept / working draft  
**Date:** 2026-12-31  
**Relationship:** Companion to `research/ILI_COLLABORATIVE_INFRASTRUCTURE.md` and `research/A_PLACE_AT_THE_TABLE_PSA.md`  
**Not yet:** Approved requirements, final UX design, technical architecture, or implementation commitment.

## Why this document exists

The ILI application should be understandable through the experience of an ordinary person using it. Rather than beginning with database entities, screens, or technical architecture, this document tells a user story and then translates each moment into provisional application behavior.

The guiding question is:

> Can an ordinary person arrive with a question or a little curiosity, find a welcoming conversation, contribute something meaningful, and see how their contribution becomes part of a larger body of shared understanding?

The interface should feel familiar and approachable, with the low-friction discovery and participation of a social platform. Underneath that friendly surface, the system should support durable knowledge, source provenance, multiple perspectives, disagreement, and continued inquiry.

The story below is illustrative. It does not establish that any feature is already built or approved.

## The user story: The plumber has a question

Meet Ray. Ray is a retired plumber. He is comfortable using a phone and browsing the internet, but he does not think of himself as a technology expert. He has heard plenty about artificial intelligence. Some of it sounds exciting. Some of it sounds alarming. He is not sure what to believe.

One evening he sees a short ILI public-service video. The line that stays with him is:

> Everyone has a piece of the picture.

He visits the ILI site.

### Scene 1: The front door

Ray arrives at a welcoming home page. It does not greet him with a wall of institutional language, a technical glossary, or a demand to choose a specialist role.

He sees:
- A plain-language explanation of what the place is for.
- Questions people are exploring.
- Topics he can browse.
- A clear invitation to ask, contribute, or simply look around.
- Community expectations and privacy information in accessible language.

**The experience should say:** You belong here. You do not need to be an expert.

**Provisional system behavior**
- Present a readable public landing page.
- Allow meaningful browsing before requiring registration, where privacy and abuse controls permit.
- Offer accessible topic discovery and search.
- Explain how contributions are used, displayed, retained, and moderated.
- Make the next step obvious without pressuring the visitor.

### Scene 2: Something catches his attention

Ray sees a question:

**"How might AI change the way essential services work?"**

He opens it. He sees a short, neutral introduction, followed by contributions from people with different experiences. A nurse describes hospital workflows. An engineer discusses reliability. A student asks whether automation could make services harder to access. Someone who works in utilities raises infrastructure concerns.

Ray recognizes something from his own working life: when a system fails, the people who depend on it may not know what happened, and the people fixing it may not have the information they need.

He realizes he has something useful to add.

**Provisional system behavior**
- Display a question as a continuing inquiry, not merely a disposable post.
- Show original contributions with author attribution and timestamps, subject to user privacy choices.
- Make it easy to distinguish personal experience, questions, evidence, interpretation, and proposed solutions.
- Let readers follow the question or topic.
- Preserve disagreement rather than flattening it into a single consensus.

### Scene 3: Ray contributes

Ray writes:

"I worked on plumbing and building systems for decades. When something automated fails, the person using it often has no idea what is wrong or how to get help. If AI is going to be used in essential services, there needs to be a clear way for a human to understand what's happening and take over when necessary."

He does not need to select an academic category or know the perfect terminology. He can write naturally. The interface may offer optional prompts to help him add context, but should not turn contribution into paperwork.

**Provisional system behavior**
- Provide a simple contribution composer.
- Allow plain-language text and optional supporting links or attachments.
- Offer optional contribution labels, such as experience, question, evidence, interpretation, or proposal.
- Explain that labels help organize material and do not determine its worth.
- Preview the contribution and its visibility before submission.
- Provide edit and correction paths while preserving a transparent revision history where appropriate.
- Apply clear moderation and reporting processes.

### Scene 4: Other people build on it

A nurse replies that human override is important in clinical settings. An engineer asks what a reliable override would require. Another participant disagrees, arguing that too much human intervention could make a system less reliable.

Ray can respond. He can ask a follow-up question. He can learn from people whose experience differs from his.

The conversation becomes more useful because different people are examining the same issue from different angles.

**Provisional system behavior**
- Support threaded replies and direct references to earlier contributions.
- Allow participants to ask clarifying questions and respectfully challenge claims.
- Make disagreement visible without turning it into a popularity contest.
- Provide reporting, moderation, blocking, and safety controls.
- Support notifications that users can control.

### Scene 5: The system helps connect the dots

As the conversation grows, the platform may identify related questions, recurring themes, unresolved issues, and competing perspectives.

For example, it might suggest that Ray's contribution is related to discussions about:
- Human oversight in automated services.
- Explainability and transparency.
- Emergency fallback procedures.
- Accountability when automated systems fail.

An AI-assisted summary could say:

"Participants have raised three recurring concerns: knowing when an automated system has failed, having a clear human escalation path, and identifying who is accountable. There is disagreement about how much human intervention should be required."

The summary links back to the original contributions. It is clearly labeled as AI-assisted, not presented as a statement that everyone agrees with. Participants can challenge or correct it.

**Provisional system behavior**
- Suggest related questions and topics, with an explanation of why they appear related.
- Generate optional summaries of long discussions.
- Link every synthesized point back to its supporting original contributions.
- Distinguish direct participant statements from AI-generated interpretation.
- Show uncertainty, disagreement, missing evidence, and minority perspectives.
- Allow users to flag inaccurate or misleading synthesis.
- Never silently replace original contributions with an AI summary.

### Scene 6: The conversation becomes part of something lasting

A week later, Ray returns. The conversation has developed. New evidence has been added. A participant has proposed a possible design principle. Another has challenged it. The original question remains available, and related discussions are connected.

Ray sees that his contribution is still there and that someone has built on it. He may have changed his mind about part of the issue. He may have learned something. He may have helped someone else notice a problem they had not considered.

He has not been asked to agree with everyone. He has been given a meaningful way to participate.

**Provisional system behavior**
- Preserve the question and its contribution history.
- Display changes, updates, and corrections transparently.
- Connect related discussions without erasing their separate contexts.
- Support ongoing questions that evolve over time.
- Make it possible to revisit a discussion and understand how its shared knowledge developed.

## The experience in one continuous path

```text
Hear about ILI
    |
    v
Arrive at a welcoming public front door
    |
    v
Browse questions, topics, and conversations
    |
    v
Find a question that matters
    |
    v
Read different perspectives
    |
    v
Contribute a question, experience, idea, evidence, or proposal
    |
    v
Other people respond, challenge, and build on it
    |
    v
System suggests connections and optional AI-assisted synthesis
    |
    v
People review, correct, and develop the shared understanding
    |
    v
Return later and continue the inquiry
```

## Provisional pseudo-code

This is behavioral pseudo-code, not a technical specification. It describes the intended experience without committing to a programming language, database, framework, or architecture.

```text
function visit_ILI(visitor):
    show_welcome_and_plain_language_purpose()

    explain_participation_privacy_and_community_rules()

    allow_browsing_public_questions_and_topics()

    if visitor.selects_question:
        show_question_context()
        show_original_contributions()
        show_distinct_perspectives_and_disagreements()
        offer_related_questions()

    if visitor.wants_to_contribute:
        if visitor.is_not_signed_in:
            offer_low_friction_account_or_guest_path_if_supported()

        contribution = collect_plain_language_input()

        optionally_label_contribution_type(contribution)
        optionally_attach_sources_or_context(contribution)

        show_visibility_and_submission_preview()

        if visitor.confirms:
            save_original_contribution_with_provenance()
            make_contribution_available_under_published_rules()
            notify_relevant_participants_if_they_opted_in()

    as_discussion_develops:
        allow_replies_questions_and_challenges()
        preserve_original_contributions_and_revision_history()
        suggest_related_questions_and_topics()

        if AI_assistance_is_enabled:
            create_labeled_summary_or_theme_analysis()
            link_synthesized_claims_to_original_contributions()
            expose_uncertainty_and_disagreement()
            allow_human_review_correction_and_challenge()

    when_visitor_returns:
        show_followed_questions_and_meaningful_updates()
        let_visitor_continue_or_explore_something_new()
```

## Experience principles

1. **Approachable outside, rigorous underneath.** The interface should feel familiar and welcoming. The system should still preserve provenance, context, disagreement, and evidence.
2. **Curiosity is a valid starting point.** People do not need a polished question, expertise, or a proposed solution.
3. **No credential hierarchy.** Professional expertise matters, but lived and practical experience can reveal things formal expertise misses.
4. **Participation is not endorsement.** Reading, contributing, disagreeing, and following a question must not imply agreement with ILI or other participants.
5. **AI assists; it does not become the author of the community's conclusions.** Generated summaries and classifications must be labeled, reviewable, and traceable to source material.
6. **Original contributions matter.** Synthesis must not replace the underlying voices.
7. **A feed is not the knowledge base.** Social discovery can help people find conversations, but the long-term value lies in preserving and connecting inquiry.
8. **People control their participation.** Notifications, profile visibility, contribution visibility, and privacy choices need clear controls.
9. **Disagreement is useful information.** The system should make differences understandable, not hide them to manufacture consensus.
10. **Do not make the first version enormous.** Test one complete question-to-shared-understanding cycle before building a broad platform.

## The smallest demonstration

A first prototype could demonstrate only one complete loop:

1. A visitor discovers one public question.
2. They read several different contributions.
3. They add a plain-language contribution.
4. Another participant responds.
5. The system suggests one related contribution or produces one clearly labeled summary.
6. The original contributions remain visible and traceable.
7. The visitor can return and see what changed.

The prototype's purpose is to test whether this interaction helps people collectively develop a more complete understanding than disconnected conversations would. It is a learning instrument and may be discarded after the lessons are captured.

## What this story does not decide

The walkthrough intentionally leaves these matters open:
- Whether visitors can contribute without creating an account.
- Identity verification, pseudonyms, and profile design.
- Moderation staffing, policies, and appeals.
- Privacy, retention, deletion, and public archive rules.
- How sources and evidence are evaluated.
- How AI-generated summaries are reviewed and corrected.
- How topics are created, merged, split, and governed.
- How the system handles harmful content, harassment, misinformation, and coordinated manipulation.
- Which features belong in the prototype versus a later system.
- Whether to build, adapt, or integrate existing platforms.

These require research, public-interest governance, user testing, and technical evaluation. The story is a way to make the questions visible, not a substitute for resolving them.

## Primary experience test

> Can a person with no institutional affiliation and no specialist credentials arrive with curiosity, contribute something meaningful, and see how that contribution helps a wider group understand a question more completely?

A successful experience should make the participant feel welcomed, respected, heard, and able to return—not merely counted as a user.

## Guiding principle

> Make it easy for people to join the conversation. Make it possible for the conversation to become lasting shared knowledge.

**ILI will preserve what it learns, not necessarily what it builds.**
