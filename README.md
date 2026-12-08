# UofC Career Ventures - CPSC 481

Final functional prototype of the Group 1 Student Career Search Portal. It is a student-facing redesign of the University of Calgary’s career portal. Students can search for jobs, check how their skills match a posting, save and compare opportunities, submit sample applications, track deadlines, and update their career profiles.

## Working demo

[Open the Student Career Search Portal](https://ebitimidambo.github.io/UofC-Career-Ventures-CPSC-481/)

| Account | Username | Password |
| --- | --- | --- |
| Primary demo account | `jialin.zhang` | `demo456` |
| Backup demo account | `erin.kim` | `demo123` |

Use the mock credentials above to sign in.

## Directory structure

| Path | Purpose |
| --- | --- |
| `index.html` | The login page and entry point for the prototype. |
| `pages/` | The main screens students use after signing in, including Home, Job Search, Job Details, Application Submission, Applications, Saved Jobs, Comparison Tool, Calendar, My Profile, and Edit Profile. |
| `components/` | Shared HTML for the sidebar and top bar. The pages load these components so navigation, notifications, and logout are available throughout the portal. |
| `assets/css/` | Stylesheets for individual pages and shared components. These define the layouts, colours, buttons, and other visual elements. |
| `assets/js/` | JavaScript for loading shared components and handling interactions such as signing in, filtering jobs, submitting applications, and editing profiles. The shared data service manages browser storage. |
| `assets/svg/` | SVG icons used throughout the interface. |
| `data/` | JSON files containing the sample accounts and job postings used in the demo. |

## How the prototype works

The portal uses HTML, CSS, and JavaScript and runs directly in the browser. It loads its starting data from JSON files and uses browser `localStorage` to mock a database. Changes such as bookmarked jobs, submitted applications, and profile edits carry over between pages and persist when you reopen the portal in the same browser. Each browser keeps its own copy of that data. Open the demo in a fresh private window to start from the sample data.

Some features simulate services that would be part of a full implementation. **Ask Anything** uses rule-based responses to demonstrate how users could ask follow-up questions about the jobs they’ve compared. Calendar reminders download a calendar file that can be imported into a calendar app.

## Run locally

From the repository root, start a local server:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000). VS Code Live Server also works.

The local server lets the browser load the shared components and JSON files. The prototype has no package installation or build step.