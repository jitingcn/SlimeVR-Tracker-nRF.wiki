
## T-Cal sample filtering

Ordinary and heated T-Cal share a bounded-memory robust accumulator. Raw gyro
samples first form approximately 250 ms blocks sized from the actual gyro ODR,
so FIFO delivery bursts do not change their acquisition support. Groups of five
block means are screened using per-axis median/MAD statistics. A block is kept
only if all three axes pass and at least three blocks survive together; rejected
blocks do not erase previously accepted history.

The residual limit is `max(0.05 degrees/s, 8.8956 * MAD)` (six robust standard
deviations). The floor applies to **block means**, not absolute raw gyro values.
These are engineering filtering settings, not hardware-qualified noise limits.
Accepted gyro and temperature contributions use the same samples and weights.
Publication requires at least 2,000 retained samples and 80% retention of the
observed finite samples. At flush, three/four pending full blocks can be screened;
fewer than three and incomplete raw blocks are discarded rather than bypassing
qualification. Too little usable data still prevents a point from being saved.

Detected motion, acceleration instability, thermal checks and lifecycle/reset
exclusion remain separate protections and may still invalidate an entire pending
window. Rejected gyro blocks do not hide observed temperature excursions.
Ordinary interval/EMA behavior and heated per-slot first-point ownership remain
unchanged. The filter assumes a local clean majority: coherent contamination or
sustained small rotation can still look like a real bias. It does not repair
existing stored points or add residual-outlier rejection to MLS.

No raw-sample FIFO or dynamic allocation is added. Target ELF measurements show
88 bytes of additional shared accumulator state (ordinary 152→240 bytes; heated
184→272 bytes), not per temperature slot. Final linked RAM increases by 128 bytes
on the checked P00, P10 and ProMicro builds. Actual thermal/noise qualification
remains necessary.

## Experimental heated T-Cal

`CONFIG_SENSOR_TCAL_HEATED` is enabled by the P00/P10 board defconfigs; their DTS
files define the heater wiring and reserved peripherals. Other boards leave it
disabled. Use the ordinary `sk-cheesecake-p00` / `sk-cheesecake-p10` workspace
build targets; no extra heater configuration or overlay is required.
The heater stays off until an explicit console start command; enabling the
feature does not start heating at boot. The feature remains experimental and
requires physical qualification before practical use.
No receiver, radio command, second-button gesture, open-loop duty/tuning command
or extended LED interface is part of this feature.

On P00/P10, the USB console provides:

```text
tcal heat start [temperature_C]
tcal heat status
tcal heat stop
```

Start requires physical external-power presence, a ready sensor, fresh finite
temperature and acceleration observations, and exclusive calibration admission.
The target must fit the configured temperature bins and leave enough temperature
span for at least four distinct bins. The default target is 44 C, ramp 0.5 C per 45 seconds,
target band +/-0.5 C, dwell 60 seconds, and maximum duty 70%. Feedforward defaults
to zero until the thermal plant is identified; PI feedback has signed integration
bounded by the full duty range and actuator anti-windup. These are software
settings, **not hardware-qualified power or temperature limits**.

The ramp is configured as active milliseconds per half degree
(`SENSOR_TCAL_HEATED_RAMP_HALF_DEGREE_MS=45000`), exactly 2/3 C per minute rather
than a rounded 667 mC/min. It is calculated from accumulated active time, avoiding
rounded per-second steps and cumulative float drift. Motion pauses do not cause
catch-up on resume.
This is the reference slope, not a guarantee of constant measured-temperature
rise: startup lag, target settling and the 70% power ceiling still matter.
The session timeout defaults to **90 minutes**, configurable from 1 to 90 minutes
with `SENSOR_TCAL_HEATED_TIMEOUT_MIN`, including pauses and holds. A nominal
31.34-to-43 C ramp takes 17.49 minutes before holds. A 25-to-44 C ramp takes
28.5 minutes, plus roughly 30 seconds for initial rest/collection and 60 seconds
of endpoint dwell. The 90-minute budget allows this ideal trajectory to finish;
thermal lag or prolonged pauses can still prevent completion. A colder
24-to-44 C start needs 30 minutes for the ramp alone.
Explicitly stop before timeout to save already qualified points; timeout itself
discards them.

