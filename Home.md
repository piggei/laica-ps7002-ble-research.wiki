# Laica PS7002 / YoHealth BLE Research Wiki

<p align="center">
  <img src="assets/laica-ps7002.png" alt="Laica PS7002 Smart body-composition scale" width="680">
</p>

This wiki documents the reverse engineering of the **Laica PS7002 Smart** body-composition scale and the wider historical **YoHealth** BLE scale family.

The directly validated reference device is the **Laica PS7002**. The project is also collecting evidence from other Laica/YoHealth models to determine how widely the BLE protocol and recovered body-composition algorithm are shared.

## Current status

The following pieces are now understood for the PS7002 reference device:

- passive BLE measurement broadcasting without pairing or a GATT connection;
- 14-byte Manufacturer Data frame used by NimBLE-Arduino;
- weight encoding and resolution;
- health/impedance field;
- stable/final measurement status behavior;
- checksum;
- YoHealth device type / precision code;
- complete input signature of historical `getHealth()`;
- complete semantic mapping of all eight `getHealth()` output fields;
- numerical formulas for BMI, body fat, water, muscle, bone mass, visceral fat, body age and BMR.

A subsequent real PS7002 weighing matched **all metrics exposed by the current Laica app**. Historical source additionally identifies bone mass, visceral fat and body age even when the current PS7002 app does not display them.

## Reference final frame

```text
02 A1 09 FF 03 27 02 99 86 FF FF 21 15 AA
```

Decoded:

```text
weight       80.7 kg
impedance    665
status       0x86
mode         0x21
checksum     valid
```

## Reference profile and recovered output

```text
sex          male
age          55
height       175 cm
weight       80.7 kg
impedance    665
```

Recovered values:

```text
BMI                  26.351020
body fat             23.286245 %
water                56.001041 %
muscle               38.730855 %
bone mass             2.856424 kg
visceral fat         10.478810 %
body age             67
BMR                 1673 kcal/day
```

## Wiki pages

- [[Protocol]] — BLE frame structure, status bits, checksum and device mode.
- [[Algorithm]] — complete recovered YoHealth body-composition formulas.
- [[Reverse-Engineering]] — how the native library and Android consumer were analyzed.
- [[Firmware]] — ESP32 logger behavior and configuration.
- [[Validation]] — how to submit controlled measurements and compare results.
- [[Compatibility]] — current cross-device evidence and how to report another scale.
- [[Contributing]] — issue forms, privacy guidance and contribution workflow.

## Important distinction

The project distinguishes between:

- **CONFIRMED** — directly observed on the PS7002 and/or matched against current app output;
- **SOURCE-MAPPED** — user-facing meaning established from historical Android source;
- **RECOVERED** — numerical behavior reconstructed from the historical native implementation;
- **OPEN** — still requires protocol or cross-device validation.

## Scope and safety

This is interoperability and protocol research. Consumer bioimpedance body-composition values are estimates and the project is **not a medical device**.

The project is not affiliated with or endorsed by Laica or the original YoHealth software authors.
