# BLE Protocol

## Overview

The Laica PS7002 broadcasts measurement data in BLE advertising and does not require pairing or a GATT request for the observed measurement flow.

NimBLE-Arduino exposes the Manufacturer Data as 14 bytes:

```text
02 A1 09 FF WW WW ZZ ZZ SS FF FF MM CC AA
```

## Frame layout

| Offset | Size | Example | Meaning | Status |
|---:|---:|---|---|---|
| 0 | 2 | `02 A1` | manufacturer/company-ID bytes as exposed by NimBLE | CONFIRMED framing |
| 2 | 2 | `09 FF` | YoHealth protocol header | CONFIRMED |
| 4 | 2 | `03 27` | raw weight, big-endian | CONFIRMED |
| 6 | 2 | `02 99` | health / impedance, big-endian | CONFIRMED algorithm input |
| 8 | 1 | `86` | status / flags | SOURCE-MAPPED + observed |
| 9 | 2 | `FF FF` | unknown / reserved | OPEN |
| 11 | 1 | `21` | device type / weight precision code | SOURCE-MAPPED |
| 12 | 1 | `15` | checksum | CONFIRMED |
| 13 | 1 | `AA` | terminator | CONFIRMED |

## Weight

For mode `0x21`:

```text
03 27 = 0x0327 = 807
807 / 10 = 80.7 kg
```

Historical YoHealth code supports a precision digit of `2`, in which case raw weight is divided by 100.

## Health / impedance

During ordinary weight acquisition the field is commonly:

```text
FF FF
```

After a successful body-composition measurement it becomes numeric, for example:

```text
02 99 = 665
```

The historical Android app passes this integer directly to `getHealth()` as its impedance/health input.

## Status byte

Historical Android source checks bit 1 (`0x02`) as the stable-data lock bit:

```text
bit 1 clear -> realtime data
bit 1 set   -> stable data
```

For body-composition devices, a stable low nibble equal to `0x2` is treated as a weight-only/no-electrode condition.

Observed PS7002 sequence:

| Status | Meaning |
|---|---|
| `0x80` | realtime / measurement in progress |
| `0x82` | stable weight only / no body-composition result |
| `0x86` | stable body-composition result |

The research firmware therefore accepts a final body-composition frame when:

```text
checksum valid
health/impedance numeric
status bit 1 set
(status & 0x0F) != 0x02
```

## Device mode / precision byte

Historical `YoHealthBtScaleHelper` treats byte 11 as a two-digit code. For digit-only bytes this is effectively BCD-like behavior.

```text
0x21 -> "21" -> code 21
```

Interpretation:

```text
ones digit 1 -> raw weight / 10
ones digit 2 -> raw weight / 100

10 < code < 20 -> weight-only device
20 < code < 30 -> body-composition device
```

Therefore PS7002 `0x21` means body-composition device with 0.1 kg resolution.

## Checksum

Recovered checksum:

```text
checksum = sum(mfg[0:12]) & 0xFF
```

That is, sum bytes 0 through 11 and keep the low 8 bits.

For:

```text
02 A1 09 FF 03 27 02 99 86 FF FF 21 15 AA
```

this produces `0x15`.

## Identification

One captured PS7002 advertised:

```text
NAME YoHealth
MAC  ff:ff:ff:ff:ff:d0
```

The decoder deliberately **does not depend on the MAC address**. It identifies packets by structure so related devices can be tested.

## Open protocol questions

- meaning of bytes 9–10;
- complete map of all status/error bits;
- unit-mode behavior beyond observed kg mode;
- whether all compatible models use the same `02 A1 09 FF` framing;
- additional YoHealth device mode codes.
