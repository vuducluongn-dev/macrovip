# Z Combo Macro — Fabric 1.21.11

Client-side Fabric mod project for Minecraft Java 1.21.11.

## Default macro

Press **R** once to run:

1. Z
2. Right mouse button
3. X
4. Right mouse button
5. Q
6. Right mouse button

The trigger is a key binding, so holding R does not continuously restart the macro.

## Speed controls

- **F6**: increase delay by 10 ms (slower)
- **F7**: decrease delay by 10 ms (faster)
- Delay range: 10–1000 ms; default: 50 ms.
- Current delay is saved in `config/z-combo-macro.properties`.

Minecraft processes gameplay input on ticks (normally 50 ms per tick), so actual timing is quantized to game ticks. The mod rounds delays up to a whole tick; values below 50 ms cannot make the game process inputs faster than one tick.

## Build

Requires Java 21 and Gradle 8.14.3 or newer compatible with Fabric Loom 1.14.

From this folder run:

```bash
gradle build
```

The remapped mod jar will be in `build/libs/`.

## Install

Copy the built `z-combo-macro-1.0.0.jar` into the Minecraft instance's `mods` folder, alongside Fabric Loader and Fabric API for 1.21.11.

## Notes

This is a source project, not a precompiled or tested JAR. Build it locally before installing. The mod simulates Minecraft client key states; exact behavior can depend on the active game screen, keybind conflicts, and server rules.
