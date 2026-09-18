# Validation Campaign

## Goal

Validation serves two purposes:

1. confirm the recovered formulas over many real measurements;
2. determine which other Laica/YoHealth scale models share the same BLE protocol and algorithm.

## Recommended measurement procedure

For each sample:

1. configure the ESP32 firmware with the same sex, age and height used by the app profile;
2. perform a complete barefoot body-composition weighing;
3. record the final Manufacturer Data frame;
4. record the ESP32 `FINAL MEASUREMENT` output;
5. record every value shown by the companion app;
6. report fields hidden by the app as `not displayed` rather than guessing.

## Useful fields

```text
scale model
app and version
BLE local name
profile sex
profile age
profile height
weight
impedance
status byte
mode byte
final Manufacturer Data
BMI
body fat
water
muscle
bone mass
visceral fat
body age
BMR
ESP32 output
```

## Privacy

Do not publish:

- names;
- exact dates of birth;
- account identifiers;
- unrelated health information.

Age in whole years is enough for algorithm validation.

## Why hidden fields matter

The historical YoHealth algorithm produces bone mass, visceral fat and body age even if a current app does not display them.

Reports from other app/device combinations that expose those values are especially useful for cross-checking source-mapped semantics.

## GitHub issue workflow

Use the **Sample measurement / algorithm validation** Issue Form for one weighing per issue when possible.

The form is intentionally structured so measurements can later be normalized into a machine-readable dataset.
