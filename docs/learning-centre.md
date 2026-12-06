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
flowchart LR
    E[Staff editor] --> A[Admin access checks] --> C[Learning Centre console]
    C --> D[Catalogue use cases] --> F[Firebase content and media]
    L[Learner catalogue] --> Q[Published catalogue queries] --> F
    L --> W[Lesson viewing screen]
    F --> W
    Y[YouTube embed] --> W
    W --> P[Learning progress and notes] --> S[Firestore]
```

## Engineering Decisions

I treated sections, series and featured placements as catalogue concepts with distinct responsibilities. Staff could curate the catalogue without treating a placement as a new copy of a course. The main cost was more relationships and write paths to validate. Keeping those rules in use cases and using Firebase through repository interfaces gave the staff and learner applications a shared understanding of the content model.

For uploaded lessons, I saved playback at configured intervals and flushed progress on pause or completion. The backend applied the course’s completion threshold. The YouTube embed shared the lesson screen, while the original timestamped-note seek relied on the uploaded video element.

I stored unfinished quiz checkpoints separately from scored submissions. Certificate eligibility uses persisted lesson progress and the course configuration, including whether an individual quiz is required.

## Technical Challenges

Restoring a video's saved position required waiting for media metadata and applying it to the selected lesson. Timestamped notes also had to work when opening a different lesson. In later catalogue QA, I connected chapter introductions to the outline, learner navigation and admin preview, and moved the course publish-state cascade into a backend use case.

## Outcomes

The merged learner integration supported course discovery, resuming uploaded video and opening the relevant lesson from a timestamped note. Staff could maintain courses, series and catalogue placement.

Later publication and completion fixes have separate verification records. Usage and time savings were not measured.

## Reflection

- **Follow one course across both roles.** I would save a staff draft, publish it and check catalogue visibility, required chapter states and learner resume. Changing media sources would also have an explicit check that cleared fields stay cleared after reopening the editor.
- **Check progress by lesson type.** Uploaded video, embedded video, readings and quizzes need separate cases for saving, switching and reopening. I would include a timestamp that targets a different lesson, a note crossing paragraphs and a quiz restart that can affect completion and certificate eligibility.
