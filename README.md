# DrumLevel

A mobile-first practice tracker and social prototype for drummers. Record self-reported tempos, track personal records, compare hand and foot speed, and share practice activity.

## Features

- Standard library of 20 exercises organized by Beginner, Intermediate and Advanced difficulty, with exercise-type filters.
- Practice logging: tempo, subdivision, duration, attempt type, technique and notes.
- Speed calculations in hits per second, including individual limb rates: BPM × hits per beat ÷ 60.
- Personal records and exercise history, with separate speed-burst and sustained practice views.
- Local profiles, activity feed, follows, likes and comments.
- Categorized forum with topics and replies across local demo accounts.
- Band and project links, plus optional YouTube video embeds in profiles.
- Web Audio metronome with BPM slider/direct entry, subdivisions (including quarters, eighths and sixteenths), volume control, accented beats, and synchronized sticking or sheet music mode.
- Responsive desktop and mobile layouts, including phone rotation and touch controls.
- Export and import practice records as JSON.

## Run the prototype

Clone or download the repository and open `index.html` in a modern browser. For the best mobile experience, serve it over HTTPS (for example, through GitHub Pages). No build, dependencies, or backend are required.

### Demo account

Use username **dev** and password **dev**. This is a deliberately public, browser-local test account, not a production credential.

## Technical approach

- HTML5, CSS media queries, and vanilla JavaScript.
- Browser local storage for practice records and profiles.
- Web Crypto PBKDF2 for prototype password hashing.
- SVG progress charts and original practice-pattern staff notation.
- Web Audio scheduling using the browser audio clock and a master gain control.
- No external libraries, analytics or API keys required. YouTube players load only on request.

The current version is a **front-end prototype**. Accounts, practice records and social activity are stored in each browser; users on different devices cannot yet interact or sync their data. All performance measurements are self-reported. Sample community posts are illustrative, and browser-local sign-in is not secure production authentication. Do not use a real password.

## Roadmap

- Backend API and shared database for real user accounts and social features.
- Production authentication and privacy settings.
- Cross-device synchronization.
- Expanded training analytics.

## Hosting

GitHub Pages can serve this repository directly from the `main` branch and root folder. In repository settings, select **Pages → Deploy from a branch → main → / (root)**.

