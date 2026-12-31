# ILI Film Production Plan
## AI-First Prototypes and Professional Handoff

**Status:** Exploratory production plan  
**Date:** 2026-12-31  
**Related work:** [A Place at the Table PSA](A_PLACE_AT_THE_TABLE_PSA.md) · [ILI App User Journey](ILI_APP_USER_JOURNEY.md)  
**Purpose:** Establish a low-friction way to prototype the two ILI films, evaluate creative choices, and prepare a professional production handoff without requiring the project initiator to become a video-production specialist.

## 1. Production approach

Use an **AI-first, human-directed workflow**:

1. Create a rough visual prototype quickly using generative tools.
2. Review story clarity, emotional effect, pacing, character continuity, and interface credibility.
3. Revise the creative direction and lock a production brief.
4. Outsource final production when the concept is sufficiently tested.

The project initiator's role is creative director and reviewer: make high-level choices, react to prototypes, and approve direction. AI assistance should handle much of the shot planning, prompt development, narration drafts, continuity documentation, and iteration. A professional producer/editor can handle final craft, sound, finishing, accessibility, and delivery.

Do not make learning a complex editing or compositing workflow a prerequisite.

## 2. Two distinct prototypes

### Film A: A Place at the Table

- Target runtime: 60 seconds.
- Purpose: Test whether the invitation feels human, inclusive, credible, and emotionally engaging.
- Prototype: A rough complete commercial, not just a collection of attractive clips.
- Key risks: inconsistent generated people, generic advertising language, pacing that overwhelms the message, and interface imagery that implies a product already exists.
- Ray, the retired plumber, is the emotional anchor, but must not be portrayed as a caricature or as more deserving than the other participants.

### Film B: Ray's Journey

- Target runtime: exploratory; determine through testing.
- Purpose: Show an ordinary person discovering a question, reading different perspectives, contributing, receiving responses, and seeing an AI-assisted synthesis that remains traceable to original contributions.
- Prototype: AI-generated cinematic footage combined with a real, clickable interface prototype for any interaction shown on screen.
- Key risk: a beautiful walkthrough that depicts functionality the prototype does not actually support.
- The user journey remains provisional. ILI may ultimately promote or support an existing collaboration platform rather than build a new one. The film must not imply a build commitment before the platform landscape review is complete.

## 3. Initial production experiment

Begin with a compact Ray character reference before generating multiple moving shots.

Suggested first visual test:
- 0–4 seconds: Ray working at a familiar garage workbench.
- 4–7 seconds: He pauses, thinking.
- 7–10 seconds: He notices something on his phone.
- No dialogue in this test. Evaluate appearance, naturalism, lighting, expression, and continuity.

Approve Ray's reference appearance before using him across both films. Maintain a character sheet with age range, facial features, hair, clothing, posture, environment, lighting, and camera language. Avoid changing multiple variables at once.

## 4. Candidate applications and services

These are candidates to evaluate, not endorsements or purchasing decisions. Product capabilities, pricing, access, and commercial-use terms change. Verify current terms before committing.

| Application | Potential role | Why consider it | Caution |
|---|---|---|---|
| **Runway** | Generative video and creative production workflow | Strong candidate for reference-led shots, character continuity, shot iteration, and editing in one workspace | Test consistency, usable clips per credit, and the exact plan's commercial terms |
| **Google Flow / Veo** | Generative video and scene creation | Candidate for naturalistic cinematic footage and generated audio; worth testing against the same Ray reference | Access, clip limits, audio controls, and commercial terms vary by product and plan |
| **Kling AI** | Generative video | Candidate for realistic motion, reference-led character shots, and multi-shot sequences | Verify exact model, plan, output rights, watermarks, and commercial-use terms |
| **Adobe Firefly** | Generative video and Adobe workflow integration | Worth considering where a more rights-conscious commercial workflow and handoff to Adobe editing tools matter | Confirm the current model, generation limits, and terms for any partner model |
| **Higgsfield** | AI video production studio | Candidate for cinematic camera control and character-led visual sequences | Check model choice, credit costs, and exact commercial terms |
| **Luma Dream Machine** | Image-to-video and cinematic b-roll | Candidate for animating approved still references and creating atmospheric cutaways | Test character stability and control over specific actions |
| **Pika** | Short-form effects and stylized clips | Useful for quick visual experiments or social cutdowns | Less likely to be the primary tool for a grounded, character-led narrative |
| **Adobe Premiere Pro** | Professional editing and finishing | Established handoff destination for a professional editor | Not necessary for the project initiator to learn |
| **DaVinci Resolve** | Editing, color, audio, and finishing | Strong professional finishing option; free version may be sufficient for some work | Powerful but has a learning curve; likely best used by an editor |
| **ElevenLabs** | Voice generation and narration experiments | Useful for testing narrator tone and timing before hiring a voice actor | Confirm voice rights, consent requirements, and commercial terms |
| **Descript** | Script-based audio/video editing and transcription | May simplify narration revisions, transcripts, and rough assembly | Evaluate whether its editing model fits the chosen production workflow |
| **Canva** | Titles, end cards, simple layouts, and social adaptations | Accessible for lightweight graphics and versioning | Not a substitute for cinematic production or professional finishing |
| **Figma** | Interface and storyboard design | Useful for screen layouts, clickable flows, and reviewable design files | Separate from the video-generation workflow; do not treat mockups as working product behavior |

