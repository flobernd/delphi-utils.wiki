## Features ##
Implements thread-safe `TAtomicBoolean`, `TAtomicInteger`, `TAtomicEnum` and `TAtomicSet` types with overloaded operators for easy read access. These atomic operations are very performant compared to other synchronization techniques like `TCriticalSection`, `TMonitor`, ...
 
### Limitations ###
Setting values is only possible by calling the `Assign` method, because Delphi does not allow to overload the assignment operator.

## Examples ##
```pascal
var
  I, J: TAtomicInt32;
  V: Integer;
  D: Double;
begin
  // Atomic writes
  I.Assign(42);         // I = 42
  J.Assign(24);         // J = 24
  V := J.Exchange(-1);  // V = 24, J = -1
  J.Inc;                // J = 0
  J.Sub(1);             // J = -1

  // We can use the atomic type just like a "normal" integer
  V := I + J;           // V = 41
  D := I / 4;           // D = 10.5

  // DON'T DO THIS! Not atomic!
  I := J;
```