# Note-Taking App with References
## Final Project Documentation

**Course:** CS 350 — Software Engineering  
**Date:** December 2, 2026  
**Team (Group C):** Jeremy Jugie, Luis Bonilla, Aarati Mishra, Mario Ovalles, and Charles Ugiabe  
**Repository:** https://github.com/JJ-CS-350/Text-Editor-With-HyperLinking  

---

## 1. Executive Summary & Problem Statement

### 1.1 Problem Domain
Traditional paper note-taking restricts students to text and static sketches, limiting the volume and variety of coursework media (such as lecture recordings, slide decks, and transcripts) they can capture. Conversely, many existing digital note-taking applications either lock user notes into proprietary file formats or lack deep, offset-level referencing into external multimedia and document files.

### 1.2 Solution
The **Note-Taking App with References** is a fast, local-first desktop Markdown environment that maps directly to standard local workspace directories. It enables students to write portable UTF-8 `.md` notes while creating one-click, deep-linked citations directly to exact **video timestamps (`#t=`)**, **PDF pages (`#page=`)**, **plain-text line numbers (`#L`)**, and **image coordinate regions (`#xywh=`)**.

---

## 2. System Scope

### 2.1 In-Scope
* **Local Workspace Management:** Open any local folder as a workspace, navigate recursive file trees, focus subfolders as the workspace root, and traverse up to parent directories.
* **Standalone Markdown Editing:** Create, edit, and auto-save notes strictly in standard UTF-8 `.md` format with both live WYSIWYG Preview and Raw Markdown views, plus one-click `.txt` to `.md` conversion.
* **Multimedia & Document Support:** Import and view video (`.mp4`, `.mkv`, `.mov`), images (`.png`, `.jpg`, `.jpeg`), plain text (`.txt`, `.md`), and PDF documents (`.pdf`) via workspace selection or drag-and-drop.
* **Split-Pane & Inline Reference Modes:** View reference media side-by-side in a resizable `SourceViewerPane`, or configure Settings to embed images and videos inline inside the editor.
* **Deep-Link Citation Engine:** Copy and navigate portable relative Markdown links containing fragment offsets:
  * Video Timestamps: `#t=<seconds>`
  * PDF Pages: `#page=<number>`
  * Text Lines: `#L<number>` / `#L=<number>`
  * Image Regions: `#xywh=<x>,<y>,<width>,<height>`
* **Defensive File Validation:** Inspect file extensions and leading binary MIME magic bytes prior to loading, routing unsupported or corrupted files to a safe diagnostic fallback view.

### 2.2 Out-of-Scope
* Real-time multi-user network collaboration and cloud account synchronization.
* Optical Character Recognition (OCR) and handwriting stroke parsing.
* Native in-place editing of binary reference media (videos, images, and PDFs are treated as read-only reference sources).
* macOS platform integration (target platforms are Windows 10/11 and x86_64 Linux).

---

## 3. Requirements Specification

### 3.1 Functional Requirements

#### Workspace & Input
* **FR-1:** The system shall allow the user to open any local directory as a workspace and navigate nested folders.
* **FR-2:** The system shall support drag-and-drop file imports into the active workspace for multimedia (`.mp4`, `.mkv`, `.mov`, `.png`, `.jpg`, `.jpeg`), text (`.txt`, `.md`), and `.pdf` files.
* **FR-3:** The system shall inspect both file extensions and leading binary magic bytes (`%PDF`, `PNG`, `JPEG`, `EBML`, `ftyp`/`moov`) before loading files to detect unsupported or corrupted formats safely.

#### Output & Data Storage
* **FR-4:** All notes shall be stored strictly as standard UTF-8 `.md` files with zero proprietary binary wrappers.
* **FR-5:** The UI shall provide a resizable split-pane layout pairing the `MarkdownEditorPane` with `SourceViewerPane`, as well as a configurable inline embedding mode for images and videos.

#### Deep-Link Citation & Navigation
* **FR-6:** The system shall provide one-click actions to copy active source offsets in standard Markdown syntax:
  * Video Timestamps: `[00:12:45](media/lecture.mp4#t=765)`
  * PDF Pages: `[Page 14](docs/presentation.pdf#page=14)`
  * Text Lines: `[Line 84](readings/lecture_transcript.txt#L84)`
  * Image Regions: `[Image](images/picture.png#xywh=240,18,60,60)`
* **FR-7:** Clicking any parsed deep link in the editor shall open or focus the target asset in `SourceViewerPane` and automatically jump to or highlight the target timestamp, page, line, or bounding box.
* **FR-8:** The system shall detect external disk modifications via a side-by-side `ConflictModal` and display non-blocking toast warnings when a clicked link points to a moved or missing file.

