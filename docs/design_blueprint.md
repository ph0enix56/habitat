# Zen Habit Tracker — Design blueprint

## 1. App Overview

The **Zen Habit Tracker** is an offline-first, mobile-centric Progressive Web Application (PWA) designed to digitalize the tactile simplicity of printed paper habit sheets (in the style of "Year in Pixels" bullet-journal grids).

Unlike conventional habit trackers that mandate binary yes/no completions, punitive streaks, notifications, or social feeds, this application focuses on calm, retrospective logging.
Users map qualitative ranges or categories (e.g., page counts read, exercise types, mood states) to distinct customizable color tokens, visually populating a full 365-day year grid or a monthly calendar.

The core philosophy is **zero friction and complete data sovereignty**:
* Instant launch, zero loading delays, 100% offline functionality.
* No accounts, no authentication, no analytics or telemetry.
* Local persistence in IndexedDB with manual JSON export and import for seamless multi-device transfer and reliable data backups.

## 2. Features: User Flows and Options

The app is organized around five core screens and accompanying primary flows:

```
[ Landing page ]
   ├── Tap "Log all habits" ─────► [ Habit Entry screen (sequential wizard) ]
   ├── Tap Habit Card ───────────► [ Habit Detail screen (Year Grid / Month Calendar) ]
   │                                    └── Tap Day / Edit ──► [ Habit Entry screen (one habit) ]
   ├── Tap Habit Options Menu ───► [ Habit configuration screen (Edit habit) ]
   └── Tap Cog icon ─────────────► [ Preferences screen (Habit options, App appearance, Data import/export) ]
                                        └── Tap "New habit" ─────► [ Habit Configuration screen (New habit) ]
```

The following sections outline the UI elements in top to bottom order, along with their expected behaviors and flows.
Unless otherwise specified, back buttons in header bars always return to the previous screen. Screens are never scrollable horizontally, and vertical scrolling must respect the stickiness of elements described on each screen design.

### 2.1 Landing page

* **Header bar:** Displays the current date formatted cleanly (e.g., *SUNDAY, OCTOBER 4*), app title, quick data backup/download icon, and "Preferences" Cog icon.

* **Daily Logging / Entry Prompt Bars:**
  * Narrow "Today" sub-header bar displaying logging status (e.g., `3 of 4 logged`), followed by a prominent action button with the text: `"Log all habits · [Today's date]"`.
  * Optional "Yesterday" reminder row with a narrower action button (`"Log all habits · [Yesterday's date]"`), toggleable via preferences.
  * Both action buttons enter the sequential Habit Entry flow, prompting to log each unlogged habit in display order for the respective date.
  * Either bar is always hidden if all habits are logged for the respective date.

* **Habit Card List:**
  * Narrow static "Your habits" header bar, followed by a vertical list of habit cards.
  * First card section displays the habit name, optional subtitle/motto (hidden when empty), and a right-aligned options menu (`⋮`).
  * Second section displays the last 7 color blocks (days), followed by an optional completion metric (e.g. `7/7` or a streak count) and a right-aligned text with current day logging status current status (e.g., `Running today`, `11–30 pages today`).
  * Card density is configurable per-habit: Full (both sections) or Compact (only the first section).
  * Tapping a habit card navigates to the Habit Detail screen, while tapping the options menu opens the Habit configuration screen, allowing to edit that habit.
  * List scrolls vertically if the number of habits exceeds the viewport height.

### 2.2 Habit Detail screen (Grid / Calendar)

* **Header Navigation:** Back arrow (`←`), habit title, year/month label with sequential chevron selectors (`‹` `›`), navigating between years or months depending on the view.

* **Selected view:** Most of the screen is occupied by either a **Year Grid** or **Month Calendar** view, with the default configurable in the Preferences.
  * **Year Grid View (365 Pixels):**
    * A matrix of cells displaying 12 labeled columns (Jan–Dec) and 31 rows (1–31).
    * Each cell is perfectly square with rounded corners, displayed in that day's logged category color or a faint outline if unlogged.
    * Tapping a cell directly opens the Habit Entry screen for that day.
    * Days exceeding a month's duration (e.g., Feb 30, Apr 31) are rendered as inactive dashes (`-`) and are not interactive.

  * **Month Calendar View:**
    * Traditional 7-column calendar grid (Mon–Sun) with labeled columns showing the selected month.
    * Tapping a filled cell highlights it with a dot indicator and outline, and renders the day's logged card below (Category chip, title, user notes, and an `Edit entry` button).
    * For these cells, the Habit Entry screen is accessed only by tapping the `Edit entry` button after selecting that day first.
    * Unlogged days are displayed with a faint outline, and tapping them directly opens the Habit Entry screen for that day.

* **Legend (Category Colors):** Visual key below the grid/calendar showing the active color swatches and their labels (e.g., *Workout, Running, Tennis, Badminton, Rest day*).