The controller first collects a qualified 25-second starting window, then ramps
and holds. Heated windows stay within one temperature slot. A different slot
must persist for 250 ms before the old window is finalized; transition-candidate
samples are excluded rather than mixed into either window. Each slot keeps its
first qualified point for that session, without repeated replacement. Short or
rejected visits remain eligible for a later attempt; missing slots are not filled
by interpolation. Normal target completion may finish a qualified partial window.
Movement pauses sampling and ramp progression but may maintain heat; five seconds
of rest are required to resume. Raw and filtered temperatures are checked for
overtemperature; the raw rise-rate check uses a one-second window to avoid treating
individual quantization steps as excessive heating.
Missing, stale or nonfinite acceleration rejects the current sample bucket;
missing gyro input produces no points. These data failures do not independently
stop heating while temperature/control guards remain healthy. The controller
can continue until coverage rejection or session timeout; `sampling=yes` denotes
the motion sampling gate, not proof that samples were accepted.

Accepted raw-gyro points stay staged in RAM, leaving the existing model unchanged
during collection. Normal completion requires distinct-bin and starting/target-band
coverage. Explicit `tcal heat stop` first turns off the heater, then asynchronously
merges already qualified slots without requiring the target or full-session
coverage. The unfinished window is discarded; zero qualified slots leave the old
model unchanged. Fewer than four total points do not make a usable compensation
curve. Timeout, faults and lifecycle cancellation still discard the candidate;
stop cannot turn an already faulted session into a successful save.

While publication is pending, status reports `state=finalizing` and
`model-applied=no`, and new calibration admission remains blocked. Successful
publication merges the staged bins, invalidates the model once and schedules
existing warm persistence. `model-applied=yes` means applied in RAM, not verified
NVS durability or measured calibration accuracy. Ordinary automatic calibration
settings and its interval/EMA collection policy are not changed.

PWM1/P0.31 and TIMER4 are reserved exclusively. Two allocated GPPI connections
repeatedly stop PWM on the observation-age deadline or a fixed 2-second backstop,
without relying on sensor-thread or workqueue progress. Only a new valid physical
temperature observation can renew the lease. PWM STOP may take another 20 ms
period; 100% duty is forbidden so stopped PWM falls back to GPIO LOW. This is
**not a latched hardware interlock** against an in-flight CPU write resuming
after expiry. A repeated STOP bounds a late restart rather than proving it
cannot occur. GPIO/power-stage failure and debug/clock behavior still require
physical qualification.

Suspend, restart, OTA and power teardown require a successful heater-off result;
failure retains calibration exclusion and blocks unsafe teardown. Status queries
never renew heating. Independent cutoff behavior, heater current, hottest-part
temperature, supply margin and heating/cooling calibration residuals must be
measured before practical use. Host fault injection and successful firmware
builds are not electrical, thermal or calibration-quality validation.


## Heated calibration start controls

Heated T-Cal is enabled on P00/P10 builds with `CONFIG_SENSOR_TCAL_HEATED`.
It never starts automatically at boot. Local `tcal heat start [temp]`,
`tcal heat stop`, and `tcal heat status` remain available.

P00 explicitly maps the `heater-button` devicetree alias to `button1`, the
same node as `sw1`. Firmware uses `DT_ALIAS(heater_button)`, not the presence
of `sw1`, to enable this input. P10 has no heater-button mapping; its P0.13
is the IMU chip select.

While running, release the heater button, then hold it for approximately
3 seconds to start at the configured default target (currently 44 C).
The input uses 50 ms release debounce and one attempt per hold. A button held
at boot or a GPIO read failure requires a fresh stable release; an interrupted
hold restarts the 3-second timer. OTA, an existing heated session, or a rejected
start consumes the gesture; continuing to hold cannot start heating later.
This button does not stop an active session.

Matching receiver firmware and its updated host tool also support
`send <id|all> tcal heat start`. HID opcode/PONG flag `0x27` starts with
the tracker's configured default target; it carries no temperature argument.
`0xE0` remains reserved for receiver event subscriptions.
Both new inputs use the same heater admission and safety checks as the
local CLI. A refused wireless start is consumed, not deferred until the
tracker becomes available. Receiver ACK confirms delivery, not successful
heater admission or calibration; use local `tcal heat status` to inspect
the session. Wireless stop and calibration-event watching are not added.