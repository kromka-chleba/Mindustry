![Logo](core/assets-raw/sprites/ui/logo.png)

[![Build Status](https://github.com/Anuken/Mindustry/workflows/Tests/badge.svg?event=push)](https://github.com/Anuken/Mindustry/actions)
[![Discord](https://img.shields.io/discord/391020510269669376.svg?logo=discord&logoColor=white&logoWidth=20&labelColor=7289DA&label=Discord&color=17cf48)](https://discord.gg/mindustry)  

The automation tower defense RTS, written in Java.

_[Trello Board](https://trello.com/b/aE2tcUwF/mindustry-40-plans)_  
_[Wiki](https://mindustrygame.github.io/wiki)_  
_[Javadoc](https://mindustrygame.github.io/docs/)_ 

## Contributing

See [CONTRIBUTING](CONTRIBUTING.md) for general code style and PR guidelines.

If you are a first-time contributor looking for features to implement or bugs to fix, see the issues tagged with 'candidate' [in the Mindustry-Suggestions repostiory](https://github.com/Anuken/Mindustry-Suggestions/issues?q=is%3Aissue%20state%3Aopen%20label%3Acandidate).

## Building

Bleeding-edge builds are generated automatically for every commit. You can see them [here](https://github.com/Anuken/MindustryBuilds/releases).

If you'd rather compile on your own, follow these instructions.

**Requirements:**
- [JDK 17](https://adoptium.net/temurin/releases/?os=any&arch=any&version=17) — **other JDK versions will not work**
- [Apache Ant 1.10.6+](https://ant.apache.org/bindownload.cgi) — used as the build system; Ivy is bootstrapped automatically on the first run

Open a terminal in the Mindustry directory and run the following commands:

### Desktop

| Task | Command |
|------|---------|
| Run | `ant desktop-run` |
| Build JAR | `ant desktop-dist` |
| Sprite Packing | `ant pack` |

The output JAR is written to `build/dist/Mindustry.jar`.

### Server

| Task | Command |
|------|---------|
| Run | `ant server-run` |
| Build JAR | `ant server-dist` |

The output JAR is written to `build/dist/server-release.jar`.

### Unit Tests

```
ant test
```

### Android

Android builds are not yet supported by the Ant build system. Use the Gradle files
in the `android/` subdirectory with Android Studio or a standalone Android SDK if you
need an Android build.

### Other Useful Targets

| Target | Description |
|--------|-------------|
| `ant compile-core` | Compile only the core module |
| `ant update-scripts` | Regenerate built-in scripts and `ClassMap.java` |
| `ant clean` | Delete all build output |

### Where is the `mindustry.gen` package?

As the name implies, `mindustry.gen` is generated *at build time* based on other code. You will not find source code for this package in the repository, and it should not be edited by hand.

The following is a non-exhaustive list of the "source" of generated code in `mindustry.gen`:

- `Call`, `*Packet` classes: Generated from methods marked with `@Remote`.
- All entity classes (`Unit`, `EffectState`, `Posc`, etc): Generated from component classes in the `mindustry.entities.comp` package, and combined using definitions in `mindustry.content.UnitTypes`.
- `Sounds`, `Musics`, `Tex`, `Icon`, etc: Generated based on files in the respective asset folders.

---

Ant (via Apache Ivy) may take a few minutes to download dependencies on the first run. Be patient. <br>
After building, the output `.jar` file is in `build/dist/Mindustry.jar` for desktop and `build/dist/server-release.jar` for server.

## Feature Requests

Post feature requests and feedback [here](https://github.com/Anuken/Mindustry-Suggestions/issues/new/choose).

## Downloads

| [![](https://static.itch.io/images/badge.svg)](https://anuke.itch.io/mindustry)    |    [![](https://play.google.com/intl/en_us/badges/images/generic/en-play-badge.png)](https://play.google.com/store/apps/details?id=io.anuke.mindustry)   |    [![](https://fdroid.gitlab.io/artwork/badge/get-it-on.png)](https://f-droid.org/packages/io.anuke.mindustry)	| [![](https://flathub.org/assets/badges/flathub-badge-en.svg)](https://flathub.org/apps/details/com.github.Anuken.Mindustry)  
|---	|---	|---	|---	|
