# Ryu Garage — Handling Filter

One resource that replaces half a dozen anti-abuse and realism scripts: antibump,
progressive crash damage, brake-boost and double-clutch prevention, air control lock,
wheelie limiter, prop remover, manual transmission and engine-brake removal.

**[▶ Buy on Tebex](https://ryugarage.tebex.io/package/7404520)** · **[💬 Discord](https://discord.gg/WutjUKnpsa)**

> This repository holds the **documentation only**. The resource itself is delivered
> through Tebex.

---

## No framework required

This is the one resource in the Ryu Garage line that touches **no framework at all**.
No ESX, no QBCore, no vRP, no database, no inventory item, no bridge to configure.
It runs the same everywhere — including on a fully standalone server.

Everything it stores lives in entity statebags, which means other resources (your HUD,
your mechanic, your garage) can read the state directly with no export.

## Systems

Each one has its own switch in `config.lua` and, when turned off, **creates no thread
at all**.

### Anti-abuse

| System | What it stops |
|---|---|
| **Antibump** | Cars being launched into the air by collisions and side hits |
| **Brake boost** | Holding brake and throttle together for free acceleration |
| **Double clutch** | The RPM trick that fakes extra acceleration in low gears |
| **Air control** | Steering the car mid-air off ramps and jumps, per vehicle class |
| **Wheelie limiter** | Bikes gaining speed while pulled up, with three detection modes |

### Damage and realism

- **Progressive crash stall** — each hard crash counts a stall: engine misfire sound,
  smoke, and after a configurable number the car breaks for good. Optional hazard
  lights, engine shutoff, power reduction and fuel loss per stall.
- **Automatic repair detection** — the counter clears itself when the vehicle's health
  goes back up, so your mechanic script needs no integration.
- **Stall smoke visible to everyone** — every client renders it locally from the
  statebag, so it costs no extra network traffic.
- **Tire burst on impact** — configurable chance of blowing a tire in a high-speed crash.
- **Prop remover** — street lights, traffic lights, signs, bins and hydrants get removed
  when run over. Only by collision, never by gunfire. Server-validated.
- **Passenger weight removal** — a full car no longer drags.

### Driving feel

- **Manual transmission** — globally, per vehicle list, or toggled at runtime per car
- **Engine brake removal** — the car coasts when you lift off instead of slowing itself
  down (`freewheel_no_gas`)
- **Speed limiter** — four vehicle groups plus a default, each with its own top speed
- **Steering angle** — the wheel keeps the angle it was left at when the engine is off,
  with a slight random angle on parked cars so they are not all perfectly straight.
  `/steering` lets the player pick an exact angle. Great for car meets and screenshots.

## Playing well with others

This is where most handling scripts fail, so it is worth being specific:

- **Manual transmission and engine brake use bitwise writes** (`| 1024`, `& ~256`) and
  only write when the value actually changes, so they never wipe the antibump flag or
  anything another resource set.
- **Antibump stores and restores the original flag** per entity.
- **It detects antibump applied by other resources** on a blacklisted car and clears it.
- **Drift aware**: if `rgarage_drift` is running, antibump and handling reduction switch
  themselves off on a car with drift active. Absent, nothing breaks.

## Exports

24 client exports, so your other scripts can read and drive the state:

```lua
-- Stall / damage
exports['rgarage_handlingfilter']:GetVehicleStallCounterInfo(veh)  -- { current, max }
exports['rgarage_handlingfilter']:IsVehicleStalled(veh)
exports['rgarage_handlingfilter']:RepairVehicle(veh)

-- Runtime overrides, one car at a time — good for selling a "sport chip" item
exports['rgarage_handlingfilter']:ToggleManualTransmission(veh)
exports['rgarage_handlingfilter']:ToggleEngineBrakeRemoval(veh)

-- Antibump, for tuning resources that must not fight it
exports['rgarage_handlingfilter']:GetStrAdvancedFlagsForVehicle(veh)
```

Replicated statebags any resource can read without an export:
`Stall`, `VehicleBroken`, `manualGear`, `noEngineBrake`.

## Requirements

- [`ox_lib`](https://github.com/overextended/ox_lib) — used only by the `/steering` menu
- No database, no framework, no inventory item

## Install

1. Drop `rgarage_handlingfilter` in your resources folder
2. `ensure rgarage_handlingfilter` in `server.cfg`, after `ox_lib`
3. Open `config.lua` and turn on the systems you want

There is no per-framework setup, so there is no per-framework guide.
See **[INSTALL.md](INSTALL.md)** for what each option does and what to tune first.

## Performance

Threads are adaptive: they sleep long while the player is on foot and only tighten up
while driving. Systems disabled in the config never start a thread.

Being straight about it: the antibump thread runs close to per-frame while the player is
inside any vehicle. It is the heaviest loop in the resource. Everything else idles
between 250 ms and 10 s.

## Languages

**Ten languages** — English, Portuguese (BR), Spanish, French, German, Italian,
Russian, Chinese, Japanese and Korean. Only the `/steering` menu shows text to the
player, and every string of it goes through `Locales.lua`. Set `Config.Language` and
edit the file freely: it ships unencrypted.

## What is open

`config.lua`, `Locales.lua` and `fxmanifest.lua` ship unencrypted — every system
switch, threshold, blacklist, prop hash and string is yours to edit. Core logic is
escrow protected.

## Support

Found a bug or need help? Open an issue in this repository.
