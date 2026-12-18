# JavaScript SDK Wiki — AI Agent Index

This index helps AI agents find the right documentation page without reading the entire wiki. **Read this file first, then load only the specific pages relevant to your task.**

## Page Origin

This wiki contains two types of pages:

- **Shared docs** (lowercase-hyphenated filenames) — Synced from the canonical source in the backend repo at `backend/public/js/tracking/full-stack-docs/` (`concepts/` and `guides/` subdirs). These cover cross-SDK concepts and are identical across the JS and PHP SDK wikis. Do not edit them here — edits will be overwritten on the next sync.
- **JS-specific docs** (CamelCase filenames) — Written for this SDK only: quickstart, installation, configuration, types, code examples, build.

## Getting Started

| Page | When to read |
|------|-------------|
| [How Convert Works](how-convert-works) | High-level overview of the Convert platform and SDKs |
| [Architecture Overview](architecture-overview) | System architecture, module relationships, data flow |
| [Data Model Reference](data-model) | Entity relationships: Experience, Variation, Feature, Variable, Goal, Audience, Location |
| [Quickstart Overview](quickstart-overview) | Cross-SDK quickstart concepts before diving into JS-specific setup |
| [Requirements & Constraints](fullstack-constraints) | SDK limitations, environment requirements, known constraints |

## JavaScript SDK Reference

| Page | When to read |
|------|-------------|
| [Quickstart](Quickstart) | Step-by-step JS/TS setup and first experiment |
| [Installation](Installation) | Install via npm, yarn, or CDN |
| [Initialization](Initialization) | Import patterns, SDK Key init, static config, `onReady()`, and what happens when the config fetch fails (retries, refresh, a late `ready`) |
| [Configuration Options](Configuration) | Full SDK config reference, including the `debugToken` QA option |
| [TypeScript Types](ConfigTypes) | Where the types come from — generated config entity types vs. the hand-written SDK surface, and how to import them |
| [Code Examples](CodeExamples) | Complete JS/TS examples for all SDK methods, including `setPreview()` |

## Core Concepts (Shared)

| Page | When to read |
|------|-------------|
| [Experiences & Variations](experiences-and-variations) | A/B test structure, variation assignment, activation |
| [Feature Flags](feature-flags) | Feature flag evaluation, variable values, feature status |
| [Bucketing Algorithm](bucketing-algorithm) | Hash-based visitor assignment, traffic allocation, deterministic bucketing |
| [Rule Evaluation & Targeting](rule-evaluation) | Audience matching, location matching, scheduling rules |
| [Segments](segments) | Visitor segmentation logic and custom segments |
| [Data Management](data-management) | Data access layer, project config, entity lookups |
| [Event System](event-system) | Event pub/sub, lifecycle hooks, custom events |
| [API Communication & Tracking](api-communication) | HTTP communication, config fetching, event tracking, queue management |

## How-To Guides (Shared)

| Page | When to read |
|------|-------------|
| [Running Experiences](running-experiences) | End-to-end guide: activate experiments, get variations for a visitor |
| [Running Features](running-features) | Feature flag usage: evaluate flags, get variable values |
| [Tracking Conversions](tracking-conversions) | Goal tracking, conversion events, revenue tracking |
| [Visitor Context & Properties](visitor-context) | Visitor identification, custom properties, cross-session persistence |
| [Persistent DataStore](persistent-datastore) | Custom data store integration for visitor state persistence |
| [QA & Preview](qa-and-preview) | Debug tokens (loading draft/paused experiences into the config) and preview links that force one variation with zero trace |
| [Mutually Exclusive Experiments](mutual-exclusion) | The `bucketed_into_experience_key` audience rule — excluding or deliberately layering experiments |
| [Client-Side Experimentation](client-side-experimentation) | Running the SDK in the browser |
| [Server-Side Experimentation](server-side-experimentation) | Running the SDK on the server, and splitting the decision from the rendering |
| [Tracking Script → SDK](from-tracking-script-to-sdk) | Moving from the web tracking script to Full Stack |
| [Direct Tracking Endpoint](direct-tracking-endpoint) | Posting events to the tracking endpoint without an SDK |
| [Troubleshooting](troubleshooting) | Common issues, debugging techniques, diagnostic steps |

## Edge & Integrations (Shared)

| Page | When to read |
|------|-------------|
| [Cloudflare Workers](cloudflare-workers) | Edge-side experimentation using Cloudflare Workers |
| [LLM / AI Testing](llm-testing) | Server-side A/B testing for LLM prompts and responses via llms.txt |
| [Shopify](shopify) | Convert's Shopify integration |

## Contributing

| Page | When to read |
|------|-------------|
| [Build & Custom Bundling](BuildConfiguration) | Environment variables, custom builds, submodule integration |

## Module Dependency Map

```
ConvertSDK/Core
  ├── creates → Context
  ├── fetches config via → ApiManager
  ├── fires events via → EventManager
  └── uses → DataManager
Context
  ├── runs experiments via → ExperienceManager
  ├── runs features via → FeatureManager
  ├── accesses data via → DataManager
  └── releases queues via → ApiManager
DataManager
  ├── buckets via → BucketingManager
  ├── matches rules via → RuleManager
  ├── enqueues tracking via → ApiManager
  └── fires events via → EventManager
```
