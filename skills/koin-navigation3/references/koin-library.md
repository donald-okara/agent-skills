# These helpers compared with Koin's koin-compose-navigation3

Koin ships its own Navigation 3 module, `io.insert-koin:koin-compose-navigation3`. At its core it works the same way as these helpers. This file compares the two and records why you might not use Koin's module yet.

## Status, checked 2026-12-16

Checked against Maven Central and the published source jars.

| | |
|---|---|
| First release | `4.2.0-alpha1`, 2025-11-04 |
| First stable version number | `4.2.0`, 2026-03-17 |
| Latest stable | `4.2.2`, 2026-06-15 |
| Latest overall | `4.3.0-Beta1`, 2026-11-04 |
| API status | In both 4.2.2 and 4.3.0-Beta1, every public declaration (`navigation<T>`, `koinEntryProvider`, `EntryProviderInstaller`, `EntryProvider`) is marked `@KoinExperimentalAPI`. Koin's docs also call the integration experimental. |
| Navigation 3 it's built on | 4.2.2 depends on `androidx.navigation3:navigation3-runtime` 1.0.1. These helpers use the per-key metadata overload of `addEntryProvider` from Navigation 3 1.2.0. |

**Why you might not use it yet.** The version number looks stable, but Koin itself marks the API experimental, so it can change in any release without notice. It's still experimental in the 4.3 beta.

**When to look again.** When a Koin release drops `@KoinExperimentalAPI` from this module.

## What's the same

Both store a small function in Koin that adds one screen to Navigation 3's `entryProvider { }`. Both name it after the key type, and both build the provider with `getAll`. The two providers are near line for line the same.

Koin 4.2.2:

```kotlin
internal fun <T : Any> Scope.getEntryProvider(): EntryProvider<T> {
    val entries = getAll<EntryProviderInstaller>()
    val entryProvider: EntryProvider<T> = entryProvider {
        entries.forEach { builder -> (this as EntryProviderScope<Any>).builder() }
    }
    return entryProvider
}
```

These helpers:

```kotlin
fun Koin.navigationEntryProvider(): (NavKey) -> NavEntry<NavKey> =
    entryProvider {
        getAll<EntryInstaller>().forEach { it() }
    }
```

## Where they differ

| | These helpers | Koin's koin-compose-navigation3 4.2.2 |
|---|---|---|
| Declare an entry | `navigation<K> { key -> Route(key) }` | `navigation<T> { key -> Route(key) }`, where the lambda also gets the Koin `Scope` as its receiver |
| Key type | `K : NavKey` | `T : Any` |
| Layout metadata | Per key, from marker interfaces (`DetailPaneKey` and the others) | One fixed `metadata` map per declaration |
| Detail placeholder | `detailPlaceholder = { … }` | None; build it into the metadata map yourself |
| Saved-state keys | `navKeys(name, registration)` and `navigationSavedStateConfiguration()` | None; build the `SavedStateConfiguration` yourself |
| Entry identity (content key) | The key itself | Navigation 3's default, `key.toString()` |
| Build the provider | `koin.navigationEntryProvider()`, a plain function you `remember` | `koinEntryProvider<T>()`, a `@Composable` that reads the current Koin scope |
| Scoped entries | No | Yes: `ScopeDSL.navigation<T>` declares an entry inside a Koin scope |

## Switching later

Once you use marker layouts or the detail placeholder, switching is more than an import change:

1. Replace `navigation<K>(detailPlaceholder = …) { … }` with Koin's `navigation<K>(metadata = …) { … }`. Pass each key's layout explicitly, or through a small helper that calls `sceneMetadataOf`.
2. Keep `NavKeyRegistration`, `navKeys` and `navigationSavedStateConfiguration`. Koin has nothing that replaces them.
3. Replace `koin.navigationEntryProvider()` with `koinEntryProvider<NavKey>()`.
4. Delete your own `Module.navigation` and `navigationEntryProvider`, and update their tests.
5. Check that Koin's module is built on a Navigation 3 version at least as new as yours.
