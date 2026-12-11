# Unified Android Voice Interface

Standalone Android application with a voice-operated document workspace

Version 1.0\
11 December 2026\
Requirements and licensing-policy draft; implementation pending

## Contents

- [1. Purpose and scope](#1-purpose-and-scope)
- [2. Requirements and completion standard](#2-requirements-and-completion-standard)
- [3. Voice interaction inside the application](#3-voice-interaction-inside-the-application)
- [4. Document features](#4-document-features)
- [5. Implementation components and dependency policy](#5-implementation-components-and-dependency-policy)
- [6. Complete example journeys](#6-complete-example-journeys)
- [7. Reliability, accessibility, and cost](#7-reliability-accessibility-and-cost)
- [8. Licensing and release-source requirements](#8-licensing-and-release-source-requirements)
- [9. Validation tests and completion gates](#9-validation-tests-and-completion-gates)
- [10. Open implementation decisions](#10-open-implementation-decisions)
- [11. Possible Future Features](#11-possible-future-features)

## 1. Purpose and scope

Provide a standalone Android application with its own voice-operated interface for finding, reading, organizing, dictating, editing, merging, and saving a shared document collection. The primary user is substantially blind. A second person can maintain the shared collection from a computer without owning an Android device.

**Current scope:** the application provides its own voice interface and document workspace.

-   **Users:** one or two people, with independent routine operation through spoken commands and spoken feedback after setup.
-   **Platform:** Android is the initial implementation target. The distribution permission is intended to cover mobile stores generally; an iOS implementation is a separate development decision.
-   **Services and cost:** prefer built-in OS facilities, suitable Google services, and zero additional recurring cost. Direct service integrations are selected to support the application’s document workflows.
-   **Shared source:** both people work with a clearly identified authoritative collection. The shared storage and computer-access mechanism remain to be selected.
-   **Dependency terms:** every included dependency must permit the project’s GPLv3-plus-exception distribution model. No dependency may impose incompatible requirements.
-   **Status:** this is a requirements and licensing-policy specification. The application has not been implemented or validated.

Continuous listening, a wake word, and locked-screen access are separate implementation decisions and are not assumed capabilities.

## 2. Requirements and completion standard

A required target is necessary for the complete product. An optional feature is deferred. A gap identifies an unmet requirement. Every claimed capability must be demonstrated in the application on the intended device and document collection.

**Required target capabilities**

| ID  | Capability                       | Observable result                                                                                                              |
|-----|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| R01 | Accessible voice operation       | Routine tasks, clarification, recovery, and completion use speech without required touch or visual interpretation after setup. |
| R02 | Subject-based recall             | Find and list documents using their content and titles; disclose the search scope and omissions.                               |
| R03 | Document reading                 | Read actual source text, navigate accessible structure, and retain reading positions and bookmarks.                            |
| R04 | Shared organization              | Apply a requested filing change to the authoritative collection and verify the saved result.                                   |
| R05 | Dictation and precise correction | Enter, select, spell, correct, and review exact text by speech, then verify its saved destination.                             |
| R06 | Complex editing and merge/save   | Open several sources within the app, revise or merge them, and save a new shared document.                                     |
| R07 | Shared persistence and cost      | Both people can retrieve the intended saved version; required services meet the agreed cost limit.                             |
| R08 | Recovery and orientation         | Identify the current screen, document, pending action, and last confirmed change; recover from errors and interruptions.       |
| R09 | Personalization                  | Retain speech, explanation, result-list, and private-audio preferences, with clear microphone state.                           |
| R10 | Release source access            | Each release using the distribution exception includes an accessible link to matching source and build materials.              |
| R11 | Compatible dependencies          | All distributed components permit the project’s stated licensing and distribution model.                                       |

Search and reading alone are a useful first stage; completion also requires the specified organization, editing, merge/save, recovery, and release-source features.

## 3. Voice interaction inside the application

### 3.1 Entry, context, and spoken feedback

The app provides its own command entry, document selection, reader, editor, and task state. Expose accessible labels and structure to the user’s screen reader. Coordinate the app’s speech with TalkBack so output does not compete. Support normal OS accessibility and text-input services within the app.

-   Provide predictable commands: “Help,” “Where am I?”, “Repeat,” “Stop,” “Continue,” “Go back,” and “Cancel.”
-   Distinguish listening, dictating, processing, speaking, awaiting clarification, completed, and failed states. A stopped microphone must not be described as listening.
-   Keep spoken result lists short. Retain stable result numbers until a new list is announced.
-   Resolve duplicate titles, unclear dictation, and references such as “that one” aloud.
-   Provide meaningful control labels and alternatives to icons, color, visual highlighting, and drag-and-drop.

### 3.2 Commands versus content

Make dictation and command modes explicit. “Start dictation” introduces document text; “Stop dictation” returns to commands. Document contents and synthesized speech must not become instructions to move, edit, or delete records.

Distinguish a generated draft, a local save, a synchronized version, and a document available to the collaborator. Announce only states the application has verified.

### 3.3 Recovery and orientation

-   **Current context:** identify the current screen, document, section or editing position, input mode, pending action, and last confirmed change.
-   **Errors and interruptions:** provide repeat, back, cancel, and retry paths for recognition errors, OS interruptions, permission dialogs, and interrupted tasks. Restore the selected document and position. Respect device authentication and permissions.
-   **Failed saves:** retain unsaved work where possible, identify the last confirmed destination, and check actual state before retrying an operation that may already have completed.
-   **Independent recovery:** routine mistakes must have a demonstrated spoken recovery path without required sighted assistance.

### 3.4 Personalization and spoken output

Provide adjustable speech rate, explanation length, result-list length, and private-audio preferences. Retain user choices. Expose clear microphone status and an immediate stop action.

Test audio routing and headphone disconnection. Private content must follow the user’s chosen output behavior. Preserve TalkBack compatibility throughout reading, editing, recovery, and source-notice retrieval.

## 4. Document features

### F01. Shared collection and efficient retrieval

Identify the authoritative collection and each user’s access rights. Maintain a searchable index with clear coverage and freshness information. Cache and update efficiently; avoid unnecessary duplicate imports and repeated processing.

The app may use local storage or an authorized direct storage-service interface. A direct Google Drive integration is a candidate for shared storage. Preserve source identity, version, title, and location. Disclose inaccessible, stale, or unreadable files.

Start with a defined set of readable text documents. Add other formats only after their reading, editing, and export behavior is established. Offline document access, offline search, offline speech recognition, and offline AI processing must be validated separately.

### F02. Find, return, and list documents by subject

Support “Return all documents on subject Y” and “List all documents on subject Y.” Read manageable batches of titles and allow stable selections such as “Read document two.” Search content and related terminology as well as filenames.

Distinguish an inventory of a defined collection, exact-filter matches, and likely semantic matches. Exact lists must be complete for their stated scope. Semantic relevance does not prove exhaustive recall. Report known omissions and unreadable sources.

### F03. Read the actual document

“Read document Z” opens that document inside the app, announces its title, and reads its source text. Summaries require a separate request and must be identified as summaries.

Support pause, resume, repeat, pace adjustment, bookmarks, and retained reading position across interruptions and reopening. Navigate headings, paragraphs, lists, and accessible tables, announcing relevant headers and row or cell context. Report omitted or unreadable material.

Imported scans need usable recognized text and correct reading order. Mark uncertain or missing text rather than reconstructing it silently. Camera-based capture and a complete paper-to-document workflow remain deferred.

### F04. Organize the shared collection by voice

“Organize all documents on subject Y” first establishes scope and destination, such as a topic folder or collection. Apply changes to the authoritative records and provide a spoken result with exceptions.

Clarify ambiguous destinations and broad classifications. Support undo or a recoverable history. Verify actual saved moves, renames, or group changes; a proposed arrangement alone is incomplete.

### F05. Dictation and complex editing

Dictate into the chosen document and position. Select and replace passages, add sections, and follow instructions such as “Reorganize this section by topic” or “Combine these paragraphs without losing their different facts.” Keep commands distinct from dictated content.

Support spelling and character-level correction for names, addresses, numbers, and other exact text. Identify selected text before replacement, review the changed passage, and confirm the saved destination. Protected fields retain appropriate secure-input behavior and suppress automatic readback of secrets.

Keep a recoverable version history. A generated revision must be applied or saved in the app’s document workflow before it counts as completed.

### F06. Open multiple documents, merge, and save

-   **Select and read:** identify every source and obtain its complete readable content. Resolve duplicate titles and report missing material or length limits.
-   **Compose:** follow the requested organization and tone; preserve unique facts, numbers, and citations; remove only intended repetition; flag contradictions.
-   **Review:** read the change summary and unresolved conflicts and make the complete draft available through speech.
-   **Save:** create a new document with a clear title and shared destination. Retain originals unless explicitly instructed otherwise.
-   **Verify:** reopen the result, check its content, and report synchronization status. The collaborator must be able to retrieve the same saved version.

The complete operation takes place in the app’s own workflow. A model response alone is insufficient. Text synthesis does not establish preservation of images, tables, footnotes, comments, layout, or history; required format fidelity must be defined and tested.

## 5. Implementation components and dependency policy

**Candidate components**

| Component                                                                   | Intended role                                                                          | Boundary                                                                                         |
|-----------------------------------------------------------------------------|----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Application command and document engine                                     | Maintain voice context, search, reading, editing, organization, and saved state.       | All user workflows operate within this application. Implementation remains pending.              |
| OS speech and audio facilities                                              | Speech recognition, text-to-speech, microphone state, and audio routing.               | Validate device support, languages, offline behavior, and cost.                                  |
| [TalkBack](https://support.google.com/accessibility/android/answer/6283677) | Read and navigate the app’s accessible controls and document structure.                | Verify accessible control labels, reading order, and document navigation.                        |
| Storage and synchronization                                                 | Authoritative documents, shared access, conflict handling, and computer collaboration. | Select local/shared storage and any direct cloud interface explicitly.                           |
| Optional Google service interfaces                                          | Direct document access or model requests where selected and available.                 | Verify available service quotas, cost, account permissions, and supported read/write operations. |
| Search and document-processing libraries                                    | Indexing, supported format parsing, and optional local processing.                     | License terms must permit the complete GPLv3-plus-exception model.                               |

Maintain a dependency and license inventory for release code, models, and bundled assets. Preserve required notices. Reject a dependency whose terms prevent the intended source disclosure or binary-distribution permission; obtain compatible permission or replace the component.

## 6. Complete example journeys

### Journey A. Find and read

“List all documents on gardening” identifies the searched collection and whether results are exact or semantic. “Read the second document” opens the selected source. “Pause,” “Repeat the paragraph,” and “Continue” retain the document and position.

### Journey B. Edit, merge, and create

“Open Garden Plan and Plant Notes. Merge them by topic, keep every unique instruction, and save Garden Guide.” The app resolves the sources, reports inaccessible material, creates and reviews a draft, and saves a new shared document. It verifies the title, destination, and synchronized version.

### Journey C. Recover an interrupted task

After an interruption, “Where am I?” identifies the current document, section, input mode, and pending change. “Cancel that edit” or “Continue reading” restores the document and an understandable task state.

### Journey D. Retrieve release source information

“Open source and license information” opens the app’s Content → License and Source view. The app identifies its release version and reads the bundled source notice. The user can retrieve or export that notice and follow its release-specific source link.

## 7. Reliability, accessibility, and cost

-   **Independent operation:** the helper may prepare shared files and initial settings. Routine operation must not depend on required touch or someone else selecting or saving documents.
-   **Shared consistency:** use the intended originals and disclose stale data and conflicting changes. Retain recoverable work and distinguish local saves from confirmed shared versions.
-   **Truthful completion:** identify proposals, applied edits, generated drafts, and saved files accurately. Explain failures and provide a recovery action.
-   **Voice usability:** validate precise selection, correction, retained reading positions, personalization, private audio, and interruption recovery.
-   **Performance:** avoid needless reprocessing, acknowledge accepted commands, and report ongoing work. Measure latency on the actual device and corpus.
-   **Cost:** prefer free facilities and included quotas. Do not substitute a paid service automatically; document any unresolved recurring cost.
-   **Device states:** describe only validated offline and locked-screen capabilities. Respect normal OS authentication and permissions.

## 8. Licensing and release-source requirements

**Requested license model:** GNU GPL version 3 only, with a separate Mobile Store Distribution and Installation Exception. Preserve the unmodified GPLv3 text. The exception is intended to permit original and derivative mobile binaries to use ordinary store packaging, signing, distribution controls, and restrictions on replacing the installed binary, including on Google Play and Apple’s App Store.

**Installation waiver:** a distributor invoking the exception must not be required to enable replacement or execution of modified binaries on the recipient’s target device, or supply Installation Information otherwise required by GPLv3 section 6. Production signing keys, platform credentials, and device-unlocking methods are outside the required source package.

**Source condition:** every release invoking the exception must include an accessible source notice identifying the exact release and linking to its complete Corresponding Source, including modifications and the build files, configurations, dependency information, and instructions needed to build that release’s program. Recipients must obtain these materials at no additional charge under GPLv3. Preserve rights to modify and redistribute the source and independently built versions.

**Location:** bundle SOURCE.txt, the GPL license, and the exception text in the release package’s content directory. Expose those files through the app’s own accessible Content → License and Source view. Users must not need access to a private installation directory to retrieve them. Provide source directions alongside the binary download as required by the selected GPL distribution method.

**Version match:** use a release-specific source archive or revision, not merely the latest development branch. The materials must build the corresponding application code. Reproducing private production signatures or store-added encryption byte for byte is not required by this policy.

**Scope of additional permission:** source-notice requirements attach to use of the exception; ordinary GPLv3 distribution remains available. Any relaxation of store-required contractual or technical restrictions must be confined to the supplied store binary and specified expressly in the operative exception. Other GPL obligations remain. The permission covers only material whose copyright holders authorize it.

**Legal basis:** [GPLv3 section 1](https://www.gnu.org/licenses/gpl-3.0.html#section1) defines Corresponding Source; [section 6](https://www.gnu.org/licenses/gpl-3.0.html#section6) addresses binary distribution and conditional Installation Information obligations; [section 7](https://www.gnu.org/licenses/gpl-3.0.html#section7) permits additional permissions and their downstream removal. [Section 10](https://www.gnu.org/licenses/gpl-3.0.html#section10) governs downstream restrictions. This section records the requested licensing policy; final operative exception wording requires legal review.

## 9. Validation tests and completion gates

These are proposed product tests and have not been executed. Use the intended device, user account, and a small known corpus. The blind participant must complete required routine steps through speech without required touch or visual assistance after setup.

**Product validation matrix**

| Test | Scenario                           | Pass condition                                                                                                                      |
|------|------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| AT01 | Application scope and dependencies | Required workflows operate within the application, and dependency terms support the license and exception.                          |
| AT02 | Shared corpus                      | Both users retrieve the intended originals and saved versions using the chosen shared-data mechanism.                               |
| AT03 | Exact and semantic search          | Exact fixture matches are complete; semantic results state scope and known omissions.                                               |
| AT04 | Reading and navigation             | Correct text is read; pause/resume, bookmarks, retained position, and accessible-structure navigation work.                         |
| AT05 | Precise editing                    | The user dictates, spells, and corrects names and numbers, reviews the changed passage, and verifies its saved destination.         |
| AT06 | Organization                       | A spoken request changes the intended shared structure and supports recovery.                                                       |
| AT07 | Merge/save                         | Three known sources produce a new shared document retaining expected unique content, flagging conflicts, and preserving originals.  |
| AT08 | Complete voice operation           | Selection, filing, editing, merge/save, clarification, and recovery work inside the app through speech.                             |
| AT09 | Failure and device states          | Permission failures, unavailable sources, limits, network loss, and locked states produce accurate outcomes.                        |
| AT10 | Recovery and orientation           | After errors, interruptions, or failed saves, the user identifies context and pending changes and resumes independently.            |
| AT11 | Personalization and audio          | Preferences persist; microphone state is clear; spoken output is coordinated; private-audio behavior works.                         |
| AT12 | Release source retrieval           | The user retrieves the bundled notice from the app content view; its link resolves to matching complete source and build materials. |

**Gate 1:** establish the app’s accessible reader, shared data, orientation, and personalization. **Gate 2:** establish search, dictation, and precise correction. **Gate 3:** establish organization, merge/save, recovery, and release-source retrieval. Record unmet requirements explicitly.

## 10. Open implementation decisions

-   Android device and OS version, accessibility setup, speech languages, and supported input services.
-   Corpus size, supported formats, source ownership, shared-storage provider, and helper access from a computer.
-   Local indexing approach and any direct cloud/model interfaces, including license terms and cost.
-   Filing semantics, concurrent editing, offline behavior, source-format fidelity, and performance targets.
-   Release source hosting, archive retention, build reproducibility, and final exception wording.

The implementation must meet the document, voice interaction, accessibility, licensing, and release-source requirements in this specification. No implementation or test completion is implied.

## 11. Possible Future Features

These candidates are deferred and are outside the current required product tests. They must follow the dependency-license policy and the app’s accessibility requirements.

### 11.1 Additional accessible interaction methods

Evaluate complete alternate workflows using supported screen-reader gestures, keyboard, and braille input. Retain the required full spoken path and current TalkBack compatibility.

### 11.2 Printed-material capture

Evaluate camera-based text capture within the app using suitable OS facilities or compatible components. A complete workflow would capture, correct, name, and save a readable document.

### 11.3 Additional daily and campaign workflows

Evaluate in-app appointments, reminders, form preparation, structured registers, and an optional campaign or encounter ledger. Any external data integration needs a defined direct interface.
