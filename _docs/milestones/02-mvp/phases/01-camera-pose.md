# Phase 01 – Camera and pose

**Milestone:** 02-mvp  
**Scope:** Integrate live camera, MediaPipe pose detection, rep-count logic, timer, and optional keypoint overlay. No persistence yet; in-memory session only.

## Goals

- User can grant camera permission and see a live video feed.
- MediaPipe runs on the stream; rep count is derived from pose (e.g. one exercise type to start: push-ups or squats).
- Start/Stop controls start and stop the session; timer shows elapsed time; rep counter updates in real time.
- Optional overlay: toggle to show keypoints/skeleton on the video for debugging.
- Layout and controls follow [ui-rules](../../planning/milestones/00-initial-milestones/ui-rules.md); styling follows [theme-rules](../../planning/milestones/00-initial-milestones/theme-rules.md).

## Deliverables

- Camera hook or lib: request stream, attach to video element, cleanup.
- MediaPipe init and pose loop (e.g. in a hook or lib); rep-detection logic in a small, testable function (e.g. angle thresholds).
- Workout UI: Start/Stop, timer (MM:SS), rep count, overlay toggle.
- Video area with optional canvas overlay for keypoints.
- No database yet—session exists only in memory and resets on refresh.
