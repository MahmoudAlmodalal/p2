# Quick Tasks

A small React task dashboard for capturing work, setting priorities and due dates, and reviewing today’s tasks and progress. It includes demo tasks and light and dark themes.

## Run locally

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. The app has no accounts or backend: task and theme data stay in the current browser. When browser storage is unavailable, new changes remain in the open session. The app retries saving when storage is accessible again, without replacing a different snapshot written by another tab. Unpersisted changes may be lost when the tab closes. Resetting the demo replaces the current demo task list.

## Checks

```sh
npm test
npm run typecheck
npm run build
```
