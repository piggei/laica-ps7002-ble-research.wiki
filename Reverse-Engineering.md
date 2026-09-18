# Reverse Engineering

## Historical material

The research used historical artifacts from an earlier reverse-engineering effort involving a Laica PS7200L / YoHealth application:

- decompiled Android Java source;
- RetDec C reconstruction of `libyohealth.so`;
- ARM disassembly of the native library.

These proprietary/decompiled artifacts are **not redistributed** by the MIT-licensed repository. They are external research references.

## Why the Java consumer was decisive

The RetDec C output contains imperfect type recovery around ARM floating-point calling conventions. Numerical formulas could be recovered, but several output fields initially had unknown semantics.

The historical Android consumer resolved those ambiguities.

It declares a native function equivalent to:

```text
getHealth(int, int, int, double, int)
```

and calls it logically as:

```text
getHealth(sex, age, height_cm, weight_kg, impedance)
```

## Complete output mapping

The native routine returns eight comma-separated values. `YoHealthBtScaleHelper` maps them as follows:

```text
field 0 -> BMI
field 1 -> body fat fraction      -> * 100
field 2 -> water fraction         -> * 100
field 3 -> muscle fraction        -> * 100
field 4 -> native bone value      -> / 30
field 5 -> visceral fat fraction  -> * 100
field 6 -> body age
field 7 -> BMR
```

The listener names the corresponding values:

```text
weight
bmi
fatPercentage
musclePercentage
waterPercentage
boneMass
visceralFatPercentage
bodyAge
BMR
```

This conclusively resolved the fields previously labelled `native metric X` and `native metric Y`.

## BLE helper behavior

The same historical helper also reveals protocol behavior:

- recognizes the `YoHealth` family;
- reads weight and health/impedance from the advertising frame;
- interprets the mode/precision byte;
- distinguishes realtime from stable data using status bit 1;
- recognizes a stable no-body-composition condition;
- calculates body-composition values only for valid stable frames.

## Historical UI behavior

The older Laica Bodytouch UI stores/displays:

- weight;
- BMI;
- body fat;
- water;
- muscle;
- bone mass;
- BMR.

The listener also receives visceral fat and body age, although the reviewed main screen does not expose them.

The current PS7002 app used during this project hides even more of the historical YoHealth output, illustrating why **algorithm semantics** and **current UI visibility** must be documented separately.

## Confidence model

The project deliberately separates:

- **RECOVERED** numerical behavior;
- **SOURCE-MAPPED** semantic names established by consumer code;
- **CONFIRMED** values verified on the reference hardware/app;
- **OPEN** questions still requiring experimentation.
