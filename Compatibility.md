# Device Compatibility

## Scope

The repository is named after the **Laica PS7002**, but the broader research target is the historical **YoHealth** BLE scale family.

Compatibility with another device is never assumed purely from branding.

## Current matrix

| Device | BLE protocol | Algorithm | Evidence |
|---|---|---|---|
| Laica PS7002 Smart | CONFIRMED | CONFIRMED for current app-exposed fields | direct captures + app comparison |
| Laica PS7200L | historically documented as YoHealth family | historical source uses same `getHealth()` routine | 2018 reverse-engineering artifacts; not independently re-tested here |
| Other Laica / YoHealth scales | UNKNOWN | UNKNOWN | community reports requested |

## Strong protocol-compatibility evidence

- local name `YoHealth`;
- 14-byte Manufacturer Data matching the documented structure;
- weight at bytes 4–5;
- health/impedance at bytes 6–7;
- compatible status logic;
- mode/precision byte following the YoHealth scheme;
- matching checksum.

## Strong algorithm-compatibility evidence

Using the same profile values, compare:

```text
BMI
body fat
water
muscle
BMR
```

A match across those fields is strong evidence that the same algorithm family is in use.

If another model/app also exposes bone mass, visceral fat or body age, those values are particularly valuable.

## How to report another scale

Use the **Device compatibility report** Issue Form and include:

- manufacturer and exact model;
- app name/version;
- BLE local name;
- one or more raw Manufacturer Data frames;
- displayed weight;
- body-composition values when available;
- capture environment.
