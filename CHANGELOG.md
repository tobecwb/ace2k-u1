# Changelog

## v0.8.1 — 2026-12-01 — beta

For ace2k `v0.17.1`. The adapter is the same as v0.8.0. The installer now installs ace2k `v0.17.1`,
whose flasher also finds a unit whose bootloader runs at 1000000 baud, and checks the unit's
device id before and after the write. The units' image is the same as v0.17.0.

## v0.8.0 — 2026-11-29 — beta

For ace2k `v0.17.0`. The units and the host both move to ace2k `v0.17.0`, which sends fewer
reports on the shared link. Update the firmware, the host and this adapter together.

### Changed

- **The ease and the eject work with less frequent reports.** After a stop, the ease reads the
  lane 0.2 seconds later. It no longer waits for a report. The eject reads the switches that the
  unit's events keep current. A probe move whose final event is lost is judged on the feed's state
  reports.
- The taut stops of the probe and the eject still count pushed reports, but only on an image
  without the stop on the plunger, where the sensors stay at 0.1 s.

## v0.7.2 — 2026-11-22 — beta

For ace2k `v0.15.0`. No new firmware: the units stay on ace2k `v0.15.0`.
This release fixes the guided steps of the Print tab.

### Fixed

- **A put step waits for its spool's tag, then uses that bay.** While the unit read the tag of a
  spool just put in, the page saw a spool with no material in that bay. It sent the step's colour
  to another empty bay and moved on without noting the bay. The next steps then asked for spools in
  other bays. Now the step waits while the tag is read, and its card says so. Once the tag is read,
  the colour prints from that bay and the guide moves to the next step. A spool with no tag: press
  Done to use it.

## v0.7.1 — 2026-11-15 — beta

For ace2k `v0.15.0`. No new firmware: the units stay on ace2k `v0.15.0`. This release fixes
`ACEK_SPLITTER_MEASURE`, which failed on long tubes and on heads fed by several units.

### Fixed

- **A lost final event no longer fails the measure.** When the unit's final event for a move never
  came, the move waited for its deadline and the measure failed. Once the unit reports the lane
  idle for ace2k's `gone_after_s`, the move now counts as over, with the distance of the lane's
  encoder.
- **The measure puts its lanes back.** After a failure, and after a pass, each lane it moved rolls
  back to where it started, so the next try or the next pair starts from the right place.
- **The measure works on long tubes.** The first lane backs off the head's sensor by up to 200 mm,
  and the second lane waits 150 mm back, so the slack of a long tube no longer leaves a tip on the
  sensor or in the splitter.
- **A tip that catches no longer stops the measure.** No tip is in the extruder during the
  measure, so every roll back of it frees a catch, as `ACEK_ROLLBACK FREE=1`.
- **The tube size is corrected in the docs**: the README and `install.md` now say PTFE tubes
  with a 3 mm inner diameter, which is the right size. The earlier 2 mm was wrong.

## v0.7.0 — 2026-11-14 — beta

For ace2k `v0.15.0`. No new firmware: the units stay on ace2k `v0.15.0`.

**This release is a beta.** A print with a shared head (several lanes on one head, through a
splitter) needs a prime tower. The lane swap in a shared head is experimental: stay near the
printer during such a print.

### Added

- **The light background swap, `light_background_heads`** (off by default). A head in this list
  swaps its lane while it is parked, and its dock needs no modification. When a `T` docks the
  head and its next tool needs another lane, the head forms its tip and takes its filament out of
  the sensor at the cleaning area before it leaves. While it is parked, its unit rolls the old
  lane back and pushes the new one up to the head. Nothing is extruded in the dock. At the head's
  `T` the load, the purge, the cut and the clean run, as at the end of an inline swap. A
  departure that fails never pauses the print: the swap then runs at the head's `T`. A head may
  not be in both `light_background_heads` and `background_heads`
  ([`configuration.md`](docs/configuration.md)).
