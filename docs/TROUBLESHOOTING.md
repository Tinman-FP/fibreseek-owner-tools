# FibreSeeker 3 troubleshooting field guide

This guide collects useful, reproducible diagnostic methods learned while
commissioning one FibreSeeker 3. It is deliberately not a defect list. A
symptom on one machine or software release should not be assumed to affect
another machine.

Start with observation and log collection. Change one thing at a time, retain
the original files, and record the installed firmware version.

For a defect on the printed part, such as missing fiber, a fiber jam, shifted
layers or rough walls, go straight to
[Print and fiber defects](#print-and-fiber-defects).

## Identify the failing layer

The FibreSeeker combines several layers that can report similar-looking
failures:

| Layer | Useful evidence |
| --- | --- |
| Network | Printer IP, browser reachability, TCP connection result |
| Moonraker/API | `/server/info`, HTTP status, request timestamp |
| Klipper | `klippy.log`, `print_stats`, homed axes, heater targets |
| Touchscreen | `anisotouch` logs and the exact on-screen message |
| Tool selection | Active extruder, physical nozzle, first `T0`/`T1` commands |
| Contact probing | Raw repeated probe values at the same XY and temperature |
| Slicer/G-code | Submitted filename, checksum, tool and heater commands |

A screenshot alone can be ambiguous. Pair it with the timestamp and a support
bundle whenever possible.

## Read-only status checks

Moonraker is available through the printer web server on tested stock software.
Replace `PRINTER_IP` with the printer's address:

```sh
curl -fsS http://PRINTER_IP/server/info | python3 -m json.tool
curl -fsS http://PRINTER_IP/printer/info | python3 -m json.tool
curl -fsS http://PRINTER_IP/machine/system_info | python3 -m json.tool
```

Capture useful live state without sending printer commands:

```sh
curl -fsS \
  'http://PRINTER_IP/printer/objects/query?print_stats&virtual_sdcard&toolhead&heater_bed&extruder&extruder1&heater_generic%20chamber&bed_mesh&probe' \
  | python3 -m json.tool
```

Or use the repository collector:

```sh
python3 scripts/collect_diagnostics.py PRINTER_IP
```

The collector does not home, heat, move, calibrate, print, restart services, or
write configuration.

## Useful log locations

On the tested software, useful files under `~/printer_data/logs/` included:

- `klippy.log`: Klipper configuration, G-code execution, probe results, and
  shutdown reasons.
- `moonraker.log`: HTTP/API requests, component startup, update status, and
  print-start responses.
- `print_logs/anisotouch_YYYY-MM-DD.log`: touchscreen and OEM workflow events.
- `fibreseek_install.log`: firmware installation activity.
- `fibretouch-ai.log`: AI service activity.
- `blackbox.log`: compact event records.
- `fibretouch_remote_logs/moonraker_broker_bridge.log`: remote-service bridge
  activity.

File availability and names can change by firmware release. The collector first
asks Moonraker for the actual log inventory and downloads only recognized
current logs plus the newest touchscreen log.

## Tool selection and probing

On the tested machine:

- Physical `T0` was the left composite head.
- Physical `T1` was the right plastic FFF nozzle.
- A full stock `G28` selected `T0` for Z contact probing even before a T1-only
  plastic print.

That distinction matters. A T1-only G-code file can still depend on the
condition, seating, and calibration of T0 during homing and bed measurement.
Before diagnosing a probing failure, record both the intended printing tool and
the physical tool used for contact probing.

After changing either nozzle, use the manufacturer's nozzle-offset and bed
calibration sequence before judging print quality or Z accuracy.

## Probe repeatability

An accepted home or mesh does not by itself prove repeatability. To separate
bed shape from contact-sensing variation, compare multiple touches at exactly
the same XY coordinate.

Record:

- printer and firmware version;
- physical probing tool;
- nozzle condition and whether it was recently changed;
- bed, nozzle, and chamber temperatures;
- XY coordinate;
- every raw reading, range, and standard deviation; and
- configured sample tolerance.

Run the same comparison cold and at normal operating temperature. A test that
passes cold but varies hot is useful evidence for checking nozzle seating,
toolhead rigidity, sensor mounting, connectors, and temperature-dependent
signal behavior. Do not hide poor raw repeatability by increasing a tolerance
or relying only on a filtered mesh statistic.

## Print start returns HTTP 504

During testing, a print-start request sometimes reached the printer and entered
preparation even though nginx later returned HTTP 504 to the client. Treat a
timeout as an ambiguous result:

1. Do not immediately submit the same start request again.
2. Query `print_stats` and `virtual_sdcard`.
3. Compare the active filename with the requested filename.
4. If the matching job is `preprinting`, `printing`, or `paused`, treat the
   original request as accepted.
5. If the printer is idle or the filename differs, preserve the HTTP response
   and logs before retrying.

This avoids duplicate or conflicting starts while still exposing a genuine
failure when no matching job exists.

## Cancel during preparation

Some preparation macros are long-running. A normal cancel request may not be
processed immediately while one is executing. Avoid sending repeated cancel or
start commands. Record the request time, watch live state, and use the printer's
documented controls if immediate intervention is required.

## Door and other preflight messages

When a start is rejected before heating or motion, capture:

- the HTTP status and response body;
- the exact touchscreen message;
- the corresponding sensor object state; and
- Moonraker and Klipper logs covering the same timestamp.

This helps distinguish a physical sensor state, a touchscreen workflow check,
a Moonraker preflight decision, and a Klipper runtime sensor action. Repair and
verify the physical interlock rather than treating a software bypass as the
finished solution.

## Firmware version sources

The update screen, package filename, `/server/info`, and `/printer/info` may not
all expose the same version fields. Record the touchscreen's installed version,
the exact package filename, the update timestamp, and the status returned by the
updater. Avoid inferring the installed release from only one missing or `?`
field.

## G-code parser isolation

If a command works alone but fails when followed by an inline `; comment`, save
both lines and the exact log error. Reproduce with a comment-free command rather
than assuming a heater or motion failure. This produces a small, useful parser
case for the manufacturer while keeping the machine-state diagnosis separate.

## Print and fiber defects

This part summarizes six troubleshooting procedures (SOPs) that FibreSeek
support sent to an owner in December 2026. They are dated August 2026 and
written for the FibreSeeker 3. The summaries are ours; the documents belong to
FibreSeek and are not included here, so ask FibreSeek support for the originals
before you take anything apart. Text marked **Observed** comes from our own
machines, not from FibreSeek.

Menu names are given as the SOPs print them. They can differ between firmware
releases.

### Start with what you see

| What you see | Go to | FibreSeek SOP |
| --- | --- | --- |
| Fiber missing or broken; the extruder turns but no fiber comes out; the spool jams | [Missing fiber](#missing-fiber) | *Troubleshooting Missing Fibre* |
| "Extruder fiber filament clogging", or a pause during a fiber run | [Fiber folded in the tension sensor](#fiber-folded-in-the-tension-sensor) | none |
| Fiber feeds in fits, comes out the wrong length, or carries too little plastic | [Fiber layer defects](#fiber-layer-defects) | *Troubleshooting Fibre Layer Defects* |
| Fiber ends stick out, or fiber lifts off the surface | [Fiber ends that stick out](#fiber-ends-that-stick-out) | *Troubleshooting Fibre Splaying and Protrusion* |
| Fiber and plastic are both clean but don't line up | [Fiber and plastic out of line](#fiber-and-plastic-out-of-line) | *Troubleshooting Carbon Fibre Print Path Deviation* |
| Whole layers step sideways | [Layer shifts](#layer-shifts) | *Troubleshooting Layer Shifting in Plastic-Only or Fibre-Only Printing* |
| Rough, pitted, bulging or faceted outer walls | [Rough outer walls](#rough-outer-walls) | *Improving Shell Print Quality* |

### Before you open anything

- Photograph the defect and note the layer, the tool and the time. Save the logs
  first; the [collector](#read-only-status-checks) only reads.
- Note where the fiber stopped or folded **before** you pull it out. Clearing a
  jam destroys the best evidence of its cause.
- Turn the printer off and let the hotends cool before you reach into the
  extruder, belts or toolhead, unless a step needs heat. Cut fiber is sharp and
  splinters: wear eye protection and gloves.
- Change one thing, then test it. Several of these faults look the same on the
  part.

### Two calibrations to repeat after most repairs

**Fiber length.** Settings > Calibration > Fibre Extrusion Calibration. Measure
the **second** segment, because the first is not reliable, and enter its length. The SOP's limit is ±0.5 mm. Repeat until it holds
that limit before you print a part you need. Do this after any work on the fiber
extruder, its roller or its hotend.

**Nozzle offset.** Settings > Calibration > Print Calibration > Nozzle Offset. Do
this after any hotend is removed or changed.

### Missing fiber

| Check | What the SOP says to do |
| --- | --- |
| Extruder screws too tight | the pressure crushes and breaks the fiber: back off to a moderate grip |
| Extruder grip too weak | the fiber slips: raise the pressure a little at a time |
| Rubber coating on the roller | replace it when worn or hardened |
| Nozzle and fiber tube | clear any clog |
| Fiber path | lead the fiber squarely into the gripping area |
| Drive motor, chain or belt | inspect when the grip is right but nothing feeds |
| Spool | seat it centered so it turns freely, and clean off residue |

Too much pressure and too little can leave the same empty part, so look at the
fiber before you turn a screw: crushed fiber means the grip is already too tight.

### Fiber folded in the tension sensor

**Observed (2026-12-23, one machine; its owner reports it as a common fault).**
None of the six SOPs covers this one.

- About 78 seconds into a fiber run the printer paused with "extruder fiber
  filament clogging in the extruder!". `klippy.log` had `JAMMING DETECTED` with a
  tension deviation above its limit of 55,000.
- The fiber had doubled up inside the **tension sensor**, which sits between the
  fiber extruder and the toolhead. Its cable is labelled "MB->Tension Sensor".
  Nothing was clogged at the extruder, whatever the message says. The sensor did
  its job: it stopped the print.
- The cause is not known. The fiber is pushed through the sensor, so drag further
  along (tube, cutter, nozzle), a step where a tube meets the sensor, or a rough
  fiber tip could each fold it. It was the first print after new fiber tubing,
  which makes worn tubing unlikely and leaves the tube's cut and seating open.

What to do:

1. Save `klippy.log`, then find the fold before clearing it: at the sensor's
   inlet, inside it, or at its outlet.
2. Clear it, and check that each tube end is cut square and seated fully.
3. Push a length of fiber through by hand with the head end free. It should pass
   smoothly. If it reaches the head but not the nozzle, look at the cutter, guide
   and hotend instead.
4. Recalibrate the fiber length and watch the first few fiber runs.

On that machine the sensor sat behind a panel. The owner moved it outside, where
it can be reached, and the next print finished without a jam. That is one short
print, so it shows easier access, not a cure. If you move yours, protect the
cable and connector, because a loose sensor may no longer detect jams.

### Fiber layer defects

Work from the cheapest check to the most work:

1. **Arm screw loose.** Move the arm. If it wobbles, tighten the screw, then open
   and close the arm several times to prove it. Check it again from time to time.
2. **Partial clog in the hotend.** Heat to 20 °C above the normal printing
   temperature and extrude by hand several times. Then clear gently with a
   cleaning needle. A scratch inside the nozzle is permanent.
3. **Full clog.** Remove the hotend and clear it from both ends. If it won't
   clear, replace it.
4. **Extruder gear.** Replace it if the teeth are flat, scored or loose, and
   clean out plastic dust. Set the arm so the filament neither slips nor is
   crushed.
5. **Rubber roller.** Light wear: clean it, set it parallel, set the pressure and
   measure the fiber length again. Heavy wear or peeling: replace the whole
   roller assembly.

Finish with the fiber length calibration.

### Fiber ends that stick out

- **The feature is small.** At 55 mm or less, the SOP says, the plastic can't
  fully cover the fiber ends. Change the fiber angle, enlarge the feature, or
  print it without fiber.
- **The fiber is the wrong length.** Calibrate it. If it won't hold ±0.5 mm, look
  at the rubber coating.
- **Too little plastic around the fiber.** Clear the composite head's *plastic*
  hotend, or replace it.
- **The layer height varies.** Level the bed, then check the lead screws, rails
  and bearings of the Z axis.

### Fiber and plastic out of line

1. Run the Nozzle Offset calibration.
2. If they still don't line up, measure how far the plastic sits from the fiber,
   seen from above with the printer's zero at the bottom left.
3. Correct it in Settings > More Settings > Print Settings > Offset Value
   Settings. The fiber nozzle is fixed, so this moves only the right-hand plastic
   nozzle.

| The plastic sits | Change |
| --- | --- |
| to the right of the fiber | lower X by the measured distance |
| to the left | raise X |
| above | lower Y |
| below | raise Y |

FibreSeek's example: plastic 2.41 mm to the left, X −33.37 becomes −30.96. Yours
will be different; write down the old value first. If the error comes back or
changes along the part, look for worn belts or a motor losing steps instead.

### Layer shifts

- **Belts, pulleys, guides.** A loose belt skips teeth and a tight one overloads
  the motor. Check the pulley set screws, then clean and lubricate the guides.
- **Bed.** Tighten its screws, and check by hand that it doesn't move.
- **Z axis and bed level.** A sticking Z axis lets the nozzle scrape or lose
  contact. Level the bed and check the Z travel.
- **Cooling.** Plastic that is still soft gets dragged by the next pass. Use more
  cooling, or lay the fiber more slowly.

**Observed (on another make of printer).** A curled edge that the nozzle hits can
also cause one sudden shift. Look for a mark at that height.

### Rough outer walls

- **Model.** Export at a 0.01 mm tolerance and 3 to 5°. Repair overlaps and
  holes. If you remesh, keep triangle sides at 0.2 mm or less.
- **Wall thickness, 0.4 mm nozzle.** At least 1.2 mm, in steps of the nozzle size
  (1.2 or 1.6 mm).
- **Slicer.** 3 to 4 plastic walls and at least 5 top layers. Layers of 0.10 to
  0.15 mm for looks or 0.2 mm for strength. First layer 0.2 mm with a brim.
- **PETG.** 250 °C nozzle, 75 °C bed, flow 1.0, and 1.0 to 1.1 on the first layer.
- **Printer.** Clean a partly clogged nozzle, level the bed, calibrate the nozzle
  offset.

The SOPs don't agree on PETG: this one gives 250 °C, while *Troubleshooting Fibre
Layer Defects* uses 230 °C as its example. Take the temperature from a tower
printed with your own filament. For flow, pressure advance, cooling and size, use
[Tinmans Tuning Guide](https://github.com/Tinman-FP/tinmans-tuning-guide/wiki)
for ordinary plastic, and
[Tinman's Rocket Slicer Tuning Guide](https://github.com/Tinman-FP/tinmans-rocket-slicer-tuning-guide)
for Rocket's settings.

### More from FibreSeek

FibreSeek also has step-by-step procedures for unclogging the composite head's
plastic and fiber paths and the plastic hotend, replacing the fiber extruder's
rubber roller and the nozzle fan, setting belt tension, and first-layer problems.
Ask support for the current versions.

## Before sharing diagnostics

The collector redacts common IP, MAC, email, hostname, machine-ID, and serial
fields unless `--include-identifiers` is supplied. Redaction is best effort.
Always inspect the generated directory and ZIP before posting them publicly.

For manufacturer support, identifiers may be necessary; use
`--include-identifiers` only when the resulting bundle will be sent privately.
