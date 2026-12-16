# Fortnite 15.30 Engine Port — Migration & Validation Report

Target: Fortnite Chapter 2 Season 5, **15.30-CL-15341163**, UE4.26.
Executable: `FortniteClient-Win64-Shipping.exe`, PE `TimeDateStamp = 0x601DE460`
(linker timestamp — distinct from the Fortnite changelist 15341163).

Source ported from `ogfn-custom-settings` (12.41) via the Tellurium skeleton.

## 1. Repository analysis

Version-specific code found and ported:

| File | 12.41-specific content | 15.30 handling |
|---|---|---|
| `Engine1241.*` | hardcoded RVAs (GObjects/GWorld/FNamePool/AppendString), member offsets, ProcessEvent index 0x42 | replaced by `Engine1530.*` — runtime signature/scan resolution, no hardcoded addresses |
| `Fov.cpp` | 9 member offsets + GetFOVAngle vtable index + 2 class names | all resolved via UProperty reflection / UFunction thunk→vtable at runtime |
| `SettingsTab.cpp` | ~25 function RVAs, ~25 member offsets, 3 vtable indices, struct layouts | functions via UFunction→thunk→impl, offsets via reflection, vtable slots via thunk analysis; unresolved items disable gracefully |
| `Hooks.cpp` / curl redirect | pattern-based, version-agnostic | unchanged |
| `CustomSettings.*`, `TabIcon.h`, UI code | none | unchanged |

## 2. Engine1530 bootstrap (runtime-validated)

`Bootstrap()` resolves, in order, with validation at each step:

- **PE identity**: `IsSupported()` checks `TimeDateStamp == 0x601DE460`.
- **Section map**: `.text`/`.rdata`/`.data` RVA ranges for pointer classification.
- **GObjects**: chunk-array access pattern scan (stride-0x18 `FUObjectItem`, 0x10000 chunk shift).
- **GWorld**: `48 89 05` store pattern + pointer validation.
- **FNamePool**: block-table scan; `NameToString`/`MakeName` verified end-to-end.
- **Reflection layout**: `UStruct::ChildProperties`, `FField::Next/Name`,
  `FProperty::Offset_Internal` auto-detected using `PlayerCameraManager` as
  the known-property probe.
- **Validation**: `FindClass(L"Object")` must succeed or bootstrap fails and
  every feature stays disabled (no crashes, clear log).

## 3. Runtime resolution added

- `PropertyOffset(Class, Prop)` — walks the UStruct super chain via FField
  `ChildProperties`; `PropertyOffsetAny` tries candidate names.
- `VTableSlotForFunction(Class, Func)` — UFunction `Func` thunk → call/jmp
  targets → vtable slot match.
- `DetectProcessEventIndex()` — modal vtable slot across all live class
  vtables (ProcessEvent is inherited untouched).
- `MemberFuncFor` / `MemberFuncForAny` — resolves the C++ implementation
  behind a UFunction (thunk target, or vtable entry for virtuals).
- `TransientPackage()`, `MakeText` (via `Conv_StringToText`),
  `AssignText` (refcount-aware FText copy), `DumpProperties` (diagnostics).

## 4. Fov.cpp — fully ported

All 12.41 constants removed. Resolved at runtime: `PlayerController`,
`PlayerCameraManager`, `PCOwner`, `InputYaw/PitchScale`, `AcknowledgedPawn`,
`CurrentWeapon` (tries FortPlayerPawn/Athena/Pawn/Character), `GetFOVAngle`
vtable slot. Unresolved offsets degrade gracefully (sensitivity/FOV simply
don't apply; logged).

## 5. SettingsTab.cpp — ported with documented gaps

Resolved at runtime: all member offsets (candidate property names), all
function pointers that exist as UFunctions, `OnInitialize`/shim/ProcessEvent
vtable slots, transient package, FText creation/assignment.

**Known unresolved (needs one in-game run to finish):**

1. `StaticConstructObject_Internal` — not a UFunction; needed to create
   setting objects. `NewSetting()` currently returns nullptr, so the
   collection build is inert until this is found (offline sig or xref).
2. Setting data-source objects (`MakeDataSource`) — internal UI classes,
   no verified 15.30 equivalent; `Bind()` no-ops.
3. Some settings member functions may not be UFunctions in 15.30 —
   `ResolveFunctions()` logs exactly which resolved.
4. Internal widget struct layouts (`TabInfo*`, `LabelInfo`, `BrushSize`,
   registered-tab map element size, brush member offsets, pink-background
   brush byte offsets) are **unverified 12.41 carry-overs** — marked in code;
   the tab-add path uses them and needs in-game validation.

`EnsureVersionLayer()` calls `DumpProperties()` for all key classes — after
one game launch, `%LOCALAPPDATA%\Shatter\client.log` contains every property
name+offset needed to finish mapping the remaining offsets.

## 6. Build

- `Tellurium.sln` — Release|x64 and Debug|x64 both compile clean
  (2 harmless unused-variable warnings in Engine1530.cpp).
- Output: `x64\Release\Tellurium.dll`, `x64\Debug\Tellurium.dll`.
- vcxproj updated: Engine1530/Fov/SettingsTab/CustomSettings/TabIcon added.
- `Hooks::Init` now calls `Fov::Start()` then `SettingsTab::Start()` before
  the blocking curl-hook loop.

## 7. Testing status — honest

- Compilation: verified (both configs).
- Executable identification: timestamp check implemented; not yet run in-game.
- Bootstrap/reflection/vtable resolution: implemented with runtime
  validation and logging; **not yet exercised in the live 15.30 process**.
- Settings tab: scaffolded end-to-end but cannot function until
  `StaticConstructObject_Internal` and the data-source path are resolved —
  do not report it as working.
- FOV/sensitivity: code path complete; requires in-game test.

## 8. Next steps

1. Inject `Tellurium.dll` into 15.30, open `%LOCALAPPDATA%\Shatter\client.log`.
2. Send the log — it reports every resolved/unresolved function, offset,
   and vtable slot, plus full property dumps for the settings classes.
3. Remaining work: locate `StaticConstructObject_Internal` (offline capstone
   xref from `UClass::CreateDefaultObject`, or runtime via CDO-creation
   thunk), identify the 15.30 setting data-source classes, and validate the
   carried-over struct layouts against the dumps.
