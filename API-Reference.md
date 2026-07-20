# API Reference

All conversions are relative to the `Energy` struct's base unit, joules (`Energy.Joules`). Every unit below has a matching pair of extension methods: a creation method (`int`/`double` → `Energy`) and a conversion method (`Energy` → `double`).

## `Energy` struct

| Member | Description |
|---|---|
| `Energy.Joules` | The stored value, always in joules |
| `+`, `-` | Add/subtract two `Energy` values |
| `*`, `/` (with `double`) | Scale an `Energy` value |
| `/` (with `Energy`) | Ratio between two `Energy` values (returns `double`) |
| `<`, `>`, `<=`, `>=`, `==`, `!=` | Full comparison support |

## `MarcusMedina.Units.Energy.Metric` — `MetricEnergyExtensions`

SI-standard and electrical energy units.

| Unit | Creation | Conversion |
|---|---|---|
| Nanojoule | `Nanojoules()` | `ToNanojoules()` |
| Microjoule | `Microjoules()` | `ToMicrojoules()` |
| Millijoule | `Millijoules()` | `ToMillijoules()` |
| Joule | `Joules()` | `ToJoules()` |
| Kilojoule | `Kilojoules()` | `ToKilojoules()` |
| Megajoule | `Megajoules()` | `ToMegajoules()` |
| Gigajoule | `Gigajoules()` | `ToGigajoules()` |
| Terajoule | `Terajoules()` | `ToTerajoules()` |
| Watt-hour | `Watthours()` | `ToWatthours()` |
| Kilowatt-hour | `Kilowatthours()` | `ToKilowatthours()` |
| Megawatt-hour | `Megawatthours()` | `ToMegawatthours()` |
| Gigawatt-hour | `Gigawatthours()` | `ToGigawatthours()` |

## `MarcusMedina.Units.Energy.Scientific` — `ScientificEnergyExtensions`

Atomic physics, CGS, and thermochemical units.

| Unit | Creation | Conversion | Note |
|---|---|---|---|
| Electronvolt | `Electronvolts()` | `ToElectronvolts()` | 1 eV = 1.602176634e-19 J (exact, SI 2019) |
| Kiloelectronvolt | `Kiloelectronvolts()` | `ToKiloelectronvolts()` | |
| Megaelectronvolt | `Megaelectronvolts()` | `ToMegaelectronvolts()` | |
| Gigaelectronvolt | `Gigaelectronvolts()` | `ToGigaelectronvolts()` | |
| Erg (CGS) | `Ergs()` | `ToErgs()` | 1 erg = 1e-7 J |
| Thermochemical calorie | `CaloriesThermo()` | `ToCaloriesThermo()` | 1 cal = 4.184 J |
| International Table calorie | `CaloriesIT()` | `ToCaloriesIT()` | 1 cal = 4.1868 J |
| Kilocalorie | `Kilocalories()` | `ToKilocalories()` | 1 kcal = 4184 J |
| Ton of TNT | `TonsOfTNT()` | `ToTonsOfTNT()` | 1 ton TNT = 4.184 GJ |

## `MarcusMedina.Units.Energy.US` — `USEnergyExtensions`

US customary / British energy units.

| Unit | Creation | Conversion | Note |
|---|---|---|---|
| BTU | `BTUs()` | `ToBTUs()` | 1 BTU (IT) = 1055.05585262 J |
| Foot-pound | `FootPounds()` | `ToFootPounds()` | 1 ft·lb = 1.3558179483 J |
| Foot-poundal | `FootPoundals()` | `ToFootPoundals()` | 1 ft·pdl = 0.0421401100938 J |
| Therm | `Therms()` | `ToTherms()` | 1 US therm = 105 480 400 J |

Creation methods are available on both `int` and `double` throughout.
