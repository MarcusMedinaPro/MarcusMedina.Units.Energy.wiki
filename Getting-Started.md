# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Units.Energy
```

**Requirements:** .NET 10.0+, C# 14.0+

## Philosophy

Every energy value is represented by the `Energy` struct, which always stores its magnitude internally in joules. You never work with a raw `double` and hope you remember which unit it was in — instead, you create an `Energy` from whichever unit fits the problem, and read it back out in whichever unit you need.

Creation and conversion are always separate extension methods:

- Creation: `500.Kilocalories()` → returns an `Energy`
- Conversion: `energy.ToKilojoules()` → returns a `double`

Because both directions go through joules as the common base, you can freely mix units from different families (metric, scientific, US customary) in the same expression — arithmetic and comparisons just work.

## First example

```csharp
using MarcusMedina.Units.Energy.Metric;
using MarcusMedina.Units.Energy.Scientific;
using MarcusMedina.Units.Energy.US;

// Create an Energy from any supported unit
Energy meal   = 650.Kilocalories();
Energy photon = 2.5.Electronvolts();
Energy heater = 1.BTUs();

// Convert to whatever unit you need
double kilojoules = meal.ToKilojoules();     // ≈ 2721
double joules     = photon.ToJoules();       // ≈ 4.0e-19

// Arithmetic works directly on Energy values, mixing unit families freely
Energy total = meal + 1.Kilojoules() + heater;

// Comparisons
bool bigger = meal > photon;
```

From here, see [[API Reference]] for the full list of supported units per namespace.
