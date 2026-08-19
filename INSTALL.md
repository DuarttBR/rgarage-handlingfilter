# rgarage_handlingfilter — Installation

There is no per-framework guide because there is no framework code. This resource does
not talk to ESX, QBCore, vRP or any database. The steps below are the same everywhere.

---

## 1. Install

```cfg
ensure ox_lib
ensure rgarage_handlingfilter
```

`ox_lib` is the only dependency, and it is used solely by the `/steering` menu.

## 2. Turn on what you want

Everything is switched in `config.lua`. A system set to `false` **never starts a
thread**, so leaving unused features off costs nothing.

```lua
Config.EnableAntibump              = true    -- cars stop being launched by collisions
Config.EnableDamageStall           = true    -- progressive crash damage
Config.EnableDoubleClutchPrevention = true
Config.EnableBreakBoostPrevention  = true
Config.DisableAirControl           = true    -- no steering mid-air
Config.RemoveWeightPassenger       = true
Config.EnableWheeliePrevention     = true
Config.EnableTireBurstOnCrash      = true
Config.EnablePropRemover           = true
Config.EnableManualTransmission    = false
Config.EnableEngineBrakeRemoval    = false   -- on = every car, minus the blacklist
Config.EnableSpeedLimiter          = false
```

## 3. Clean the sample lists

The config ships with entries from the developer's own server. They are harmless if
left, but they will not match your fleet:

- `Config.AntibumpBlacklist` — drift add-ons
- `Config.EngineBrakeRemovalBlacklist` — cars that should keep their engine braking
- `Config.AirControlAllowlist` and `Config.WheeliePreventionVehicles` — custom bikes
  (`lb_kawasaki`, `lbfatboy`, `lb_polkandra`)

Replace them with your own spawn names, or empty the tables.

## 4. Tune the crash damage

This is the system players notice most, so it is worth a pass:

```lua
Config.StallCounterAmount     = 5      -- crashes until the car breaks for good
Config.StallCounterHealth     = 6      -- minimum body damage to count as a crash
Config.StallCounterSpeed      = 90     -- minimum speed lost to count as a crash
Config.StallDetectionCooldown = 1500   -- ms between counts, stops one crash counting twice
```

Optional effects, all off or on independently: hazard lights, engine shutoff after N
stalls, progressive power reduction, and fuel loss per stall.

`Config.SpeedUnit` (`"kmh"` or `"mph"`) applies to every speed value in the file.

## 5. Performance mode

```lua
Config.PerformanceMode      = "balanced"   -- "aggressive" | "balanced" | "quality"
Config.SkipNonCriticalChecks = false       -- skip checks while health is high
```

`aggressive` polls less often and reacts a little later; `quality` does the opposite.

---

## Optional integrations

**Drift** — if `rgarage_drift` is running, antibump and handling reduction turn
themselves off on a car with drift active. Nothing to configure, and nothing breaks if
the resource is absent.

**Repair from your mechanic** — the stall counter clears itself when the vehicle's
health goes back up, so most repair scripts need no integration at all. For an explicit
reset:

```lua
exports['rgarage_handlingfilter']:RepairVehicle(vehicle)
exports['rgarage_handlingfilter']:ResetVehicleStallCounter(vehicle)
```

**Your HUD** — read the stall state straight from the replicated statebag, no export
needed:

```lua
local info = Entity(vehicle).state.Stall          -- current stall count
local dead = Entity(vehicle).state.VehicleBroken  -- permanently broken
```

**Sell a tuning item** — toggle per vehicle at runtime:

```lua
exports['rgarage_handlingfilter']:ToggleManualTransmission(vehicle)
exports['rgarage_handlingfilter']:ToggleEngineBrakeRemoval(vehicle)
```

**Other tuning resources** — if you run a handling editor or tuning chip that writes
`strAdvancedFlags`, ask this resource what the value should be so the two do not fight:

```lua
local flags = exports['rgarage_handlingfilter']:GetStrAdvancedFlagsForVehicle(vehicle)
```

---

## Troubleshooting

**Cars still jump on collision**
`Config.EnableAntibump` is off, or the vehicle spawn name is in `AntibumpBlacklist`.

**The car breaks too easily**
Raise `StallCounterAmount`, or raise `StallCounterHealth` and `StallCounterSpeed` so
light bumps stop counting.

**Props are not disappearing**
The model hash is not in `Config.PropRemoverList`. The list ships with ~50 mapped and
commented by name; add yours.

**`/steering` does nothing**
It only works in the driver's seat with the engine off. Check `Config.SteeringMenu.enabled`.
