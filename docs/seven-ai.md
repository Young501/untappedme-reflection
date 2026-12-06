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

```mermaid
flowchart LR
    U[Chat interface] --> A[Authenticated chat handler] --> S[Conversation use case] --> G[Gemini adapter]
    G --> U
    U <--> H[Browser-local conversation history]
    S -. Structured-response iteration .-> R[Tool and knowledge retrieval]
```

The project snapshot contains an SDK-based streaming path. A separate iteration documented in the development chats used retrieval planning followed by a structured response. Its staged waiting cues and progressive display are described here as presentation behaviour. The release status of that iteration is still under review.

## Engineering Decisions

In the first prototype, the server generated the text while the browser calculated the tool suggestions separately. I chose one response contract for both so the answer and the shortcuts could stay in agreement. I also used the latest turn to anchor tool recommendations and brought recent history in selectively for genuine follow-ups. In the structured-response iteration, the model planned what to look up and generated a reply from retrieved candidates. The service checked suggested identifiers and could return an answer without a shortcut. Two model steps added latency and failure points, so the interface showed that a request was still being processed.

I separately investigated how existing SFIA retrieval could use skills and experience to rank assessment suggestions. That investigation defined where personalisation could enter the flow. The profile-aware extension remained a research proposal.

## Technical Challenges

A user could refresh and still see history, then leave the chat route and return to an apparently empty screen. Comparing browser storage with in-memory state also showed a reply missing from a stored snapshot. The iteration consolidated writes around an explicit session update, saved the latest snapshot when leaving the view and waited for restoration before rendering the empty state. Older stored messages also needed safe defaults when new display fields were introduced.

## Outcomes

The iteration demonstrated multi-turn conversations, relevant shortcuts and recovery from browser history.

The final branch, rollout and usage are unverified.

## Reflection

- **Diagnose incorrect recommendations at each stage.** I would keep examples for a company question, a pricing-to-game pivot, a short follow-up and the ambiguous word “plan”. For each, I would check the retrieval topic, candidates, validation result and visible action. Reading the generated answer alone can miss a wrong shortcut.
- **Measure feedback and test recovery separately.** I would capture time to the first visible waiting state and time to the full answer. Refresh, rapid conversation switching and older stored formats would be regression cases before deciding on cross-device history and its deletion rules.
