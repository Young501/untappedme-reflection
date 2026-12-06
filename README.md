# UntappedMe — Engineering Reflection

During my engineering internship at Untapped Talent, I worked on UntappedMe’s Seven AI assistant, Learning Centre and core platform features. The application was built for the company’s commercial product, so its source code remains private. This reflection covers my decisions around conversational recommendations, course delivery and keeping platform state useful across sessions.

- [Seven AI](docs/seven-ai.md) · Conversational guidance and relevant tool recommendations.
- [Learning Centre](docs/learning-centre.md) · Staff course management, video lessons, quizzes and certificates.
- [Platform workflows](TICKETS.md#platform-workflows) · Account verification and recovery, directory search, organisation settings, bookings, profile skills and price display.
- [Engineering tickets](TICKETS.md)

## My Contributions

- Worked on conversational context, model-led retrieval, valid tool recommendations and browser-local history in the Seven AI iteration.
- Built staff workflows for courses, series, sections and featured items, and connected this catalogue to the learner-facing course pages.
- Built the video viewing interface with chapter navigation, captions and a YouTube embed. Added saved progress, resume and timestamped notes for uploaded video.
- Added progress for text lessons, saved quiz checkpoints and server-side scoring. Connected completion of required lessons to certificate issuance and PDF download.
- Built account and directory flows and contributed staff session scheduling, organisation membership controls, profile skill ordering and selectable price currency.

## Overview

UntappedMe is a self-awareness and learning platform. My work covered two journeys within it. Seven AI helped users get answers and find relevant tools. The Learning Centre let staff curate courses and learners watch, resume and take notes on lessons.

## Business Challenge

Users could lose the thread when they changed topics in chat or returned to a previous conversation. The learning side had a different continuity problem. Staff needed to publish and organise content, while learners needed to navigate lessons and return to the right point in a video.

## Tech Stack

Next.js, React, TypeScript, Firebase and Bun. Seven AI used Gemini and the Vercel AI SDK. The Learning Centre used HTML video for uploaded media and an embedded player for YouTube.

## System Architecture

```mermaid
flowchart LR
    U[UntappedMe learner] --> A[Seven AI]
    A --> B[Conversation use case] --> C[Gemini and product retrieval]
    A <--> D[Browser-local history]
    S[Staff editor] --> E[Learning Centre catalogue]
    E --> F[Firebase content and media]
    U --> G[Lesson viewer] --> F
    G --> H[Playback, reading and quiz progress]
    H --> J[Certificate eligibility]
```

The Seven AI diagram shows the responsibilities covered by the work. The application snapshot contains an SDK streaming path, and the historical design record describes a later structured-response iteration.

## Engineering Decisions

For Seven AI, I defined a single server response for the answer and any shortcuts. The model could interpret an ambiguous request and propose tools, while the application validated them against available options. In the Learning Centre, I kept course contents separate from catalogue placement and saved video progress through a backend use case at intervals and on pause or completion.

## Technical Challenges

The chat iteration needed to restore browser history after refresh and route changes without showing an empty state prematurely. On the lesson screen, media metadata had to be ready before applying saved playback positions or seeking to a timestamp from a different lesson.

## Outcomes

**Merged delivery.** The Learning Centre connected staff-curated courses to the learner catalogue. Learners could open uploaded videos, save their progress and resume a lesson.

**Demonstrated iteration.** Seven AI showed contextual answers, relevant tool shortcuts and local conversation recovery. The final branch and rollout are still unverified.

## Reflection

- **Evaluate recommendations at conversation level.** A correct answer can still carry the wrong shortcut. I would keep a small set of pricing-to-game pivots, company questions that need no shortcut and short follow-ups that do need context. Checking the answer, candidate tools and final action separately would help isolate context, retrieval and rendering failures.
- **Verify the course lifecycle across both roles.** I would follow one fixture from staff draft and publication through catalogue visibility, learner resume, quiz submission and certificate eligibility. Component checks alone can miss mismatches between publishing, playback and progress.
