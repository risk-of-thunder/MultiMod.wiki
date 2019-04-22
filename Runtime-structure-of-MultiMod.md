This page outlines the current layout of MultiMod's runtime structure in order to aid in understanding the code.

# Code outline

This part outlines general parts of ModTool's API via code examples. The exact implementation details are not yet discussed.

## Bootstrapping

In essence, ModTool can be bootstrapped to load mods from any directory with relatively low amount of code:

```csharp
// Bootstraps all of the required components and automatically tries to load mods from
// `<Game root>/Mods` folder
var instance = ModManager.instance;

// Adds given path to mod search path and automatically try to load mods from there
instance.AddSearchDirectory("...");

// Causes the mod to be loaded when found
instance.ModFound = mod => mod.Load();

// Optional: set time interval between which search directories should be checked for added/modified/removed mods
// By default set to 0 (no automatic refresh)
instance.refreshInterval = 10;

// Optional: if refreshInterval is not set (or in addition to that), you can force automatic folder refresh
instance.RefreshSearchDirectories();
```

Notice that **you have to load mods yourself by calling `Mod.Load()`**! This is important, as ModTool itself does not load or unload the mods unless you explicitly ask it to do it. 

In addition, you can listen to other events related to mods:

```csharp
var instance = ModManager.instance;

instance.ModLoaded += mod => Debug.Log($"Mod {mod.name} loaded");
instance.ModUnloaded += mod => Debug.Log($"Mod {mod.name} unloaded"); 
```

`ModManager` is a `MonoBehaviour`, in which case you can prematurely destroy it (and thus shut down ModTool altogether) via `Destroy(ModManager.instance)`.

## `MonoBehaviours` inside a mod

Since ModTool allows to bundle scripts and objects, it also allows to include your own assemblies with custom `MonoBehaviour`s. Such objects and `MonoBehaviour`s can be created the same way as in any Unity game. However, new objects and components that were instantiated programmatically via such custom `MonoBehaviour`s will not be unloaded by default, since ModTool has no way of automatically detecting which objects were created by the scripts within a mod.

To remedy that, ModTool provides `ContentHandler` class that keeps track of objects you create. When a mod is unloaded, objects created via `ContentHandler` will be automatically destroyed too. In order to access `ContentHandler` via mod's scripts, you must make behaviours inherit from `ModBehaviour` instead:

```csharp
public class MyModScript : ModBehaviour 
{
    void Awake() 
    {
        // ModBehaviour is a special MonoBehavour that provides ContentHandler for object creation and mod metadata
        Debug.Log($"I am bundled in mod {contentHandler.mod.name} with {contentHandler.prefabs.Count()} prefabs");
        var someComponent = contentHandler.AddComponent<SomeComponent>(gameObject);
        
        // In addition, ModBehaviour overwrites some default implementations from MonoBehaviour,
        // in which case you can use the same code as usually
        var sameComponent = AddComponent<SomeComponent>();
    }
}
```

`ContentHandler` provides various mod metadata alongside a reference to the `Mod` object itself.

# Structure of ModTool runtime

The main components of ModTool runtime are as follows:

* `ModManager` -- the main container of all mods and related events
* `Dispatcher` -- helper code to run coroutines or methods on the main game thread
* Types to represent all loadable/unloadable resources (that inherit from `Resource`):
    * `Mod` -- base mod that is a container of asset bundles, scenes and assemblies
    * `AssetBundleResource` -- an asset bundle
    * `ModScene` -- a scene that the mod provides
* Helper classes:
    * `ModSearchDirectory` -- handles checking for changed mods and conflicts. Dispatches mod creation/deletion events.
    * `SceneExtensions` -- extensions to `Scene` class
    * `UnitySingleton` -- A `MonoBehaviour` that has a static reference to itself

# Mod loading processes

This part outlines the mod loading processes of ModTool

## Watching for mods

ModTool does not simply load mods from the given folder. Instead, ModTool watches the folders with `ModSearchDirectory` that in turn dispatches all main mod load/unload/reload events to `ModManager`.

### Registering mod search directory

