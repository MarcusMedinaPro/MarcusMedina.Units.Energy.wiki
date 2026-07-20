# MarcusMedina.Units.Energy

Fluent energy unit conversion for .NET 10+ — metric, scientific, and US customary units, all built on a single strongly-typed `Energy` struct.

```bash
dotnet add package MarcusMedina.Units.Energy
```

## Why this exists

> This one came from a student's chemistry studies — energy units kept coming up in ways I had a hard time following myself. So I did what I always do when I don't understand something: I turned it into code, so I could keep up with my own student. I wanted each unit conversion broken into the same small, obvious steps, so the formulas would finally make sense to me too, not just to whoever wrote the textbook.

## Who this is for

- **New to C#?** The API is a straightforward set of extension methods — `500.Kilocalories()` — with no hidden magic, so it's a reasonable example of how fluent APIs are built.
- **Need real conversions?** Every unit is backed by an explicit, documented conversion factor against joules — no guessing which raw `double` means what.

## Pages
- [[Getting Started]]
- [[API Reference]]

## Quick Example

```csharp
using MarcusMedina.Units.Energy.Metric;
using MarcusMedina.Units.Energy.Scientific;

Energy meal   = 650.Kilocalories();
Energy photon = 2.5.Electronvolts();

double kilojoules = meal.ToKilojoules();     // ≈ 2721
double joules     = photon.ToJoules();       // ≈ 4.0e-19

Energy total = meal + 1.Kilojoules();
bool bigger = meal > photon;
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Units.Energy/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Units.Energy)
