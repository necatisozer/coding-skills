---
name: android-conventions
description: Use for Android device verification, performance measurements and platform rules when using MutableList, updating compileSdk, targeting API 35+, or running Compose code in Android host (unit) tests. Prevents runtime NoSuchMethodError from removeFirst/removeLast, and host tests that fail with not-mocked errors on every composition.
user-invocable: false
paths: "**/*.kt,**/*.kts,**/*.java"
---

## Never Use removeFirst() / removeLast() on MutableList
Use `removeAt(0)` and `removeAt(list.lastIndex)` instead. Compiling against API 35+ (`compileSdk 35`) causes `NoSuchMethodError` on Android 14 and below.

```kotlin
// BAD - crashes on Android 14 and below when compileSdk 35
list.removeFirst()
list.removeLast()

// GOOD
list.removeAt(0)
list.removeAt(list.lastIndex)
```

## Android Host Tests That Run Compose Code Need `isReturnDefaultValues = true`
In a module on the KMP `androidLibrary {}` plugin, host tests run with `testAndroidHostTest`, not `testDebugUnitTest` (gradle-conventions › references/kmp-and-tooling.md).

Without it, the Compose runtime's `android.os.Trace.beginSection` throws "not mocked" on *every* composition. The report blames `android.util.Log`, but that is only the second throw, raised while it logs the first. The iOS simulator target has neither problem, so a green iOS run proves nothing about Android. Run both.

## Emulator First, Phone for Device-Only Behaviour
Start on an emulator for routine checks with `adb`, screenshots, logs and simulated locations.

Use a physical phone for release checks and for behaviour that depends on real hardware or services. Examples include billing, camera capture, audio, vibration, sensors and changes between cellular and Wi-Fi networks.

If the emulator cannot reproduce a reported phone issue, repeat the check on a phone before you draw a conclusion.

## Measure Performance with a Baseline
Record a baseline on a phone because emulator timings depend on the host. Change one variable per build. Use the same device, build type and workload for each run.