Firstly, a mod search directory is registered with `ModManager.AddSearchDirectory()`.  
If the path has already been registered, the method returns immediately ([`ModManager.AddSearchDirectory()`](https://github.com/denikson/MultiMod/blob/master/MultiMod/MultiMod/ModManager.cs#L179))
The method creates a new instance of `ModSearchDirectory` that will:

1. Initialize values and do sanity checks on the provided path
2. **Create a new watcher thread for the folder** that is controlled by `refreshEvent` mutex  
(from [`ModSearchDirectory.ctor:`](https://github.com/denikson/MultiMod/blob/master/MultiMod/MultiMod/ModSearchDirectory.cs#L24))

Next, `ModManager` start listening to mod load events (`ModFound`, `ModRemoved`, `ModChanged`) and adds the search directory to its search directory collection.

Finally, `ModSearchDirectory.Refresh()` is called that triggers `refreshEvent` which will cause the watcher thread to refresh mod listing for the directory it watches.

### Refreshing mod listing

When `refreshEvent` is triggered (via `ModSearchDirectory.Refresh()`), the watcher thread refreshes its mod listing in [`ModSearchDirectory.DoRefresh()`](https://github.com/denikson/MultiMod/blob/master/MultiMod/MultiMod/ModSearchDirectory.cs#L100).

The refreshing happens as follows:

1. All mod info files (`.info`) are located in the path recursively
2. Found info files are checked against the info files of already loaded mods (if any):
    1. If the previously present info file is missing, the mod remove event is fired.
    2. The last write timestamp of the folder containing the info file is checked with the previously known time stamp. If they don't match, the mod reload event is dispatched. The same check is done recursively for the subfolders and all the files contained within.
3. If there are info files that are not present in the previous run, the mod add event is dispatched for each mod.
4. Finally, if any of the mods were added/removed/changed, mod change event is dispatched.

Note that `ModSearchDirectory` tracks all files by keeping a dictionary of known files/folders and their last write timestamps (`ModSearchDirectory._modPaths`). The dictionary is updated accordingly during refresh.

## Adding new mods

When mod directory watches sees a new mod info (`.info`) file, it fires a mod loading event. The event is caught by `ModManager` (via `OnModFound`) which in turn starts loading the new mod via `ModManager.AddMod(string)` on a separate thread (using a thread pool). [`ModManager.AddMod(string)`](https://github.com/denikson/MultiMod/blob/master/MultiMod/MultiMod/ModManager.cs#L260) does three main things:

1. Checks if the mod is already loaded
2. Creates a new `Mod` instance
3. Calls `ModManager.AddMod(Mod)` back on the main thread via the `Dispatcher`

### Initializing `Mod` instance

The [`Mod.ctor()`](https://github.com/denikson/MultiMod/blob/master/MultiMod/MultiMod/Mod.cs#L40) receives the path to the mod and starts to loading the mod assets. The process goes as follows:

1. Mod info file is parsed into `ModInfo` class via `ModInfo.Load()` (basically a glorified `JsonUtility.FromJson`)
2. Assemblies and asset/scene resources are initialized but not yet loaded
3. `Mod.Initialize()` is called to initialize event handlers and the content handler
4. `Mod.VerifyAssemblies()` is called to check assemblies for illegal content (disabled in MultiMod)
5. `Mod.CheckResources()` is called to verify that resources defined in the mod info file are present

If at any point there are errors, the mod is marked as invalid via `Mod.isValid` property.

### Adding the mod to the mod manager

Finally, the mod is added into mod manager in [`ModManager.AddMod(Mod)`](https://github.com/denikson/MultiMod/blob/master/MultiMod/MultiMod/ModManager.cs#L278). The following occurs:

1. Mod-related events are registered to the mod (to be forwarded into `ModManager`'s events)
2. Mod is checked for conflicts with already loaded mods (in `other.UpdateConflicts`). The mod is added into `_conflictingMods` list if
    1. a mod has an assembly the name of which is the same as assembly name of some other mod
    2. a mod has a scene the name of which is the same as a scene name in some other mod
3. Other mods are checked for conflicts with the mod currently being loaded
4. The mod is added to the list of all registered mods (`_mods`)
5. `ModManager.ModFound` event is fired with `Mod` object as a parameter, at which point it's the job of ModTool's user to actually handle conflicts and load the contents of the mod via `Mod.Load`

## Loading assets of a mod

As mentioned, ModTool will not actually load the assets automatically and instead will do so only after the user calls `Mod.Load` or `Mod.LoadAsync`. Both will load the asset via coroutine provided by `Resource` superclass and run by `Dispatcher`. 

All resources (except assemblies) are loaded using coroutines backed by a state machine. This is a simple, yet interesting structure one must examine in more detail.

### Load states

Each `Resource` has a load state that is internally represented by a [`Resource.LoadState`](https://github.com/denikson/MultiMod/blob/master/MultiMod/MultiMod/Resource.cs#L191) class and exposed to other classes as a `ResourceLoadState` enum.

Each load state provides its own `Load` and `LoadAsync` methods that modify the load state of a resource and return a coroutine that must be executed for the given state. Due to how Unity coroutines work, when a coroutine yields an `IEnumerable`, Unity will execute it synchronously (think of `await` in `Task`s). 

This allows to easily represent a state machine and provide ModTool users with live information on load state.

A resource can have the following load states:

* `UnloadedState`: The resource is unloaded. Calling `Load`/`LoadAsync` will change state to `LoadingState` and call `Resource.LoadResources`(`Async`).
* `LoadingState`: The resource is being loaded. Calling `Load`/`LoadAsync` will change state to `LoadedState`
* `LoadedState`: The resource is loaded. Calling `Unload` will either change state to `UnloadingState` or `UnloadedState` depending on whether the resource is already unloaded
* `CancellingState`: The resource load is being cancelled. `Load`/`LoadAsync` will change state back to `LoadingState` and call `Resource.OnLoadResumed`, while calling `End` will change state to `UnloadedState` and unload resources
* `UnloadingState`: The resource is being unloaded. `Load`/`LoadAsync` will switch state back to `LoadedState`, while `End` will unload the resource and change state to `UnloadedState`

### Loading different resources

Since all main resources (mods, asset bundles and scenes) inherit from `Resource`, they have their own implementations of `LoadResources`(`Async`). Here's the outline how each resource is handled:

**`Mod`**

1. Loads assembles via `Assembly.Load(byte[])` (**Note: assemblies cannot be unloaded from an app domain in mono**)
2. Loads assets by calling `AssemblyResource:Load`
3. Loads scenes by calling `ModScene.Load`

**`AsetBundleResource`**

Simply calls `AssetBundle.LoadFromFile`

**`ModScene`**

Loads the scene asynchronously (using `SceneManager.LoadSceneAsync`).

### Difference between sync and async versions

The main difference is the progress updating. Calling the async version will provide live progress information via the coroutine. Can be accessed via `Resource.loadProgress` (or even better, by calling `Resource.LoadResourcesAsync` yourself).