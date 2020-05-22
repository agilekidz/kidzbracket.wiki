## Libraries

## Folder structure

The folder structure used in this project is heavily inspired by [this Gist](https://gist.github.com/ryanflorence/daafb1e3cb8ad740b346) by Ryan Florence.

## Component structure

Components are separated into multiple files as follows

```
component
├── component-data.tsx (optional)
├── component-logic.tsx (optional)
├── component-styles.ts (optional)
├── component-view.tsx
└── index.ts
```

in order to separate the view and the logic. The `component-data.tsx` fetches data, the `component-logic.tsx` contains logic, such as state, the `component-styles.ts` contains css styling for the view, and the `component-view.tsx` only contains HTML markup and/or other components, no logic. All properties that the view needs are passed down from the logic or data. The `index.ts` only imports from the component file furthest up in the hierarchy (data > logic > view) and re-exports it.
