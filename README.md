# Unreal Engine 5.8 agent traps: six of 47

I spent August to November 2026 building two games in Unreal Engine 5.8 by driving a coding agent, with the editor running headless on one Windows 11 PC. The 47 things that went wrong became a guide, and these are six of them. When the cause is in the engine I quote the lines that decide it, by file and line, from the 5.8.3 launcher source (changelist 58210709). Where I only read something in the source and never ran it, I say so. The full guide is [Forty-seven traps, most of them silent: Unreal Engine 5.8 driven by a coding agent on Windows](https://tegridyreporanch.gumroad.com/l/ue5-ai-agent-traps).

## 16. The cook fails with exit 25 after cooking every asset

My driving game had never been packaged, and when I finally asked for a build it turned out it couldn't be. `BuildCookRun` ended in `Error_UnknownCookFailure`, exit 25, after every asset had cooked. The line that mattered:

```text
LogGameFeatures: Error: Asset manager settings do not include a rule for assets of type
GameFeatureData, which is required for game feature plugins to function
```

It comes from `GameFeaturesSubsystem.cpp:785`, and that one Error line was enough to fail the cook. The project's `Config` had no `[/Script/Engine.AssetManagerSettings]` section at all. Adding the default rule to `DefaultGame.ini` turned the cook green and changed nothing about what ships. The second line is long and has to stay one line:

```ini
[/Script/Engine.AssetManagerSettings]
+PrimaryAssetTypesToScan=(PrimaryAssetType="GameFeatureData",AssetBaseClass="/Script/GameFeatures.GameFeatureData",bHasBlueprintClasses=False,bIsEditorOnly=True,Directories=((Path="/Game")),SpecificAssets=,Rules=(Priority=-1,ChunkId=-1,bApplyRecursively=True,CookRule=AlwaysCook))
```

## 21. Lights set from Python are blue when they should be warm

Every "warm" light in three sets of captures rendered cold blue, and I kept reading the frames as night whatever the sun elevation was. The rig scripts built the sun colour as `unreal.Color(255, 209, 153)`.

```cpp
// CoreUObject/Public/UObject/NoExportTypes.h:1483
struct FColor
{
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category=Color, SaveGame,
        meta=(ClampMin="0", ClampMax="255"))
    uint8 B;
```

G, R and A follow in that order. The struct has no custom make function in 5.8, so the Python wrapper's generic initialiser assigns positional arguments in property order (`PyWrapperStruct.cpp:371`, with the parameter list built from the properties at 1533). The call stored b=255, g=209, r=153. `FLinearColor` is declared R, G, B, A and takes 0 to 1, and the scripts switched to it:

```python
light.set_light_color(unreal.LinearColor(1.0, 0.82, 0.60, 1.0))
```

That cured the blue and still isn't the colour the rig asked for. `SetLightColor` has a second parameter, `bSRGB`, which defaults to true (`LightComponent.h:296`), and the function stores `NewLightColor.ToFColor(bSRGB)` (`LightComponent.cpp:1132`). So 0.82 and 0.60 are taken as linear and encoded to sRGB, which comes out at about (255, 234, 203). Warm, but a good deal paler than 255, 209, 153. To store those bytes, turn the conversion off. `ToFColor(false)` is a rounded quantise (`Color.h:867`), so the values are just the bytes over 255. Keeping the default and passing the linear equivalents, 1.0, 0.638 and 0.319, lands on the same bytes. I got both of those from the source and some arithmetic and haven't run either:

```python
light.set_light_color(unreal.LinearColor(1.0, 0.82, 0.60, 1.0), False)
```

Keyword arguments on `unreal.Color` should be safe as well, since the parameters are named after the properties, but I haven't tried that either.

## 22. dict.pop and "in" silently miss on a map read from a property

A cleanup step that removed one entry from a map property removed nothing for three runs, with no error, and a character kept playing a broken clip in every capture. The code was `d = dict(asset.get_editor_property("clips"))` followed by `d.pop("some_key", None)`, on a `TMap<FName, ...>`.

```cpp
// PythonScriptPlugin/Private/PyWrapperName.cpp:113 (RichCmp) and :124 (Hash)
if (!PyConversion::Nativize(InOther, Other, PyConversion::ESetErrorState::No))
...
const PyUtil::FPyHashType PyHash = (PyUtil::FPyHashType)GetTypeHash(InSelf->Value);
```

Comparison converts the other side, so `unreal.Name("x") == "x"` is true. But the hash is the FName's own rather than Python's hash of the string, and two objects that compare equal and hash differently never meet in a dict. So `pop` and `in` both miss, and neither complains. I normalise the keys on the way in:

```python
d = {str(k): v for k, v in (asset.get_editor_property("clips") or {}).items()}
```

Writing the str-keyed dict back with `set_editor_property` works.

## 23. LODs built from mesh descriptions ignore the triangles you authored

Trees I'd had authored at 792, 442, 196 and 152 triangles shipped at 792, 396, 198 and 99, exactly a half, a quarter and an eighth of LOD 0. A prop authored at 39999, 12000, 3499 and 899 came out at 39999, 20000, 9999 and 4999, each within one triangle of 0.5, 0.25 and 0.125 of LOD 0. Grass blades meant to be 49, 15 and 4 shipped as 49, 49 and 49, which isn't halving at all. I don't know why those didn't reduce, but the fix below sorted them out with the rest. All of them were built in C++ from mesh descriptions.

```cpp
// Engine/Private/StaticMesh.cpp:5995
ThisSourceModel.ReductionSettings.BaseLODModel = PreviousCustomLODIndex;
if (!IsMeshDescriptionValid(Index) && !IsReductionActive(Index))
{
    //Set the Reduction percent
    ThisSourceModel.ReductionSettings.PercentTriangles =
        FMath::Pow(0.5f, (float)(Index-PreviousCustomLODIndex));
}
```

`BuildFromMeshDescriptions` calls `SetNumSourceModels` before it commits your descriptions (line 8957). Every new LOD is created empty, gets a reduction of half per level based on LOD 0, and the non-fast build then honours the reduction over the geometry it was handed. The fix is to size the array first and switch the reduction off per source model:

```cpp
Mesh->SetNumSourceModels(NumLods);
for (int32 L = 0; L < NumLods; L++)
{
    FStaticMeshSourceModel& S = Mesh->GetSourceModel(L);
    S.ReductionSettings.PercentTriangles = 1.f;
    S.ReductionSettings.PercentVertices = 1.f;
    S.ReductionSettings.BaseLODModel = L;
}
Mesh->LODForCollision = FMath::Clamp(CollisionLod, 0, NumLods - 1);   // has to be set before the build
UStaticMesh::FBuildMeshDescriptionsParams Params;
Params.bFastBuild = false;
Params.bBuildSimpleCollision = false;
Params.bCommitMeshDescription = true;
Params.bMarkPackageDirty = true;
Mesh->BuildFromMeshDescriptions(Ptrs, Params);   // Ptrs: TArray<const FMeshDescription*>
```

The description counts look right while the render data is wrong, so the check that caught it reads `GetNumTriangles(L)` off the built mesh. Fixing the grass LODs alone was worth 0.6 to 0.8 ms of GPU per frame.

## 26. new_level, duplicate_asset and spawn_actor_from_object return False or None, and the script carries on

A level-generation script produced 30 actors on its first run, 60 on the second and 90 on the third, because `new_level()` on a path that exists logs an error, returns False without raising, and the script carried on into whatever map was open. That much is the same in the full editor:

```cpp
// Editor/LevelEditor/Private/LevelEditorSubsystem.cpp:445
if (FPackageName::DoesPackageExist(ObjectPath))
{
    UE_LOGF(LevelEditorSubsystem, Error, "NewLevel. Failed to validate the destination "
        "'%ls'. There's alreay an asset at the destination.", *ObjectPath);
    return false;
}
```

(It's one string in the source. I split it to fit and kept the typo.) The check is against the package on disk, and in the commandlet an in-editor `delete_asset` of the map left the `.umap` file there, so the next run refused as well. The generator deletes the `.umap` from disk before the editor process starts and raises if `new_level` returns False.

`EditorAssetLibrary.duplicate_asset(src, dst)` failed with "The AssetData ... could not be found in the Asset Registry." By path, it resolves the source with a registry query (`EditorAssetSubsystem.cpp:951`, landing on the lookup at line 85). The pythonscript commandlet isn't on the list of commandlets that search all assets at start (`AssetRegistry.cpp:11135`, with the list itself, `CommandletsUsingAR`, at `BaseEngine.ini:2979`), so what the registry knows when a script runs depends on what has been scanned by then. I hit it on an `/Engine` asset and assumed engine content was special, but nothing in the source says it is. Loading the object skips the registry:

```python
src = unreal.load_asset(SRC)
dup = unreal.AssetToolsHelpers.get_asset_tools().duplicate_asset(name, folder, src)
```

`spawn_actor_from_object(mesh, ...)` on the `EditorActorSubsystem` logged "No actor was spawned" and returned None. The call goes through the level viewport's placement path (`TryPlacingActorFromObject`, `EditorActorSubsystem.cpp:140`). I don't know which precondition fails without a viewport. Spawning by class and assigning the mesh worked, with `eas` the `EditorActorSubsystem`:

```python
a = eas.spawn_actor_from_class(unreal.StaticMeshActor, loc, rot)
c = a.static_mesh_component
if not c.set_static_mesh(sm):
    raise RuntimeError('set_static_mesh failed for ' + sm.get_path_name())
```

## 35. "The process cannot access the file because it is being used by another process" on a log

A long job appended progress lines to a log with `Add-Content`, and the agent watched the log with `tail -F` from Git Bash. Every append after that failed with an IOException. The job kept running, and the "done" line the next step was waiting for never got written. At the time I put it down to msys `tail` opening the file without write sharing, and I was wrong about that.

| Writer | Reader holding the file | Result |
| --- | --- | --- |
| Add-Content, PowerShell 5.1 | tail -F | IOException |
| Add-Content, PowerShell 7.6.10 | tail -F | OK |
| [IO.File]::AppendAllText, PowerShell 5.1 | tail -F | OK |
| Add-Content, PowerShell 5.1 | .NET FileStream opened Read, sharing ReadWrite | IOException |
| Add-Content, PowerShell 7.6.10 | same FileStream | OK |

I re-ran it against scratch files with Windows PowerShell 5.1.26100.9818, PowerShell 7.6.10 and Git for Windows 2.55.0.

A reader that explicitly shares read and write still breaks it, and a different append call from the same 5.1 process works fine under `tail`. So it's `Add-Content` in Windows PowerShell 5.1 that won't open a file something else has open for reading, and `tail` was only ever a bystander. Writers that have to stay on 5.1 can append like this:

```powershell
[IO.File]::AppendAllText($log, $line + [Environment]::NewLine)
```

The watcher's lifetime is the other half. When the agent's log monitor expired, its `tail.exe` and `grep.exe` children were orphaned and went on holding the file for hours, so a log that had stopped growing stayed stopped. Listing them shows whose they are, and the PID is what to stop:

```powershell
Get-CimInstance Win32_Process -Filter "Name='tail.exe'" | Select-Object ProcessId, CommandLine
```

## All 47

The six above are linked. The rest are in the guide.

### Runtime and rendering code

1. Chase camera stutters once the car is moving, and the frame times are clean
2. A sound cue fires about 100 times a second for twelve seconds, then stops by itself
3. Landscape grass after a flush in a packaged game, and swapping the grass type on a cooked map
4. Grass comes out ten times sparser than the density you set
5. Frame spikes while driving over grass that a p99 doesn't show
6. HighResShot called from C++ writes no file and logs nothing
7. Canvas text draws nothing, or draws blurry
8. Additive canvas drawing: alpha is ignored, text asserts, lines don't blend

### Measuring

9. The frame rates and screenshots in my docs were of a game nobody was playing
10. Feature cuts that measure as noise, and a shadow pass that re-renders under a still sun

### Animation

11. Retargeted glTF clips play about 90 degrees sideways in game and look fine in the asset
12. A character's mesh runs away from its capsule and snaps back every loop
13. Assertion failed: NodeData [AnimNodeBase.h:825] from an engine anim node in a native graph
14. A clip from another skeleton plays as the reference pose
15. Importing animations only, with no dialog, onto an existing skeleton

### Cooking, packaging and testing packaged builds

16. [The cook fails with exit 25 after cooking every asset](#16-the-cook-fails-with-exit-25-after-cooking-every-asset)
17. Something drawn in the editor is missing from every packaged build
18. Game processes pile up after automated runs
19. A firewall dialog covers the window of every new build
20. Automated key presses go to the wrong window, and screenshots show whatever is on top

### Editor Python and the pythonscript commandlet

21. [Lights set from Python are blue when they should be warm](#21-lights-set-from-python-are-blue-when-they-should-be-warm)
22. [dict.pop and "in" silently miss on a map read from a property](#22-dictpop-and-in-silently-miss-on-a-map-read-from-a-property)
23. [LODs built from mesh descriptions ignore the triangles you authored](#23-lods-built-from-mesh-descriptions-ignore-the-triangles-you-authored)
24. get_editor_subsystem returns None in the commandlet
25. A mesh built from mesh descriptions has no collision
26. [new_level, duplicate_asset and spawn_actor_from_object return False or None, and the script carries on](#26-new_level-duplicate_asset-and-spawn_actor_from_object-return-false-or-none-and-the-script-carries-on)
27. Python source sent to the editor is treated as a file path

### The headless editor and MCP

28. A PowerShell caller hangs for as long as the editor lives
29. Two editors fight over the MCP ports, or one agent kills the editor another is using
30. The MCP server shows as connected and the agent has no tools
31. Every request to the editor by name takes two seconds, and the tools fetch times out
32. A game window appears although you asked for offscreen
33. An editor nobody is looking at keeps the GPU and CPU busy
34. A test reports no output the second time it runs

### PowerShell and Git for Windows

35. ["The process cannot access the file because it is being used by another process" on a log](#35-the-process-cannot-access-the-file-because-it-is-being-used-by-another-process-on-a-log)
36. A /Game/... argument is ignored when the game is launched from Git Bash
37. A line-ending check says clean on a CRLF file

### Claude Code's Bash and Edit tools

38. A command-line filter matches the agent's own shells, and the kill line on record can't kill anything
39. Control characters appear in paths written by a generated script
40. A six-line edit shows as 356 changed lines

### Seven small ones

41. Only the first value of a comma-separated command-line argument is read
42. Only the first console command in -ExecCmds runs
43. Material facing test never passes on a scaled mesh
44. Material graph built by script has missing links
45. MipGenSettings fails to compile for the game target
46. Shared PowerShell script broke for every caller after a small edit
47. D8021 invalid numeric argument, or C2487 in an exported class

The other 41, with the scripts and code files that go with them, are in the full guide ($19): https://tegridyreporanch.gumroad.com/l/ue5-ai-agent-traps

## License

The text is CC BY 4.0 and the code snippets are MIT. The lines quoted from Unreal Engine source are Epic's and aren't covered by either. Details in [LICENSE](LICENSE).