* **Day's logged card (Calendar view only):** Displays the date, logged category chip and title, optional user note, and an `Edit entry` button.

* **Segmented Switcher (Floating Bottom Pill):** Toggle between **Grid** and **Calendar**.

* In either view, the screen should never scroll vertically, and horizontally only if needed on narrow viewports. The view always expands to fill the viewport while keeping the cells square.

### 2.3 Habit entry screen and flow

* **Access Points:** Triggered via `"Log all habits"`, tapping an unlogged day on the calendar, or tapping `"Edit entry"`.

* **Header Navigation:** Back arrow (`←`) and a title displaying: the date and the habit's logging order when triggered from Log all (e.g., `October 4, 2026 (1 of 4)`), or the habit name when triggered from the Habit Detail screen (e.g., `Exercise`).

* **Main title:** Displays the habit name (when triggered from Log all), or the date as a title and the day of the week as a subtitle (when triggered from Habit Detail).

* **Radio Category Picker:** Large, ergonomic vertical list of radio selectors, titled "Select a category". Each option features its assigned color swatch, label, and native-feeling radio indicator. If the screen does not fit vertically, only this section scrolls, while other elements remain sticky.

* **Optional Journal Note:** A clean text area (`Comment`) for micro-notes (e.g., *"A slow 5 km by the river."*).

* **Actions:**
  * `Skip / remove entry` (secondary outlined button): if triggered from Log all or not yet logged, leaves the habit unlogged for that day; if triggered from Habit Detail and already entered, removes the logged entry for that day.
  * `Save entry` (primary filled pill button): saves the current entry and navigates to the next habit in sequence (or home screen if last, from Log all), or back to Habit Detail (when triggered from there).

### 2.4 Habit Configuration screen

* **Header Navigation:** Back arrow (`←`) and a title displaying `New habit` or `Edit habit` based on the context. Remains sticky at the top.

* **Metadata Inputs:** Habit name input (`Name`) and optional subtitle input (`Subtitle (optional)`).

* **Category Definition Builder:**
  * Dynamic list of colored tiers/ranges.
  * Each row includes a color swatch trigger (for picking custom hex/palette colors), an inline text label input, a delete button (`delete`), and a drag-and-drop reorder handle (`drag_handle`).
  * Action button: `+ New category`.

* **Display Configuration:**
  * `Home page visual`: Dropdown selectors for card density (*Full* or *Compact*) and counter type (*None*, *Streak* or *Count*).

* **Save Action:** Sticky bottom button: `Save habit`.

### 2.5 Preferences screen

* **General Settings:**
  * `Theme`: Segmented switcher between `Light` and `Dark`.
  * `Default habit view`: Segmented switcher between `Grid` and `Calendar`.
  * `Show yesterday section`: Boolean toggle switch to show or hide the logging prompt on the home screen.

* **Habit Management:**
  * `Active habits`: List of habits with archive actions and drag reorder handles. A `+ New habit` button at the bottom opens the Habit Configuration screen for creating a new habit.
  * `Archived habits`: Separate list showing archived habits with restore (`unarchive`) and permanent delete actions. User confirmation is required for permanent deletion.

* **Data Backup:**
  * `Export app data`: Generates a timestamped `.json` file containing all configuration and habit logs.
  * `Import app data`: File picker to parse and overwrite IndexedDB from a valid backup file.

## 3. Architectural Guidelines

### 3.1 Technological Stack

