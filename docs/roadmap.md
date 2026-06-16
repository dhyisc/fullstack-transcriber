# Roadmap

## Roadmap Mental Model

Build the app in layers:

1. Frontend shape.
2. Frontend state.
3. Node gateway connection.
4. File upload through the gateway.
5. Mock transcript data.
6. Export formatting.
7. Python transcription service.
8. Real transcription.
9. Async processing.
10. Persistence and accounts.
11. Deployment-ready infrastructure.

Each phase should teach one main concept. Avoid combining several unfamiliar technologies in the same step.

## Phase 0: Documentation And Project Rules

**Goal:** Define the project direction before implementation.

- Keep the old Streamlit app as reference only.
- Define target stack.
- Define guest-first product direction.
- Define learning missions.
- Define UI design principles.
- Later, add `AGENTS.md` repository rules for code quality and workflow.

**Exit Criteria:**

- Planning docs describe what to build and what not to build yet.
- The roadmap separates Learning MVP, Real MVP, Portfolio MVP, and future features.

## Phase 1: Static React UI

**Goal:** Learn React page structure, TSX, Tailwind layout, and component boundaries.

- Scaffold React + TypeScript + Vite.
- Add Tailwind.
- Build a static transcription workspace.
- Use mock text directly in components at first.
- No backend.
- No upload logic.

**Exit Criteria:**

- App opens in the browser.
- Page visually communicates upload, transcript, and export areas.
- Components are small enough to understand.

## Phase 2: React State And Upload UI

**Goal:** Learn client-side state before involving the backend.

- Add file picker and drag/drop UI.
- Store selected file in React state.
- Show file name, size, and type.
- Add validation messages for unsupported file types.
- Add disabled/loading button states.

**Exit Criteria:**

- User can select a file.
- UI updates without page refresh.
- Invalid files show clear feedback.

## Phase 3: Node Gateway Health And Mock Endpoint

**Goal:** Learn where the main web backend sits in the stack.

- Scaffold a small Node.js + TypeScript API gateway.
- Add `GET /health`.
- Add a mock transcript endpoint.
- Call the endpoints from React.
- Display loading, success, and error states.

**Exit Criteria:**

- React can call the Node gateway.
- You can explain request, response, status code, and JSON.
- You can explain that the gateway is the frontend-facing backend.

## Phase 4: File Upload Without Whisper

**Goal:** Learn multipart file upload separately from transcription.

- Add Node gateway upload endpoint.
- Accept one file.
- Validate basic file metadata.
- Return file name, MIME type, and size.
- Do not run Whisper yet.

**Exit Criteria:**

- React sends a real file to the Node gateway.
- The gateway returns structured JSON about the file.
- Upload errors are visible in the UI.

## Phase 5: Mock Transcript Rendering

**Goal:** Learn the transcript data shape before real AI output.

- Return mock transcript segments from the Node gateway.
- Render timestamped segments in React.
- Add simple transcript editing in React state.
- Keep export based on the current edited transcript state.

**Exit Criteria:**

- Transcript segments render from API data.
- Edited text updates the exported result.
- Data shape matches the future real transcription shape.

## Phase 6: Export Formatting

**Goal:** Learn pure functions and tests through useful product behavior.

- Implement `.txt` formatting.
- Implement `.srt` formatting.
- Implement `.vtt` formatting.
- Add tests for timestamp formatting.
- Add UI controls for export format.

**Exit Criteria:**

- Exports are generated from transcript segments.
- SRT and VTT timestamps are correct.
- Formatting logic is tested outside the UI.

## Phase 7: Python/FastAPI Transcription Service Boundary

**Goal:** Learn why the AI/media service is separate from the main Node gateway.

- Scaffold a small Python/FastAPI transcription service.
- Add an internal health endpoint.
- Add a temporary mock transcription endpoint.
- Call the Python service from the Node gateway, not directly from React.
- Keep response shape compatible with the existing mock transcript segments.

**Exit Criteria:**

- React still talks only to the Node gateway.
- The Node gateway can call the Python service.
- You can explain why Node owns web-app concerns and Python owns transcription.

## Phase 8: Real Small-File Transcription

**Goal:** Add `faster-whisper` only after the upload, gateway, and service flow are clear.

- Install Python transcription dependencies.
- Add a Python transcription service function.
- Start with tiny local files.
- Add language selection.
- Add optional transcription settings from the prototype.
- Return normalized transcript segments.

**Exit Criteria:**

- A tiny audio/video file can produce a real transcript.
- The UI does not need major changes because mock and real transcript shapes match.
- Known limits are documented in the UI or README.

## Phase 9: Async Jobs With Redis And Workers

**Goal:** Refactor from synchronous learning flow to production-shaped processing.

- Add Redis.
- Add a worker process for transcription jobs.
- Create transcription jobs.
- Move real transcription out of normal request/response.
- Add job statuses: queued, processing, completed, failed.
- Add polling from React.

**Exit Criteria:**

- Upload creates a job quickly.
- Worker processes the job.
- UI shows status changes.
- Failed jobs show readable errors.

## Phase 10: PostgreSQL Persistence

**Goal:** Store jobs and transcripts durably.

- Add PostgreSQL.
- Add database models for jobs and transcript segments.
- Include nullable `user_id` from the start.
- Store guest jobs with `user_id = null`.
- Store user jobs with `user_id` after auth exists.

**Exit Criteria:**

- Completed transcripts survive backend restart.
- Data model supports guest-first now and accounts later.

## Phase 11: Minimal Auth

**Goal:** Add accounts only after the core guest flow works.

- Add email/password signup.
- Add email/password login.
- Use HttpOnly session cookies.
- Add logout.
- Add current-user endpoint.
- Connect saved history to logged-in users.

**Exit Criteria:**

- Guests can still transcribe without login.
- Logged-in users can view saved history.
- Job access is scoped correctly.

## Phase 12: Portfolio Readiness

**Goal:** Make the project presentable to reviewers.

- Add folders.
- Add summaries if the core app is stable.
- Add settings.
- Add Docker Compose.
- Add S3-compatible storage.
- Improve README and screenshots.
- Add a short architecture explanation.

**Exit Criteria:**

- A reviewer can run the app locally.
- The README explains the learning path and architecture.
- The app demonstrates frontend, backend, database, auth, background jobs, and product design.
