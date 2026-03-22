# Frontend Architecture

The frontend of the Smart Business Performance Analyzer is a robust **React** application built with **Vite** and **TypeScript**. It utilizes modern global state management to handle complex user flows without prop-drilling or messy context layers.

## Technology Stack
- **React 18** + **TypeScript** for strict UI development.
- **Vite** for incredibly fast Hot Module Replacement (HMR) and optimized builds.
- **Zustand** for lightweight global state management.
- **Tailwind CSS** for fully responsive, robust, and inline utility styling.
- **React Router v6** for client-side routing.
- **Recharts** for building complex, animated data visualizations out-of-the-box.
- **Lucide React** for crisp vector icons.

## Global State Stores (`frontend/src/store/`)
We use **Zustand** to decouple state logic from React components.

1. **`authStore.ts`**: Manages the user session. It stores the JWT token cleanly and persists it to `localStorage` or `sessionStorage`. 
   - `setSession()` automatically logs the user in globally.
   - `logout()` instantly clears stored tokens and UI views.
2. **`themeStore.ts`**: Toggles Dark Mode simply by mutating a single boolean and injecting the `.dark` class securely to the main HTML `documentElement`.

## Components and Layouts
- **`AppShell.tsx`**: The main Layout wrapper. It wraps protected routes inside a `RequireAuth` component, placing the `Sidebar` and `Topbar` dynamically.
- **`RequireAuth.tsx`**: A wrapper that checks if the JWT token exists in `authStore`. If not, the user is forcefully navigated back to `/login`.
- **Reusable Components (`frontend/src/components/`)**: Minimal, heavily standardized components like `Button.tsx` and `Card.tsx` that adhere exactly to the UI guidelines and Tailwind classes, keeping styling DRY (Don't Repeat Yourself).

## The Multi-Step Analysis Pipeline (`frontend/src/pages/analysis/`)
The core feature of the app is an 8-step wizard.
* **Structure**: Steps 1 through 8 are distinct UI pages rendered by `AnalysisStepper.tsx`. 
* **State Management**: Because analysis needs to save data (e.g., step 1 file upload -> step 3 column selection -> step 8 final summary) between routes without losing context, `analysisStore.ts` stores the wizard progression.
* **Recharts Rendering**: Upon completion of the backend V3 pipeline, JSON configuration is pulled into the store and dynamically rendered by `Charts` in Steps 6 and 7, parsing the backend's strict JSON output directly into SVG components instantly.
