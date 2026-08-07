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

- [How Convert Works](how-convert-works)
- [Architecture Overview](architecture-overview)
- [Data Model Reference](data-model)
- [Quickstart Overview](quickstart-overview)
- [Requirements & Constraints](fullstack-constraints)

## JavaScript SDK

- [Quickstart](Quickstart)
- [Installation](Installation)
- [Initialization](Initialization)
- [Configuration Options](Configuration)
- [TypeScript Types](ConfigTypes)
- [Code Examples](CodeExamples)

## Core Concepts

- [Experiences & Variations](experiences-and-variations)
- [Feature Flags](feature-flags)
- [Bucketing Algorithm](bucketing-algorithm)
- [Rule Evaluation & Targeting](rule-evaluation)
- [Segments](segments)
- [Data Management](data-management)
- [Event System](event-system)
- [API Communication & Tracking](api-communication)

## How-To Guides

- [Running Experiences](running-experiences)
- [Running Features](running-features)
- [Tracking Conversions](tracking-conversions)
- [Visitor Context & Properties](visitor-context)
- [Persistent DataStore](persistent-datastore)
- [Client-Side Experimentation](client-side-experimentation)
- [Server-Side Experimentation](server-side-experimentation)
- [From the Tracking Script to the SDK](from-tracking-script-to-sdk)
- [Troubleshooting](troubleshooting)
- [Direct Tracking Endpoint](direct-tracking-endpoint)
- [QA & Preview](qa-and-preview)
- [Mutually Exclusive Experiments](mutual-exclusion)

## Edge & Integrations

- [Cloudflare Workers](cloudflare-workers)
- [LLM / AI Testing (llms.txt)](llm-testing)
- [Shopify](shopify)

## Contributing

- [Build & Custom Bundling](BuildConfiguration)
