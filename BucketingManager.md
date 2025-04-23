# Chapter 6: BucketingManager

Welcome back! In [Chapter 5: DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager), we learned how the `DataManager` acts as the central librarian, storing project data and coordinating the process of deciding which variation a visitor sees. We saw that when a visitor qualifies for an experiment (rules pass) and hasn't been assigned a variation before, the `DataManager` asks another specialist to make the final assignment based on traffic percentages.

Let's meet that specialist: the `BucketingManager`.

## The Problem: Fair and Consistent Sorting

Imagine our A/B test for the website headline:

*   **Variation A:** "The Best Cloud Service" (shown to 50% of visitors)
*   **Variation B:** "Lightning Fast Cloud Hosting" (shown to 50% of visitors)

When a new visitor, let's call her 'visitor456', arrives on the homepage, how does the SDK decide *exactly* which headline she sees? And critically, how does it make sure that:

1.  **Fairness:** Over time, roughly 50% of visitors see Variation A and 50% see Variation B, matching the percentages we set.
2.  **Consistency:** If 'visitor456' comes back tomorrow, she sees the *same* headline variation she saw today? We don't want her experience changing randomly!

We need a mechanism that can reliably and consistently sort visitors into different variations according to the specified traffic split.

## What is `BucketingManager`? The Sorting Hat

Think of the `BucketingManager` as the **Sorting Hat** from Harry Potter, but for your website visitors and experiments.

Just like the Sorting Hat takes a student and decides which house they belong to, the `BucketingManager`:

1.  **Receives the Visitor:** It gets the unique `visitorId` (like 'visitor456').
2.  **Knows the "Houses" (Variations):** It gets the list of variations for an experiment and their traffic allocation percentages (e.g., Variation A: 50%, Variation B: 50%).
3.  **Performs "Magic" (Hashing):** It performs a mathematical calculation (a hash function) using the visitor's ID and some details about the experiment (like a unique seed number). This calculation always produces the *same* result for the *same* input.
4.  **Assigns the House (Variation):** Based on the result of the calculation and the traffic percentages, it deterministically places the visitor into one specific variation's "bucket".

The key here is **determinism**. Because the hashing calculation is consistent, the same visitor ID will always land in the same bucket (variation) for a given experiment, ensuring they see the same experience across different visits or sessions.

## How it's Used (Internally)

Like many managers we've seen, you will almost **never call the `BucketingManager` directly** in your code. It works entirely behind the scenes.

Who uses it? The [DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager)!

Remember the `dataManager.getBucketing` flow from the previous chapter?