- **The swap's purge follows the colour pair.** A lane swap purges `purge_fill_mm` (30 mm by
  default) to fill the nozzle, plus `purge_wash_factor` (0.2) times the volume the slicer's
  `flush_volumes_matrix` gives for the two colours, up to `purge_max_mm` (80 mm). For example,
  black to white purges more than white to black. When the colour that leaves the head is not
  known, the swap purges 40 mm. `ACEK_SWAP_LOAD` receives the length as `PURGE`; a custom macro
  that does not read it purges as before ([`configuration.md`](docs/configuration.md)).

### Changed

- **The swap's purge with no colour pair is 40 mm again, not 10 mm.** After a light background
  swap, 10 mm left the new filament short of the nozzle, and the first lines of the part came out
  in the old color.

### Fixed

- **Two tools on one lane keep their head hot.** The slicer cooled one of them after it had
  heated the other, so the print waited over the prime tower for the head to heat again. That
  cool-down is now dropped ([`commands.md`](docs/commands.md)).

## v0.6.0 — 2026-11-13 — beta

For ace2k `v0.15.0`.

**This release is a beta.** A print with a shared head (several lanes on one head, through a
splitter) needs a prime tower. The lane swap in a shared head is experimental: stay near the
printer during such a print.

### Breaking

- **A unit may move a lane that feeds no head on its own.** The adapter now tells each unit which
  lanes are in use. With ace2k `v0.15.0`, the unit moves a lane that is not in use a little when
  it cannot tell which of two neighbour lanes a tag belongs to. It never moves a lane that feeds a
  head that prints or is paused, or a lane loaded in its head.

### Changed

- **A tag goes to the lane it follows.** The adapter tells each unit which lanes are in use and
  which were named by hand. `ACEK_SPOOL` names a lane by hand: the reader then never changes that
  lane's material until its filament leaves the bay. On a shared head whose lane is not known
  (after a restart), every lane with filament counts as in use until the head's lane is known.
  This needs ace2k `v0.15.0`. With an older image, nothing changes.
- **Read tag on a lane named by hand reads it again.** It also clears the lane's by-hand mark.
- **A lane set by hand gets no read with motion after its load.** Its tag is never taken, so the
  move was for nothing.
- **The read with motion after a load waits while another lane of the unit moves.** Before, the
  unit refused it and the screen showed errors.