* **Runtime & Package Manager:** [Bun](https://bun.sh/) for ultra-fast package resolution, build scripts, and local execution.
* **Core Framework:** **Svelte 5** (utilizing the native Runes reactivity model: `$state`, `$derived`, `$props`, `$effect`).
* **Build Tool:** **Vite** with `@sveltejs/vite-plugin-svelte`.
* **PWA Engine:** `vite-plugin-pwa` configured with `registerType: 'autoUpdate'`, offline caching via Workbox, and a complete web app manifest.
* **Language:** **TypeScript** with strict mode (`strict: true`) for type safety across data stores and UI models.
* **Persistence:** `idb-keyval` as a lightweight IndexedDB wrapper, combined with `navigator.storage.persist()` on app startup to prevent mobile browser storage eviction.
* **Icons:** **Google Material Symbols Outlined** (variable font loaded via self-hosted `.woff2`), rendered cleanly through string names (e.g., `<span class="material-symbols-outlined">settings</span>`), establishing future readiness for a user-facing daily icon picker without bundle overhead.

### 3.2 Design Tokens & Theming Strategy

The app uses pure CSS Custom Properties (Variables) defined at the root, completely decoupled from rigid CSS-in-JS runtimes.

Dynamic habit palette colors are stored directly as hex values in the database. When rendered in cells or legend pills, they are applied via inline `style="background-color: {cat.color}"`.

### 3.3 Target Folder Structure

```
habitat/
├── public/
│   ├── favicon.svg
│   ├── pwa-192x192.png
│   └── pwa-512x512.png
├── src/
│   ├── assets/
│   │   └── fonts/                     # Self-hosted Material Symbols font
│   ├── lib/
│   │   ├── types/
│   │   │   └── index.ts               # Core TypeScript interfaces (Habit, Log, Config)
│   │   ├── stores/
│   │   │   ├── db.ts                  # idb-keyval operations & persistence logic
│   │   │   ├── habits.svelte.ts       # Reactive global state for habits and entries
│   │   │   └── preferences.svelte.ts  # Theme and global UI settings
│   │   ├── ui/                        # Reusable "Zen" atomic primitives
│   │   │   ├── Button.svelte          # Filled, outlined, icon-only variants
│   │   │   ├── Card.svelte            # Standard rounded container
│   │   │   ├── Icon.svelte            # Material Symbol font wrapper
│   │   │   ├── SegmentedControl.svelte# Bottom floating pill switch
│   │   │   ├── ModalSheet.svelte      # Mobile bottom sheet container
│   │   │   └── Input.svelte           # Standard styled inputs & textareas
│   │   └── tracker/                   # Domain-specific components
│   │       ├── HabitCard.svelte       # Home dashboard habit card
│   │       ├── YearGrid.svelte        # 12x31 interactive pixel grid
│   │       ├── MonthCalendar.svelte   # 7-day monthly view with detail panel
│   │       ├── ColorLegend.svelte     # Active palette chip row
│   │       └── PalettePicker.svelte   # Color selection popover
│   ├── views/                         # Primary screen views
│   │   ├── HomeView.svelte
│   │   ├── HabitDetailView.svelte
│   │   ├── HabitEntryView.svelte
│   │   ├── HabitConfigView.svelte
│   │   └── PreferencesView.svelte
│   ├── styles/
│   │   └── tokens.css                 # CSS variables, typography, reset
│   ├── App.svelte                     # View orchestrator & global theme mount
│   └── main.ts                        # Application mount & PWA registration
├── index.html
├── package.json
├── svelte.config.js
├── tsconfig.json
└── vite.config.js
```

### 3.4 General Design Principles

1. **Zen & Quiet:** Zero visual clutter, no aggressive red "streak lost" banners, no gamification badges. The aesthetic relies on generous whitespace, subtle borders (`#e5e5ea`), rounded corners (`18px`), and soft, muted pastels.
2. **Mobile First & Touch Ergonomics:**
   * Interactive targets must measure at least $44 \times 44\text{px}$ in touch bounding boxes, even when rendering smaller visual elements (like pixels in the Year Grid).
   * Primary interactions and modal save buttons reside in the lower half of the viewport for comfortable one-handed reach.
3. **Decoupled Primitives:** Domain components (`YearGrid`, `HabitCard`) consume basic UI primitives (`Button`, `Card`). Tweaking padding, borders, or colors across the app requires updating only `tokens.css` and the 5 primitive components in `src/lib/ui/`.

## 4. Implementation Guidelines & Best Practices

### 4.1 Strict TypeScript Models

All application data structures must be defined in `src/lib/types/index.ts` to enforce uniform shapes across storage and UI layers.

### 4.2 State Management with Svelte 5 Runes

Manage state through localized, encapsulated `.svelte.ts` modules instead of monolithic external state stores:

### 4.3 Year-in-Pixels Grid Performance & Touch Handling

* **CSS Grid Over Large Virtual DOMs:** Render the 365 cells using a single CSS Grid container with 12 columns. Avoid wrapping individual cells in complex component hierarchies; use plain `<button>` elements with `aria-label` tags containing the date and logged category.

* **Touch Targets on Dense Grids:** On narrow mobile viewports ($< 380\text{px}$), the 12-column layout can compress cells below $24\text{px}$. Enable horizontal touch scrolling (`overflow-x: auto; -webkit-overflow-scrolling: touch;`) with a minimum container width of $340\text{px}$ to preserve comfortable tap targets.

* **Days per Month Logic:** Ensure leap years and month lengths are calculated dynamically using `new Date(year, monthIndex + 1, 0).getDate()` so invalid dates (e.g., February 30) are cleanly disabled with dash placeholders.

### 4.4 Icon Implementation Pattern

Wrap Material Symbols in a typed helper component to ensure consistent rendering and size scaling.

### 4.5 Data Safety & Eviction Prevention

1. **Persistent Storage Request:** On application bootstrap, call `navigator.storage.persist()` and log the status. If granted, the browser will not wipe IndexedDB data under storage pressure.
2. **Atomic JSON Backup & Validation:** When importing JSON files, validate the object against the `AppExportPayload` schema before committing to IndexedDB. Provide explicit error messages if the JSON structure is malformed.
3. **Date Key Normalization:** Always store and query calendar dates in ISO `YYYY-MM-DD` string format (padded with leading zeros) to avoid timezone offsets and DST conversion glitches when comparing logs.
