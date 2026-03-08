# Phase plan: 02-mvp / 01-camera-pose

Execute in order. Follow branch-first, commit/push at logical points, README step, progress doc, and final approval step.

---

1. **Create and check out branch**  
   Create and switch to branch `02-mvp/01-camera-pose`.

2. **Camera access and video feed**  
   - Add hook or lib to request getUserMedia (video), attach stream to a video element, handle permission denied/unavailable, cleanup on unmount.
   - Render video in the main workout area; show clear message and CTA if camera is unavailable.
   - **Commit:** "feat: add camera hook and video feed".

3. **MediaPipe pose integration**  
   - Add MediaPipe dependency; init pose solution (e.g. in a hook). Run pose detection in a loop (e.g. requestAnimationFrame) on video frames.
   - Expose pose results (landmarks) for downstream use. Ensure cleanup on stop/unmount.
   - **Commit:** "feat: integrate MediaPipe pose detection".

4. **Rep detection and counter**  
   - Implement rep-detection logic in `src/lib/pose/` (or similar): e.g. angle-based for one exercise (push-ups or squats), threshold and direction. Keep it a pure function for testability.
   - Wire pose results into rep count; expose current count and session state (active/stopped).
   - **Commit:** "feat: add rep detection and counter logic".

5. **Timer and Start/Stop UI**  
   - Add timer (elapsed MM:SS) when session is active; start/stop buttons that start camera + pose + timer and stop them, resetting or finalizing count.
   - Style per [ui-rules](../../planning/milestones/00-initial-milestones/ui-rules.md) and [theme-rules](../../planning/milestones/00-initial-milestones/theme-rules.md).
   - **Commit:** "feat: add timer and start/stop controls".

6. **Optional keypoint overlay**  
   - Add toggle (in controls or drawer) to show/hide overlay. Draw pose keypoints/skeleton on a canvas over the video using MediaPipe landmarks.
   - **Commit:** "feat: add optional keypoint overlay for debugging".

7. **README and progress doc**  
   - Update project root README if needed (e.g. camera requirement, supported browsers). Add or update `_docs/progress/02-mvp/01-camera-pose.md` with summary of what was implemented, key files, and link to this phase plan. After user approval, final pass on progress doc and include it in the final commit in step 8.
   - **Commit:** "docs: update README and add progress for 02-mvp/01-camera-pose".

8. **Final step (after user approval)**  
   - After the user confirms the phase work is complete: add any remaining changes (e.g. progress doc update), commit, and push. Example: "chore(02-mvp): complete 01-camera-pose phase [approved]".