### 3.2 Non-Functional Requirements
* **Usability & Responsiveness:** File-system scanning, binary media reading, and image decoding execute asynchronously off the UI thread to keep editor typing latency below **16 ms**.
* **Memory Efficiency:** Standalone base idle memory remains strictly under **1 GB RAM**, supported by explicit `URL.revokeObjectURL()` cleanup (`AbstractMediaSource.dispose()`) when switching or closing media.
* **Cross-Platform UI Consistency:** Scalable Vector Graphics (SVGs) replace OS-dependent Unicode emojis so interface icons render identically across platforms.
* **Reliability:** Automatic non-blocking saves occur after **3 seconds** of keyboard inactivity, supplemented by immediate active buffer flushing when switching files, closing panes, or closing the application window (`beforeunload`).
* **Maintainability:** Strict MVC separation is maintained between React Views, Controllers, Models, and the `WorkspaceManager` Façade, documented directly inside the app via `DocsModal`.
* **Portability:** Standalone native desktop builds target **Windows 10/11** and **x86_64 Linux** distributions using automated POSIX forward-slash (`/`) path normalization.

---

## 4. Primary Use Case Analysis

**Title:** Referencing a Text File (`#L` Deep-Linking)  
**Primary Actor:** Student  
**Preconditions:** The student has an open workspace containing an active Markdown note (`notes/notes.md`) and a plain-text transcript (`readings/lecture_transcript.txt`).

| Step | Actor Action | System Response |
| :--- | :--- | :--- |
| **1** | Opens `readings/lecture_transcript.txt` alongside `notes/notes.md`. | Displays a split-pane layout: `MarkdownEditorPane` on the left, line-numbered `SourceViewerPane` on the right. |
| **2** | Locates a target sentence at line 84, right-clicks the line, and selects **"Copy reference link"**. | Formats `[Line 84](readings/lecture_transcript.txt#L84)` using POSIX relative paths and copies it to the clipboard. |
| **3** | Pastes the reference (`Ctrl + V`) into the Markdown note editor. | Custom paste handler converts the Markdown syntax into a styled, clickable hyperlink. |
| **4** | Closes the transcript in the right-hand viewer pane. | `SourceViewerPane` unmounts and `MarkdownEditorPane` expands to fill 100% of the viewport. |
| **5** | Clicks `[Line 84]` inside the note. | `NavigationController` validates the file, reopens `SourceViewerPane`, scrolls smoothly to line 84, and highlights it. |

**Postconditions:** The Markdown note contains a portable, standard Markdown citation link, and the viewer displays and highlights the exact target line.

---

## 5. Software Architecture & Design Patterns

### 5.1 Technology Stack
* **Desktop Runtime:** Tauri v2 (Rust backend with `@tauri-apps/plugin-dialog` and `@tauri-apps/plugin-fs`)
* **Frontend Framework:** React + TypeScript + Vite
* **Rich-Text / Markdown Engine:** TipTap (`@tiptap/starter-kit`, `tiptap-markdown`, `@tiptap/extension-image`, `@tiptap/extension-highlight`, `@tiptap/extension-color`, and a custom `VideoExtension` node)

### 5.2 Model-View-Controller (MVC) Architecture
* **Model Layer:** Encapsulates domain state and disk/validation logic independently of React:
  * `WorkspaceDirectory`: Stores the active workspace root path and recursive `FileNode` tree.
  * `NoteDocument`: Manages active Markdown text, 3-second debounced auto-save, immediate `flushToDisk()`, and external disk conflict detection.
  * `AbstractMediaSource` (and subclasses): Encapsulates media state, Blob URL lifecycle (`dispose()`), and anchor parsing.
  * `FileTypeValidator`: Inspects file extensions and 16-byte binary MIME headers prior to loading.
* **View Layer:** Renders UI state and forwards user events without touching the filesystem directly:
  * `SidebarPane` & `WorkspaceTreePane`: Displays the workspace folder hierarchy, root-zoom controls, and live save-status indicator.
  * `MarkdownEditorPane`: Renders the TipTap WYSIWYG editor, Raw Markdown toggle, toolbar, and right-click context/radial menus.
  * `SourceViewerPane`: Delegates rendering to the native video player, zoomable image region selector, embedded PDF iframe, or line-numbered text reader.
  * `UnsupportedFilePane`: Renders a diagnostic fallback card with an **"Open in System Default Application"** action when validation fails.
* **Controller Layer:** Coordinates user inputs, Model updates, and View refreshes:
  * `WorkspaceController`: Handles folder selection, directory scanning, note creation, file switching, and `.txt` to `.md` conversion.
  * `NavigationController`: Intercepts Markdown link clicks, resolves relative paths, runs `FileTypeValidator`, commands `AbstractMediaSource.seekOffset()`, and routes to `SourceViewerPane` or `UnsupportedFilePane`.

