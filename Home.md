# Convert Javascript SDK

The Convert Javascript SDK allows developers to easily integrate **A/B testing**, **feature flags**, and *personalization* into their web applications.
It helps manage different user *experiences* and *features* based on visitor data and defined rules, while also tracking visitor interactions and *conversions*.


**Source Repository:** [packages](https://github.com/convertcom/javascript-sdk/tree/main/packages)

```mermaid
flowchart TD
    A0["ConvertSDK / Core
"]
    A1["Context
"]
    A2["DataManager
"]
    A3["RuleManager
"]
    A4["BucketingManager
"]
    A5["ApiManager
"]
    A6["ExperienceManager
"]
    A7["FeatureManager
"]
    A8["EventManager
"]
    A9["Config / Types
"]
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

## User Guide

- [User Guide](https://github.com/convertcom/javascript-sdk/wiki/UserGuide) — Installation, configuration, and API reference for all SDK methods
- [Data Model Reference](https://github.com/convertcom/javascript-sdk/wiki/DataModel) — Entity relationships: Experience, Variation, Change, Feature, Variable, Goal, Audience, Location

## Core Modules

1. [ConvertSDK / Core](https://github.com/convertcom/javascript-sdk/wiki/Core)
2. [Context](https://github.com/convertcom/javascript-sdk/wiki/Context)
3. [ExperienceManager](https://github.com/convertcom/javascript-sdk/wiki/ExperienceManager)
4. [FeatureManager](https://github.com/convertcom/javascript-sdk/wiki/FeatureManager)
5. [DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager)
6. [BucketingManager](https://github.com/convertcom/javascript-sdk/wiki/BucketingManager)
7. [RuleManager](https://github.com/convertcom/javascript-sdk/wiki/RuleManager)
8. [ApiManager](https://github.com/convertcom/javascript-sdk/wiki/ApiManager)
9. [EventManager](https://github.com/convertcom/javascript-sdk/wiki/EventManager)
10. [Config / Types](https://github.com/convertcom/javascript-sdk/wiki/ConfigTypes)

## Integration Guides

- [Cloudflare Workers Edge Experimentation](https://github.com/convertcom/javascript-sdk/wiki/CloudflareWorkers)
- [Server-Side llms.txt Testing](https://github.com/convertcom/javascript-sdk/wiki/LLMTesting)