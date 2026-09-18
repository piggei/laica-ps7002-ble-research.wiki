# Contributing

Contributions are welcome, especially measurements from other Laica/YoHealth scale models.

## Issue forms

The repository provides structured forms for:

- **Sample measurement / algorithm validation**;
- **Device compatibility report**;
- **Bug report**.

Please use the most specific form available.

## Measurement submissions

One complete weighing per issue is preferred. Always include the exact scale model.

Do not include names, exact dates of birth, account identifiers or unrelated health information. Age in whole years is sufficient.

## Code and documentation

When changing decoder logic or formulas:

- distinguish directly observed behavior from source-mapped behavior and inference;
- preserve reference-vector regression tests;
- document protocol changes in both the repository docs and wiki when appropriate;
- avoid adding proprietary/decompiled binaries or source to the MIT-licensed repository.

## Compatibility reports

A useful compatibility report includes raw BLE evidence whenever possible, not only a statement that an app appears similar.
