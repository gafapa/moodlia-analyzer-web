# MoodlIA Analyzer Web

> [!WARNING]
> **Discontinued.** This project is no longer maintained and the repository is archived. It is replaced by [MoodlIA Analyzer](https://github.com/gafapa/moodlia-analyzer), a desktop app for Windows, macOS and Linux that connects to any Moodle site with or without the MoodlIA plugin and covers this project's analyses and more.

Client-side web application that reproduces the core Moodle analysis workflow of the desktop Python project in a React + Vite stack.

[Status](#status) · [Getting started](#getting-started) · [Usage](#usage) · [Development](#development) · [Security and privacy](#security-and-privacy) · [Documentation](#documentation) · [License](#license)

## Status

Implemented frontend-only application. English and Spanish are maintained. Direct Moodle access depends on the site's REST permissions and browser CORS policy.

Implemented as a frontend-only SPA.

- No custom backend.
- Data is fetched directly from the Moodle REST API from the browser.
- Profile names, Moodle URLs, UI language, and non-secret AI settings are stored locally in the browser. Moodle tokens and AI API keys remain in session storage and disappear when the browser session ends.

## Getting started

### Local launch

Requirements:

- Node.js 22+
- npm 10+

Commands:

```bash
npm install
npm run dev
npm run lint
npm run build
```

Default local execution target:

- Dev server host: `localhost`
- Preview host: `localhost`

Open the app locally with:

```text
http://localhost:5173/moodlia-analyzer/
```

## Usage

### Scope

The current web app includes:

- Moodle connection with token or credential-based token generation
- Optional Chrome extension bridge for Moodle requests when browser CORS blocks direct access
- White, high-contrast visual theme with a cleaner information hierarchy
- Course listing and selection with a dedicated action card, inline threshold control, and direct double-click analysis
- Course listings enriched with readable Moodle category names from the category catalog
- Configurable passing threshold
- Course-wide student analysis
- Student risk classification and recommendations
- Working UI language switching for shared labels and the main workflow screens
- UI language support is now intentionally limited to English and Spanish, the two fully maintained catalogs
- Nested tabbed course and student workspaces so each major area is split into focused subviews instead of one long scroll
- Larger chart canvases for comparative views, heatmaps, and question review charts
- Built-in explanations for every analysis block, now structured as short "what it shows / how to read it / why it matters" guides inside the chart surfaces
- Persistent workspace navigation so the app remembers the last dashboard and student subviews
- IndexedDB-backed local analysis cache keyed by Moodle host, course, and passing threshold for faster re-entry; entries expire after four hours and can be cleared from the connection screen
- Lazy-loaded analytics screens and chart-heavy workspaces to reduce the initial bundle and improve startup time
- Trend comparison views that contrast the latest 7-day window against the previous one for course activity, participation, and submissions
- Intervention center with automatic alerts, dynamic student segments, and a prioritized intervention queue
- Advanced student roster controls with quick filters, sorting, and CSV/JSON export
- Expanded course analytics including engagement distributions, predicted vs actual grades, risk-ranked students, top-vs-bottom cohorts, course funnel, forum activity by risk, activity heatmaps, persistence vs consistency, submission punctuality, quiz performance by activity, course activity mix, section workload, completion bottlenecks, resource format distribution, assessment timelines, and assignment grading turnaround
- Expanded student analytics including radar profile, percentile view, recent-vs-previous momentum summaries, quiz history, question-level quiz review, submission timing, weekly activity, activity heatmaps, submission status breakdown, forum interaction breakdown, tracked completion by activity type, grading turnaround per assignment, persistence and consistency indicators, and prediction summaries
- Optional AI-assisted reports through a local OpenAI-compatible endpoint

### Verified Moodle API coverage

Validated against a live Moodle instance on April 15, 2026:

- Target instance: `https://centros.edu.xunta.gal/iesmontevila/aulavirtual`
- The provided token exposed 467 web service functions through `core_webservice_get_site_info`.
- `core_enrol_get_my_courses` can be sparse or incomplete for some tokens, so the client falls back to `core_enrol_get_users_courses` and then `core_course_get_courses`.
- Verified working read endpoints for analytics included course contents, enrolled users, grade items, activity completion, assignments, assignment grades, submissions, quizzes, attempt review, forums, pages, resources, calendar action events, course modules, analytics contexts, and course grade overview.
- `mod_quiz_get_attempt_review` is now used lazily from the student assessment workspace so the app can inspect question-level outcomes without slowing down the full-course analysis phase.
- Verified live limitations included optional logs (`report_log_get_log` failed on this Moodle service) and course completion criteria (`core_completion_get_course_completion_status` returned `nocriteriaset` when the course did not define course-level completion rules).

See `MOODLE_API_AUDIT.md` for the field-level audit summary used to expand the frontend analytics.

### Chrome extension bridge

The Chrome MV3 extension lives in the separate `moodlia-browser-bridge` project.

Use it when:

- the Moodle server has broken CORS headers
- you still want to keep the main app frontend-only

Load it in Chrome:

1. Open `chrome://extensions`
2. Enable **Developer mode**
3. Click **Load unpacked**
4. Select your local `moodlia-browser-bridge` project directory

Once installed on the same browser/profile as the app, the web UI will detect the `proxy-extension` bridge automatically and route Moodle API requests through it.

If the extension is not installed, the connection screen now shows an explicit installation warning with the required steps.

### Constraints

- Browser access depends on the Moodle instance allowing the required REST endpoints and CORS policy.
- Credential-based token generation is only possible when the Moodle site allows browser requests to `login/token.php`.
- Local AI integrations expose requests from the browser directly to the configured endpoint.
- AI report payloads omit student names and email addresses, but still contain internal identifiers and academic metrics. Use only an institution-approved endpoint.
- Remote Moodle and AI-provider URLs must use HTTPS. HTTP is accepted only for loopback development services, and credential-bearing requests reject redirects.
- Some Moodle tokens do not return reliable data from `core_enrol_get_my_courses`; the app already falls back to user-course and catalog endpoints to avoid an empty course picker.
- Some Moodle services do not expose logs even when the rest of the course endpoints are available; the app treats logs as optional and keeps analysis working without them.
- If Moodle returns invalid CORS headers, such as multiple `Access-Control-Allow-Origin` values, this frontend-only app cannot connect. In that case you need either a server-side fix or a backend/proxy.

## Development

### Declared dependency ranges

- `react@^19.2.5`
- `react-dom@^19.2.5`
- `vite@^8.3.5`
- `typescript@^6.0.2`
- `framer-motion@^12.38.0`
- `recharts@^3.8.1`
- `lucide-react@^1.8.0`

`package-lock.json` records the exact installed dependency versions; the ranges above come from `package.json`.

### Project structure

- `src/api/moodleClient.ts`: Moodle REST client for browser use.
- `src/analysis/dataCollector.ts`: raw course and student data collection.
- `src/analysis/metrics.ts`: per-student metric computation.
- `src/analysis/courseAnalyzer.ts`: prediction, risk, recommendations, and course aggregates.
- `src/analysis/reportAgent.ts`: optional local AI report generation.
- `src/components/dashboard/`: specialized dashboard panels for trends, intervention workflows, and roster management.
- `src/constants/ui.ts`: shared UI constants such as risk colors and default form values.
- `src/components/common/`: reusable UI building blocks such as tiles, tabs, heatmaps, report panes, dialogs, and loading overlays.
- `src/components/screens/`: top-level application screens split by workflow stage.
- `src/lib/analysisCache.ts`: four-hour IndexedDB storage for cached course analyses, including explicit deletion controls.
- `src/lib/courseInsights.ts`: derived trend, alert, intervention, and segmentation helpers.
- `src/lib/extensionBridge.ts`: page-to-extension bridge for Chrome MV3.
- `src/lib/storage.ts`: browser persistence for profiles, AI settings, language, runtime diagnostics, and workspace navigation preferences.
- `src/lib/uiData.ts`: chart-oriented data helpers shared across screens, including funnel, heatmap, cohort, completion, assessment timeline, and grading turnaround datasets.
- `src/App.tsx`: application shell and state orchestration.
- `src/lib/`: storage, formatting, i18n, shared analytics helpers, and shared UI data helpers.
- `MOODLE_API_AUDIT.md`: live Moodle REST audit describing verified endpoints, payload coverage, and known limitations.

### Quality checks

```bash
npm run check
```

This command runs linting, behavioral tests, TypeScript checking, and the production build. Tests cover Moodle authentication and REST requests, optional-endpoint fallbacks, student metrics, and browser persistence.

The 2026-10-25 development-tool lockfile refresh updates Vite to 8.3.5,
Vitest and its mocker to 4.1.12, and Zod to 4.6.7. The complete `npm audit`
reports zero known vulnerabilities for this lockfile. CI checks lint, tests,
TypeScript and the production build, and fails on moderate or higher audit
findings with `npm audit --audit-level=moderate`.

## Security and privacy

Moodle data is fetched directly by the browser. Profile names, Moodle URLs and non-secret settings persist locally; Moodle tokens and AI keys remain in session storage. Optional AI analysis sends selected content to the configured provider.

## Documentation

- [Project Pages](https://gafapa.github.io/moodlia-analyzer-web/)

Build the repository documentation portal with `python tools/build-project-page.py`. Its status comes from this README; purpose and first steps are maintained in `docs/project-page.json`. The `pages.yml` workflow publishes the portal without deploying the application or changing `moodlia.com`.

Browser-based Moodle analysis; [Analyzer Desktop](https://github.com/gafapa/moodlia-analyzer-desktop) provides the Python alternative.

- [Source code](https://github.com/gafapa/moodlia-analyzer-web)
- [Issue tracker](https://github.com/gafapa/moodlia-analyzer-web/issues)
- [MoodlIA website](https://moodlia.com)


## License

Released under the MIT License. See `LICENSE`.
