# Simply Assignment Tracker

Keep track of assignments and their due dates. Add an assignment, pick a due date, mark it done, filter the list, and clear it when you're finished. The list is saved in your browser's local storage, so it is still there when you come back.

Live: https://simply-at.netlify.app

The app starts empty: add an assignment to see it in action. There is also a small food search page, which I used to practise routing and list filtering.

## Stack

React 18, TypeScript, Vite, Zustand for state, TanStack Router for routing, Tailwind CSS.

## Run it

```bash
npm install
npm run dev
```

Then open the local address Vite prints. `npm run build` produces the production build in `dist/`.

## What I practised

- Global state with Zustand instead of prop drilling
- File-based routing with TanStack Router
- Persisting state to local storage and loading it back on start
