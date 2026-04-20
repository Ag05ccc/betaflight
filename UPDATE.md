# Betaflight-Gater 2026.6.0

Fork of Betaflight that adds two safety gates aimed at preventing accidental
actuations on the ground:

1. **In-flight gate for AUX-driven modes** — per-row opt-in flag that prevents a
   mode from activating unless the drone is actually flying, and requires a fresh
   low→high switch transition once airborne.
2. **Global servo gate until armed** — firmware-wide switch that suppresses every
   servo PWM write while disarmed, including before the very first arm after
   power-on.

Both features default to OFF. Existing Betaflight behaviour is preserved unless
you opt in via CLI.

---

## 1. In-flight gate for AUX modes

### What it does

A new per-condition flag `in_flight` (0 or 1) is added to every row of the
`aux` command. When `in_flight = 1`:

- The mode stays inactive while disarmed.
- The mode stays inactive while armed but not yet airborne (throttle has not
  been raised past the airmode threshold since the last arm).
- Once `wasThrottleRaised()` becomes true (the same signal airmode uses), the
  switch must be observed LOW at least once before a subsequent HIGH will
  activate the mode. This prevents "switch was already up at takeoff" accidents.
- On disarm, the per-row armed-for-trigger state resets, so each new flight
  requires a fresh low→high flip.

When `in_flight = 0` (default) the row behaves identically to stock Betaflight.

### Why wasThrottleRaised()

`wasThrottleRaised()` is Betaflight's existing signal for "the pilot has
committed throttle after arming" (used by airmode). It requires no extra
sensors, works on every target, and latches true for the duration of a flight.
Altitude- or GPS-based "is flying" would be more accurate but would silently
fail on barometer-less builds.

### Source changes

| File | Change |
|------|--------|
| `src/main/fc/rc_modes.h` | Added `uint8_t requiresInFlight;` to `modeActivationCondition_t`. |
| `src/main/fc/rc_modes.c` | Added `#include "fc/core.h"`. Added `static bool macArmedForTrigger[MAX_MODE_ACTIVATION_CONDITION_COUNT]`. In `updateActivatedModes()`: compute `inFlight = wasThrottleRaised()`; if not in flight, zero the whole state array; inside the MAC loop, for rows with `requiresInFlight=1`, override the range-active result to enforce the gate. PG version bumped 5 → 6. |
| `src/main/cli/cli.c` | `printAux()` now prints 8 columns (added `in_flight`). `cliAux()` now parses the 7th positional argument. Help string updated. Back-compat: 4/5/6-arg forms still accepted; `requiresInFlight` defaults to 0. |

### CLI syntax

```
aux <index> <mode> <aux> <start> <end> <logic> <linked> <in_flight>
```

`in_flight` = 0 (normal) or 1 (gated).

---

## 2. Global servo gate until armed

### What it does

New global flag `gate_until_armed` (0 or 1, default 0). When set:

- While disarmed (including before the first arm after power-on), `writeServos()`
  returns immediately. No PWM pulses are written to any servo.
- While armed, servos behave exactly as stock.
- On disarm, PWM writes stop again. Most servos will hold their last position
  when PWM stops; behaviour depends on the servo model.

**Side effect:** the first arm after boot will start PWM output, so a servo
whose mechanical rest position differs from the mixer's current commanded
value will snap to that value. This is unavoidable for any "no signal →
signal" transition.

### Source changes

| File | Change |
|------|--------|
| `src/main/flight/servos.h` | Added `uint8_t gate_until_armed;` to `servoConfig_t`. |
| `src/main/flight/servos.c` | PG version 0 → 1. Default value 0 set in `pgResetFn_servoConfig`. Early return at top of `writeServos()` when `gate_until_armed && !ARMING_FLAG(ARMED)`. |

### CLI syntax

```
set gate_until_armed = ON   # or 1
set gate_until_armed = OFF  # or 0 (default)
```

---

## 3. Firmware identification

| File | Change |
|------|--------|
| `src/main/build/version.h` | `FC_FIRMWARE_NAME` set to `"Betaflight-Gater"`. `FC_VERSION_SUFFIX` cleared (no `-alpha` suffix). MSP identifier `BTFL` retained so Betaflight Configurator still connects. |

CLI `version` will show: `# Betaflight-Gater / <TARGET> (...) 2026.6.0 ...`.

---

## Required configuration after flashing

**Both gates default to OFF** — you must explicitly enable them. The PG version
bumps on `modeActivationConditions` and `servoConfig` mean your existing
AUX-row and servo settings will be **reset to defaults on first boot** after
flashing. Back up your config first:

```
# In a CLI terminal BEFORE flashing
diff all          # copy output to a file
```

### Step 1 — flash

Flash the `.hex` produced by `make <TARGET>` in the normal way. Betaflight
Configurator will still see the board because `FC_FIRMWARE_IDENTIFIER` is
unchanged.

### Step 2 — restore / reconfigure AUX rows

Re-enter your `aux` rows. To enable the in-flight gate on a specific row, set
the 8th argument to `1`:

```
# Example: AUX3 (channel index 2), mode USER1 (permanent id 40),
# active between 1700–2100µs, OR logic, no link, IN-FLIGHT GATE ON
aux 0 40 2 1700 2100 0 0 1
```

Rows written with the old 7-argument form are still accepted and treated as
`in_flight = 0`.

### Step 3 — enable the servo gate (if wanted)

```
set gate_until_armed = ON
save
```

### Step 4 — verify

```
# Confirm fork identity
version

# Inspect AUX rows including new column
aux

# Inspect servo gate
get gate_until_armed
```

### Step 5 — bench test before flying

1. Power the craft. Confirm servos do NOT move (if `gate_until_armed = ON`).
2. Flip any AUX switch that was marked `in_flight = 1`. Confirm in the
   Configurator Modes tab that the mode does NOT activate.
3. Arm the craft (props off). Confirm servos move as expected once armed and
   that the gated AUX mode still refuses to activate until throttle is raised.
4. Raise throttle briefly past airmode threshold (props off). Land, disarm.
   Repeat the AUX switch test — it should now only activate on a fresh
   low→high flip during the next armed throttle-up.

---

## Reverting to stock Betaflight

All changes are backwards-compatible at the config syntax level. To roll back:

1. Flash an official Betaflight release for the same target.
2. `defaults` in CLI, then restore your backup `diff all`.

The two new fields (`requiresInFlight`, `gate_until_armed`) do not exist in
stock firmware; any rows written with 8 arguments will be re-parsed as
7-argument rows by stock Betaflight (the trailing column is ignored on write
and absent on read).

---

## Licence

This fork is distributed under the terms of the GNU General Public License v3
or later, identical to upstream Betaflight. See `LICENSE`.
