# Engineering tickets / UntappedMe

[Project overview](README.md)

**Reading guide:** Merged means a change was integrated into source history; Implemented describes recorded implementation work; Feature branch or Development iteration indicates work whose final integration is not established here; Technical review and Research do not imply implementation. Verified locally, Verified workflow and Deployment checks recorded indicate the specific checks described, not a comprehensive assurance of production behaviour.

**Acceptance vs evidence:** Acceptance criteria are illustrative scenarios unless the evidence section specifically reports a completed check. Example data is fictional; source code, private issue links and internal records are excluded.

**Record type:** Retrospective engineering work log. IDs were assigned for this portfolio; they are not original issue-tracker IDs. The entries cover features, fixes, reviews and research, not a count of independently shipped tickets.

- [Seven AI](#seven-ai)
- [Learning Centre](#learning-centre)
- [Platform workflows](#platform-workflows)

## Start here — selected engineering decisions

- [SEVEN-02 — Return the answer and the recommended action together](#seven-02)
- [SEVEN-03 — Use model-led retrieval with application checks](#seven-03)
- [SEVEN-09 — Trace a recommendation across retrieval, model and validation](#seven-09)
- [LCTR-03 — Apply course publication state from the backend](#lctr-03)
- [LCTR-06 — Persist an explicit clear action for optional lesson fields](#lctr-06)
- [LCTR-08 — Save and restore uploaded-video progress](#lctr-08)

---

## Seven AI

These tickets cover my Seven AI iteration and identify the existing platform integration where it forms the baseline.

<a name="seven-01"></a>

### SEVEN-01 · Map the contextual chat request and streaming baseline

**Technical review**

**Problem**

A chat turn needs both the current question and enough earlier turns to interpret a real follow-up. The team needed a baseline before changing how answers and actions were produced.

**My contribution / approach**

I traced the authenticated request from the chat UI through the conversation use case and Gemini adapter. I used that path to define the boundary between submitted messages, the provider response and the UI. The team’s existing Vercel AI SDK handler provided the genuine transport-streaming reference.

**Acceptance criteria**

- A fresh conversation sends its first message through the authenticated handler and receives incremental text on the baseline path.
- After a first question about a product feature, a short follow-up such as “How do I get there?” retains the current topic.
- A failed or interrupted request leaves the conversation readable and makes a retry possible.

**Evidence and scope**

The repository confirms the baseline Gemini streaming path. The base chat UI is credited to a teammate. My design and validation work on the later conversation iteration is covered in the following tickets.

<a name="seven-02"></a>

### SEVEN-02 · Return the answer and the recommended action together

**Development iteration**

**Problem**

The backend could answer a question about a game while the browser independently offered an unrelated subscription action. A standalone topic change could be treated as a follow-up.

**My contribution / approach**

I moved answer and action selection into one server response contract for the iteration. I used the latest turn to anchor a new request and brought in recent context for a true continuation. This kept the interface from making a second decision after the answer was generated.

**Acceptance criteria**

- In a synthetic pricing-to-game pivot, the answer and any action both address the game question.
- A short context-dependent follow-up can still use the preceding relevant turn.
- A knowledge-only answer with no eligible action renders without an empty action card.

**Evidence and scope**

Before-and-after diagnostic examples support the development iteration. Final integration is not asserted.

<a name="seven-03"></a>

### SEVEN-03 · Use model-led retrieval with application checks

**Development iteration**

**Problem**

A keyword rule could interrupt a clear question and a model could suggest a tool that was unavailable. The product needed a way to distinguish knowledge requests, actions and real ambiguity.

**My contribution / approach**

I specified a two-step flow. Gemini first proposed what to retrieve, then generated a structured answer using available tool and knowledge candidates. The application restricted recommendations to allowed candidates, removed duplicates, capped the list and supported an answer-only fallback. A second model call increased latency and added a failure boundary.

**Acceptance criteria**

- A clear request proceeds without unnecessary clarification, while a genuinely ambiguous request can ask one focused question.
- With synthetic fixtures, an unknown, disabled or duplicate tool suggestion is excluded and the action list stays within its configured limit.
- When planning fails or no candidate is usable, a readable answer-only outcome remains available.

**Evidence and scope**

The development record supports the planner, structured response and application validation iteration; this is not a release claim.

<a name="seven-04"></a>

### SEVEN-04 · Keep configured shortcuts usable from chat

**Development iteration**

**Problem**

A shortcut could appear with no working destination after a staff configuration change. The UI had to distinguish routed pages, dialogs and configured external links.

**My contribution / approach**

I worked through the configuration path from the editor’s saved destination to the chat client. The iteration added an explicit external link destination beside routes and dialogs and refreshed tool configuration on the consuming side. The interface used a clear unavailable state when it had no valid destination.

**Acceptance criteria**

- A synthetic route and dialog each trigger their configured action.
- A newly saved external destination reaches the chat after refreshing the tool data and opens as configured.
- A missing destination shows an understandable message without attempting navigation.

**Evidence and scope**

The documented iteration covers the schema, editor and display path, including a reported navigation failure. A complete end-to-end replay remains an acceptance case.

<a name="seven-05"></a>

### SEVEN-05 · Restore multiple conversations after refresh and route changes

**Development iteration**

**Problem**

The user saw existing conversations after one navigation path and an empty panel after another. Comparison of the live state and stored snapshot also showed a missing answer.

**My contribution / approach**

I compared active-session, in-memory and persisted state separately. The iteration consolidated session writes around the latest snapshot, waited for restoration before deciding the history was empty and retained compatibility with an older stored conversation shape. I specified create, reopen and delete actions in the collapsible history UI.

**Acceptance criteria**

- Create two synthetic conversations and complete a reply in each. Refresh, leave the chat route, then return and verify both histories and the latest completed reply.
- Reopen a previous session, delete the active session and confirm the resulting selection remains valid.
- Load an older browser-local record and verify its text renders with safe defaults for fields introduced later.

**Evidence and scope**

Diagnostic comparisons and fixes are documented. Recovery uses browser-local persistence; final integration and a complete replay are not asserted.

<a name="seven-06"></a>

### SEVEN-06 · Give feedback during the structured-answer wait

**Development iteration**

**Problem**

Moving to planning and composition added processing time. During a slow request, a quiet screen made it difficult to tell whether submission had worked.

**My contribution / approach**

I specified a visible processing state and a progressive presentation of the completed response. I treated model processing and display as separate stages so latency and error states could be discussed accurately.

**Acceptance criteria**

- A delayed synthetic response produces visible feedback promptly and leaves submission in a stable pending state.
- Success replaces the waiting state with a coherent response and its validated actions. Failure clears the pending state and permits retry.
- An observer can distinguish progressive display of the structured response from the baseline network stream.

**Evidence and scope**

The development record shows the waiting and display iteration. Timing and usability have yet to be measured on a released version.

<a name="seven-07"></a>

### SEVEN-07 · Remove cross-layer dependencies introduced during the iteration

**Development iteration**

**Problem**

Tool and retrieval logic had started to depend directly on presentation configuration and infrastructure-only helpers, making the conversation code harder to maintain.

**My contribution / approach**

I set a Clean Architecture review checklist for the changes. The cleanup moved reusable configuration and similarity logic into core-owned locations, kept repository/provider boundaries intact and preserved the agreed chat interaction after review.

**Acceptance criteria**

- Core chat logic can load without importing UI modules.
- Retrieval and valid shortcut fixtures still produce the same results after moving the shared logic.
- History and recommendation controls retain their agreed behaviour.

**Evidence and scope**

The development review records the dependency findings, cleanup and UI follow-up. Final integration is not asserted.

<a name="seven-08"></a>

### SEVEN-08 · Retrieve relevant product knowledge before composing the answer

**Development iteration**

**Problem**

A generic introduction was replacing answers about a specific company, plan or product area. A large undifferentiated context would also make failures harder to reproduce.

**My contribution / approach**

I worked through real query failures and specified separate retrieval inputs for knowledge and actions. The planner requested relevant knowledge, the service supplied a bounded set of candidates, and the responder composed the answer from those candidates. This separated information selection from the decision to offer a product shortcut.

**Acceptance criteria**

- With synthetic company and pricing entries, each query uses the corresponding information.
- A knowledge-only query can receive an answer without a navigation shortcut.
- An ambiguous or unmatched question produces clarification or a limited answer without inventing a plan.

**Evidence and scope**

The development record covers query failures and the structured-response iteration. A production knowledge-base workflow is not claimed.

<a name="seven-09"></a>

### SEVEN-09 · Trace a recommendation across retrieval, model and validation

**Development iteration**

**Problem**

A wrong shortcut could be caused by a stale topic, irrelevant retrieval, a model choice or rejected output. The answer alone gave little indication of where to look.

**My contribution / approach**

I specified a development readout for conversation focus, retrieval hints, the model decision and allowed candidates. I clarified that the rule-based labels represented retrieval hints, so reviewers could follow the model and application decisions separately.

**Acceptance criteria**

- A synthetic topic pivot shows the correct latest turn and a distinguishable retrieval candidate set.
- The diagnostic distinguishes a candidate that was retrieved and rejected from one that was never available.
- A failed recommendation can be reproduced using synthetic inputs without including customer chats or internal prompts in the project reflection.

**Evidence and scope**

Diagnostic comparisons and label changes were recorded during development. Production logging and retention were outside the iteration.

<a name="seven-10"></a>

### SEVEN-10 · Keep the history panel and active conversation independent

**Development iteration**

**Problem**

A saved conversation was still hard to find if the history panel behaved like the active thread or if renewed interaction automatically changed the selection.

**My contribution / approach**

I specified the compact collapsible history control and the create, select and delete flows. Panel visibility was treated as temporary UI state. The selected conversation and transcripts were managed separately, so browsing the panel did not discard the current session.

**Acceptance criteria**

- Collapse and reopen the panel without changing the current thread.
- Create a new synthetic thread, return to an older one and verify each has its own transcript.
- Delete one thread and reload. It stays absent and the remaining history can still be opened.

**Evidence and scope**

User requests and snapshots record the history interaction. Merge and release remain unverified. SEVEN-05 covers the separate persistence and hydration issue.

<a name="seven-11"></a>

### SEVEN-11 · Investigate profile-aware SFIA skill recommendations

**Research only**

**Problem**

Guiding someone to the SFIA tool and ranking which skills they should assess are different decisions. Existing skills and experience could help with the second.

**My contribution / approach**

I traced the existing embedding-based SFIA retrieval and documented a two-level design. Seven AI could recommend the tool. The SFIA workflow could use eligible profile evidence to rank skills and exclude ones already assessed. I identified where the proposed experience inputs would enter the workflow.

**Acceptance criteria**

- A design review identifies the existing retrieval boundary and the proposed profile input.
- A synthetic skill already assessed is excluded from the illustrative recommendation set.
- The design describes what to do when a profile has too little evidence.

**Evidence and scope**

Research and design only; implementation and evaluation are not claimed.

## Learning Centre

My direct scope covered the staff catalogue and the learner experience, including the lesson viewer, uploaded-video progress and notes. This work used the team’s existing Firebase staff access and its later Bun workspace layout.

<a name="lctr-01"></a>

### LCTR-01 · Build staff editing for courses, series, sections and featured items

**Merged**

**Problem**

Editors needed to edit a course and curate how it appeared without treating every placement as a separate course.

**My contribution / approach**

I built the admin screens, request handlers, application use cases and Firebase-backed repositories for the catalogue. Sections, series and featured entries carry placement intent, while courses retain their own content identity.

**Acceptance criteria**

- A permitted editor creates a standalone course, places it in a series and creates a featured entry.
- Editing the course preserves its identity and updates the content available through its placements.
- An unauthorised action or failed save cannot be mistaken for a successful update.

**Evidence and scope**

The authored admin course and series change is recorded in Git. The UI and service coverage apply to the Learning Centre.

<a name="lctr-02"></a>

### LCTR-02 · Bring existing courses into the learner catalogue

**Merged**

**Problem**

The new catalogue needed to serve existing courses without leaving them discoverable only through the old path.

**My contribution / approach**

I added a migration workflow for existing standalone courses and wired the learner’s catalogue and course view to the managed data. I kept the learner flow read-only and used the same course identity across staff placement and learner navigation.

**Acceptance criteria**

- An existing synthetic course remains openable after adding it to the standalone catalogue.
- A published section, series and featured placement appear as intended in the learner view.
- Refreshing the learner page retains the correct course membership and navigation target.

**Evidence and scope**

Authored implementation and learner-integration commits substantiate the work. The synthetic replay is defined here for portfolio review.

<a name="lctr-03"></a>

### LCTR-03 · Apply course publication state from the backend

**Feature branch**

**Problem**

Toggling a course’s publication status left related chapters and lessons out of sync. A browser loop made the repeated write sequence a UI responsibility.

**My contribution / approach**

I moved the cascade into a backend use case and changed the editor to submit one course-level action. The editor blocks duplicate submissions, then refreshes the relevant state. A backend use case gives all callers one place to apply the rule.

**Acceptance criteria**

- Publishing a synthetic draft course applies the expected state to its chapters and lessons. Returning to Draft applies the reverse.
- A pending update cannot be triggered twice from the editor.
- After success and reload, course, chapter and lesson labels agree. Failed updates surface a clear result.

**Evidence and scope**

The QA record describes the original client-driven cascade and the backend use-case change. The follow-up is documented development work.

<a name="lctr-04"></a>

### LCTR-04 · Make chapter descriptions useful in preview and learning

**Feature branch**

**Problem**

Editors could save a chapter description without being able to locate it in the learner experience. A rich-text conversion also displayed encoded spaces literally.

**My contribution / approach**

I defined the field as the learner’s chapter introduction. The iteration connected it to the course outline, the learning navigation and staff preview. Plain-text rendering decoded the supported HTML entities and normalised whitespace after removing tags.

**Acceptance criteria**

- A short saved description appears in the intended preview and learner locations.
- A rich-text description with ordinary, numeric and hex-encoded non-breaking spaces renders readable plain text.
- An empty description leaves the chapter navigation and layout intact.

**Evidence and scope**

The QA record and associated changes support the described refinement. The delivery scope remains the development change.

<a name="lctr-05"></a>

### LCTR-05 · Refresh lesson draft badges after an edit

**Feature branch**

**Problem**

Saving a lesson as published could leave its old Draft badge visible. The local list only looked at lesson IDs when determining whether to refresh.

**My contribution / approach**

I worked through the state comparison and updated it to consider persisted changes that affect display, including draft status and position. The lesson can keep the same ID while its state changes.

**Acceptance criteria**

- Change the draft status of an existing lesson, save and confirm its badge updates without switching pages.
- Switch to another chapter and back, then verify saved badges and ordering.
- Reload the editor and confirm the sidebar agrees with the saved curriculum.

**Evidence and scope**

The draft-label correction is documented as a separate issue from the course-wide publication cascade.

<a name="lctr-06"></a>

### LCTR-06 · Persist an explicit clear action for optional lesson fields

**Feature branch**

**Problem**

Clearing an optional lesson field could look correct until the editor reloaded and displayed its previous value. Save needed to distinguish ‘leave unchanged’ from ‘clear’.

**My contribution / approach**

I followed the clear intent across the editor, API and Firestore update. The iteration sent explicit clear flags and removed the stored field when clearing was requested. Updating a different property continued to preserve the optional value.

**Acceptance criteria**

- Clear a populated optional field, save and reopen the lesson. The previous value does not reappear.
- Edit a different property without explicitly clearing the field. The existing value is retained.
- Set the optional field again and confirm it saves normally.

**Evidence and scope**

User confirmation after the clear/delete correction is recorded.

<a name="lctr-07"></a>

### LCTR-07 · Build the learner’s video lesson viewing screen

**Merged**

**Problem**

After selecting a course, learners needed to move between chapters and watch both uploaded and externally hosted lessons from a consistent page.

**My contribution / approach**

I built the learner lesson screen and connected its chapter and lesson selection to the course data. The screen used native HTML video for uploaded lessons, with subtitle tracks where configured, and a YouTube embed for external lessons. Keeping both paths inside one screen preserved the learner’s navigation context. Media errors on the uploaded path prompted learners to check the format or availability of the video.

**Acceptance criteria**

- Open a synthetic course, switch chapters and select a video lesson. The current lesson and sidebar selection stay aligned.
- An uploaded lesson presents playback controls and configured captions. A YouTube lesson renders in the same lesson workspace through its embed.
- An unsupported or unavailable uploaded video shows a clear media error. The learner can still navigate to another lesson.

**Evidence and scope**

The authored learner-platform change added the lesson screen and was merged. Subsequent YouTube completion integration and changes to media-download behaviour were delivered by a teammate.

<a name="lctr-08"></a>

### LCTR-08 · Save and restore uploaded-video progress

**Merged**

**Problem**

Learners returning to an unfinished video needed to resume near their last saved position. Writing progress on every player event would create unnecessary writes, and the UI alone should not decide whether a lesson is complete.

**My contribution / approach**

I connected uploaded-video events to an authenticated progress endpoint and a Firestore-backed use case. The player saved at a configured interval and also sent the current position on pause or playback end. The server used the course’s configured completion threshold. The learner screen reapplied an unfinished lesson’s saved position once the player had loaded its media metadata.

**Acceptance criteria**

- Watch a synthetic uploaded lesson, pause partway through, and reopen it. Playback resumes at the saved point once the media is ready.
- Continue until the configured completion threshold is reached and confirm the persisted progress is reflected in the course view.
- Switch between synthetic lessons and confirm each uses its own progress. Playback events produce interval-based updates instead of a write on every tick.

**Evidence and scope**

The authored, merged learner integration includes the player hooks, progress endpoint and repository use case. The scenarios above apply to its uploaded-video path.

<a name="lctr-09"></a>

### LCTR-09 · Link a learning note to a moment in an uploaded video

**Merged**

**Problem**

A learner’s text note can lose its context if it sits apart from the exact point in the lesson it refers to.

**My contribution / approach**

I connected notes to a course, lesson and playback timestamp. Opening a note in the lesson seeks the uploaded video to that point. Selecting a note from another lesson first opens the relevant lesson, then waits for the target player before seeking. The original embed path explicitly communicates that timestamp seeking is available for uploaded videos.

**Acceptance criteria**

- Save a note partway through an uploaded synthetic lesson, reopen the note, and confirm the video seeks to its saved moment.
- Open a note attached to a different synthetic lesson. The correct lesson opens before applying the seek.
- Try the timestamp action on a YouTube lesson and confirm the interface explains the limitation without moving the current player.

**Evidence and scope**

The notes workflow and player integration appear in the same authored, merged learner change. The cross-lesson scenarios are listed as a synthetic portfolio walkthrough.

<a name="lctr-10"></a>

### LCTR-10 · Record completion for reading lessons

**Merged**

**Problem**

The course contains video, text and quizzes. Learners completing a reading needed their own action in the same progress model.

**My contribution / approach**

I added a text-lesson completion endpoint and application use case. It stores progress against the course, chapter and lesson, allowing the course session to present reading completion alongside other lesson types without passing through video tracking.

**Acceptance criteria**

- Mark a synthetic reading complete and see the corresponding lesson status update.
- Reload the course and confirm the saved status remains attached to the reading.
- Completion of one reading leaves the progress of neighbouring lessons intact.

**Evidence and scope**

The merged learner-platform change includes the text completion endpoint and use case.

<a name="lctr-11"></a>

### LCTR-11 · Resume quiz attempts and score final submissions

**Merged**

**Problem**

Learners can pause before submitting a quiz. Saved answers and submitted answers have different consequences for course progress.

**My contribution / approach**

I added separate quiz checkpoint and submission paths. Checkpoints persisted current selections. On submission the server compared the selected option sets with configured correct answers and applied the lesson’s required or optional rule and passing threshold.

**Acceptance criteria**

- Leave a synthetic half-completed quiz, reopen it and recover the answer selections without a completion marker.
- Submit a below-threshold and an above-threshold attempt against a required quiz.
- Verify an optional quiz follows its configured completion rule without blocking all course progress.

**Evidence and scope**

The merged learner integration contains the checkpoint, scoring, result and persistence paths.

<a name="lctr-12"></a>

### LCTR-12 · Issue a certificate after required lessons are complete

**Merged**

**Problem**

A course certificate needs to reflect completion requirements and remain downloadable after the learner returns.

**My contribution / approach**

I integrated automatic certificate issuance with persisted learning progress. The service checked the course’s configuration and the status of required lessons, reused an existing active certificate in the normal repeat flow and exposed a PDF download path.

**Acceptance criteria**

- A synthetic course with a required lesson incomplete does not auto-issue a certificate.
- Complete the required work in a configured course and verify the qualification and PDF download path.
- Reopen the course and download the existing certificate. An optional quiz is not treated as a required one.

**Evidence and scope**

Merged learner integration. The authored code supports ordinary reuse of an issued certificate. Concurrent issuance still requires separate verification.

<a name="lctr-13"></a>

### LCTR-13 · Let eligible free courses start without a purchase

**Feature branch · Local build recorded**

**Problem**

Zero-price courses displayed a paid workflow even though eligible learners should be able to go straight to the first lesson.

**My contribution / approach**

I connected the catalogue’s Free label, course Start/Resume action and the access rule for eligible free courses. I aligned the display and entitlement decisions so the learner reached the correct route.

**Acceptance criteria**

- A zero-price synthetic course is labelled Free and opens directly for an eligible learner.
- An existing learner can resume the same free course with retained progress.
- A positive-priced course still uses the established purchase or entitlement flow.

**Evidence and scope**

The development record reports the changed paths and a successful web build. This is not a merge or release claim.

<a name="lctr-14"></a>

### LCTR-14 · Remove individual recipients in the organisation course purchase interface

**Feature branch**

**Problem**

Staff assigning training to several teams or users needed to correct one selection without reopening the selector or clearing the others.

**My contribution / approach**

I added independent removal controls to selected teams and members in the course purchase flow. Removal updated the matching selection collection and stopped the click from reopening its parent picker.

**Acceptance criteria**

- Remove one of two synthetic teams while retaining the other team and a selected individual.
- Remove an individual from the selected chips without opening the picker.
- Reopen the picker and confirm it reflects the updated selections.

**Evidence and scope**

The authored course QA commit contains the control and event changes. The follow-up is present on a feature branch.

## Platform workflows

Product work outside Seven AI and the Learning Centre, grouped here within the same UntappedMe repository.

<a name="um-01"></a>

### UM-01 · Verify account email after registration

**Merged**

**Problem**

New users needed to understand whether their email was verified and how to continue when the verification step had not finished.

**My contribution / approach**

I updated the registration form and user registration flow to connect account creation with the Firebase verification experience. The settings card reflects verification status and gives eligible users a route to resend or recheck it.

**Acceptance criteria**

- Register a synthetic account and verify the interface communicates its pending verification state.
- After completing verification, refresh the account state and confirm the verified status becomes visible.
- If the email cannot be resent, the interface leaves the user with a clear feedback state.

**Evidence and scope**

The authored verification change is included in the recorded main branch. Deliverability outcomes remain unmeasured.

<a name="um-02"></a>

### UM-02 · Provide password recovery and signed-in password change

**Merged**

**Problem**

People who forgot their password and people maintaining an existing account enter from different contexts. Each needed a clear credential recovery flow.

**My contribution / approach**

I added the forgot-password screen and backend reset request around the existing Firebase identity provider. I also updated the signed-in settings card with current and new password handling and separate request feedback.

**Acceptance criteria**

- An existing synthetic account can request recovery from the sign-in experience and follow the provider handoff.
- A signed-in synthetic user can complete an eligible password change in settings.
- A rejected or invalid password action leaves the form recoverable and provides actionable feedback.

**Evidence and scope**

The authored reset/change commit is included in the recorded main branch. Private identity configuration stays outside the case.

<a name="um-03"></a>

### UM-03 · Search people and organisations from a shared directory

**Merged**

**Problem**

A generic results list did not give users enough information to choose a person or organisation, or to continue to the relevant details.

**My contribution / approach**

I built the search result views for people and organisations, the corresponding detail pages and the application queries behind them. Follow-up changes improved loading and the organisation join request flow from the result experience.

**Acceptance criteria**

- A synthetic search query returns people and organisations in their corresponding views.
- Open a result and confirm the relevant detail is accessible, with explicit loading and empty states.
- For an eligible organisation fixture, submitting a join request yields the correct pending or failure feedback.

**Evidence and scope**

The authored search/directory and follow-up commits are included in the recorded main branch.

<a name="um-04"></a>

### UM-04 · Let an eligible member leave an organisation

**Merged**

**Problem**

A member needed a deliberate way to leave an organisation and understand the impact on their access. The interface had to reflect the membership change after confirmation.

**My contribution / approach**

I added a guarded leave action and confirmation form, including the option to record a reason. The application use case updates membership and records the organisation activity. The UI returns the person to the organisation entry after a successful request.

**Acceptance criteria**

- An eligible synthetic member can confirm leaving and no longer sees the prior membership after refresh.
- Cancelling the confirmation keeps the organisation membership.
- An invalid request or rejected membership transition returns feedback without presenting a successful exit.

**Evidence and scope**

The authored leave flow, endpoint and organisation activity schema are in the recorded main branch.

<a name="um-05"></a>

### UM-05 · Restrict organisation link editing controls by member role

**Merged**

**Problem**

Regular members could see an add-link control intended for people managing organisation settings.

**My contribution / approach**

I corrected the frontend role handling in organisation link management so editing controls appear only for eligible settings users. The display remains available for users who can view the organisation’s links.

**Acceptance criteria**

- A synthetic regular member does not get add or edit controls.
- An eligible management role sees the intended control and can open the supported workflow.
- Switch role fixtures and confirm the visible list remains appropriate to the user.

**Evidence and scope**

The change covers frontend control visibility only; this is not an authorisation claim.

<a name="um-06"></a>

### UM-06 · Make booked-session details and outcomes usable for staff

**Merged**

**Problem**

A session table did not show enough detail for booking follow-up. Staff also needed the completion and cancellation outcomes to remain understandable later.

**My contribution / approach**

I built a session details dialog and a completion confirmation. In a follow-up I added a cancellation reason dialog and carried the reason through the cancellation use case into the stored session record, so staff could review it afterward.

**Acceptance criteria**

- Open an upcoming synthetic booking and see the session details from the table.
- Mark an eligible sample session complete and confirm its status updates.
- Cancel a different sample booking with a reason and reopen it to see the stored outcome.

**Evidence and scope**

The authored details and cancellation changes are included in the recorded main branch.

<a name="um-07"></a>

### UM-07 · Reschedule a booking without rejecting a different time on the same day

**Merged**

**Problem**

Changing a session required a date and time update with visible feedback. An existing booking’s day needed to remain selectable for a time-only correction.

**My contribution / approach**

I built the reschedule dialog, backend action and use case for booked sessions. I subsequently adjusted date validation to allow the original date with a different time and reject a no-op selection. I paired it with staff table status, context and date filters.

**Acceptance criteria**

- Change a synthetic booking to an eligible new date and see the revised date and time after reload.
- Choose the original date with a different valid time and confirm it is allowed.
- Submitting the original date and original time yields the validation message. A failed update leaves the existing booking intact.

**Evidence and scope**

Authored reschedule and same-day fixes are included in the recorded main branch.

<a name="um-08"></a>

### UM-08 · Persist the preferred order of SFIA skills on a profile

**Merged**

**Problem**

Users wanted to control the order in which their assessed skills appear rather than accepting the default record order.

**My contribution / approach**

I built sortable skill chips and connected the final order to a user-scoped reorder request and persistence use case. The operation changes presentation order while preserving the underlying skill entries.

**Acceptance criteria**

- Reorder three synthetic skill chips and reload the profile to verify their order persists.
- Other fields for each assessment are unchanged after reordering.
- An empty or invalid reorder request receives the expected response without updating a different user’s data.

**Evidence and scope**

The authored SFIA reorder change is included in the recorded main branch. It is independent of the proposed profile-aware recommendation research.

<a name="um-09"></a>

### UM-09 · Show consistent price currency across browsing and checkout

**Merged**

**Problem**

Visitors selected a country or currency, but prices shown on product, cart and pricing surfaces needed to follow the same display choice.

**My contribution / approach**

I added country/currency selection and centralised converted display formatting around the existing AUD price and rate lookup. I reused the display formatting in plan, product review and checkout surfaces while keeping this change focused on how prices are shown.

**Acceptance criteria**

- Select a fixture display currency and verify pricing, cart and checkout preview use its consistent formatting.
- Switch the selection and confirm the same source price is used for the new display.
- With a rate response unavailable, observe the existing loading or fallback behaviour and confirm the page remains usable.

**Evidence and scope**

The authored currency display change is included in the recorded main branch. Actual multi-currency settlement is outside this confirmed scope.