1.  [DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager) checks if a decision is already stored for the visitor.
2.  If not, it checks if the visitor meets the targeting rules using the [RuleManager](https://github.com/convertcom/javascript-sdk/wiki/RuleManager).
3.  **If rules pass**, the [DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager) calls the `BucketingManager`. It passes the visitor's ID and the variation traffic splits to the `BucketingManager`'s `getBucketForVisitor` method.
4.  The `BucketingManager` calculates and returns the chosen variation ID.
5.  The [DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager) stores this decision and returns the variation details.

So, `BucketingManager` is the specialized calculator that `DataManager` relies on for the core step of assigning visitors to variations based on percentages.

## Under the Hood: How the Sorting Works

How does the "Sorting Hat" actually perform its deterministic assignment? It's a two-step process:

**Step 1: Calculate a Consistent Number for the Visitor**

*   The SDK needs a number between 0 and a maximum value (say, 9999, representing 100.00% of traffic) that is *unique* to the visitor *within the context of this experiment* but *always the same* for that visitor.
*   It achieves this using a **hashing function**.
    *   **Input:** The visitor's ID (e.g., 'visitor456') and a unique seed value (often related to the experiment ID or a default seed).
    *   **Process:** The hash function scrambles the input bits in a complex but repeatable way. Think of it like a fancy blender that always produces the exact same smoothie texture if you put in the exact same ingredients.
    *   **Output:** A large number (the hash value).
    *   **Scaling:** This large hash number is then scaled down mathematically to fit within our desired traffic range (0-9999).
*   **Result:** A number, let's say 'visitor456' consistently hashes to **7352** for our headline experiment.

**Step 2: Map the Number to a Variation Bucket**

*   The SDK knows the traffic allocation: Variation A gets 50%, Variation B gets 50%.
*   It imagines the total traffic range (0-9999) being divided according to these percentages:
    *   Variation A: Range 0 to 4999 (5000 points = 50%)
    *   Variation B: Range 5000 to 9999 (5000 points = 50%)
*   It checks where the visitor's calculated number (7352) falls.
*   Since 7352 is within the range 5000-9999, 'visitor456' is assigned to **Variation B**.
*   If another visitor, 'user789', consistently hashes to 1234, they would fall into the 0-4999 range and be assigned to **Variation A**.

This ensures both fairness (the ranges match the percentages) and consistency (the visitor's hash number doesn't change).

Here's a simple diagram showing the interaction when `DataManager` needs to bucket a visitor:

```mermaid
sequenceDiagram
    participant DM as DataManager
    participant BM as BucketingManager

    Note over DM, BM: Visitor 'visitor456' needs bucketing for 'headline-test' (50/50 split)
    DM->>+BM: getBucketForVisitor(buckets={'varA': 50, 'varB': 50}, visitorId='visitor456', options={seed: 123, experienceId: 'exp1'})
    BM->>BM: Calculate hash('exp1' + 'visitor456', seed=123) -> scaledValue = 7352
    BM->>BM: Check ranges: 0-4999 (varA), 5000-9999 (varB)
    BM->>BM: 7352 falls into varB range.
    BM-->>-DM: Return { variationId: 'varB', bucketingAllocation: 7352 }
```

## Code Dive: BucketingManager Implementation

Let's peek at simplified snippets from `bucketing-manager.ts`.

**1. The Constructor (`bucketing-manager.ts`)**

The constructor mainly sets up configuration values, like the default hash seed and the maximum traffic value (often 10000 to represent percentages like XX.XX%).

```typescript
// File: packages/bucketing/src/bucketing-manager.ts (Simplified)

import {generateHash} from '@convertcom/js-sdk-utils'; // The hashing function utility
// ... other imports

// Default values used if not configured
const DEFAULT_HASH_SEED = 9999;
const DEFAULT_MAX_TRAFFIC = 10000; // Represents 100.00%
const DEFAULT_MAX_HASH = 4294967296; // Max output of the hash function used

export class BucketingManager implements BucketingManagerInterface {
  private readonly _max_traffic: number;
  private readonly _hash_seed: number;
  // ... other properties like loggerManager

  constructor(
    config?: Config, // SDK configuration object
    { loggerManager }: { loggerManager?: LogManagerInterface } = {}
  ) {
    // Use configured values or fall back to defaults
    this._max_traffic = config?.bucketing?.max_traffic || DEFAULT_MAX_TRAFFIC;
    this._hash_seed = config?.bucketing?.hash_seed || DEFAULT_HASH_SEED;
    // Store logger if provided
    this._loggerManager = loggerManager;
    // ... logging ...
  }

  // ... bucketing methods ...
}
```

*   It reads configuration like `bucketing.max_traffic` and `bucketing.hash_seed` if provided, otherwise uses defaults. These values influence the hashing and range calculations.

**2. Calculating the Visitor's Number (`getValueVisitorBased`)**

This method implements Step 1: get a consistent number for the visitor within the traffic range.

```typescript
// File: packages/bucketing/src/bucketing-manager.ts (Simplified)

// Inside BucketingManager class:
  /**
   * Get a value based on hash from Visitor ID to use for bucket selecting
   */
  getValueVisitorBased(visitorId: string, options?: BucketingHash): number {
    // Get seed and experiment ID from options, or use defaults
    const {seed = this._hash_seed, experienceId = ''} = options || {};

    // === Perform Hashing ===
    // Combine experiment ID + visitor ID for uniqueness per experiment
    const hashInput = experienceId + String(visitorId);
    // Call the utility function to generate the hash
    const hash = generateHash(hashInput, seed); // e.g., returns 3158987456

    // === Scale to Traffic Range ===
    // Calculate the value as a proportion of the max hash value,
    // then scale it to the max traffic range (0-9999).
    // (hash / max_possible_hash) * max_traffic_value
    const scaledValue = (hash / DEFAULT_MAX_HASH) * this._max_traffic; // e.g., (315... / 429...) * 10000 = 7352.34...

    // Convert to an integer
    const result = parseInt(String(scaledValue), 10); // e.g., 7352

    this._loggerManager?.debug?.('Value calculated:', { visitorId, experienceId, seed, hash, result });
    return result; // This is the consistent number for the visitor (e.g., 7352)
  }
```

*   It combines the `experienceId` and `visitorId` to ensure the hash is specific to that user *in that experiment*.
*   It calls `generateHash` (an external utility function) with the combined string and a `seed`.
*   It scales the raw hash output down to fit within the `0` to `_max_traffic` range (e.g., 0-9999).
*   It returns the final integer value.

**3. Mapping the Number to a Variation (`selectBucket`)**

This method implements Step 2: find which variation's range the calculated number falls into.

```typescript
// File: packages/bucketing/src/bucketing-manager.ts (Simplified)

// Inside BucketingManager class:
  /**
   * Select variation based on its percentages and the visitor's calculated value
   */
  selectBucket(
    buckets: Record<string, number>, // e.g., { 'varA': 50, 'varB': 50 }
    value: number, // The visitor's calculated number (e.g., 7352)
    redistribute = 0 // Adjustment factor, usually 0
  ): string | null { // Returns the ID of the chosen variation ('varA' or 'varB')
    let chosenVariationId = null;
    let currentEndOfRange = 0; // Start at 0

    // Loop through each variation ID ('varA', 'varB') in the buckets
    Object.keys(buckets).some((variationId) => {
      // Calculate the end of this variation's range
      // e.g., varA: 0 + (50 * 100) + 0 = 5000
      // e.g., varB: 5000 + (50 * 100) + 0 = 10000
      currentEndOfRange += buckets[variationId] * 100 + redistribute;

      // Check if the visitor's value falls BELOW the end of this range
      if (value < currentEndOfRange) {
        chosenVariationId = variationId; // Found it!
        return true; // Stop looping (.some exits when true is returned)
      }
      // If not, continue to the next variation
      return false;
    });

    this._loggerManager?.debug?.('Bucket selected:', { value, buckets, chosenVariationId });
    return chosenVariationId; // e.g., 'varB'
  }
```

*   It takes the `buckets` (variation IDs and their percentages) and the visitor's `value`.
*   It iterates through the variations, calculating the cumulative end point of each variation's range (multiplying percentage by 100 to match the 0-9999 scale).
*   As soon as it finds a range where the visitor's `value` is less than the `currentEndOfRange`, it means the visitor falls into *that* variation's bucket.
*   It returns the ID of the selected variation.

**4. Tying it Together (`getBucketForVisitor`)**

This is the main method called by the [DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager). It uses the previous two methods.

```typescript
// File: packages/bucketing/src/bucketing-manager.ts (Simplified)

// Inside BucketingManager class:
  /**
   * Get a bucket (variation) for the visitor using hashing and allocation.
   */
  getBucketForVisitor(
    buckets: Record<string, number>, // { 'varA': 50, 'varB': 50 }
    visitorId: string, // 'visitor456'
    options?: BucketingHash // { seed: 123, experienceId: 'exp1' }
  ): BucketingAllocation | null { // Returns { variationId: 'varB', bucketingAllocation: 7352 }

    // Step 1: Calculate the visitor's consistent number
    const value = this.getValueVisitorBased(visitorId, options); // e.g., 7352

    // Step 2: Map the number to a variation ID
    const selectedVariationId = this.selectBucket(
      buckets,
      value,
      options?.redistribute // Usually 0
    ); // e.g., 'varB'

    // If a variation was successfully selected...
    if (selectedVariationId) {
      // Return an object containing the chosen variation ID and the value used
      return {
        variationId: selectedVariationId,
        bucketingAllocation: value // Store the value for potential debugging/info
      };
    }

    // If for some reason no bucket was selected (e.g., empty buckets object)
    return null;
  }
```

*   It calls `getValueVisitorBased` to get the visitor's number (e.g., 7352).
*   It calls `selectBucket` with that number and the variation percentages to get the chosen variation ID (e.g., 'varB').
*   It packages the result (variation ID and the calculated number) into a `BucketingAllocation` object and returns it.

## Conclusion

The `BucketingManager` is the SDK's deterministic "Sorting Hat". It ensures that visitors are consistently assigned to experiment variations based on the traffic allocation you define.

You've learned:

1.  Why consistent and fair visitor allocation (bucketing) is necessary.
2.  That `BucketingManager` uses hashing (`getValueVisitorBased`) to generate a consistent number for each visitor within an experiment's context.
3.  That it maps this number to a specific variation based on traffic percentages (`selectBucket`).
4.  That this process guarantees the same visitor always sees the same variation.
5.  That `BucketingManager` is primarily used internally by the [DataManager](https://github.com/convertcom/javascript-sdk/wiki/DataManager).

Now we understand how the SDK assigns variations fairly *after* deciding a visitor qualifies. But how does it check those initial qualification rules – things like "only show this experiment to visitors using Chrome" or "only target users in Canada"? That's the job of the [RuleManager](https://github.com/convertcom/javascript-sdk/wiki/RuleManager).

Let's explore how the SDK evaluates targeting conditions in the next chapter: [Chapter 7: RuleManager](https://github.com/convertcom/javascript-sdk/wiki/RuleManager)!
