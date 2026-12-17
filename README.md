# sensors_f1

A C program that reads data from the sensors of a Formula 1 car out of a **binary file**, keeps
them in a dynamically allocated array of generic sensors, and runs diagnostics on them through an
**array of function pointers**.

> The diagnostic functions in `operations.c` were provided; reading the file, the data structures
> and the commands in `main.c` are my implementation.

## Sensors

Each sensor holds a pointer to its data (`void *`) and the list of diagnostics to run on it.
There are two kinds, stored as **packed structs** so they match the binary file byte for byte:

| Sensor | Data |
|---|---|
| **Tire** | pressure, temperature, wear level, performance score |
| **Power Management Unit (PMU)** | voltage, current, power consumption, energy regenerated, energy stored |

After loading, the sensors are sorted so that the PMUs come before the tire sensors.

## Commands

| Command | Effect |
|---|---|
| `print <i>` | print the data of sensor `i` |
| `analyze <i>` | run sensor `i`'s diagnostics, calling each one through the function-pointer table |
| `clear` | delete every sensor with out-of-range values and shrink the array with `realloc` |
| `exit` | free all memory and exit |

## Example

With one tire sensor and one PMU in `sensors.bin`:

```
$ ./main sensors.bin
print 0
Power Management Unit
Voltage: 15.00
Current: 20.00
Power Consumption: 300.00
Energy Regen: 40%
Energy Storage: 80%
analyze 1
Tire has normal pressure.
The tire performance score is: 10
exit
```

## Build

```bash
make build
./main <binary input file>
```
