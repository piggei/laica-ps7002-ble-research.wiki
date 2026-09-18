# Recovered YoHealth Algorithm

## Inputs

Historical Android source establishes the logical native call:

```text
getHealth(sex, age, height_cm, weight_kg, impedance)
```

with:

```text
sex          0 = male, 1 = female
age          whole years
height_cm    centimetres
weight_kg    kilograms
impedance    raw 16-bit YoHealth health value
```

The native function returns eight CSV fields. Historical Android code maps them to:

```text
0  BMI
1  body fat fraction
2  water fraction
3  muscle fraction
4  native bone value, divided by 30 by Android -> bone mass
5  visceral fat fraction
6  body age
7  BMR
```

## BMI — CONFIRMED

```text
BMI = weight_kg / (height_cm / 100)^2
```

## Lean-mass estimate — RECOVERED

Internal value:

```text
lean_mass =
    0.00067 * height_cm^2
  + 2.0
  + 0.53 * weight_kg
  - 0.00095 * impedance
  - 3.0 * sex
  - 0.05 * age
```

## Body fat — CONFIRMED

```text
fat_fraction = (weight_kg - lean_mass) / weight_kg
```

Native low-fat correction:

```text
if fat_fraction < 0.10:
    fat_fraction += 0.7 * (0.10 - fat_fraction)
```

```text
body_fat_pct = fat_fraction * 100
```

## Water — CONFIRMED

```text
water_fraction = 0.73 * lean_mass / weight_kg
water_pct = water_fraction * 100
```

## Muscle

Male:

```text
muscle_pct =
    (7.78 * height_cm + 334 - 9.8 * age) / weight_kg
    + 24.4
```

Female:

```text
muscle_pct =
    (7.74 * height_cm - 318 - 9.8 * age) / weight_kg
    + 24.4
```

The male formula is directly validated on the PS7002 reference profile. The female branch is recovered from source and still benefits from independent validation.

## Bone mass — SOURCE-MAPPED

Intermediate user-facing bone mass:

```text
bone_mass =
    0.0077200001 * weight_kg
  + 0.0045 * height_cm
  + 1.95
  - 0.00636 * age
  - 0.000232 * impedance
```

Female adjustment:

```text
bone_mass *= 0.75
```

The native function emits:

```text
field_4 = 30 * bone_mass
```

Historical Android code explicitly divides field 4 by 30 and names the result `boneMass`.

## Visceral fat — SOURCE-MAPPED

Native field 5 is a fraction derived from body-fat fraction:

```text
male:   visceral_fraction = fat_fraction * 0.45
female: visceral_fraction = fat_fraction * 0.20
```

Android multiplies by 100 and names it `visceralFatPercentage`:

```text
male:   visceral_fat_pct = body_fat_pct * 0.45
female: visceral_fat_pct = body_fat_pct * 0.20
```

## BMR

Male:

```text
BMR = round(
    13.7 * weight_kg
  + 5.0 * height_cm
  - 6.8 * age
  + 66
)
```

Female:

```text
BMR = round(
    9.6 * weight_kg
  + 1.8 * height_cm
  - 4.7 * age
  + 655
)
```

BMR has been validated against a subsequent PS7002 weighing and current-app output.

## Body age — SOURCE-MAPPED

```text
if age < 20:        body_age = age
else if BMI > 28:   body_age = age + 15
else if BMI > 26:   body_age = age + 12
else if BMI > 25:   body_age = age + 7
else if BMI > 23:   body_age = age + 4
else if age < 30:   body_age = 18
else if age <= 44:  body_age = age - 12
else:               body_age = age - 16
```

## Reference vector

Input:

```text
sex        male
age        55
height     175 cm
weight     80.7 kg
impedance  665
```

Output:

```text
BMI                  26.351020
lean mass            61.908000 kg
body fat             23.286245 %
water                56.001041 %
muscle               38.730855 %
bone mass             2.856424 kg
visceral fat         10.478810 %
body age             67
BMR                 1673 kcal/day
```

## UI visibility versus algorithm output

The historical YoHealth routine produces all eight fields. A particular Laica app version may choose not to display all of them.

On the current PS7002 app used for validation, bone mass, visceral fat and body age are not all exposed in the UI. This does **not** mean the recovered algorithm lacks those outputs.