- **A lane's Edit spool record goes whenever its filament leaves the unit.** When the bay has
  read empty for 2 s with the lane at rest, the record and its forgotten tag are dropped, however
  the bay was emptied: `ACEK_EJECT`, Unload on the U1's screen, a runout, a roll back or a pull by
  hand. Before, only `ACEK_EJECT` dropped them, so the tag of the next spool was never taken
  ([`commands.md`](docs/commands.md#acek_spool), "`ACEK_SPOOL`").
- **The swap purges 10 mm, not 30 mm.** The U1's unload forms the tip and takes the filament out,
  so little old filament is left in the nozzle. A few specks of the old color may show where the
  new one starts. If they matter, set the purge higher in `ACEK_SWAP_LOAD` and in
  `background_purge_mm`.
- **`arrival_wipe`** (on by default) wipes the nozzle on the pads once more at the end of every
  swap and refill, just before the head goes to its idle position. `arrival_wipe: False` turns it
  off.
- **The Print tab's times count the stops for swaps.** The plan uses the swap times measured on
  your printer, kept in `swap-times.json`, not a fixed 90 s. The time left, the total and the time
  to the next swap count the stops still to come.
- **A parked head's tip no longer trips the U1's tangle check.** The adapter holds that head's
  check off while the moves of a parked head run, and turns it on again after them.
- **The background swap** (off by default, **not recommended as it is**). `background_heads:`
  lists heads that swap their lane while parked in the dock, while another head prints. Use it
  only on a head whose dock has an adapted nozzle wiper with an opening under the nozzle, and a
  larger waste bin. Even then, the chance that oozed plastic or a strand soils the print, or that
  colors mix in it, is high. New commands: `ACEK_BG_STATUS`, `ACEK_BG_SWAP`, `ACEK_BG_STOP`,
  `ACEK_BG_MOVE`
  ([`commands.md`](docs/commands.md#acek_bg_status-acek_bg_swap-acek_bg_stop-acek_bg_move-the-background-swap)).

## v0.5.0 — 2026-11-08 — beta

For ace2k `v0.14.0`.

**This release is a beta.** A print with a shared head (several lanes on one head, through a
splitter) needs a prime tower. The lane swap in a shared head is experimental: stay near the
printer during such a print.

### Changed

- **A swap retracts what the slicer will push back.** The slicer retracts a tool before each
  tool change (10 mm in the files seen) and pushes that much back when the tool returns. When a
  tool returns to a shared head during a print, the swap now retracts that much at its end.
  Before, the push landed on a full nozzle and left a blob on the prime tower
  ([`commands.md`](docs/commands.md), "`T0`–`T31`").
- **The Print tab's color picker: the bay you choose is the color's.** Click a color and choose a
  bay for it, an empty one too. The color prints from that bay, its row shows the bay, and the
  steps never move its spool. The bay stays the color's until you change it. If the bay has no
  spool, or its spool is not ready, Print says what is missing, for example
  `No spool for color 2: put one in a:2 or pick a bay.` A spool of the same material in another
  color prints, with one message for each new spool
  ([`commands.md`](docs/commands.md), "Print tab").
- **New-spool steps are clearer.** A step reads `put a new … spool — the planner picks the bay`,
  and the color's row reads `new spool → a:2`.
- **A failed `ACEK_EJECT` forgets the spool once the bay is empty.** If the unload ended with an
  error and you pull the filament out by hand, the bay's Edit spool record and its tag are now
  dropped, as after an eject that ends well. Before, the next spool without a tag in that bay
  took the old material and color with no warning
  ([`commands.md`](docs/commands.md), "`ACEK_EJECT`").
- **`swap_speed` defaults to 80 mm/s** (it was 70), or to the unit's top speed when that is
  lower. With ace2k `v0.14.0` a swap's moves run at 80 mm/s, as fast as the factory firmware.
  With an older ace2k image they run at 70, and the console says so once. A value you set
  outside the unit's speeds is warned about once in the console. The bench G-codes take `SPEED`
  up to 80. `feed_speed` and `tag_push_speed` stay at 70.
- **Tested on the paxx extended firmware `2.0.0-paxx12-24`.** The installer no longer asks you to
  confirm this version. Another paxx version is still warned about, and the installer asks before
  it goes on.

## v0.4.0 — 2026-11-03 — beta

For ace2k `v0.13.0`. The changes since `v0.3.0-rc.1`. There was no final `v0.3.0`: this release
follows the release candidate.

**This release is a beta.** A print with a shared head (several lanes on one head, through a
splitter) needs a prime tower. The lane swap in a shared head is experimental: stay near the
printer during such a print.

### Breaking

- **A custom `ACEK_SWAP_LOAD` must purge** (2026-11-03). The U1's pre-extrusion at the end of a
  swap no longer purges its own 20 mm, so the macro's purge is the swap's only one. The default
  macro purges 30 mm. A custom macro with no purge leaves the nozzle unprimed
  ([`configuration.md`](docs/configuration.md), "The lane swap's macros").
- **The installer runs ace2k's flasher as one file, `ace2k_flash.pyz`** (2026-10-20). A release
  whose ace2k has no `ace2k_flash.pyz` is refused, and nothing changes.
- **A load, an eject and a print need the lane's material** (2026-10-25). A lane's material comes
  from its spool's tag, or from Edit spool on the web page. The U1's load of a lane with no
  material rolls the lane back out of the head and fails. Set Edit spool for a spool without a tag.
- **Every G-code command is named `ACEK_*`.** See the entry below, under "Earlier changes since
  the release candidate".

### New

- **Mounting notes** in the README and in [`install.md`](docs/install.md#mounting): PTFE tubes
  with a 2 mm inner diameter, and the units turned on before the U1 or with it.
- **The installer handles several units** (2026-10-27). It blinks each unit's LEDs and asks for
  its name, asks which lanes feed each head, flashes the units one at a time, and writes each
  unit's `uid:`. `--update` adds or takes out a unit
  ([`install.md`](docs/install.md), "Several units").
- **`ACEK_SPLITTER_MEASURE HEAD=n`** (2026-11-03) measures how far a lane of a shared head must
  roll back to leave its splitter, and stages `headN_splitter_mm` for `SAVE_CONFIG`
  ([`commands.md`](docs/commands.md#acek_splitter_measure)).
- **The Print tab** (2026-10-26 to 2026-11-02). It plans a print from a file: the file's colors, a
  lane for each, and where to put each spool for the fewest swaps. It shows the swaps along the
  print on a timeline with zoom, and the print's progress while it runs.
- **The dryer's mode on the page** (2026-10-26): Manual, Humidity and During print. Humidity
  shows only with `unattended_drying: True`, and it opens a warning first. The page names the new
  dryer fault `lid`: "The heater stopped: the box did not warm up — is the lid open?"
- **The dryer's temperature follows the lanes' materials** (2026-10-26), from the tags or from
  Edit spool.
- **A temperature outside the range of the lane's material is warned about** (2026-10-26).

### Changed

- **A faster lane swap** (2026-11-02). A docked head takes the slicer's pre-heat, so it is hot
  when its swap starts. The swap loads at one temperature, and the first wait for temperature
  after it does not hold the head. A swap takes about 95 s.
- **The end-of-print unload pre-heats every head** (2026-11-02), in order.
- **`runout_source: unit` also refills a head that one lane feeds** (2026-10-30): the print
  pauses at the end of the spool, the head is unloaded, and Resume loads the new spool.
- **A spool's tag is read when its lane moves** (2026-11-02), with ace2k `v0.13.0`. A spool left
  in its bay keeps its tag across a Klipper restart (2026-10-31).
- **The docs, the installer's messages and the page are in American English** (2026-10-31).
- **Many small fixes** from the code reviews of the adapter, the installer and the page.

### Earlier changes since the release candidate

- **Editing an ace2k key and restarting no longer stops the U1** (2026-10-17). With ace2k
  v0.13.0, changing `laneN_insert_mv`, the encoder scale or the other ace2k keys no longer makes
  Klipper restart inside its process, the restart the U1's RFID reader fails
  ([`install.md`](docs/install.md), "Troubleshooting").

- **After an emergency stop, Klipper comes back by itself** (2026-10-17). ace2k now sends one
  `FIRMWARE_RESTART` at a start that meets a board still stopped from an emergency stop or a lost
  unit ([`install.md`](docs/install.md), "Troubleshooting").

- **After an emergency stop** (2026-10-17). [`install.md`](docs/install.md), "Troubleshooting",
  says what `MCU shutdown` or `Can not update MCU config as it is shutdown` at start means: a
  board still stopped from an earlier emergency stop or a lost unit, which neither the init
  script's restart nor turning the printer off and on clears for the units. `FIRMWARE_RESTART`
  does. "Restart" no longer says that Firmware restart fails on the U1: it does not load new `.py`
  files, and can fail right after a `SAVE_CONFIG`.

- **A spool put into a shared head's bay goes to the parking point** (2026-10-17). It was pulled
  in only about 40 mm (the grip), because the grip was the only load without the tag search, and
  the search could reach the splitter. At 40 mm the probe's roll back of 100 mm took it out of
  the unit. Now the adapter asks ace2k for the park (host interface 15): the load goes to the
  parking point (about 300 mm), reads the tag on the way, and does not search past it. The
  probe's roll back leaves the lane in the unit. A unit on an older image is gripped as before,
  with one console line ([`install.md`](docs/install.md), "During the print").

- **An eject of a short filament ends done, not in error** (2026-10-17). A lane holding a few
  hundred millimetres could leave its end past the unit's drive gear, under the bay's sensor: the
  unload ended `unload_incomplete`, and the eject said it failed and left the lane in error. Now
  that end clears the lane's error and says to take the filament out of the bay by hand
  ([`commands.md`](docs/commands.md), `ACEK_EJECT`). An unload that carried a whole move still
  unloads again, as before. It stays a failure when the unload spent its whole length, during a
  print or one of the U1's own flows, and while the head's sensor still sees that filament.

- **Restarting Klipper without a terminal** (2026-10-17). [`install.md`](docs/install.md),
  "Restart", now names the extended firmware's Firmware Config page (Troubleshooting, Restart
  Klipper), which runs the same command as the terminal, and says not to use the Restart and
  Firmware restart buttons of Fluidd or Mainsail, which restart Klipper inside its process: on the
  U1 that fails and does not load new `.py` files.

- Fixed: `ACEK_EJECT` could take a filament held in the head's gear for a free one. While the
  follow is on, the tube and the buffer between the unit and the head can hold slack. The eject's
  test rolled the filament back only 10 mm, which took up that slack and nothing more. The unit
  then tried to unload the filament, met the gear and stopped with `eject failed: stuck`. Now the
  test rolls back up to 80 mm (`eject_probe_mm`, from 20 to 150 mm). It stops as soon as the
  buffer plunger is pulled tight, which means the head holds the filament. Without a proven link
  to the unit, the test stays 10 mm long. When the head holds the filament, the adapter now feeds
  back the length of filament that came out, not the motor's travel. If your configuration sets
  `eject_probe_mm` below 20, the adapter uses 20 and prints a warning when Klipper starts. Update
  ace2k's host module with the adapter: the longer test needs its new `sensors_reports`.
- New: if the unit's unload still stops `stuck`, `motor_stalled` or `tangled` within the first
  150 mm, and the head's sensor still sees filament, the eject goes on by itself. It does not
  during a print or while the U1 runs its own load or unload on that head. It clears the lane's error, feeds the filament back, unloads the head on the U1 and then
  unloads the unit. The console says `the unload met the head's gear … — unloading the head on
  the U1`. This happens once per eject.

- **The follow is on at Klipper's start.** ace2k now turns the follow on for every lane with
  filament when Klipper starts, whatever the head holds. Before, a lane waited for a load or a
  print. A filament you insert later goes into the follow once the U1 has pushed it to the head.
  The adapter needs ace2k's host interface 8. With an older one it does not attach, and the
  console says `ace2k host interface older than 8`. Update ace2k's host module and the adapter
  together.
- A move you type on a lane in the follow, such as `ACEK_FEED`, now pauses the follow and turns
  it back on afterwards. The adapter takes that quietly. Nothing else changes on the U1: each
  lane has its own head, so `ACEK_LANE_ACTIVE` is never needed.
- Fixed: at Klipper's start the adapter could start the follow twice on one lane, then report
  `follow stopped by hand; left off` and leave that lane off. A stop the adapter or ace2k sends
  is no longer read as one by hand.
- Fixed: each line of the adapter appeared twice in `klippy.log`.

- **Breaking: every G-code command is now named `ACEK_*`.** The old `ACE_*` names are gone, with
  no alias. For example, `ACE_EJECT` is now `ACEK_EJECT` and `ACE_ADAPTER_STATUS` is
  `ACEK_ADAPTER_STATUS`. ace2k's own commands changed the same way (`ACE_FEED` is now
  `ACEK_FEED`). This leaves the `ACE_*` names free for other ACE modules. When you update, replace
  ace2k's host module, the adapter's `.py` files and the web page together. With an older ace2k
  host module the adapter does not attach, and the console says
  `ace2k host interface older than 8`. Then update your own
  macros and every line of your configuration that calls one of these commands. See "Updating"
  in [`docs/install.md`](docs/install.md#updating).

- The dryer's PLA preset is 45 °C for 6 h. It was 50 °C.
- The install guide no longer describes the burn-in logger: its section "The burn-in logger
  (optional)" and the logger's steps in the upgrade and removal sections are gone.

## v0.3.0-rc.1 — 2026-10-09

First public release (Release Candidate).

ace2k-u1 is the Snapmaker U1 side of ace2k. It lets one ACE 2 Pro unit work with the U1's own
filament flows when each of the four heads is fed directly by one lane of the unit:

- load, unload, the print-start feed and the print-end unload;
- runout and tangle detection;
- spool tags carried to the printer, and a web page (`/ace2k/`) showing the unit, its lanes, the
  dryer and a chart of the chamber.

The adapter supports exactly one unit: lane n feeds head n.

See [`docs/install.md`](docs/install.md) and [`docs/commands.md`](docs/commands.md).

The long-run print test (burn-in) is pending.
