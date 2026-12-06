# Learning Centre Admin Console and Learner Experience

I worked on the Learning Centre during my engineering internship at Untapped Talent, covering both the staff editor and the learner experience. It was part of the company’s commercial platform, so the source code is private. This reflection focuses on publishing, playback and tracking learner progress.

[Project overview](../README.md) / [Engineering tickets](../TICKETS.md#learning-centre)

## Overview

UntappedMe used a staff console to manage its Learning Centre. I worked on both sides of that workflow, from curating courses and series to the screen where learners navigate chapters, watch a lesson and return to their place.

## Business Challenge

Editors needed to manage both the learning material and how learners discovered it. Editing a course, curating a series and choosing what to feature are different tasks. Learners also needed one place to find the right lesson, watch it and pick up where they left off.

## My Contributions

- Built the administrative workflow for standalone courses, sections, series and featured items. This included editor screens, request handlers, application use cases and Firebase-backed repositories.
- Added a workflow for migrating existing courses into the standalone catalogue and integrated the admin-managed content with the learner-facing course pages.
- Built the learner’s lesson screen with chapter navigation, uploaded-video playback, captions where configured and a YouTube embed path. For uploaded videos, I added saved playback position, completion tracking and timestamped notes that can seek back to a moment in the lesson.
- Added text-lesson completion, quiz checkpoints and server-side quiz scoring. Integrated required-lesson progress with the existing certificate service and added the learner PDF download flow.
- Worked within the application’s staff access controls and separated course data from catalogue placement. The application later used a Bun workspace with distinct web and admin apps and shared packages.

## Tech Stack

Next.js, React, TypeScript, Firebase Authentication, Firestore and Cloud Storage. The lesson screen used HTML video for uploaded media and an iframe for YouTube. Bun workspaces and shared domain, application and infrastructure packages describe the later repository layout.

## System Architecture

```mermaid
flowchart TD
    E[Staff editor] --> A[Admin application]
    A --> C[Catalogue and publish use cases]
    C --> F[(Course content and placements)]
    F --> Q[Learner catalogue]
    Q --> W[Lesson viewer]
    W --> P[Progress and notes use cases]
    P --> S[(Persisted learner state)]
    W --> T[Quiz submission]
    T --> S
    S --> J[Certificate eligibility]
```

The catalogue contains content and placement information; learner-specific progress is a separate concern. Uploaded media and embedded YouTube content share the screen, but their playback capabilities are not identical.

## Engineering Decisions

### Catalogue placement is not course content

I separated courses, series, sections and featured placements. Staff can change how a course is discovered without treating each placement as a new copy of the course. This increases the relationships that need validation but avoids duplicated course content.

A later publication-state fix moved the browser's repeated update sequence into a backend use case. That gives callers a common place to apply the rule and reduces duplicate submissions. It does not, by itself, establish transaction-level atomicity.

### Periodic progress and explicit update intent

I saved uploaded-video progress at configured intervals and on pause or completion. Writing every player event would be wasteful; longer intervals, on the other hand, can increase the amount of progress lost during interruption. The server applies the configured completion threshold. The viewer waits for media metadata before seeking to the saved position.

An optional-field bug exposed a different semantic problem: leaving a field unchanged is not the same as clearing it. I followed the clear intent through the editor and API to persisted data, using an explicit clear instruction in the development iteration. This keeps unrelated partial edits from removing a value.

### Draft quiz state and completion

Unfinished quiz checkpoints are stored separately from scored submissions. This allows learners to resume without treating a saved draft as a completed assessment. Certificate eligibility uses persisted progress and course requirements; I worked on integration with the existing certificate service.

## Technical Challenges

Restoring a video's saved position required waiting for media metadata and applying it to the selected lesson. Timestamped notes also had to work when opening a different lesson. In later catalogue QA, I connected chapter introductions to the outline, learner navigation and admin preview, and moved the course publish-state cascade into a backend use case.

## Outcomes

The merged learner integration supported course discovery, resuming uploaded video and opening the relevant lesson from a timestamped note. Staff could maintain courses, series and catalogue placement.

Later publication and completion fixes have separate verification records. Usage and time savings were not measured.

## Reflection

I would establish explicit update semantics at the application boundary before adding more editor features. Moving publication into a backend use case was a useful correction to the earlier browser-driven flow, and optional-field clearing showed why partial updates need a clear contract. For future evolution I would distinguish set, preserve and clear deliberately.

For video progress, I would measure actual write frequency and acceptable resume error before changing the checkpoint interval. If usage increased, I would evaluate batching and recovery options, with a separate policy for uploaded video and embedded content.

The most useful end-to-end acceptance scenario remains a single course moving from staff draft to publication, learner playback, assessment and certificate eligibility. That links the product outcome to the architecture rather than testing every component in isolation.
