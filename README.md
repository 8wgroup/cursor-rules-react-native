# Cursor Rules for React Native

This repository provides a **scoped Cursor ruleset** for modern **React Native** development with **TypeScript**. The rules are split into small, high-signal `.mdc` files so agents load relevant guidance for the task at hand instead of one long, always-on prompt.

## Why scoped rules?

- **Focused context**: navigation rules apply when you work in routing files; testing rules apply in test files—without diluting every conversation with unrelated policy.
- **Easier maintenance**: update one concern (lists, accessibility, native modules) without editing a monolithic document.
- **Predictable behavior**: only the project-wide invariants are always active; everything else attaches by file pattern or when you enable a manual rule.

## Defaults

- **Expo-first** for mainstream greenfield work and typical product apps; reach for bare workflows only when project constraints require it.
- **Expo Router** is the default recommendation for new **Expo** apps; it still maps to **React Navigation** concepts under the hood, so stack/tab patterns and interoperability guidance remain relevant.

These rules assume **TypeScript**, **pure function components and hooks**, **effects only for real external synchronization**, **accessible platform-appropriate UI**, **pragmatic list/render performance**, and **typed boundaries** around APIs, persistence, and native capabilities.

## Repository structure

```text
.cursor/rules/
  00-rn-project-invariants.mdc
  10-typescript-and-react-style.mdc
  20-react-native-ui-and-components.mdc
  30-state-data-fetching-and-effects.mdc
  40-navigation-and-routing.mdc
  50-performance-and-lists.mdc
  60-accessibility-and-platform-behavior.mdc
  70-testing.mdc
  80-native-modules-and-device-capabilities.mdc
  90-manual-large-refactor.mdc
README.md
LICENSE
.gitignore
```

### Rule files

| File | Purpose |
|------|---------|
| `00-rn-project-invariants.mdc` | Repo-wide engineering invariants: minimal diffs, preserve architecture, TypeScript-first, no secrets in logs, dependency discipline, and migration awareness. **Always on.** |
| `10-typescript-and-react-style.mdc` | Function components, naming, types, immutable updates, lean props, pure render, hooks extraction, and avoiding unnecessary memoization. |
| `20-react-native-ui-and-components.mdc` | Core RN composition, `Pressable`, styling consistency, small presentational components, and separation from data/business logic. |
| `30-state-data-fetching-and-effects.mdc` | Local vs shared state, server vs UI state, effects for synchronization only, async races, loading/error/empty states, typed boundaries. |
| `40-navigation-and-routing.mdc` | Expo Router defaults, typed params, stack/tab behavior, deep linking alignment, and cautious refactors. |
| `50-performance-and-lists.mdc` | `FlatList`/`SectionList`, stable keys, lean `renderItem`, rerender pitfalls without premature micro-optimization. |
| `60-accessibility-and-platform-behavior.mdc` | Labels, roles, states, touch targets, Dynamic Type, platform-appropriate dialogs and navigation affordances. |
| `70-testing.mdc` | Jest baseline, RN Testing Library and Detox when already in use, behavioral tests, deterministic async, fixtures over real network. |
| `80-native-modules-and-device-capabilities.mdc` | Expo SDK first, typed native boundaries, permissions and failure modes, platform capability guards, New Architecture awareness. |
| `90-manual-large-refactor.mdc` | **Manual rule**—enable for large migrations: seams, phased steps, behavior preservation, risk notes. |

## Usage

1. Copy the `.cursor/rules/` directory into your project (merge with existing rules if you already have some).
2. Restart Cursor or reload the window if rules do not appear.
3. Keep **`00-rn-project-invariants.mdc`** as the only `alwaysApply: true` rule unless you intentionally promote others.

Only **`00-rn-project-invariants.mdc`** is configured as always-on. Other rules apply based on globs or when you attach the manual refactor rule for large work.

## Who this is for

- Teams shipping **Expo** apps or **Expo-compatible** workflows.
- **React Native** codebases using **TypeScript** and component-driven UI.
- Engineers who want **practical Cursor guidance** without bloated, all-purpose prompts.

## Notes

- If your repository is **bare React Native** rather than Expo, keep the same rules but treat Expo-specific bullets as **optional**—prefer native or community modules already in the project.
- Older code may follow different conventions; **preserve local patterns** when touching legacy areas, and modernize only when the task calls for it.

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 YOUR_NAME

Replace `YOUR_NAME` in `LICENSE` (and the line above) with the copyright holder before publishing your fork.
