# Coding Skills

A Claude Code plugin with convention skills for Kotlin, Android and Compose Multiplatform (KMP and CMP) projects. It also has skills for iOS device work from the command line, Gradle and Git.

Each skill is a short list of rules. Each rule names the mistake that it prevents, gives the reason, and shows the correct code. Claude Code loads a skill only when the task needs it. Half of the skills also have a `paths:` filter, so they load only when Claude works on matching files (for example `*.kt`).

## Who it is for

Teams that use Claude Code on Android, KMP or CMP apps. The rules target mistakes that compile and pass review but fail at runtime, in tests, or on one platform only.

## Example

Without the plugin, an agent can write `list.removeFirst()` on a Kotlin `MutableList`. With `compileSdk 35`, this compiles to the Java 21 `List.removeFirst()`, and the app crashes with `NoSuchMethodError` on Android 14 and lower.

`android-conventions` loads when Claude edits a `.kt` file and gives this rule:

```kotlin
// BAD - crashes on Android 14 and below when compileSdk 35
list.removeFirst()
list.removeLast()

// GOOD
list.removeAt(0)
list.removeAt(list.lastIndex)
```

## Installation

On Claude Code 2.1.275 or later, install in one step:

```
/plugin install coding-skills --marketplace necatisozer/coding-skills
```

On earlier versions, add the marketplace first:

```
/plugin marketplace add necatisozer/coding-skills
/plugin install coding-skills
```

## Skills

### Kotlin and Compose Multiplatform

| Skill | What it prevents |
|---|---|
| `kotlin-conventions` | Persisted enums that break on rename, `throw` vs `Result<T>` errors, wrong Duration and Instant APIs, generic type erasure at the iOS boundary, `expect`/`actual` constructor mistakes |
| `kotlin-coroutines-conventions` | Swallowed `CancellationException` in `runCatching`, async work in constructors and `init`, double dispatch around main-safe suspend functions, wrong app-lifetime scopes |
| `kotlin-serialization-conventions` | Serialized enums that fail on new values, redundant defaults, nullable response fields with no typed error |
| `compose-conventions` | Wrong modifier padding, missing lazy-layout keys, state lost on rotation, lifecycle and one-shot effect bugs, touch targets under 48dp, inset errors |
| `compose-resource-conventions` | Wrong image format, brand art turned into `ImageVector`, lost WebP alpha, wrong SVG sizing, `\'` escapes in CMP strings, missing `Res.*` imports |
| `molecule-testing-conventions` | In projects that use molecule: flaky tests of `@Composable` effects in `commonTest` (recomposition mode, snapshot notifications, virtual time) |

### Android and iOS

| Skill | What it prevents |
|---|---|
| `android-conventions` | `NoSuchMethodError` crashes on Android 14 and lower after `compileSdk 35`, Compose host tests that fail with "not mocked" errors |
| `ios-device-conventions` | Simulator results taken as proof of device behaviour, wrong signing of the WebDriverAgent runner, misread captures. Covers `devicectl`, logs and crash reports, location simulation, frame measurement, network capture and StoreKit sandbox |

### Build and Git

| Skill | What it prevents |
|---|---|
| `gradle-conventions` | A "build passed" claim when a shell pipe hid the exit code, stale CMP iOS resources, KMP iOS link and CocoaPods pitfalls |
| `git-conventions` | Stashes that take every staged new file, binary patches that do not apply. Covers stacked PRs with `gh stack` |
| `code-editing-conventions` | A fix applied to one call site but not its siblings, guessed values in TODO or placeholder config |

### Tool extras

| Skill | What it prevents |
|---|---|
| `figma-conventions` | Colours, sizes and icons that are not in the design node, icons sized to the SVG box instead of the icon frame, low-resolution exports |
| `slack-conventions` | Broken links and formatting in messages sent through Slack MCP tools |
| `gws-conventions` | Wrong Google Workspace CLI (`gws`) commands for Sheets, Docs and other Workspace APIs |

## KMP developer agent

Use `kmp-developer` for a specific Android or Kotlin Multiplatform feature or fix. Specify the module, expected behaviour and test target. The agent writes tests before new domain logic and loads Figma and iOS device guidance only when needed.

## License

[MIT](LICENSE)
