# Convert Javascript SDK

The Convert Javascript SDK allows developers to easily integrate **A/B testing**, **feature flags**, and *personalization* into their web applications.
It helps manage different user *experiences* and *features* based on visitor data and defined rules, while also tracking visitor interactions and *conversions*.


**Source Repository:** [packages](https://github.com/convertcom/javascript-sdk/tree/main/packages)

```mermaid
flowchart TD
    A0["ConvertSDK / Core"]
    A1["Context"]
    A2["DataManager"]
    A3["RuleManager"]
    A4["BucketingManager"]
    A5["ApiManager"]
    A6["ExperienceManager"]
    A7["FeatureManager"]
    A8["EventManager"]
    A9["Config / Types"]
    A0 -- "Creates" --> A1
    A0 -- "Fetches config via" --> A5
    A0 -- "Fires events via" --> A8
    A1 -- "Runs experiments via" --> A6
    A1 -- "Runs features via" --> A7
    A1 -- "Accesses data via" --> A2
    A1 -- "Releases queues via" --> A5
    A2 -- "Buckets via" --> A4
    A2 -- "Matches rules via" --> A3
    A2 -- "Enqueues tracking via" --> A5
    A2 -- "Fires events via" --> A8
    A2 -- "Uses types from" --> A9
    A6 -- "Gets data/buckets via" --> A2
    A7 -- "Gets data/buckets via" --> A2
    A0 -- "Uses" --> A2
```

## Getting Started

- [How Convert Works](https://github.com/convertcom/javascript-sdk/wiki/how-convert-works)
- [Architecture Overview](https://github.com/convertcom/javascript-sdk/wiki/architecture-overview)
- [Data Model Reference](https://github.com/convertcom/javascript-sdk/wiki/data-model)
- [Quickstart Overview](https://github.com/convertcom/javascript-sdk/wiki/quickstart-overview)
- [Requirements & Constraints](https://github.com/convertcom/javascript-sdk/wiki/fullstack-constraints)

## JavaScript SDK

- [Quickstart](https://github.com/convertcom/javascript-sdk/wiki/Quickstart)
- [Installation](https://github.com/convertcom/javascript-sdk/wiki/Installation)
- [Initialization](https://github.com/convertcom/javascript-sdk/wiki/Initialization)
- [Configuration Options](https://github.com/convertcom/javascript-sdk/wiki/Configuration)
- [TypeScript Types](https://github.com/convertcom/javascript-sdk/wiki/ConfigTypes)
- [Code Examples](https://github.com/convertcom/javascript-sdk/wiki/CodeExamples)

## Core Concepts

- [Experiences & Variations](https://github.com/convertcom/javascript-sdk/wiki/experiences-and-variations)
- [Feature Flags](https://github.com/convertcom/javascript-sdk/wiki/feature-flags)
- [Bucketing Algorithm](https://github.com/convertcom/javascript-sdk/wiki/bucketing-algorithm)
- [Rule Evaluation & Targeting](https://github.com/convertcom/javascript-sdk/wiki/rule-evaluation)
- [Segments](https://github.com/convertcom/javascript-sdk/wiki/segments)
- [Data Management](https://github.com/convertcom/javascript-sdk/wiki/data-management)
- [Event System](https://github.com/convertcom/javascript-sdk/wiki/event-system)
- [API Communication & Tracking](https://github.com/convertcom/javascript-sdk/wiki/api-communication)

## How-To Guides

- [Running Experiences](https://github.com/convertcom/javascript-sdk/wiki/running-experiences)
- [Running Features](https://github.com/convertcom/javascript-sdk/wiki/running-features)
- [Tracking Conversions](https://github.com/convertcom/javascript-sdk/wiki/tracking-conversions)
- [Visitor Context & Properties](https://github.com/convertcom/javascript-sdk/wiki/visitor-context)
- [Persistent DataStore](https://github.com/convertcom/javascript-sdk/wiki/persistent-datastore)
- [Client-Side Experimentation](https://github.com/convertcom/javascript-sdk/wiki/client-side-experimentation)
- [Server-Side Experimentation](https://github.com/convertcom/javascript-sdk/wiki/server-side-experimentation)
- [From the Tracking Script to the SDK](https://github.com/convertcom/javascript-sdk/wiki/from-tracking-script-to-sdk)
- [Troubleshooting](https://github.com/convertcom/javascript-sdk/wiki/troubleshooting)
- [Direct Tracking Endpoint](https://github.com/convertcom/javascript-sdk/wiki/direct-tracking-endpoint)
- [QA & Preview](https://github.com/convertcom/javascript-sdk/wiki/qa-and-preview)
- [Mutually Exclusive Experiments](https://github.com/convertcom/javascript-sdk/wiki/mutual-exclusion)

## Edge & Integrations

- [Cloudflare Workers](https://github.com/convertcom/javascript-sdk/wiki/cloudflare-workers)
- [LLM / AI Testing (llms.txt)](https://github.com/convertcom/javascript-sdk/wiki/llm-testing)
- [Shopify](https://github.com/convertcom/javascript-sdk/wiki/shopify)

## Contributing

- [Build & Custom Bundling](https://github.com/convertcom/javascript-sdk/wiki/BuildConfiguration)
