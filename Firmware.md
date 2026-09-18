# ESP32 Research Firmware

## Purpose

The firmware passively scans BLE advertising, filters YoHealth-compatible frames, waits for a valid final body-composition result and calculates the complete recovered YoHealth output locally on the ESP32.

No BLE connection, pairing or outbound command is required.

## Requirements

- ESP32 with BLE support;
- Arduino-compatible build environment;
- NimBLE-Arduino 2.x;
- Serial Monitor at 115200 baud.

## Profile configuration

The profile constants must match the values configured in the companion app during validation:

```cpp
static constexpr bool    PROFILE_MALE      = true;
static constexpr uint8_t PROFILE_AGE_YEARS = 55;
static constexpr float   PROFILE_HEIGHT_CM = 175.0f;
```

Age is an explicit algorithm input, so update it when the app profile age changes.

## Packet acceptance

The firmware checks:

- 14-byte Manufacturer Data length;
- `02 A1 09 FF` framing;
- final `AA` terminator;
- checksum;
- stable body-composition status;
- numeric health/impedance value.

The final-frame logic is intentionally based on the historical status-bit behavior rather than only hard-coding `0x86`, although `0x86` is the observed PS7002 final state.

## Session behavior

Repeated identical BLE advertisements are not printed continuously. The logger prints payload transitions and emits the full `FINAL MEASUREMENT` block once per weighing session.

A gap between YoHealth advertisements starts a new session.

## Output fields

The final block includes:

```text
Weight
Impedance / health
BMI
Lean mass (internal)
Body fat
Water
Muscle
Bone mass
Visceral fat
Body age
BMR
```

It also reports protocol diagnostics:

```text
RSSI
Manufacturer Data
Checksum
Status
Device mode
Weight resolution
```

## CSV output

Each final measurement also emits a machine-readable CSV row suitable for collecting validation datasets.

The repository contains a matching CSV template under `data/`.

## Offline calculator

The same algorithm is implemented independently in Python so firmware calculations can be regression-tested without BLE hardware:

```bash
python3 tools/yohealth_calc.py \
  --weight 80.7 \
  --impedance 665 \
  --height 175 \
  --age 55 \
  --male
```

Regression test:

```bash
python3 tools/selftest.py
```
