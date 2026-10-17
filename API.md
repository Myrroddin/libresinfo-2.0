# LibResInfo-2.0 API Documentation

LibResInfo-2.0 is a CLEU-free resurrection tracking library for World of Warcraft addons.

The library tracks:

- single-target resurrection casts
- mass resurrection casts
- resurrection targets becoming alive
- self-resurrection availability
- fastest resurrection resolution per target

---

## Table of Contents

- [Callback Registration](#callback-registration)
- [Public APIs](#public-apis)
  - [Unit-Specific APIs](#unit-specific-apis)
    - [GetAllCastersForUnit(unit)](#getallcastersforunitunit)
    - [GetCasterInfo(unit)](#getcasterinfounit)
    - [GetResurrectionCastInfo(unit)](#getresurrectioncastinfounit)
    - [GetTargetInfo(unit)](#gettargetinfounit)
    - [IsUnitBeingResurrected(unit)](#isunitbeingresurrectedunit)
    - [UnitCanSelfResurrect(unit)](#unitcanselfresurrectunit)
    - [UnitHasResWaiting(unit)](#unithasreswaitingunit)
  - [Mass Resurrection APIs](#mass-resurrection-apis)
    - [IsMassResBeingCast()](#ismassresbeingcast)
- [Callbacks](#callbacks)
  - [Single-Target Resurrection](#single-target-resurrection)
    - [ResCast_Finished](#rescast_finished)
    - [ResCast_Started](#rescast_started)
    - [ResCast_Stopped](#rescast_stopped)
    - [ResTargetGUID_HasResOffer](#restargetguid_hasresoffer)
    - [ResTargetGUID_IsAlive](#restargetguid_isalive)
    - [ResTargetGUID_Resolved](#restargetguid_resolved)
    - [ResTargetGUID_WaitingTimeExpired](#restargetguid_waitingtimeexpired)
  - [Mass Resurrection](#mass-resurrection-callbacks)
    - [MassResCast_Finished](#massrescast_finished)
    - [MassResCast_Started](#massrescast_started)
    - [MassResCast_Stopped](#massrescast_stopped)
  - [Fastest Resurrection](#fastest-resurrection)
    - [FastestRes_Changed](#fastestres_changed)
  - [Self-Resurrection](#self-resurrection)
    - [UnitSelfRes_Available](#unitselfres_available)
    - [UnitSelfRes_Consumed](#unitselfres_consumed)
- [Table Structures](#table-structures)
  - [ResCastInfo](#rescastinfo)
  - [ResTargetInfo](#restargetinfo)
  - [SelfResOptionInfo](#selfresoptioninfo)
- [Unknown Targets](#unknown-targets)
- [Mass Resurrection](#mass-resurrection)
- [Resurrection Waiting State](#resurrection-waiting-state)
- [Callback Tables](#callback-tables)
- [API Validation](#api-validation)

---

## Callback Registration

LibResInfo-2.0 embeds CallbackHandler-1.0 methods directly onto the addon object.
CallbackHandler passes the callback name as the first argument to callback handlers. The callback argument tables below begin after the callback name argument.

Example

```lua
local MyAddon = LibStub("AceAddon-3.0"):NewAddon("MyAddon", "LibResInfo-2.0")

-- Register embedded callbacks:
function MyAddon:OnEnable()
    self:RegisterCallback("ResCast_Started")
end

-- Unregister embedded callbacks:
function MyAddon:OnDisable()
    self:UnregisterCallback("ResCast_Started")
    self:UnregisterAllResInfoCallbacks()
end

-- Handle the ResCast_Started callback (the first explicit parameter is the callback name):
function MyAddon:ResCast_Started(callbackName, casterGUID, targetGUID, casterInfo, targetInfo)
    local target = targetGUID == "UNKNOWN" and UNKNOWN or targetGUID -- UNKNOWN is a Blizzard global string which is automatically translated to "Unknown"
    self:Print(casterGUID .. " is resurrecting " .. target)
end
```

---

## Public APIs

---

### Unit-Specific APIs

---

#### GetAllCastersForUnit(unit)

Returns all active resurrection casters for a target.

Arguments

| Name | Type     | Description                                      |
|------|----------|--------------------------------------------------|
| unit | `string` | unitID, GUID, short unit name, or full unit name |

Returns

| Return  | Type             | Description                                      |
|---------|------------------|--------------------------------------------------|
| casters | `table` or `nil` | Active resurrection casters keyed by caster GUID |

Example

```lua
local casters = MyAddon:GetAllCastersForUnit("player")
```

Example table:

```lua
{
    ["Player-1-00000001"] = "SINGLE",
    ["Player-1-00000002"] = "MASS",
}
```

---

#### GetCasterInfo(unit)

Returns the full active `ResCastInfo` table for a caster.

Arguments

| Name | Type     | Description                                      |
|------|----------|--------------------------------------------------|
| unit | `string` | unitID, GUID, short unit name, or full unit name |

Returns

| Return     | Type                   | Description                           |
|------------|------------------------|---------------------------------------|
| casterInfo | `ResCastInfo` or `nil` | Full active cast table for the caster |

Example

```lua
local casterInfo = MyAddon:GetCasterInfo("raid1")
```

---

#### GetResurrectionCastInfo(unit)

Returns the compact cast status for a caster.

Arguments

| Name | Type     | Description                                      |
|------|----------|--------------------------------------------------|
| unit | `string` | unitID, GUID, short unit name, or full unit name |

Returns

| Return     | Type                | Description                                                 |
|------------|---------------------|-------------------------------------------------------------|
| endTime    | `number` or `false` | Absolute cast end time in seconds comparable to `GetTime()` |
| targetGUID | `string` or `nil`   | Target GUID for single-target casts, otherwise `nil`        |
| resType    | `string` or `nil`   | `"SINGLE"` \| `"MASS"` \| `nil`                             |

Example

```lua
local endTime, targetGUID, resType = MyAddon:GetResurrectionCastInfo("raid1")
```

---

#### GetTargetInfo(unit)

Returns the active resurrection target table for a target.

Arguments

| Name | Type     | Description                                      |
|------|----------|--------------------------------------------------|
| unit | `string` | unitID, GUID, short unit name, or full unit name |

Returns

| Return     | Type                     | Description                              |
|------------|--------------------------|------------------------------------------|
| targetInfo | `ResTargetInfo` or `nil` | Active target information for the target |

Example

```lua
local targetInfo = MyAddon:GetTargetInfo("player")
```

---

#### IsUnitBeingResurrected(unit)

Returns whether a unit is currently being resurrected and, if so, information about the fastest resurrection currently affecting that unit.

Arguments

| Name | Type     | Description                                      |
|------|----------|--------------------------------------------------|
| unit | `string` | unitID, GUID, short unit name, or full unit name |

Returns

| Return               | Type                            | Description                                     |
|----------------------|---------------------------------|-------------------------------------------------|
| isBeingResurrected   | `boolean`                       | Whether the unit is currently being resurrected |
| fastestCasterGUID    | `string` or `nil`               | Fastest caster GUID, or `nil`                   |
| fastestRemainingTime | `number` or `nil`               | Remaining cast time in seconds, or `nil`        |
| fastestResType       | `"SINGLE"` \| `"MASS"` \| `nil` | Fastest resurrection type, or `nil`             |

Example

```lua
local isBeingResurrected, fastestCasterGUID, fastestRemainingTime, fastestResType = MyAddon:IsUnitBeingResurrected("player")
```

---

#### UnitCanSelfResurrect(unit)

Returns whether a unit currently has one or more self-resurrection options available.

Arguments

| Name | Type     | Description                                      |
|------|----------|--------------------------------------------------|
| unit | `string` | unitID, GUID, short unit name, or full unit name |

Returns

| Return     | Type                                    | Description                                                                              |
|------------|-----------------------------------------|------------------------------------------------------------------------------------------|
| canSelfRes | `boolean`                               | Whether the unit has at least one self-resurrection option                               |
| optionInfo | `SelfResOptionInfo` \| `table` \| `nil` | A single `SelfResOptionInfo` table, multiple option tables keyed by option key, or `nil` |

Example

```lua
local canSelfRes, optionInfo = MyAddon:UnitCanSelfResurrect("player")
```

---

#### UnitHasResWaiting(unit)

Returns whether the library currently tracks an expected or confirmed resurrection offer for a unit.

Arguments

| Name | Type     | Description                                      |
|------|----------|--------------------------------------------------|
| unit | `string` | unitID, GUID, short unit name, or full unit name |

Returns

| Return        | Type               | Description                                                 |
|---------------|--------------------|-------------------------------------------------------------|
| hasResWaiting | `boolean`          | Whether the unit has an expected or confirmed waiting offer |
| remainingTime | `number` or `nil`  | Remaining waiting time in seconds, or `nil`                 |

Example

```lua
local hasResWaiting, remainingTime = MyAddon:UnitHasResWaiting("player")
```

---

### Mass Resurrection APIs

---

#### IsMassResBeingCast()

Returns whether any mass resurrection is currently being cast.

Returns

| Return               | Type              | Description                                           |
|----------------------|-------------------|-------------------------------------------------------|
| isBeingCast          | `boolean`         | Whether any mass resurrection is currently being cast |
| fastestMassResGUID   | `string` or `nil` | Fastest mass-resurrection caster GUID, or nil         |
| fastestRemainingTime | `number` or `nil` | Remaining cast time in seconds, or nil                |

Example

```lua
local isBeingCast, fastestMassResGUID, fastestRemainingTime = MyAddon:IsMassResBeingCast()
```

---

## Callbacks

---

### Single-Target Resurrection

---

#### ResCast_Finished

Fired when the library resolves a single-target resurrection cast as finished. This does not indicate that the target is alive.

Arguments

| # | Name       | Type            |
|---|------------|-----------------|
| 1 | casterGUID | `string`        |
| 2 | targetGUID | `string`        |
| 3 | casterInfo | `ResCastInfo`   |
| 4 | targetInfo | `ResTargetInfo` |

Notes

- `targetGUID` may be `"UNKNOWN"` if Blizzard never exposed the target before the cast finished.
- `"UNKNOWN"` targets are not tracked for alive confirmation.
- Reliable resurrection spells finish when Blizzard reports a successful spellcast outcome.
- Engineering resurrection devices finish only when the target's client confirms that an offer was received. On clients which cannot observe that confirmation, the activation ends through `ResCast_Stopped` after a short confirmation window.

---

#### ResCast_Started

Fired when a single-target resurrection cast begins.

Arguments

| # | Name       | Type            |
|---|------------|-----------------|
| 1 | casterGUID | `string`        |
| 2 | targetGUID | `string`        |
| 3 | casterInfo | `ResCastInfo`   |
| 4 | targetInfo | `ResTargetInfo` |

Notes

- `targetGUID` may temporarily be `"UNKNOWN"`.
- When `targetGUID` is `"UNKNOWN"`, `targetInfo` contains only that caster's unresolved entry, not all unresolved casts.

---

#### ResCast_Stopped

Fired when a single-target resurrection cast stops before completion.

This includes:

- interrupted
- failed
- cancelled
- an engineering resurrection activation which completed but did not produce a confirmed offer on that client

Arguments

| # | Name       | Type                     |
|---|------------|--------------------------|
| 1 | casterGUID | `string`                 |
| 2 | targetGUID | `string`                 |
| 3 | casterInfo | `ResCastInfo` or `nil`   |
| 4 | targetInfo | `ResTargetInfo` or `nil` |

Notes

- `targetGUID` may be `"UNKNOWN"` if Blizzard never exposed the target before the cast stopped.
- When `targetGUID` is `"UNKNOWN"`, `targetInfo` contains only that caster's unresolved entry.

---

#### ResTargetGUID_HasResOffer

Fired when the local player receives a resurrection offer.

Arguments

| # | Name       | Type              |
|---|------------|-------------------|
| 1 | targetGUID | `string`          |
| 2 | casterGUID | `string` or `nil` |
| 3 | spellID    | `number` or `nil` |

Notes

- `targetGUID` is the local player's valid GUID and is never `"UNKNOWN"`.
- `casterGUID` and `spellID` are provided when the request can be correlated with tracked or recently finished cast data. Either may be `nil` when Blizzard withholds enough information to prevent safe correlation.
- This callback is not inferred from `UNIT_SPELLCAST_SUCCEEDED` or `INCOMING_RESURRECT_CHANGED`; it represents a resurrection offer observed by the target's client.

---

#### ResTargetGUID_IsAlive

Fired when a completed resurrection target becomes alive.

Arguments

| # | Name       | Type     |
|---|------------|----------|
| 1 | targetGUID | `string` |

Notes

- `targetGUID` is always a valid GUID.
- This callback never fires for `"UNKNOWN"` targets.

---

#### ResTargetGUID_Resolved

Fired when a tracked target identity is resolved or corrected to a valid GUID.

Arguments

| # | Name       | Type            |
|---|------------|-----------------|
| 1 | casterGUID | `string`        |
| 2 | targetGUID | `string`        |
| 3 | casterInfo | `ResCastInfo`   |
| 4 | targetInfo | `ResTargetInfo` |

Notes

- `targetGUID` is always a valid GUID.

---

#### ResTargetGUID_WaitingTimeExpired

Fired when a resurrection offer expires without the target becoming alive.

Arguments

| # | Name       | Type     |
|---|------------|----------|
| 1 | targetGUID | `string` |

Notes

- `targetGUID` is always a valid GUID.
- This callback never fires for `"UNKNOWN"` targets.
- If the target becomes alive before the waiting timer expires, the waiting state is cleared silently and this callback is not fired.

---

### Mass Resurrection Callbacks

---

#### MassResCast_Finished

Fired when a mass resurrection cast successfully completes. This does not indicate that any target is alive.

Arguments

| # | Name       | Type          |
|---|------------|---------------|
| 1 | casterGUID | `string`      |
| 2 | casterInfo | `ResCastInfo` |

---

#### MassResCast_Started

Fired when a mass resurrection cast begins.

Arguments

| # | Name       | Type          |
|---|------------|---------------|
| 1 | casterGUID | `string`      |
| 2 | casterInfo | `ResCastInfo` |

---

#### MassResCast_Stopped

Fired when a mass resurrection cast stops before completion.

Arguments

| # | Name       | Type                   |
|---|------------|------------------------|
| 1 | casterGUID | `string`               |
| 2 | casterInfo | `ResCastInfo` or `nil` |

---

### Fastest Resurrection

---

#### FastestRes_Changed

Fired when the fastest resurrection changes for a target.

Arguments

| # | Name       | Type            |
|---|------------|-----------------|
| 1 | targetGUID | `string`        |
| 2 | targetInfo | `ResTargetInfo` |

Notes

- Fired only when the fastest result changes.
- Never fired for `"UNKNOWN"` targets.
- `targetGUID` is always a valid GUID.

---

### Self-Resurrection

---

#### UnitSelfRes_Available

Fired when a unit gains a self-resurrection option.

Arguments

| # | Name       | Type                |
|---|------------|---------------------|
| 1 | unitGUID   | `string`            |
| 2 | optionInfo | `SelfResOptionInfo` |

---

#### UnitSelfRes_Consumed

Fired when a self-resurrection option is consumed or removed.

Arguments

| # | Name               | Type                |
|---|--------------------|---------------------|
| 1 | unitGUID           | `string`            |
| 2 | consumedOptionInfo | `SelfResOptionInfo` |
| 3 | remainingInfo      | `table` or `nil`    |

Notes

- `remainingInfo` is `nil` if no self-resurrection options remain.

---

## Table Structures

---

### ResCastInfo

| Field      | Type               | Description                                             |
|------------|--------------------|---------------------------------------------------------|
| castBarID  | `integer` or `nil` | Blizzard cast-bar sequence ID, when available           |
| castGUID   | `string`           | GUID of the spellcast                                   |
| casterGUID | `string`           | GUID of the caster                                      |
| castTime   | `number`           | in seconds                                              |
| spellID    | `integer`          | EX: 2006 for Resurrection                               |
| targetGUID | `string`           | GUID of the target or `"UNKNOWN"`                       |
| textureID  | `integer`          | FileID of the spell's icon                              |
| endTime    | `number`           | When the spellcast ends, compared to `GetTime()`        |

`castBarID` is optional and is not guaranteed to exist on every supported client or for every cast. Check that the field exists before using it.

---

### ResTargetInfo

| Field             | Type              | Description                       |
|-------------------|-------------------|-----------------------------------|
| targetGUID        | `string`          | GUID of the target or `"UNKNOWN"` |
| fastestCasterGUID | `string` or `nil` | GUID of the fastest caster        |
| fastestResType    | `string` or `nil` | `"SINGLE"` \| `"MASS"` \| `nil`   |

Additional caster tables may also exist on this table, keyed by caster GUID.

---

### SelfResOptionInfo

| Field          | Type               | Description                                                   |
|----------------|--------------------|---------------------------------------------------------------|
| unitGUID       | `string`           | GUID of the unit being checked                                |
| spellID        | `integer` or `nil` | EX: 47883 for Soulstone Resurrection Rank 7                   |
| itemID         | `integer` or `nil` | EX: 19290 for Darkmoon Card: Twisting Nether                  |
| auraInstanceID | `integer` or `nil` | Blizzard aura instance ID for the self-res aura               |
| expirationTime | `number` or `nil`  | Absolute expiration time in seconds comparable to `GetTime()` |

Only populated fields are present.

---

## Unknown Targets

Single-target resurrection casts may temporarily use:

```lua
"UNKNOWN"
```

as the targetGUID until Blizzard exposes enough information to resolve the target.

`"UNKNOWN"` is a staging marker, not a real target identity. Multiple unresolved casts may exist at the same time, and they may not belong to the same actual target.

Because of this:

- `"UNKNOWN"` targets are not used for fastest-caster calculations.
- `FastestRes_Changed` is never fired for `"UNKNOWN"` targets.
- `ResTargetGUID_IsAlive` is never fired for `"UNKNOWN"` targets.
- callback `targetInfo` for an `"UNKNOWN"` target contains only the caster's own unresolved entry.

---

## Mass Resurrection

Mass resurrection casts do not expose target GUIDs.

---

## Resurrection Waiting State

LibResInfo-2.0 may track a known target in a waiting state while a resurrection offer is expected or confirmed to remain available.

Known target GUIDs enter this state after:

- a reliable `ResCast_Finished`
- `MassResCast_Finished` for targets snapshotted while the cast was active
- `ResTargetGUID_HasResOffer`, which directly confirms an offer received by the local player

Engineering resurrection activations do not enter an expected waiting state from `UNIT_SPELLCAST_SUCCEEDED` alone. If the target's client does not confirm an offer during the short confirmation window, the activation ends through `ResCast_Stopped`.

The waiting state ends when:

- the target becomes alive
- the resurrection offer expires

Waiting state information can be queried through:

```lua
local hasResWaiting, remainingTime = MyAddon:UnitHasResWaiting(unit)
```

Related callbacks:

- `ResTargetGUID_IsAlive`
- `ResTargetGUID_WaitingTimeExpired`

Notes

- Waiting state tracking only occurs for known target GUIDs.
- `"UNKNOWN"` targets are never tracked in the waiting state.
- Waiting state for remote reliable casts is inferred from the successful cast outcome; `ResTargetGUID_HasResOffer` is the direct local confirmation callback.
- A target becoming alive clears the waiting state immediately.
- Expired waiting states fire `ResTargetGUID_WaitingTimeExpired`.

---

## Callback Tables

Callback info tables should be treated as read-only.

---

## API Validation

Public APIs validate incoming unit arguments.

Supported values:

- unitID
- GUID
- short unit name
- full unit name: `Name-Realm` on clients without regional unique names or `Given Surname` where regional unique names are enabled (currently WoW Forever)

Invalid argument types, empty strings, and `"UNKNOWN"` raise Lua errors. Valid but unresolved unit names return the API's normal "not found" result.