### 5.3 Polymorphic Media Hierarchy (`AbstractMediaSource`)
`AbstractMediaSource` defines the common contract (`load()`, `validate()`, `seekOffset(anchor: string)`, and `dispose()`), allowing `NavigationController` to navigate any supported media type uniformly:
* **`TextDocumentSource`:** Parses `#L<N>` / `#L=<N>` and sets `activeLine` for gutter scrolling and highlighting.
* **`PdfDocumentSource`:** Parses `#page=<N>` and updates `activePage` for embedded PDF navigation.
* **`VideoMediaSource`:** Parses `#t=<seconds>` or `#t=HH:MM:SS` and seeks HTML5 video playback to `activeTimestamp`.
* **`ImageMediaSource`:** Parses `#xywh=x,y,w,h` into an `activeRegion` (`Rectangle`) to render coordinate highlight overlays.

### 5.4 Supporting Design Patterns
* **Observer Pattern:** `NoteDocument` acts as the Subject. Whenever content changes or auto-save status transitions (`unsaved` $\rightarrow$ `saving` $\rightarrow$ `saved`), registered observers (`MarkdownEditorPane` and `SidebarPane`) are notified automatically.
* **Façade Pattern:** `WorkspaceManager` provides a unified static interface over Tauri's native filesystem and dialog plugins, centralizing Windows-to-POSIX path normalization (`\` to `/`), relative path resolution, header byte reading, and Blob URL creation.

---

## 6. Iterative Development Plan & Delivered Milestones

| Phase | Core Deliverables Completed | Verification Milestone |
| :--- | :--- | :--- |
| **Iteration 1:** Workspace & Editor Shell (September) | Requirements gathering, MVC planning, workspace folder picker, recursive file tree, core `.md` editor, and 3-second auto-save. | Created, edited, and auto-saved raw UTF-8 Markdown files across workspace subfolders. |
| **Iteration 2:** Split View & Text/Image Deep-Linking (October) | Collapsible split-pane viewer, line-numbered `.txt` reader with right-click reference copy (`#L`), interactive image bounding-box selection (`#xywh=`), and SVG UI refinement. | Executed *"Referencing a text file"* end-to-end and verified coordinate box highlighting on images. |
| **Iteration 3:** Media & PDF Viewers (November) | Native `.mp4`/`.mkv`/`.mov` video player (`#t=`), embedded `.pdf` viewer (`#page=`), one-click offset copy actions, and configurable Split vs. Inline Embed mode. | Verified `#page=N` PDF jumping, `#t=` video seeking, and inline `<video>` / `<img>` embedding. |
| **Iteration 4:** Hardening & Delivery (December) | Cross-platform path normalization, `FileTypeValidator` and `UnsupportedFilePane`, active buffer flush on window/pane close (`beforeunload`), and final desktop packaging. | Verified clean TypeScript/Vite/Tauri production builds and full end-to-end demonstration readiness for December 2nd. |

---

## 7. Risk Assessment & Mitigations

| Identified Risk | Potential Impact | Implemented Mitigation |
| :--- | :--- | :--- |
| **Unsupported or Corrupted File Types** | App crashes, freezes, or garbled binary text when dropping `.exe`, `.zip`, or corrupt media. | **Magic-Byte Sniffing:** `FileTypeValidator` inspects leading 16-byte headers before loading; failures route cleanly to `UnsupportedFilePane`. |
| **Cross-Platform Path Inconsistencies** | Broken Markdown links when sharing workspaces between Windows (`\`) and Linux (`/`). | **POSIX Path Abstraction:** `WorkspaceManager` stores all links with forward slashes and normalizes separators during disk resolution. |
| **UI Freezing on Large Media Imports** | Typing latency exceeds 16 ms during file scanning or media loading. | **Asynchronous I/O & Cleanup:** File reads and header checks run asynchronously, and `AbstractMediaSource.dispose()` revokes Blob URLs on close. |
| **Link Rot (Moved/Renamed Files)** | Deep links break if source files are reorganized externally. | **Relative Path Binding:** Links resolve relative to the active note/workspace and display a non-blocking warning toast if a target file is missing. |

---

## 8. Verification, Build Hardening & Known Limitations

* **Static Type & Build Verification:** All cross-layer MVC interfaces were verified using strict TypeScript compilation (`tsc`) and Vite production bundling (`npm run build`), alongside Tauri desktop packaging (`npm run tauri build`).
* **Manual End-to-End Verification:** All functional requirements—including workspace traversal, 3-second auto-save, external `ConflictModal` diffing, `#L`/`#page=`/`#t=`/`#xywh=` deep-linking, inline embedding, and corrupt-file magic-byte rejection—were verified manually in the packaged desktop application.
* **Known Limitations:** Automated unit test suites and macOS-specific builds were deferred as future enhancements beyond the December 2nd delivery scope.