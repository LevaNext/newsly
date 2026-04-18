# Newsly

Cross-platform app built with **Expo** and **React Native**. Uses file-based routing, TypeScript, **pnpm** for installs, and **Biome** for linting and formatting.

[![Expo](https://img.shields.io/badge/Expo-SDK%2054-000020?style=flat&logo=expo)](https://expo.dev)
[![React Native](https://img.shields.io/badge/React%20Native-0.81-61DAFB?style=flat&logo=react)](https://reactnative.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![pnpm](https://img.shields.io/badge/pnpm-10-F69220?style=flat&logo=pnpm&logoColor=white)](https://pnpm.io)
[![Biome](https://img.shields.io/badge/Biome-2-60A5FA?style=flat&logo=biome)](https://biomejs.dev)

---

## Stack

| Area | Choice |
|------|--------|
| Runtime & tooling | [Expo](https://expo.dev) SDK 54 |
| UI | [React](https://react.dev) 19 · [React Native](https://reactnative.dev) 0.81 |
| Navigation | [Expo Router](https://docs.expo.dev/router/introduction/) (file-based routes in `app/`) |
| Language | [TypeScript](https://www.typescriptlang.org) |
| Package manager | [pnpm](https://pnpm.io) (version pinned via `packageManager` in `package.json`; enable with [Corepack](https://nodejs.org/api/corepack.html)) |
| Lint & format | [Biome](https://biomejs.dev) (single tool instead of ESLint + Prettier) |

---

## Requirements

- [Node.js](https://nodejs.org) (LTS recommended)
- [pnpm](https://pnpm.io/installation) — e.g. `corepack enable && corepack prepare pnpm@10.33.0 --activate` to match the repo

---

## Getting started

Install dependencies:

```bash
pnpm install
```

Start the dev server:

```bash
pnpm start
```

Then use the terminal UI to open:

- [iOS Simulator](https://docs.expo.dev/workflow/ios-simulator/) (`pnpm ios`)
- [Android emulator](https://docs.expo.dev/workflow/android-studio-emulator/) (`pnpm android`)
- [Expo Go](https://expo.dev/go) or a [development build](https://docs.expo.dev/develop/development-builds/introduction/)
- Web (`pnpm web`)

Edit routes and screens under **`app/`**. Shared UI lives in **`components/`**.

---

## Scripts

| Command | Description |
|---------|-------------|
| `pnpm start` | Expo dev server ([`expo start`](https://docs.expo.dev/workflow/expo-cli/)) |
| `pnpm ios` | Start and open iOS simulator |
| `pnpm android` | Start and open Android |
| `pnpm web` | Start web target |
| `pnpm check` | Run Biome: lint + format check |
| `pnpm lint` | Same as `pnpm check` |
| `pnpm lint:fix` | Biome with `--write` (apply safe fixes + format) |
| `pnpm run reset-project` | Move starter app to `app-example` and scaffold a blank `app/` |

---

## Code quality

- Config: [`biome.json`](./biome.json)
- CI / pre-commit: run `pnpm check` and fix with `pnpm lint:fix` as needed
- For fixes Biome marks as unsafe: `pnpm exec biome check --write --unsafe .`

VS Code: install the recommended **Biome** extension (see [`.vscode/extensions.json`](./.vscode/extensions.json)) for format-on-save aligned with the project.

---

## Reset to a blank app

When you outgrow the template:

```bash
pnpm run reset-project
```

This moves the sample app into **`app-example`** and gives you an empty **`app/`** to build from.

---

## Learn more

- [Expo documentation](https://docs.expo.dev/)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [Biome documentation](https://biomejs.dev/guides/getting-started/)

Community: [Expo on GitHub](https://github.com/expo/expo) · [Expo Discord](https://chat.expo.dev)
