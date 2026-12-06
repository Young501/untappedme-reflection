# LLM-powered Chat Platform

I worked on Seven AI during my engineering internship at Untapped Talent. It was part of the commercial UntappedMe platform, so the source code is private. This reflection focuses on how I handled topic changes, validated tool recommendations and restored conversations.

[Project overview](../README.md) / [Engineering tickets](../TICKETS.md#seven-ai)

## Overview

Seven AI explored how UntappedMe, a self-awareness and learning platform, could guide users through conversation. A user could ask a question, follow up and, where relevant, get a shortcut to an existing product tool.

## Business Challenge

A user asking about a subscription might next ask where to find a game or learning feature. Older context could help resolve a short follow-up, but it could also anchor a recommendation to an earlier topic. The chat needed to handle both cases and give users a way to return to a prior conversation.

## My Contributions

- Worked on Seven AI conversation behaviour, including contextual follow-ups, recommendation logic and a browser-local history experience.
- Defined the responsibilities of the model and application code in a structured-response iteration. I asked the model to judge ambiguity and propose a response, while the application bounded the candidate tools and validated the returned choices.
- Investigated missing conversation state using side-by-side in-memory and persisted snapshots. I also specified a visible waiting state and a collapsible history panel with create, resume and delete actions.
- Separated product-knowledge retrieval from the choice to recommend a tool. I used step-by-step diagnostics to see whether an irrelevant recommendation started with the question context, retrieved candidates or the final selection.

## Tech Stack

Next.js, React, TypeScript, Google Gemini and the Vercel AI SDK. Firebase supported platform services. The historical multi-conversation iteration used browser-local storage for resumable sessions.

## System Architecture

The existing team baseline streamed model text through the Vercel AI SDK. The later development iteration instead coordinated retrieval and a structured answer; the diagram shows that iteration, not a claim about a production release.

```mermaid
flowchart TD
    U[Chat client] --> A[Authenticated handler]
    A --> P[Model retrieval plan]
    P --> R[Product knowledge and eligible tool candidates]
    R --> G[Model structured response]
    G --> V[Application validates suggestions]
    V -->|Valid| O[Answer and shortcuts]
    V -->|No eligible action| F[Answer only]
    O --> U
    F --> U
    U <--> H[Browser-local history]
```

## Engineering Decisions

### One response contract

The earlier prototype generated text on the server and calculated recommendations independently in the browser. When the user pivoted from pricing to a game, the two decisions could disagree. I worked on a unified server response so the answer and action refer to the same request. The latest turn anchors a topic change; relevant earlier turns remain available for genuine follow-ups.

### The model proposes; the application constrains

The structured development iteration uses one model step to plan retrieval and another to compose the answer using available candidates. A theoretical single-call alternative could be faster, but would still require access to the right candidate information and output validation. The two-stage approach separates retrieval from composition at the cost of additional latency and failure handling.

The application limits recommendations to eligible candidates, removes duplicates and bounds the list. If the model proposes an unavailable option, the application can return an answer without that shortcut. These are product navigation recommendations, not unrestricted execution of external tools.

For diagnosis, I separated the conversation focus, retrieval candidates, model choice and final validated action. That helps identify whether the problem occurred before generation or after it.

### Local history and presentation

I worked on browser-local recovery of multiple conversations. This is a straightforward way to restore the experience in the same browser, but does not provide cross-device history by itself. I distinguished the existing SDK transport stream from waiting cues and progressive presentation of the later structured response.

I separately investigated profile-aware SFIA skill retrieval. The personalisation extension remained research.

## Technical Challenges

A user could refresh and still see history, then leave the chat route and return to an apparently empty screen. Comparing browser storage with in-memory state also showed a reply missing from a stored snapshot. The iteration consolidated writes around an explicit session update, saved the latest snapshot when leaving the view and waited for restoration before rendering the empty state. Older stored messages also needed safe defaults when new display fields were introduced.

## Outcomes

The development iteration demonstrated multi-turn conversations, relevant recommendations and recovery from local history. The original SDK streaming integration was a team baseline. The later structured iteration is documented as development work, not as a merged production release.

## Reflection

The most important error was treating an answer and a recommendation as if they could be independent. I would preserve the unified response and application-side validation even if the model orchestration were simplified.

I would compare a single structured call with a two-stage planner/composer using a small evaluation set: a topic pivot, a short follow-up, a knowledge-only request and an ambiguous request. The comparison should separately measure relevance, invalid suggestions, latency and model cost. A simpler path is worthwhile if it preserves behaviour; no such benchmark is claimed here.

If conversation history needed to follow users across devices, I would assess server-side storage, access control, retention and deletion before replacing local recovery. That changes privacy responsibilities as well as persistence. I would keep waiting feedback independent from transport streaming so users are not misled about whether a response is actually complete.
