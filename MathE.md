# MathE
To use the Excessives math llibrary, just add:
`include Excessives;`
to the top of your *.cs file.

## Constants
There are a few supported mathematical that may come in useful whilst working on your projects, these include:
 - MathE.GOLDENRATIO = 1.6180339887498948482
 - MathE.PLASTICNUMBER = 1.32471795724474602596
 - MathE.TAU = 6.283185307179586
 - MathE.SPEEDOFLIGHT = 299792458
 - MathE.PLANCKLENGTH = 1.61622938 * (10 * -35)
 - MathE.PLANCKTIME = 5.3911613 * (10 ^ -44)
 - MathE.PLANCKTEMPERATURE = 1.41680833 * (10 ^ 32)
 - MathE.PLANCKMASS = 4.341 * (10 ^ -9)
 - MathE.GRAVITATIONALCONSTANT = 6.6740831 * (10 ^ -11)
 - MathE.PLANCKSCONSTANT = 6.62 * (10 ^ -34)
 - MathE.LIGHTYEAR = 9460730472580800

## Clamping
Often you will need to ensure that a value never falls outside a specific range, this can be done with clamping.
If `value` falls outside the min-max range, it will clamp it back to those extremes.
```csharp
int oldVal = 100
MathE.Clamp(oldVal, 15, 1).WriteLine();
```
> & 15