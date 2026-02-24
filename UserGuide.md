# User Guide

This guide covers everything you need to install, configure, and use the Convert JavaScript Fullstack SDK. It serves as a practical API reference complementing the [architectural deep-dive chapters](https://github.com/convertcom/javascript-sdk/wiki/Home) and the [Data Model Reference](https://github.com/convertcom/javascript-sdk/wiki/DataModel).

> **Scope:** This SDK is designed for **Fullstack projects** (server-side A/B testing, feature flags, and feature rollouts). It supports `a/b_fullstack` and `feature_rollout` experience types with `fullStackFeature` variation changes only.

## Table of Contents

1. [Requirements](#1-requirements)
2. [Installation](#2-installation)
3. [Importing the SDK](#3-importing-the-sdk)
4. [Initialization](#4-initialization)
5. [SDK Configuration Options](#5-sdk-configuration-options)
6. [Creating a User Context](#6-creating-a-user-context)
7. [Running Experiences](#7-running-experiences)
8. [Running Features](#8-running-features)
9. [Tracking Conversions](#9-tracking-conversions)
10. [Segments](#10-segments)
11. [Visitor Properties](#11-visitor-properties)
12. [Config Entity Lookup](#12-config-entity-lookup)
13. [Releasing Queues](#13-releasing-queues)
14. [Events](#14-events)
15. [Persistent DataStore](#15-persistent-datastore)
16. [Build Configuration](#16-build-configuration)
17. [Custom Build](#17-custom-build)
18. [Common Errors](#18-common-errors)

---

## 1. Requirements

Fullstack projects differ from web-based projects. Key constraints:

### General

All entities must have a unique identifier `key` (a `string`) when defined in the Convert web interface.

### Audiences

The SDK does not manage persistence directly. You can provide your own DataStore to make user bucketing persistent. All audiences in a Fullstack project should be of type `transient`, where conditions are checked each time the visitor encounters the experience.

### Segments

Segments represent audiences of type `segmentation`. Conditions are checked on every page view until they are met. In Fullstack projects, segments do not persist unless you provide a DataStore.

### Rules

Rules are limited to the following types:

| Rule Type | Allowed Matching Types |
|-----------|----------------------|
| `generic_bool_key_value` | `equals` |
| `generic_numeric_key_value` | `equalsNumber`, `less`, `lessEqual` |
| `generic_text_key_value` | `matches`, `regexMatches`, `contains`, `endsWith`, `startsWith` |

Each rule must have a unique `key` (a `string`).

### Experiences

Experiences are limited to:

| Type | Description |
|------|-------------|
| `a/b_fullstack` | A standard A/B experience |
| `feature_rollout` | An experience with only one non-original variation |

### Features

Features support the following variable types:

| Type | Description |
|------|-------------|
| `boolean` | True/false |
| `integer` | Whole number |
| `string` | Text |
| `json` | JSON object or array |

### Environments

All matching rules apply only to entities within the same `environment`. The default environments are `staging` and `production`.

---

## 2. Installation

```bash
npm install --save @convertcom/js-sdk
```

The package provides entry points in multiple formats:

| Format | File | Minified |
|--------|------|----------|
| CommonJS (CJS) | `lib/index.js` | `lib/index.min.js` |
| ES Modules (ESM) | `lib/index.mjs` | `lib/index.min.mjs` |
| Universal Module Definition (UMD) | `lib/index.umd.js` | `lib/index.umd.min.js` |

You can also load via [unpkg](https://unpkg.com/) (evaluation purposes only):

```html
<script src="https://unpkg.com/@convertcom/js-sdk/lib/index.js"></script>

<!-- or minified -->
<script src="https://unpkg.com/@convertcom/js-sdk/lib/index.min.js"></script>
```

---

## 3. Importing the SDK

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

---

## 4. Initialization

### Using SDK Key

The SDK fetches the project configuration from Convert's CDN and refreshes it at the configured interval.

```typescript
import type {ConvertInterface, ConvertConfig} from '@convertcom/js-sdk';
import ConvertSDK from '@convertcom/js-sdk';

const convertSDK: ConvertInterface = new ConvertSDK({
  sdkKey: 'xxx',
  sdkKeySecret: 'xxx', // required when using an authenticated SDK key
  dataRefreshInterval: 300000, // in milliseconds (5 minutes)
  environment: 'staging' // or "production"
} as ConvertConfig);

convertSDK.onReady().then(() => {
  // SDK is ready - create user context and run experiences
});
```

### Using Static Configuration

Provide a project configuration object directly. The config data can be fetched from `https://cdn-4.convertexperiments.com/api/v1/config/{account_id}/{project_id}`.

```typescript
import type {ConvertInterface, ConvertConfig} from '@convertcom/js-sdk';
import ConvertSDK from '@convertcom/js-sdk';

const convertSDK: ConvertInterface = new ConvertSDK({
  projectConfig: { /* your static project configuration */ },
  environment: 'staging'
} as ConvertConfig);

convertSDK.onReady().then(() => {
  // SDK is ready immediately when using static config
});
```

---

## 5. SDK Configuration Options

```typescript
import {LogLevel} from '@convertcom/js-sdk';

const config = {
  sdkKey: '',              // either this or 'data' is required
  sdkKeySecret: '',        // required when using an authenticated SDK key
  environment: 'staging',
  logger: {
    logLevel: LogLevel.DEBUG,
    customLoggers: []      // allows 3rd party loggers
  },
  bucketing: {
    hash_seed: 9999,              // MurmurHash seed
    max_traffic: 10000,           // max hash value (100% traffic)
    excludeExperienceIdHash: false // whether to ignore prefixing hash with experience id
  },
  dataStore: null,         // optional persistent DataStore (see section 15)
  dataRefreshInterval: 300000, // config refresh interval in ms (5 minutes)
  data: projectData,       // static project configuration (alternative to sdkKey)
  events: {
    batch_size: 10,        // max events per network batch
    release_interval: 10000 // time in ms between queue releases
  },
  network: {
    tracking: true,        // set false to disable tracking events
    cacheLevel: 'default', // 'low' for short-lived cache (dev only)
    source: 'js-sdk'       // source identifier in network requests
  }
};
```

The `projectData` structure is documented in the [Data Model](https://github.com/convertcom/javascript-sdk/wiki/DataModel) and at the [Convert Serving API docs](https://api.convert.com/doc/serving/#tag/Project-Config).

---

## 6. Creating a User Context

A `Context` ties all SDK actions to a specific visitor. A unique `userId` is required for deterministic bucketing. See [Context (Chapter 2)](https://github.com/convertcom/javascript-sdk/wiki/Context) for architectural details.

```typescript
import type {ContextInterface} from '@convertcom/js-sdk';

const userContext: ContextInterface = convertSDK.createContext(
  'user-unique-id',
  {
    country: 'US',
    language: 'en'
  }
);
```

As long as the `userId` and experience configuration remain the same, bucketing stays consistent. To ensure consistency even when configuration changes, provide a [Persistent DataStore](#15-persistent-datastore).

### Attributes Object

Every `userContext` method that runs experiences or features accepts an optional `attributes` object:

| Property | Type | Description |
|----------|------|-------------|
| `locationProperties` | object | Key-value pairs used for evaluating experience locations |
| `visitorProperties` | object | Key-value pairs used for evaluating experience audiences (overwrites same keys from context creation) |
| `updateVisitorProperties` | boolean | Whether to permanently update in-memory visitor properties |
| `enableTracking` | boolean | Whether to track bucketing events immediately (default: `true`) |
| `environment` | string | Override environment for this call |

---

## 7. Running Experiences

### Run All Active Experiences

Loops through each active experience, evaluates targeting rules, and returns the selected variation for each.

```typescript
const variations: BucketedVariation[] = userContext.runExperiences();

// With attributes:
const variations: BucketedVariation[] = userContext.runExperiences({
  locationProperties: { url: '/pricing' },
  visitorProperties: { plan: 'pro' },
  enableTracking: true
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| attributes | object | No | See [Attributes Object](#attributes-object) above |

**Returns:** `Array<BucketedVariation>`

### Run a Single Experience

Evaluates a single experience by its key.

```typescript
const variation: BucketedVariation = userContext.runExperience('experience-key');

// With attributes:
const variation: BucketedVariation = userContext.runExperience('experience-key', {
  locationProperties: { url: '/' },
  visitorProperties: { country: 'US' }
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| experienceKey | string | Yes | The experience's unique key |
| attributes | object | No | See [Attributes Object](#attributes-object) above |

**Returns:** `BucketedVariation` (see [Data Model > BucketedVariation](https://github.com/convertcom/javascript-sdk/wiki/DataModel#bucketedvariation-runtime-extension))

**Example:**

```typescript
import type {
  ConvertInterface, ConvertConfig, ContextInterface, BucketedVariation
} from '@convertcom/js-sdk';
import ConvertSDK from '@convertcom/js-sdk';

const convertSDK: ConvertInterface = new ConvertSDK({
  sdkKey: 'xxx'
} as ConvertConfig);

convertSDK.onReady().then(() => {
  const context: ContextInterface = convertSDK.createContext('user-unique-id');
  const variation: BucketedVariation = context.runExperience('experience-key');
  console.log(variation);
});
```

---

## 8. Running Features

Features are resolved through variations of relevant experiences. See [Data Model > How Features Are Resolved](https://github.com/convertcom/javascript-sdk/wiki/DataModel#how-features-are-resolved) for the full resolution chain.

### Run All Features

Returns all features with their status and variable values for the visitor.

```typescript
const features: BucketedFeature[] = userContext.runFeatures();

// With attributes:
const features: BucketedFeature[] = userContext.runFeatures({
  locationProperties: { url: '/dashboard' },
  visitorProperties: { tier: 'premium' },
  typeCasting: true
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| attributes | object | No | See [Attributes Object](#attributes-object), plus: |
| | | | `typeCasting`: boolean - auto-convert values to the variable's defined type (default: `true`) |

**Returns:** `Array<BucketedFeature>`

### Run a Single Feature

Returns a single feature's status and variable values for the visitor.

```typescript
const feature: BucketedFeature = userContext.runFeature('feature-key');

// With attributes and experience filter:
const feature: BucketedFeature = userContext.runFeature('feature-key', {
  locationProperties: { url: '/settings' },
  visitorProperties: { role: 'admin' },
  typeCasting: true,
  experienceKeys: ['specific-experience-key']
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| featureKey | string | Yes | The feature's unique key |
| attributes | object | No | See [Attributes Object](#attributes-object), plus: |
| | | | `typeCasting`: boolean - auto-convert values to the variable's defined type (default: `true`) |
| | | | `experienceKeys`: string[] - limit evaluation to specific experiences only |

**Returns:** `BucketedFeature` (see [Data Model > BucketedFeature](https://github.com/convertcom/javascript-sdk/wiki/DataModel#bucketedfeature-runtime-result))

**Example:**

```typescript
import type {
  ConvertInterface, ConvertConfig, ContextInterface, BucketedFeature
} from '@convertcom/js-sdk';
import ConvertSDK from '@convertcom/js-sdk';

const convertSDK: ConvertInterface = new ConvertSDK({
  sdkKey: 'xxx'
} as ConvertConfig);

convertSDK.onReady().then(() => {
  const context: ContextInterface = convertSDK.createContext('user-unique-id');
  const feature: BucketedFeature = context.runFeature('feature-key');

  if (feature && feature.status === 'enabled') {
    console.log('Feature is enabled with variables:', feature.variables);
  }
});
```

---

## 9. Tracking Conversions

Sends a conversion event for a goal. The decision is made against the goal's configured triggering rules.

```typescript
userContext.trackConversion('goal-key', {
  ruleData: {
    action: 'buy'
  },
  conversionData: [
    { key: 'amount', value: 10.3 },
    { key: 'productsCount', value: 2 },
    { key: 'transactionId', value: 'transaction-unique-id' }
  ],
  conversionSetting: {
    forceMultipleTransactions: false
  }
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| goalKey | string | Yes | The goal's unique key |
| attributes | object | No | Conversion attributes (see below) |

**Attributes:**

| Property | Type | Description |
|----------|------|-------------|
| `ruleData` | object | Key-value pairs used for goal rule matching |
| `conversionData` | Array\<object\> | Transaction data entries. Each entry accepts: |
| | | `amount` (number) - order value |
| | | `productsCount` (number) - order quantity |
| | | `transactionId` (string \| number) - unique transaction identifier |
| `conversionSetting` | object | Tracking settings: |
| | | `forceMultipleTransactions` (boolean) - whether to accumulate revenue for the same visitor |

**Returns:** void

---

## 10. Segments

### Run Custom Segments

Evaluates segment rules and updates custom segments in the user context.

```typescript
userContext.runCustomSegments(['segment-key-1', 'segment-key-2'], {
  enabled: true
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| segmentsKeys | string[] | Yes | List of segment keys to evaluate |
| visitorProperties | object | No | Key-value pairs used for segment matching |

**Returns:** void

### Set Default Segments

Permanently updates the visitor's default segments for reporting. Only the following properties are included in Convert Reports:

- `browser`
- `devices`
- `source`
- `campaign`
- `visitorType`
- `country`

```typescript
userContext.setDefaultSegments({
  country: 'US',
  browser: 'chrome',
  devices: 'desktop'
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| segments | object | Yes | Key-value pairs merged with the initial visitor properties |

**Returns:** void

---

## 11. Visitor Properties

### Update Visitor Properties

Permanently updates all visitor properties used in audience evaluation.

```typescript
userContext.updateVisitorProperties({
  weather: 'rainy',
  plan: 'enterprise'
});
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| visitorProperties | object | Yes | Key-value pairs merged with the initial visitor properties |

**Returns:** void

Visitor properties can also be updated inline when calling any experience/feature method by setting `updateVisitorProperties: true` in the attributes object:

```typescript
const variation = userContext.runExperience('experience-key', {
  visitorProperties: { weather: 'rainy' },
  updateVisitorProperties: true
});
```

---

## 12. Config Entity Lookup

### Get Config Entity by Key

Find a single entity in the project configuration by its `key`.

```typescript
import ConvertSDK, {EntityType} from '@convertcom/js-sdk';
import type {Experience} from '@convertcom/js-sdk';

const experience: Experience = userContext.getConfigEntity(
  'experience-key',
  EntityType.EXPERIENCE
);
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| key | string | Yes | Entity key |
| entityType | EntityType | Yes | One of: `EntityType.AUDIENCE`, `EntityType.LOCATION`, `EntityType.SEGMENT`, `EntityType.FEATURE`, `EntityType.GOAL`, `EntityType.EXPERIENCE`, `EntityType.VARIATION` |

**Returns:** The matching entity object or null.

### Get Config Entity by ID

Find a single entity in the project configuration by its numeric `id`.

```typescript
import ConvertSDK, {EntityType, VariationChangeType} from '@convertcom/js-sdk';
import type {BucketedVariation, Feature, VariationChange} from '@convertcom/js-sdk';

const variation: BucketedVariation = userContext.runExperience('experience-key');
const changesData: VariationChange = variation.changes.find(
  ({type}) => type === VariationChangeType.FULLSTACK_FEATURE
);
const feature: Feature = userContext.getConfigEntityById(
  changesData.data.feature_id,
  EntityType.FEATURE
);
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | number | Yes | Entity numeric ID |
| entityType | EntityType | Yes | Same values as `getConfigEntity` above |

**Returns:** The matching entity object or null.

---

## 13. Releasing Queues

The SDK batches tracking events and sends them periodically (configured via `events.batch_size` and `events.release_interval`). You can manually flush all pending queues.

```typescript
const variations: BucketedVariation[] = userContext.runExperiences();

// Manually release all pending queues (e.g. on component unmount, button click, navigation)
userContext.releaseQueues().then(() => {
  console.log('all pending queues have been released');
});

// With a reason (for debugging)
userContext.releaseQueues('page-exit');
```

**Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| reason | string | No | Custom message for debugging |

**Returns:** `Promise<void>`

This is especially important in short-lived environments like Cloudflare Workers where the event batch timer may not have time to fire. See [Cloudflare Workers](https://github.com/convertcom/javascript-sdk/wiki/CloudflareWorkers) for edge-specific patterns.

---

## 14. Events

The SDK emits events that you can subscribe to for logging, analytics integrations, or debugging.

### Available Events

| Event | Triggered By | Callback Data |
|-------|-------------|---------------|
| `ready` | SDK initialization complete | null |
| `bucketing` | Running experience(s) | `{ visitorId: string, experienceKey: string, variationKey: string }` |
| | Running feature(s) | `{ visitorId: string, experienceKey: string, featureKey: string, status: string }` |
| `conversion` | Tracking a conversion | `{ visitorId: string, goalKey: string }` |
| `location.activated` | Location rules matched | `{ visitorId: string, location: { id: string, name: string, key: string } }` |
| `location.deactivated` | Location rules no longer matched (only if activated earlier) | `{ visitorId: string, location: { id: string, name: string, key: string } }` |
| `config.updated` | Configuration refreshed from CDN | null |

### Subscribing to Events

```typescript
import ConvertSDK, {SystemEvents} from '@convertcom/js-sdk';
import type {
  ConvertInterface, ConvertConfig, ContextInterface, Experience, Variation
} from '@convertcom/js-sdk';

const convertSDK: ConvertInterface = new ConvertSDK({
  sdkKey: 'xxx'
} as ConvertConfig);

// Ready event
convertSDK.on(SystemEvents.READY, function (res, err) {
  if (err) {
    console.error(err);
  }
});

// Bucketing event (e.g. for GA integration)
convertSDK.on(
  SystemEvents.BUCKETING,
  function ({visitorId, experienceKey, variationKey, featureKey, status}, err) {
    if (err) {
      console.error(err);
    } else {
      console.log(visitorId, experienceKey, variationKey, featureKey, status);

      // Example: Google Analytics integration
      const experienceName = context.getConfigEntity(
        experienceKey, EntityType.EXPERIENCE
      ).name;
      const variationName = context.getConfigEntity(
        variationKey, EntityType.VARIATION
      ).name;
      gtag('event', 'convert_bucketing', {
        experienceName,
        variationName
      });
    }
  }
);

// Conversion event
convertSDK.on(SystemEvents.CONVERSION, function ({visitorId, goalKey}, err) {
  if (err) {
    console.error(err);
  } else {
    console.log(visitorId, goalKey);
  }
});

// Config updated event
convertSDK.on(SystemEvents.CONFIG_UPDATED, function (res, err) {
  if (err) {
    console.error(err);
  }
});
```

See [EventManager (Chapter 9)](https://github.com/convertcom/javascript-sdk/wiki/EventManager) for how the pub/sub system works internally, including deferred events.

---

## 15. Persistent DataStore

You can provide your own DataStore to make bucketing persistent across sessions. The DataStore interface requires two methods: `set` and `get`.

```typescript
import type {ConvertInterface, ConvertConfig} from '@convertcom/js-sdk';
import ConvertSDK from '@convertcom/js-sdk';

class CustomDataStore {
  #data = {};

  get(key) {
    if (!key) return this.#data;
    return this.#data[key.toString()];
  }

  set(key, value) {
    if (!key) throw new Error('Invalid CustomDataStore key!');
    this.#data[key.toString()] = value;
  }
}

const dataStore = new CustomDataStore();
const convertSDK: ConvertInterface = new ConvertSDK({
  sdkKey: 'xxx',
  dataStore
} as ConvertConfig);
```

Without a DataStore, bucketing decisions are only kept in-memory for the current session. With a DataStore, the SDK reads from and writes to it via a `DataStoreManager` wrapper (see [DataManager (Chapter 5)](https://github.com/convertcom/javascript-sdk/wiki/DataManager) for details).

For Cloudflare Workers environments, use the `KVDataStore` from `@convertcom/js-sdk-cloudflare`. See [Cloudflare Workers](https://github.com/convertcom/javascript-sdk/wiki/CloudflareWorkers) for details.

---

## 16. Build Configuration

### Environment Variables

| Variable | Description | Values |
|----------|-------------|--------|
| `LOG_LEVEL` | Minimum log level to keep in the bundle (removes lower levels) | `0` = ALL, `1` = DEBUG, `2` = INFO, `3` = WARN, `4` = ERROR, `5` = SILENT |
| `BUNDLES` | Comma-separated list of bundle formats to build (defaults to all) | `cjs`, `cjs-legacy`, `esm`, `umd` |

### Examples

```bash
# Remove all log statements from the bundle
LOG_LEVEL=5 yarn sdk:build

# Build only CommonJS bundles
BUNDLES=cjs,cjs-legacy yarn sdk:build
```

---

## 17. Custom Build

You can include the SDK repository as a submodule in your TypeScript project for a custom build.

### Step 1: Add as Submodule

```bash
git submodule add https://github.com/convertcom/javascript-sdk javascript-sdk
```

### Step 2: Configure Package Resolution

**Option A: Workspaces** (add to your `package.json`):

```json
{
  "workspaces": ["javascript-sdk/packages/*"]
}
```

If using PnP, add to `pnpm-workspace.yaml`:

```yaml
packages:
  - 'javascript-sdk/packages/*'
```

**Option B: TypeScript Compiler Options** (add to `tsconfig.json`):

```json
{
  "compilerOptions": {
    "paths": {
      "@convertcom/js-sdk-api": ["./javascript-sdk/packages/api"],
      "@convertcom/js-sdk-bucketing": ["./javascript-sdk/packages/bucketing"],
      "@convertcom/js-sdk-data": ["./javascript-sdk/packages/data"],
      "@convertcom/js-sdk-enums": ["./javascript-sdk/packages/enums"],
      "@convertcom/js-sdk-event": ["./javascript-sdk/packages/event"],
      "@convertcom/js-sdk-experience": ["./javascript-sdk/packages/experience"],
      "@convertcom/js-sdk-logger": ["./javascript-sdk/packages/logger"],
      "@convertcom/js-sdk-rules": ["./javascript-sdk/packages/rules"],
      "@convertcom/js-sdk-segments": ["./javascript-sdk/packages/segments"],
      "@convertcom/js-sdk-types": ["./javascript-sdk/packages/types"],
      "@convertcom/js-sdk-utils": ["./javascript-sdk/packages/utils"],
      "@convertcom/js-sdk": ["./javascript-sdk/packages/js-sdk"]
    }
  }
}
```

### Step 3: Add Build Script

```json
{
  "scripts": {
    "build:sdk": "cd javascript-sdk && BUNDLES=cjs,esm LOG_LEVEL=5 yarn sdk:build"
  }
}
```

### Step 4: Build

```json
{
  "scripts": {
    "build": "yarn build:sdk && rollup -c"
  }
}
```

### Step 5: Install Dependencies

```bash
git submodule update --init --remote
yarn
cd javascript-sdk && yarn
yarn build
```

---

## 18. Common Errors

### SDK Initialization Failed

- **Cause:** Incorrect `sdkKey` or network issues
- **Solution:** Verify the `sdkKey` and ensure network connectivity. If using an authenticated key, ensure `sdkKeySecret` is also provided.

### User Context Creation Failed

- **Cause:** Missing or invalid `userId`
- **Solution:** Ensure a valid, non-empty `userId` string is provided to `createContext()`.

### Experience Not Found

- **Cause:** Incorrect `experienceKey` or experience not defined in the project
- **Solution:** Verify the `experienceKey` matches exactly. Ensure the experience is `active` (not `draft` or `paused`) and belongs to the correct `environment`.

### Feature Not Found

- **Cause:** Incorrect `featureKey` or feature not linked to any experience
- **Solution:** Verify the `featureKey`. Ensure at least one active experience has a variation with a `fullStackFeature` change linked to this feature.

### Visitor Not Bucketed (RuleError)

- **Cause:** The visitor's properties or location don't match the experience's audience/location rules
- **Solution:** Check that the `visitorProperties` and `locationProperties` passed to the method match the rules configured in Convert. See [RuleManager (Chapter 7)](https://github.com/convertcom/javascript-sdk/wiki/RuleManager) for how rules are evaluated.

### Tracking Events Not Appearing

- **Cause:** Tracking is disabled, events are still queued, or the SDK key is invalid
- **Solution:** Ensure `network.tracking` is not `false` in the config. Call `releaseQueues()` to flush pending events. Verify the SDK key. Check that `enableTracking` is not `false` in method attributes.
