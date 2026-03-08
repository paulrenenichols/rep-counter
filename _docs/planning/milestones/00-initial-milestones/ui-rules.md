# UI rules

Visual and interaction guidelines for the rep counter app. See [theme-rules.md](theme-rules.md) for colors and tokens.

---

## Design principles

- **Clarity first:** Numbers (rep count, timer) are large and readable; primary actions (Start/Stop) are obvious.
- **Video is hero:** Camera feed occupies the main area; controls support it without competing.
- **Minimalist but bold:** Generous spacing, rounded corners, big touch targets. Premium fitness feel, not a toy.
- **Progressive disclosure:** Drawer hides log/stats/charts until the user needs them; main view stays focused on the workout.

---

## Layout

- **Desktop:** Main area = video + overlay; controls (counter, timer, start/stop, overlay toggle) visible—e.g. below or beside the video. Drawer = sidebar (e.g. left), open/close by button.
- **Mobile portrait:** Video full-width; controls in a bottom strip or collapsible bar. Drawer = slide from left (overlay or push); open by button or swipe.
- **Mobile landscape:** Prefer side-mounted controls and drawer so video remains large.
- All layouts responsive; use Tailwind breakpoints consistently (e.g. `sm`, `md`, `lg`).

---

## Components and behavior

- **Start / Stop:** Primary button style; clear state (e.g. “Start” vs “Stop” with distinct color). Disable or hide when camera is unavailable.
- **Rep counter:** Prominent number; optional label “Reps”. Updates in real time during a session.
- **Timer:** Elapsed time (e.g. MM:SS); visible when session is active.
- **Overlay toggle:** Optional; in controls or drawer. Toggles keypoints/skeleton on the video feed.
- **Drawer:** Contains tabs: Log, Stats, Charts. Tab labels or icons; active tab clearly indicated. Close button or tap-outside to close on mobile.
- **Log list:** Rows: date, exercise, reps (and optional duration). Newest first. Scrollable.
- **Stats tab:** Summary cards or text: totals, averages, weekly trends. No chart here (that’s Charts tab).
- **Charts tab:** Recharts line/bar; responsive container. Clear axis labels and legend if needed.
- **Theme toggle:** In drawer (e.g. icon or dropdown: Light / Dark / System). Persisted via [theme-rules](theme-rules.md).

---

## Interaction

- Buttons and tappable areas: minimum touch target ~44px; adequate spacing to avoid mis-taps.
- Prefer immediate feedback: counter updates live; button state changes on click; drawer animates open/close.
- Camera permission: show a clear message and CTA if permission is denied or unavailable.
- Loading: show a simple loading state while MediaPipe or sql.js initializes; avoid blocking the whole UI for long.

---

## Accessibility

- Semantic HTML where possible (e.g. `button`, `nav`, headings in drawer).
- Sufficient color contrast per theme (see theme-rules).
- Optional: announce rep count or timer updates to screen readers (e.g. `aria-live` region) for critical feedback.

---

## Don’ts

- Don’t clutter the main workout view with secondary actions; keep them in the drawer or a single control strip.
- Don’t use tiny text for counter or timer.
- Don’t rely on color alone for state (e.g. pair “Stop” with icon or label).
