# UntappedMe — Engineering Reflection

During my engineering internship at Untapped Talent, I worked on UntappedMe’s Seven AI assistant, Learning Centre and core platform features. The application was built for the company’s commercial product, so its source code remains private. This reflection covers my decisions around conversational recommendations, course delivery and keeping platform state useful across sessions.

[Seven AI — engineering notes](docs/seven-ai.md) · [Learning Centre — engineering notes](docs/learning-centre.md) · [Engineering work log](TICKETS.md) — [SEVEN-02](TICKETS.md#seven-02), [SEVEN-03](TICKETS.md#seven-03), [SEVEN-09](TICKETS.md#seven-09), [LCTR-03](TICKETS.md#lctr-03), [LCTR-06](TICKETS.md#lctr-06), [LCTR-08](TICKETS.md#lctr-08).

[Other platform workflows](TICKETS.md#platform-workflows) cover account verification, directory and organisation workflows, bookings, SFIA skill ordering and currency display.

## My role

- Worked on conversational context, model-led retrieval, validated tool recommendations and local conversation recovery in the Seven AI development iteration.
- Built staff course and catalogue workflows and connected them to learner-facing pages.
- Built uploaded-video viewing, saved progress, resume and timestamped notes, and worked on reading completion, quiz checkpoints and certificate integration.
- Contributed account, directory, organisation, booking and profile workflows, documented in the work log.

**Stack:** Next.js, React, TypeScript, Firebase, Bun, Google Gemini and Vercel AI SDK.

## Two important system boundaries

```mermaid
flowchart TD
    U[Learner chat] --> A[Conversation use case]
    A --> P[Retrieval planning and response]
    P --> G[Gemini]
    P --> V[Application validation]
    V --> U
    U <--> H[Local conversation history]
    S[Staff editor] --> C[Catalogue use cases]
    C --> F[(Course content)]
    F --> W[Learner viewer]
    W --> B[Progress and assessment use cases]
    B --> J[(Persisted progress)]
    J --> Q[Certificate eligibility]
```

The chat path describes the structured-response development iteration; the existing team SDK streaming path is a separate baseline. The learning path represents the learner and staff features described in the work log.

## Design decisions that changed the product

### Seven AI: keep the answer and recommended action together

Originally a server-generated reply could address a new question while a browser-side rule still suggested something from the previous topic. I worked on a unified response contract so both outputs use the same interpretation of the conversation.

The structured iteration separates retrieval planning from answer generation. The model suggests what context to retrieve and which product tools may be relevant; application code restricts the eligible results and validates the suggestions. A useful reply can still be returned without an action. This avoids giving the model responsibility for expanding its own set of permitted product actions.

The cost is an additional model call and a new failure boundary. I also distinguished waiting feedback and progressive presentation of a completed answer from actual transport streaming. The later iteration is not represented as a production deployment.

### Learning Centre: treat the catalogue and progress as separate concerns

A staff member may want to feature a course without creating another copy of its content. I used separate catalogue responsibilities for courses, sections, series and placement. That makes curation more flexible while increasing the relationships the application needs to maintain.

For uploaded videos I saved progress at intervals and on pause or completion, rather than writing every player event. The server uses the configured completion rule. The viewer waits for media metadata before restoring the position and supports timestamped notes across lessons. Quiz checkpoints are distinct from scored submissions.

The key trade-off is between write frequency, resume accuracy and recovery after interruption. The uploaded-video path and the team's separate YouTube completion work should not be conflated.

## Outcomes and contribution boundaries

The Learning Centre learner integration was merged, including catalogue access, uploaded-video progress, resume and timestamped notes. Seven AI demonstrated contextual responses, tool shortcuts and conversation recovery during development. Its final integration and production release are not asserted. The existing baseline chat UI and later YouTube completion work are team contributions, as detailed in the work log.

## Reflection

For Seven AI, I would evaluate a simpler single-model-call path against the two-stage approach instead of assuming more orchestration is always better. Straightforward questions may not need the extra step. The decision should be driven by action relevance, fallback behaviour, latency and cost on representative topic changes. I would keep model suggestions bounded regardless of the orchestration pattern.

For the Learning Centre, I would define update intent explicitly at the API boundary and treat publish-state changes as application-level operations. Moving the cascade out of the browser and fixing optional-field clearing taught me that a correct UI state is not enough if the persisted state has different semantics. At higher usage I would measure progress writes and choose an appropriate checkpoint policy, with separate recovery tests for each lesson type.

The linked engineering notes go deeper into these two areas. Other platform features remain in the work log rather than competing with them on this landing page.
