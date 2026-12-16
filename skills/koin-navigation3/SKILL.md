---
name: koin-navigation3
description: Wire Jetpack Navigation 3 into Koin so each feature declares its own screens and saved-state keys in its Koin module, and the app collects them with getAll. Use when setting up Navigation 3 with Koin, adding a screen or NavKey to such a setup, debugging a missing entry or a saved-state crash, or deciding between these helpers and Koin's own koin-compose-navigation3.
---

# Koin + Navigation 3

Small helpers that let every feature plug its screens into Navigation 3 from its own Koin module. There's no central file listing every screen.

- To set them up in a project, read `references/build-from-scratch.md`.
- To compare them with Koin's own `koin-compose-navigation3`, read `references/koin-library.md`. It explains why you might not use Koin's module yet, with versions and dates.

The sections below build up from one screen.

## 1. A screen: Content, ViewModel, Route

- **Content** draws the screen from a state object and callbacks. It has no ViewModel, no Koin and no navigator, so previews can render it.
- **ViewModel** holds the state, takes events, and sends effects for anything it can't do itself. To change screens it sends an effect such as `Navigate(EditProfileKey)`; it never holds a navigator.
- **Route** connects the two. It gets the ViewModel with `koinViewModel()`, collects state into the Content, and handles effects. Navigation happens here, through a navigator from a `CompositionLocal`.

## 2. A key

A key is a small serializable value meaning "show this screen, with these arguments". Navigating means putting a key on a back stack.

```kotlin
@Serializable data object ProfileKey : NavKey
@Serializable data object EditProfileKey : NavKey
@Serializable data class ItemDetailKey(val itemId: String) : NavKey, DetailPaneKey

val profileKeyRegistration =
    NavKeyRegistration {
        subclass(ProfileKey::class, ProfileKey.serializer())
        subclass(EditProfileKey::class, EditProfileKey.serializer())
    }
```

Every key must:

- **Implement `NavKey`.** Back stacks only hold `NavKey`s.
- **Be `@Serializable`.** Stacks are saved and restored after process death.
- **Be listed in its feature's `NavKeyRegistration`.** A missing `subclass` line compiles, then crashes when the app saves state with that key on a stack.
- **Hold plain values only.** Use an ID as a `String`, not a domain object.

In a modular app, put the keys in the feature's `api` module and the screens in its `impl` module. Any feature can then push another feature's key without depending on its UI.

A key can also implement one layout marker:

| Marker | Layout |
|---|---|
| `ListPaneKey` | left pane of a list-detail layout |
| `DetailPaneKey` | right pane |
| `MainPaneKey` + `SupportingPaneKey` | main content with a narrow side pane |
| `SheetKey` | bottom sheet |

With no marker, the key shows full screen.

## 3. Navigation 3

- `NavDisplay` asks the entry provider for a `NavEntry` for each visible key: the Route to run, plus layout metadata.
- Each entry gets its own saved state and its own `ViewModelStore` through the entry decorators. So `koinViewModel()` inside a Route gives a ViewModel that lives exactly as long as that key is on the stack.

## 4. Koin

Each feature declares its part of navigation in its own module:

```kotlin
val profileModule =
    module {
        navigation<ProfileKey> { ProfileRoute() }
        navigation<EditProfileKey> { EditProfileRoute() }
        navigation<ItemDetailKey> { key -> ItemDetailRoute(key.itemId) }
        viewModelOf(::ProfileViewModel)
        navKeys("profile", profileKeyRegistration)
    }
```

The app collects them all:

```kotlin
val entryProvider = remember(koin) { koin.navigationEntryProvider() }
val configuration = remember(koin) { koin.navigationSavedStateConfiguration() }
val backStack = rememberNavBackStack(configuration, HomeKey)
```

- **`navigation<K> { Route() }`** stores an installer named after K's full class name.
- **`navKeys(name, registration)`** stores the registration under `"navKeys:$name"`. Use a unique name per feature.
- **`navigationEntryProvider()`** runs every installer inside one `entryProvider { }`.
- **`navigationSavedStateConfiguration()`** merges every registration into one `polymorphic(NavKey::class)` block.
- A registration's `subclass` calls only run when `navigationSavedStateConfiguration()` is first called. Defining it and storing it in Koin do nothing on their own.

## Recipes

**Add a screen:**

1. Write the Content, ViewModel and Route.
2. Add the key, and its `subclass(...)` line in the feature's registration.
3. In the feature's module, add `navigation<Key> { Route() }` and `viewModelOf(::ViewModel)`.
4. Push the key from a Route when the ViewModel sends a navigation effect.

**Add a feature:**

1. Create its keys and `NavKeyRegistration`.
2. Create its Koin module with `navigation<…>` lines and `navKeys("feature", …)`.
3. Include that module where Koin starts.

## The same approach inside one screen

`getAll` works for more than screens. To let features add tabs to a shared screen:

1. Define an interface in that screen's `api` module, for example `interface HubTab { val order: Int; @Composable fun Content() }`.
2. Each feature binds an implementation: `singleOf(::JobsTab) { bind<HubTab>() }`.
3. The screen reads them with `getAll<HubTab>().sortedBy { it.order }`.
4. If two entries need the same state, such as the list pane and the empty right pane both needing the selected tab, hold it in a Koin `single`. Separate entries can't share a ViewModel.

## Mistakes and what they do

| Mistake | Result |
|---|---|
| A key with no `subclass` line | Compiles. Crashes when the app saves state with that key on a stack. |
| A bare `single<EntryInstaller>` | It has no name, so another one replaces it, and a key loses its screen. Always use `navigation<K>`. |
| `navigation<SameKey>` in two modules | Both get the same name, so with Koin's default override setting the module loaded last wins. Navigation 3's own duplicate check never sees both. |
| The same `navKeys` name in two modules | The last one wins, and the other module's keys can't be saved. |
| `EntryInstaller` as a bare function type, next to another function-type binding | `getAll<EntryInstaller>()` may pick up the other binding and crash when it runs it. Wrap the installer in a class. |
| Leaving out the ViewModelStore entry decorator | Every Route shares the activity's ViewModels. |
