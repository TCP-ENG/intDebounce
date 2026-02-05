# Code Analysis: intDebounce

## Overview

A C++ library for the Teensy 4.1 microcontroller providing:
1. Interrupt-driven button debouncing with configurable delay
2. Software timers (one-shot and continuous modes)

## Project Structure

```
intDebounce/
├── intdebounce.h       # Class declaration (51 lines)
├── intdebounce.cpp     # Implementation (322 lines)
├── examples/main.cpp   # Usage example (63 lines)
└── README.md           # Basic documentation
```

## Architecture

The library uses an interrupt-driven pattern:
1. Hardware pin-change interrupt fires an ISR
2. ISR records a `millis()` timestamp
3. `handleTimers()` (called from main loop) checks if the debounce delay has elapsed
4. If so, the user-registered callback fires

Timers follow the same mechanism with `oneshot` and `continuous` modes via the `timer_type_t` enum.

## Issues Found

### Critical

1. **Missing return statement** (`intdebounce.cpp:257-259`) — The `setupTimer()` overload calls the other overload but never returns the timer ID, causing undefined behavior.

2. **No pin bounds checking** (`intdebounce.cpp:243`) — The ISR function pointer array has 42 entries (pins 0-41), but `setupPin()` accepts any `uint8_t`. Pins >= 42 cause an out-of-bounds array access.

3. **Global state maps** (`intdebounce.cpp:11-13`) — `dbDelay`, `timerType`, and `gpi_timer` are declared as globals rather than class members, breaking encapsulation and creating risks in multi-instance or RTOS scenarios.

### High

4. **Massive code duplication** (`intdebounce.cpp:26-193`) — 42 nearly identical ISR wrapper functions (`isrcallback0` through `isrcallback41`) spanning 167 lines. These could be generated with a macro or template approach.

### Medium

5. **Magic numbers** — `timerCount` starts at 256 with no explanation. Default delays (50ms, 100ms) are undocumented. Line 283 compares `tempStruct.tType == 0` instead of using the `oneshot` enum value.

6. **No timer ID validation** — `beginTimer()` and `endTimer()` perform no validation; invalid IDs silently create new map entries.

7. **Unused class members** (`intdebounce.h:32-33`) — Two STL containers (`functions` map and `functionList` vector) are declared but never used.

8. **No tests** — No test framework, no test files. High risk for timing-critical embedded code.

### Low

9. **Example typos** — "relaesed" instead of "released" in `examples/main.cpp` (lines 10, 21, 33).

10. **Empty destructor** — No cleanup of active timers or detaching of interrupts.

## Summary

| Area | Assessment |
|------|------------|
| Purpose | Clear — debouncing + timers for Teensy |
| Core design | Sound ISR-to-loop deferral pattern |
| Code quality | Poor — duplication, globals, missing return |
| Safety | Concerning — no input validation, bounds issues |
| Testing | None |
| Documentation | Minimal |

## Recommendations

1. Fix missing return statement in `setupTimer()` overload
2. Add pin bounds validation (0-41) in `setupPin()`
3. Move global maps into the class as private members
4. Replace 42 ISR wrappers with macro/template generation
5. Use enum constants instead of magic numbers
6. Add timer ID validation in `beginTimer()`/`endTimer()`
7. Remove unused class members
8. Add a test suite
