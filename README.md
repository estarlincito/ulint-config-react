# ulint-config-react ⚡

[![NPM version](https://img.shields.io/npm/v/ulint-config-react.svg?style=flat)](https://npmjs.org/package/ulint-config-react)
[![ESM-only](https://img.shields.io/badge/ESM-only-brightgreen?style=flat)](https://nodejs.org/)

> _“React linting made easy — recommended and strict rules for modern projects.”_

---

## Features ✨

- 📌 **Preconfigured ESLint rules for React** projects.
- ⚡ Includes **recommended rules** from `eslint-plugin-react`.
- 🔗 Extends `ulint-config-ts` for shared JS/JSX/TS/TSX linting consistency.
- 🛠️ Fully compatible with **ulint** and ESLint CLI.

---

## Installation 📲

```bash
npm install --save-dev ulint ulint-config-react
# or
pnpm add --save-dev ulint ulint-config-react
# or
yarn add --dev ulint ulint-config-react
```

---

## Usage 🎉

Create a `ulint.config.mjs`:

```ts
// ulint.config.mjs
import { defineConfig } from 'ulint';
import reactConfig from 'ulint-config-react';

export default defineConfig(reactConfig);
```

Then lint your React project:

```bash
ulint ."
```

---

## License 📄

MIT License – see [LICENSE](LICENSE) for details.
**Author:** Estarlin R ([estarlincito.com](https://estarlincito.com))