**Not on the current shortlist: OpenAI Sora.** Its web/app experience and API were discontinued in 2026, so it should not be treated as an available production option.

### Selection principle

Do not subscribe to several video services at once. Select at most two candidates for a short controlled test using the same Ray reference and shot prompt. Compare:
- Character and scene consistency.
- Natural human movement and facial expression.
- Prompt controllability and revision effort.
- Output resolution and clip duration.
- Generation speed and predictable cost.
- Watermarks, licensing, privacy, and commercial-use terms.
- Ability to export assets for a professional editor.

Choose the tool that produces the most usable footage with the least friction, not the one with the most impressive demo reel. Evaluate cost per *usable* clip, not merely subscription price or advertised credit count.

## 5. What ILI can prototype internally

A basic **clickable web prototype** can be produced as a lightweight HTML/CSS/JavaScript artifact. It can demonstrate navigation and a small end-to-end journey, such as:
1. Landing page.
2. Browse questions.
3. Open a question and read several contributions.
4. Add a contribution.
5. View a reply.
6. View a clearly labeled AI-assisted summary linked to the original contributions.

This can be built without a production backend. It would be a demonstrator, not a secure public service: no real accounts, durable database, moderation operations, privacy guarantees, or production AI pipeline unless separately engineered.

The interface mockup work is a **separate workstream** from film production. Its purpose is to decide what the application screens actually look like and how a visitor moves among them. The clickable prototype can later provide real screen behavior for Film B, avoiding fabricated interface footage.

A visual screen mockup and a functioning clickable prototype are related but different deliverables:
- **Screen mockups:** establish layout, typography, visual hierarchy, content density, and visual identity.
- **Clickable prototype:** tests navigation and interaction using representative content.
- **Production application:** requires engineering, security, privacy, moderation, operations, and governance decisions.

## 6. Professional production handoff

Once the AI prototype is approved, prepare a handoff package containing:
- Final script and timed narration.
- Shot list and storyboard.
- Approved character reference and continuity notes.
- Visual references and approved generated assets.
- Interface capture plan and prototype build/version.
- Music and sound direction.
- Editing and pacing notes.
- Captions, transcript, accessibility requirements.
- Required aspect ratios and deliverable specifications.
- Consent, releases, asset provenance, and licensing records.

The final production vendor should be asked to quote against a defined package rather than an open-ended concept.

## 7. Guardrails

- Label synthetic actors and illustrative scenes appropriately where viewers could otherwise infer they are real participants.
- Do not fabricate testimonials, membership numbers, or evidence of impact.
- Do not show proposed features as operational unless they work in the demonstrated prototype.
- Use a real website and call to action only when the destination is ready.
- Obtain appropriate permissions and releases for human performers, voices, music, and third-party assets.
- Preserve source files and document significant AI-generated assets and revisions.
- Keep the first phase exploratory. Do not let a prototype quietly become a commitment to build a full application.

## 8. Immediate sequence

1. Approve a first Ray character reference.
2. Test a short Ray motion sequence in one or two candidate video tools.
3. Create a rough complete 60-second PSA.
4. Separately define the app's screen-by-screen visual language and clickable user journey.
5. Use the clickable app prototype as the source of truth for any interface shown in Film B.
6. Review both prototypes and decide what should be revised, outsourced, or abandoned.

**Guiding principle:** Use AI to make the first version cheap to change. Use human judgment to decide what deserves to become real.
