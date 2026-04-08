# JavaScript SDK — Installation

> **Source Repository:** [convertcom/javascript-sdk](https://github.com/convertcom/javascript-sdk) | [Wiki](https://github.com/convertcom/javascript-sdk/wiki) | [npm](https://www.npmjs.com/package/@convertcom/js-sdk)

## Install via npm or Yarn

```bash
npm install --save @convertcom/js-sdk
```

Or:

```bash
yarn add @convertcom/js-sdk
```

## Bundle Formats

The package provides entry points in multiple formats:

| Format | File | Minified |
|--------|------|----------|
| CommonJS (CJS) | `lib/index.js` | `lib/index.min.js` |
| ES Modules (ESM) | `lib/index.mjs` | `lib/index.min.mjs` |
| Universal Module Definition (UMD) | `lib/index.umd.js` | `lib/index.umd.min.js` |

## CDN (unpkg)

You can also load the SDK via [unpkg](https://unpkg.com/) (evaluation purposes only):

```html
<script src="https://unpkg.com/@convertcom/js-sdk/lib/index.js"></script>

<!-- or minified -->
<script src="https://unpkg.com/@convertcom/js-sdk/lib/index.min.js"></script>
```

## Importing the SDK

### ES6

For modern frontend frameworks (React, Vue, Angular). Must be transpiled for browsers.

```typescript
import ConvertSDK from '@convertcom/js-sdk';
```

### ESM

For ES Module packages (`"type": "module"` in `package.json`). Must be transpiled for browsers.

```typescript
import ConvertSDKModule from '@convertcom/js-sdk';
const ConvertSDK = (ConvertSDKModule as any).default;
```

### CommonJS

For Node.js environments. Must be transpiled for browsers.

```typescript
const {default: ConvertSDK} = require('@convertcom/js-sdk');
```

### UMD

Works directly in browsers.

```html
<script src="https://unpkg.com/@convertcom/js-sdk/lib/index.umd.min.js"></script>
```

```typescript
const {default: ConvertSDK} = window.ConvertSDK;
```

## Next Steps

- [Initialization](Initialization) -- configure and start the SDK
- [Quickstart](Quickstart) -- full working example
