# High-Signal PR Report Example

**Title:** `feat(chapters): preserve previous chapter HTML while rebuilding`

````markdown
## Goal

Allow readers to keep reading the existing chapter content while a chapter rebuild (`POST /api/chapters/:id/` with `{"force": true}`) is queued or generating, and surface a non-destructive warning banner if the rebuild fails instead of wiping out the previously ready HTML.

## Logical Walkthrough

```mermaid
stateDiagram-v2
    [*] --> ready: Initial transcription succeeds
    ready --> generating: POST /api/chapters/:id/ {"force": true} (keeps html, clears error)
    generating --> ready: New transcription succeeds (replaces html)
    generating --> ready: New transcription fails (keeps old html, sets error banner)
```

1. **Retain existing chapter HTML across rebuild transitions** (`server/migrations/v0003_keep_previous_chapter_html.sql`, `server/db/chapters.py`)
   Transitioning a `ready` chapter back to `generating` no longer nulls out `chapters.html`. When a worker fails to regenerate a chapter that already has `html`, the status returns to `ready` while recording the failure message in `chapters.last_error`.
2. **Swap anchor map entries atomically on completion** (`server/services/transcribe.py`, `server/api/chapters.py`)
   The worker keeps the previous chapter's cross-chapter anchor map active while regeneration is in flight and replaces those entries in the same transaction that commits the newly compiled HTML.
3. **Render in-flight spinner and non-destructive error banner over preserved content** (`web/src/components/ChapterView.tsx`, `web/src/styles/chapter.css`)
   When `html` is non-empty, `ChapterView` stays mounted during `generating` with an inline header spinner, and renders a retryable warning banner above the preserved text when `last_error` is present.

## Plan Drifts & Surprises

- **Cascade cleanup on outline rebuild**: While testing full document outline rebuilds (`{"outline": true}`), deleting old chapter rows left orphaned chapter job records in `jobs`. Added `ON DELETE CASCADE` on `jobs.chapter_id` in `v0003_keep_previous_chapter_html.sql` so outline rebuilds remain atomic.
- **Anchor map consistency**: The initial plan rebuilt anchors at job start, which temporarily broke cross-chapter links while regeneration was still running. Deferred anchor replacement until new chapter compilation succeeds.

## Live Evidence

- **Live API state transition during forced rebuild and simulated worker failure**:
  ```console
  $ curl -s -X POST http://127.0.0.1:8000/api/chapters/ch_01/ -d '{"force":true}' | jq '{status, has_html: (.html != null), last_error}'
  {
    "status": "generating",
    "has_html": true,
    "last_error": null
  }
  $ # After worker fails with injected upstream timeout:
  $ curl -s http://127.0.0.1:8000/api/chapters/ch_01/ | jq '{status, has_html: (.html != null), last_error}'
  {
    "status": "ready",
    "has_html": true,
    "last_error": "transcription timed out after 30s"
  }
  ```
- **Browser E2E view (warning banner rendered above preserved chapter HTML)**:
  ![Rebuild failure banner over preserved chapter content](https://github.com/user-attachments/assets/example-rebuild-banner.png)
````
