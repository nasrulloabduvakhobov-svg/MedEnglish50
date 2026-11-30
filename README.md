# My Daily System

Responsive productivity dashboard with PWA support.

## Features
- Dashboard with daily checklist and progress
- ADTI weekly timetable (based on the schedule provided)
- USMLE tracker with all 186 lessons and three states: Not started, Completed, Reviewed
- IELTS weekly practice checklist and score log
- ADTI subject checklist and study notes
- Statistics and JSON export
- Local-first storage using browser localStorage
- PWA manifest and service worker for install/offline shell

## Run locally
Because service workers require HTTPS or localhost, use a local server:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Publish
Upload the folder to a static hosting provider such as Vercel, Netlify, or GitHub Pages. HTTPS is required for PWA installation and service worker support.

## Install on iPhone
1. Open the published HTTPS URL in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Open it from the new home-screen icon.

## Important limitations in v1
- Data is stored on this browser/device only. It does not sync between devices.
- No account/login or cloud database yet.
- Timetable contains class times only; independent study blocks should be customized around actual commute and energy.
- The six USMLE lessons/week pacing is represented as a goal, not auto-assigned to dates.
- Back up data periodically using Statistics → Export data.
