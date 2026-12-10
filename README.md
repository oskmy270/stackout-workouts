# Stackout workouts

The catalog of ready-made workouts sold in the [Stackout](https://claude.ai/artifact/MKbvzjP76Ar866Snst98W4) iPhone app. The app downloads `catalog.json` from this repository when someone opens the Workout Store.

## Adding or changing a workout

1. Edit `catalog.json` and commit. The app picks up the change the next time the store is opened.
2. A new workout also needs an in-app purchase in App Store Connect with exactly the same `productID`, approved by Apple. Until then the app shows it as unavailable.
3. Never change the `productID` of a workout that has been sold: buyers would lose it.

## Format

```json
{
  "schemaVersion": 1,
  "workouts": [
    {
      "id": "core-10",
      "productID": "com.myrberg.stackout.workout.core10",
      "title": "Core 10",
      "summary": "One or two sentences shown in the store.",
      "healthType": "coreTraining",
      "blocks": [ ... ]
    }
  ]
}
```

- `healthType`: `mixedCardio`, `hiit`, `functionalStrength`, `traditionalStrength`, `coreTraining`, `crossTraining` or `flexibility`.
- Each block has a `type`: `exercise`, `rest`, `warmUp`, `coolDown` or `loop`.
  - Timed blocks: `name` and `seconds`.
  - Loops: `name`, `laps`, `blocks`, and optionally `restBetween` (seconds between blocks and laps, not after the last lap) and `restAfter` (seconds after the last lap). Loops can be nested up to three levels.
- A workout the app can't build (an unknown block type, a zero time) is left out of the store. A file with a different `schemaVersion` is ignored, and the app keeps its built-in copy.
