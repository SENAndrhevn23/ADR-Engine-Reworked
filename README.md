# ADR Engine: Reworked

**ADR Engine: Reworked** is now open-source and officially released!

You're free to use this engine, modify its source code, and add new features to your own engine or projects.

## Credits

If you decide to use or implement features from ADR Engine: Reworked into your own engine, please consider giving credit.

**Credit is not mandatory, but it is greatly appreciated!**

I appreciate anyone who takes the time to use, modify, or contribute to this project.

## A Farewell to the Original ADR Engine

Rest in peace to the original ADR Engine.

Unfortunately, the original source code was deleted, and this project is a complete rework rather than a continuation of the original source.

This reworked version introduces new features, changes, and improvements.

| Version | Engine Base |
|---|---|
| Original ADR Engine | Psych Engine 1.0.4 |
| ADR Engine: Reworked | Psych Engine 0.7.3 |

Although the original ADR Engine was based on Psych Engine 1.0.4, this reworked version uses Psych Engine 0.7.3 as its foundation.

## Future Plans

Once ADR Engine: Reworked is completed, the next planned project will be:

**ADR Engine: Redux**

There are also other planned projects for the future, continuing the ADR Engine series.

## ADR Engine History

Here is the complete list of names and versions throughout the project's development:

1. **ANJ Engine** — Originally based on HRK Engine.
2. **ANJR Engine**
3. **ANJRE**
4. **ANJR Hub Engine**
5. **ADR Engine** — Based on Psych Engine 1.0.4.
6. **ADR Engine: Reworked** — Current project.
7. **ADR Engine: Redux** — Future planned project.
8. **ADR Engine: Reboot** — Another future planned project.
9. **ADR Engine: Overhauled** — Planned final entry in the ADR Engine series.

---

## Building ADR Engine: Reworked

ADR Engine: Reworked uses Haxe, Haxelib, and Lime.

These instructions cover compiling the engine on Linux.

### Requirements

- Linux
- Haxe 4.3.2
- Haxelib
- Git
- Lime

### Installing Dependencies

Install the required Haxelib libraries:

```bash
haxelib install lime 8.1.2
haxelib install openfl 9.3.3
haxelib install flixel 5.6.1
haxelib install flixel-addons 3.2.2
haxelib install flixel-tools 1.5.1
haxelib install flixel-ui 2.6.0
haxelib install hxdiscord_rpc 1.2.4
haxelib install hxCodec 3.0.2
haxelib install hxcpp 4.3.2
haxelib install tjson 1.4.0
haxelib install SScript 25.0.0
```

Install the Git-based dependencies:

```bash
haxelib git flxanimate https://github.com/ShadowMario/flxanimate dev
haxelib git linc_luajit https://github.com/nebulazorua/linc_luajit
```

### Selecting Compatible Versions

If multiple versions of a library are installed, select the versions used by ADR Engine: Reworked.

```bash
haxelib set lime 8.1.2
haxelib set openfl 9.3.3
haxelib set flixel 5.6.1
haxelib set flixel-addons 3.2.2
haxelib set flixel-tools 1.5.1
haxelib set flixel-ui 2.6.0
haxelib set hxdiscord_rpc 1.2.4
haxelib set tjson 1.4.0
```

Check the installed libraries:

```bash
haxelib list
```

### Compiling on Linux

Navigate to the ADR Engine: Reworked source directory:

```bash
cd ADR-Engine-Reworked-main
```

Compile the engine:

```bash
lime build windows
```

```bash
lime build linux
```

```bash
lime build macos
```

The compiled game will be generated in the project's export directory.

### Verified Haxelib Versions

The following versions have been confirmed working with ADR Engine: Reworked:

| Library | Version |
|---|---|
| Flixel Addons | 3.2.2 |
| Flixel Tools | 1.5.1 |
| Flixel UI | 2.6.0 |
| Flixel | 5.6.1 |
| FlxAnimate | ShadowMario Git `dev` branch |
| hxCodec | 3.0.2 |
| hxcpp | 4.3.2 |
| hxdiscord_rpc | 1.2.4 |
| Lime | 8.1.2 |
| linc_luajit | Git |
| OpenFL | 9.3.3 |
| SScript | 25.0.0 |
| TJSON | 1.4.0 |

These versions are recommended to avoid compatibility issues during compilation.

---

## Final Words

Thank you to everyone who has supported ADR Engine throughout its development.

From ANJ Engine to ADR Engine: Reworked, this project has gone through many changes, names, and iterations.

The original may be gone, but ADR Engine continues.

**Welcome to ADR Engine: Reworked.**

