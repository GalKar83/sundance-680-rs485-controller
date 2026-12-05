# Home Assistant side

Everything here runs in Home Assistant on top of the ESP's entities: helpers, automations,
scripts and the dashboard pages. It is the owner's complete working setup, exported from Home
Assistant's own files with the personal names replaced. Nothing in it is needed for the component
to work; take what you want.

> **Note:** the spa device has many diagnostic / raw-value entities. They are there on purpose while the project is in development, so that a bug report can include their output; see [the main README §12](../README.md#12-diagnostics-entities). You may hide or disable them.

- [`automations/`](automations) — one YAML file per automation (37; the optional power-measurement ones are in
  [`optional/`](optional/power-measurement)). Paste it into a new
  automation with *Edit in YAML*.
- [`scripts/`](scripts) — `spa_notify` (the quiet-hours notification queue), `spa_deliver_night_alerts_now` (sends the queue at once), the plan scripts
  `spa_plan_add`, `spa_plan_delete`, `spa_target_step` and `spa_light_toggle` (tap on the icon of the Light tile: Off -> High Speed Blend, any mode -> Off), and `spa_audio_control` (the Spa Audio previous / play-pause / next buttons;
  see [Spa audio](#spa-audio-who-is-connected-what-is-playing)).
- [`helpers/`](helpers) — the helpers the automations use: `input_boolean`, `input_button`, `input_number`,
  `input_text`, `input_datetime`, `input_select` and `counter` (create them in the UI with these
  options, or paste them into `configuration.yaml`), and `config_entry_helpers.yaml` with the template,
  utility-meter, integration and statistics helpers that the UI creates as config entries
  (`domain` = helper type, `options` = its settings; the `device_id` was removed — assign them to
  your own spa device).
- [`dashboard/`](dashboard) — the five pages: `hot_tub_view.yaml`, `hot_tub_settings_view.yaml`,
  `hot_tub_quiet_hours_view.yaml`, `hot_tub_plans_view.yaml`, `hot_tub_log_view.yaml` and `hot_tub_log_edit_view.yaml` (Spa Log calendar and its edit page; screenshots in the main README §4), and `hot_tub_setup_view.yaml`, the
  Setup page of the package install ([packages/README.md](packages/README.md)). They are *sections* views;
  add each to a dashboard with its raw configuration editor. The owner's outdoor weather block was
  left out of the Hot Tub page.
- **Spa Audio** (optional, Android Companion app): who is connected to the spa's Bluetooth audio and what is playing, with
  previous / play-pause / next buttons. It needs the helpers `input_text.spa_audio_bluetooth_mac`, three template sensors, the
  script `spa_audio_control` and one row on the Hot Tub page; see [Spa audio](#spa-audio-who-is-connected-what-is-playing)
  (a subsection of §4).
- [`optional/electricity-cost/`](optional/electricity-cost) — prices the spa's electricity in your own currency (flat price, solar / battery valued at the feed-in price, prices changing from a date, catch-up after the ESP was offline), with its own package, dashboard cards and README;
- [`optional/power-measurement/`](optional/power-measurement) — measuring the spa's power against
  the whole-house consumption, with a weekly phone summary. **Only relevant if you have a
  whole-house power sensor**, and then the entity names will differ; its own README explains it.
- The exports are taken as they are in the running system. Some helpers keep an older name in
  their storage id; the files use the entity id that the automations refer to. Notes on a few:
  `Spa Power` (template) is still used by the dashboard's power tile and the circulation
  measurement automation; the `House Load …` helpers belong to the optional power measurement, which needs a
  whole-house power sensor (they are in `optional/`);
  The earlier `Energy` integration (Spa Energy) was removed once the ESP counted energy itself
  (§3), so it is not in the export. The entry titled `Spa Energy Test` is **not** a test: it is the
  Energy Total meter (`sensor.sundance_spa_energy_total`) that the energy chart and the outage
  correction use; only its entry title is old.

Replace before use:

- `notify.mobile_app_your_phone` with your phone's notify action.
- `person.owner` and `device_tracker.owner_presence` with your person and presence entities.
- `sensor.load_power` with your whole-house power sensor. It is only used by the two optional
  power-measurement automations.

Entity IDs assume the ESP device is called `sundance-spa` / "Sundance Spa". The template helpers
are assigned to that device (the *Device* field in the helper's options), which is why their
entity IDs also start with `sundance_spa_`.

Contents

1. [Design rules](#1-design-rules)
2. [Helpers](#2-helpers)
3. [Electrical power and energy](#3-electrical-power-and-energy)
4. [Automations](#4-automations) (including [Spa audio](#spa-audio-who-is-connected-what-is-playing))
5. [Dashboard](#5-dashboard)
6. [Things learned the hard way](#6-things-learned-the-hard-way)
7. [Ideas not built yet](#7-ideas-not-built-yet)

---

## 1. Design rules

- **Quiet hours (default 23:00–06:30, set on the Settings page).** No spa notification reaches the phone at night.
  The window is the two time helpers `input_datetime.spa_quiet_hours_start` / `_end` (shown as *Quiet Hours Start / End*
  on the Settings page, with a status card); `binary_sensor.spa_quiet_hours` says whether it is on now. Never hard-code the hours.
  - *Information* goes through `script.spa_notify`, which queues it in
    `input_text.spa_night_alerts`. The queue is sent as one notification when the quiet hours end, or at once
    by tapping the status card (`script.spa_deliver_night_alerts_now`).
  - *Notifications Log* (Settings page, under *Notifications*): a logbook card of `input_button.spa_notifications_log` with every
    spa notification, marked *Sent*, *Held*, *Delayed* or *Not sent (quiet hours)*; it keeps up to 10 days, as far as the
    recorder history goes.
  - *Questions* (with Yes/No buttons) wait until the quiet hours end inside their own automation, so the
    buttons stay attached. The times they record are those of the event, not of the answer.
- **No long-lived state in waits.** Saving any automation reloads all automations and cancels
  every running wait. Anything that must survive (an open heating run, the start of a jet run) is
  kept in a helper. The automation is driven by triggers.
- **Unavailable is normal.** The spa is outdoors on Wi-Fi, and the ESP drops off for seconds to
  hours. Triggers use `not_from` / `not_to: unavailable`, or read their start time from a helper,
  so a blip in the middle of an event does not lose it or count it twice.
- **Notifications are in English**, with a unique `tag` per question. The answer's `clear_notification`
  removes the right one.
- **Event-driven, not polled.** The heating plans compute their start once and set a `time`
  trigger on an `input_datetime`; they are recomputed only when something they depend on changes
  (a plan, the water temperature, the Heat Rate, the ESP coming back). The reminders and their
  answers are separate triggers, so an HA restart does not lose a question.
- **The panel unit rules.** Everything the owner types or sees (plan temperature, "Set" answer,
  notices) is in the unit the panel shows (`sensor.sundance_spa_temperature_format`); the stored
  values and the climate entity stay in °C.
- **Change only what was asked.** A setting is sent to the spa only from an explicit pick on the
  dashboard or a notification answer, never to "sync" a value.

## 2. Helpers

### Storage helpers

| Entity | Type | Used by |
|---|---|---|
| `input_boolean.spa_session_merging` | toggle, `initial: false` | soak question: blocks a second question while follow-up runs are merged |
| `input_boolean.spa_panel_alert_sent` | toggle | panel-used-while-away: one alert per absence |
| `input_datetime.spa_in_use_since` | date + time | start of the current jet run; 1970-01-01 = none open |
| `input_text.spa_log_settings_last` | text, max 255 | Spa Log: the last logged value of each setting (JSON) |
| `input_text.spa_pending_session` | text, max 255 | soak question: the session still waiting for an answer (JSON), so an HA restart does not lose it; empty = none |
| `input_datetime.last_soak`, `input_datetime.last_shock` | date + time | end of the last soak / Shock |
| `input_datetime.spa_last_chemicals`, `input_text.spa_last_chemicals_added` | date + time, text max 100 | the last chemical added (pH+, pH-, Alkalinity+ or a typed name) and when |
| `input_datetime.spa_last_stick_test` | date + time | the last water test with a stick (test strip) |
| `input_select.spa_reminder_shock_days`, `…_bromine_days`, `…_stick_test_days`, `…_filter_rinse_days` | dropdown, days (1–30, 1–14, 1–30, 7–90; default 8, 4, 10, 30) | the *Reminders* section of the Settings page: days from the last time until the reminder starts |
| `input_select.spa_reminder_time` | dropdown, half hours outside the spa quiet hours (06:30–22:00 with the default 22:30–06:30), default 08:00 | the *Reminders* section: the time of day the four reminders are sent; the list is cut to the hours notifications can be received by `Spa - Reminder times follow the quiet hours` (when the quiet hours change and at HA start; a time that falls inside them moves to their end, with a phone notice) |
| `input_datetime.last_rinse_filter` | date + time | when the spa came back on after the last power cut answered "Yes, rinsed" |
| `input_datetime.last_replacement_filter_date`, `…_clearray_bulb_date`, `…_water_date` | date | date of the counter reset answered "Yes, replaced" |
| `counter.spa_soaking_sessions_total`, `counter.spa_shock_total` | counter | number of soaks / Shocks |
| `counter.spa_bromine_additions_total` | counter | number of bromine additions (the phone *Yes*, or a date typed by hand, see *Reminders*) |
| `input_select.spa_history_metric` | Energy (kWh) / Heater time (h) / Heater runs / Pump 1 time (h) / Pump 2 time (h) / Soaks / Soaking time (min) | the *Show* dropdown of the Statistics section of the Hot Tub page |
| `calendar.spa_log` | Local Calendar integration (optional) | the permanent log of Shocks, chemicals, stick tests, bromine, filter rinses and replacements (see *Reminders*) |
| `input_number.spa_soaking_minutes_total`, `input_number.spa_maintenance_minutes_total` | box, 0–100000000, step 0.1, min | total minutes (maintenance = every session answered *Maintenance*, Shock or chemicals) |
| `input_text.spa_last_heating` | text, max 100 | "34.0 → 35.0 °C · 31 min · 30/10 04:36" |
| `input_text.spa_heating_run_data` | text, max 60 | open heating run `start_ts;min;max` (empty = none) |
| `input_text.spa_temp_last_drop` | text, max 60 | last temperature drop `ts;temp` |
| `input_text.spa_night_alerts` | text, max 255 | notifications queued in the quiet hours |
| `input_text.spa_decoder_seen` | text, max 255 | keys already reported by the raw-decoding automation |
| `input_select.spa_set_lock` | Off / Access Lock / Temperature Lock / Settings Lock / Service Lock | the Lock dropdown on the Settings page (see *Locks* below) |
| `input_datetime.spa_quiet_hours_start`, `input_datetime.spa_quiet_hours_end` | time only | the quiet hours, set on the Settings page |
| `input_datetime.spa_last_service_lock_end` | date and time | when the last Service Lock (5+ min) ended |

### Template helpers (sensor; assigned to the Sundance Spa device)

| Name → entity | State template | Unit / class / state class |
|---|---|---|
| Power → `sensor.sundance_spa_power` | see [§3](#3-electrical-power-and-energy); availability `{{ is_state('binary_sensor.sundance_spa_status', 'on') }}` | W / power / measurement |
| Soaking Time Total → `sensor.sundance_spa_soaking_time_total` | `{{ states('input_number.spa_soaking_minutes_total') \| float(0) }}` | min / duration / total_increasing |
| Maintenance Time Total → `sensor.sundance_spa_maintenance_time_total` | `{{ states('input_number.spa_maintenance_minutes_total') \| float(0) }}` | min / duration / total_increasing |
| Soaking Count Total → `sensor.sundance_spa_soaking_count_total` | `{{ states('counter.spa_soaking_sessions_total') \| int(0) }}` | – / – / total_increasing |
| Shock Count Total → `sensor.sundance_spa_shock_count_total` | `{{ states('counter.spa_shock_total') \| int(0) }}` | – / – / total |
| Bromine Count Total → `sensor.sundance_spa_bromine_count_total` | `{{ states('counter.spa_bromine_additions_total') \| int(0) }}` | – / – / total |
| Last Soak, Last Shock, Last Rinse Filter → `sensor.sundance_spa_last_…` | `{% set d = states('input_datetime.last_soak') %}{{ as_datetime(d).strftime('%d/%m/%Y %H:%M') if d >= '2000' else none }}` | text |
| Last Replacement Filter / ClearRay Bulb / Water Date → `sensor.sundance_spa_last_replacement_…_date` | same with `'%d/%m/%Y'` on `input_datetime.last_replacement_…_date` | text |

The date sensors only exist to show a date in DD/MM/YYYY format on the dashboard. They show
nothing until the first date is recorded.

Two template **binary sensors** (also in `config_entry_helpers.yaml`):

- `binary_sensor.spa_quiet_hours` — on while now is inside the quiet hours (the window may cross midnight).
- `binary_sensor.spa_unmapped_alert_bits` — on while one of the status bits `f10` 0–3 or 5 is set. Kept as a diagnostic only: bit 5 turned
  out to mean "ClearRay counter at 0" during a scheduled cycle (main README §6), so it no longer drives a banner. The spa's alerts and faults
  come from `sensor.sundance_spa_alert` (the ESP's Alert text sensor).

### Heating plans, reminders and settings (added 3–6 Nov)

| Entity | Type | Used by |
|---|---|---|
| `input_text.spa_plan_1` … `_5` | text, max 60 | one heating plan each: `R|S;temp_c;HH:MM;once|daily|weekday digits (Mon=0…Sun=6);YYYY-MM-DD or -`. R = ready by, S = start heating. Empty = free slot |
| `input_boolean.spa_plan_1_on` … `_5_on` | toggle | pauses a plan without deleting it |
| `input_select.spa_plan_mode` / `spa_plan_repeat` | dropdown | the "Add a plan" form: Ready by / Start heating; Once / Daily / Chosen days |
| `input_select.spa_plan_temperature` | dropdown | the form's temperature in the panel unit (18.0–40.0 °C in halves, 65–104 °F) |
| `input_boolean.spa_plan_sun` … `_sat` | toggle | days for "Chosen days" |
| `input_datetime.spa_plan_when` | date + time | the form's time; `input_text.spa_plan_when_auto` remembers the value the automation last wrote |
| `input_datetime.spa_plan_next_start` / `spa_plan_ready_check` | date + time | the stored heating start and the ready-by check of the next plan (time triggers) |
| `input_text.spa_ready_by_state` | text, max 100 | the running plan: `plan_ts;previous setpoint;target;phase;ref_ts` (phase heat / warned / asked / done) |
| `input_text.spa_ready_notified` | text, max 20 | plan_ts already announced as ready |
| `input_text.spa_plan_previous_heater_mode` | text, max 10 | Eco / Day to restore after a plan switched the mode to Auto |
| `input_number.spa_heat_rate`, `input_number.spa_ready_by_margin` | box | learned heating rate (°C/h) and safety margin (min) |
| `input_datetime.spa_last_bromine` | date + time | last bromine addition (reminder every 4 days) |
| `input_datetime.spa_previous_soak` | date + time | the soak before the last one (shown on the page as *Previous Soak*) |
| `input_datetime.spa_last_power_cut` | date + time | when the spa last lost power (outage automation) |
| `input_select.spa_set_pf_start` / `_filter_change` / `_clearray` / `_water_refresh` | dropdown | the settings page dropdowns; their options are rebuilt from the spa's grid |
| `sensor.spa_next_plan`, `sensor.spa_water_f`, `sensor.spa_target_f` | template | text of the next enabled plan for the page; water and target in °F for the °F variants of the cards |

Scripts: `script.spa_plan_add` (first free slot; refuses with a persistent notification when there
is no free slot, a one-off is in the past, or no day is chosen), `script.spa_plan_delete(slot)`,
and `script.spa_target_step` (the −/+ on the Temperature row: one panel step in the panel unit).

### Run-time counters (utility_meter on the ESP totals)

Since p29 the ESP counts the on-times itself (main README §4). The *Today* counters are **daily
utility meters** on the ESP's Total Time sensors, *Week* and *Month* are utility meters on the same
totals, all with *always available* on. (Before p29 `history_stats` counted today's on-time from
the recorder, from `{{ today_at() }}` to `{{ now() }}`; that is the table below, the entity IDs
are unchanged.) A meter whose source returns from `unavailable` adds the difference, so a Wi-Fi
drop does not lose time.

| Today (history_stats) | Source, state | Type | Week / Month meters |
|---|---|---|---|
| Pumps Time Today | `binary_sensor.sundance_spa_pumps_running`, on | time | Pumps Time Week / Month |
| Pump 1 Time Today | `binary_sensor.sundance_spa_pump_1_running`, on | time | Pump 1 Time Week / Month |
| Pump 2 Time Today | `binary_sensor.sundance_spa_pump_2_running`, on | time | Pump 2 Time Week / Month |
| Heater Time Today | `binary_sensor.sundance_spa_heater`, on | time | Heater Time Week / Month |
| Heater Count Today | `binary_sensor.sundance_spa_heater`, on | count | Heater Count Week / Month |
| ClearRay Bulb Time Today | `sensor.sundance_spa_clearray_bulb`, `On` | time | ClearRay Bulb Time Week / Month |

**Soaks, Shock, Bromine, stick tests and filter rinses are counted from the Spa Log**: Soaking Count / Time, Shock Count, Bromine
Count, Stick Test Count and Filter Rinse Count Today / Week (from Sunday) / Month (and Stick Test / Filter Rinse Count Total) are template helpers (on the
Sundance Spa device) that read the counts which `sensor.spa_log_recent` (`helpers/spa_log_recent_template.yaml`) counts
from the entries of the whole calendar (soaking time = each Soak entry
from start to end), and `counter.spa_soaking_sessions_total`, `input_number.spa_soaking_minutes_total`,
`counter.spa_shock_total` and `counter.spa_bromine_additions_total` are set to the totals by
`spa_log_updates_the_last_dates` (their only writer; the Total sensors have state class `total`, so they may go down). An entry added by hand in the calendar
counts, a deleted one is taken off, an entry for an earlier day counts on that day.

Meter cycles:

- **Daily** for "Today".
- **Weekly with offset 6 days** for "Week". HA's weekly cycle starts on Monday, and the offset
  moves the reset to Sunday 00:00, the first day of the week here.
- **Monthly** for "Month".
- **Always available** is on for all of them, so a short ESP outage doesn't blank the tiles.

Pump 1 includes circulation (Jet 1's low speed), so in practice Pump 1 ≈ Pumps − Pump 2. The
ClearRay counter is the same as Pump 1 (the bulb runs whenever the Jet 1 pump does), and is kept
in case that turns out not to be so.

## 3. Electrical power and energy

> **Since p29 the ESP does this itself** (Electrical Power, Energy Counter, the Total Time sensors).
> The Energy Today / Week / Month / Year / Total meters are utility meters on the ESP's Energy
> Counter, which keeps counting while Home Assistant is away. The template and integration below
> are the earlier Home Assistant-side version: the Spa Energy integration has been removed, and the
> Spa Power template is kept only for the dashboard's power tile and the optional measurement; the
> Wi-Fi-drop correction in §4 still uses the same schedule model.

The spa does not report power. `sensor.sundance_spa_power` multiplies what is running by the power
values on the spa device: the six **Power …** numbers of the ESP (*Configuration* on the device
page; they are kept in the ESP's flash). Defaults and how they were found are in the main README
§11.

```jinja
{% set p1 = is_state('binary_sensor.sundance_spa_pump_1_running', 'on') %}
{% set p1_high = is_state('switch.sundance_spa_jet_1', 'on') %}
{% set p2 = is_state('binary_sensor.sundance_spa_pump_2_running', 'on') %}
{% set heat = is_state('binary_sensor.sundance_spa_heater', 'on') %}
{% set light = states('sensor.sundance_spa_light_status') not in ['Off', 'unknown', 'unavailable'] %}
{% set ctrl = states('number.sundance_spa_power_controller') | float(15) %}
{% set uv = states('number.sundance_spa_power_clearray') | float(20) %}
{% set lt = states('number.sundance_spa_power_light') | float(5) %}
{% set circ = states('number.sundance_spa_power_circulation') | float(370) %}
{% set jet = states('number.sundance_spa_power_jet_pump') | float(1630) %}
{% set heater = states('number.sundance_spa_power_heater') | float(2700) %}
{{ (ctrl + ((jet + uv) if p1_high else (circ if p1 else 0)) + (jet if p2 else 0)
   + (heater if heat else 0) + (lt if light else 0)) | round(0) }}
```

How the formula counts the loads:

- **Pump 1 at high** (the Jet 1 switch) = Jet Pump + ClearRay.
- **Pump 1 at low** = Circulation. The Circulation value is measured with the bulb on, so it
  already includes the ClearRay.
- **Pump 2** = Jet Pump.
- **Both jets during a filter cycle** count the same as both jets at any other time: Jet 1 at
  high replaces circulation, it is not added to it.

The chain from power to energy:

1. **Spa Energy.** An *Integration* (Riemann sum) helper on the power sensor gives
   `sensor.sundance_spa_energy` in kWh. Method *left*, precision 3, **max sub-interval 1 min**.
   The power only changes when something switches, so without the sub-interval no value is
   written for hours. With 5 min, an hour's energy spilled into the next hour, and a blip lost
   the rest of the interval.
2. **Energy Today / Week / Month / Year.** Utility meters on Spa Energy. Week resets on Sunday.
3. **Energy Total.** `sensor.sundance_spa_energy_total` is a utility meter on Spa Energy with
   **no cycle**.
   - **Why it exists:** it is what the bar chart and the outage correction use. A utility meter
     can be moved with `utility_meter.calibrate`, and an integration sensor cannot. The outage
     correction needs to move it (§4).
   - **Migrating an existing install:** copy the integration sensor's long-term statistics into
     the meter's, then calibrate the meter once so its state continues from the copied sum.
4. **Statistics.** Long-term statistics (hourly rows, kept forever by default) are what the bar
   chart shows. Year-over-year comparisons come from there too, not from the 10-day state
   history.

## 4. Automations

| File | What it does | Notes |
|---|---|---|
| `spa_track_in_use_start` | stores the start of a jet run in `input_datetime.spa_in_use_since` | the soak question reads it |
| `spa_ask_soaking_or_maintenance` | after a jet run of 5+ min, asks *Soaking / Maintenance / Soaking (edit time)*; Maintenance then asks *Shock / Chemicals / Other* (through `script.spa_session_question`) | details below |
| `spa_resume_session_question_after_restart` | HA start with a question still waiting | sends the same question again (same notification tag), so its buttons work after a restart |
| `spa_ask_filter_bulb_water_replaced` | when a service counter is reset at the panel, asks whether the item was replaced | sets the Last Replacement date only on Yes |
| `spa_after_esp_outage` | after the ESP was offline: power cut → filter-rinse question; Wi-Fi drop → adds the estimated energy | details below |
| `spa_record_last_heating` | "lowest → highest °C · minutes · start" of each heating run | stateless, see §1 |
| `spa_decoder_notice` | forwards the ESP's Decoder Notice | through `spa_notify` |
| `spa_notifications_log` | writes every spa notification sent to the phone into the *Notifications Log* | what the quiet hours hold, delay or drop is logged by `spa_notify` and the asking automations |
| `spa_deliver_night_alerts` | sends the held queue when the quiet hours end | also on HA start, if HA was down then |
| `spa_lock_dropdown_follow_the_spa` / `send_a_change` | the Lock dropdown shows the spa's lock and sends a pick through `select.sundance_spa_lock_setting` | see *Locks* below |
| `spa_after_a_service_lock_filter_rinsed` | after a Service Lock of 5+ min: "Did you rinse your filter?" (Rinsed / Replaced / No) | *Replaced* only when the Filter Change counter is at 0; stores the end time for the replaced question |
| `spa_service_counter_reached_0` | phone notice when Filter Change, ClearRay or Water reaches 0 (`Change Now`) | through `spa_notify`, so held in the quiet hours |
| `spa_error_alert` | phone notice when `sensor.sundance_spa_alert` shows a fault or `Unknown error (code N)` (not one of the three reminders), and when it is gone; the text includes the same explanation as the dashboard banner and a tap opens the Hot Tub page | through `spa_notify` (optional `url` field); see *Alerts* |
| `spa_water_temperature_alert` | phone notice when the water is 1.5 °C or more below the target (the heater should have started) or 2 °C or more above it (open the cover); fires when the water temperature crosses the limit, so a changed target does not fire it; at most once an hour; a tap opens the Hot Tub page | through `spa_notify`, so held in the quiet hours |
| `spa_power_measurement_circulation`, `spa_power_measurement_jet_pump`, `spa_power_measurement_weekly_summary` | optional (`optional/power-measurement/`): measure circulation / jet power from the house load, log each result, and send a weekly summary to the phone | never change the settings, only measure and report |
| `spa_panel_used_while_away` | alerts once per absence when someone presses a panel button | the Panel Button entity sees only physical presses |
| `spa_raw_decoding_values_changed` | optional, diagnostic: reports unknown status values once | only while the raw entities exist |
| `Spa - Heating plans` | runs the plans of the Scheduled Plans page | details below |
| `Spa - Heating plans: ready notice` | phone notice "Spa ready" the moment the water reaches a running plan's target | once per plan |
| `Spa - Ready by: ask what next` | after the plan: back to the old set point, keep, or type a new one | details below |
| `Spa - Plan form: When stays in the future` | keeps the form's time at the earliest possible moment | one-off plans only |
| `Spa - Plan temperature follows the panel unit` | swaps the form's temperature list between °C and °F | also at HA start |
| `Spa - Settings dropdowns: follow the spa` / `send a change` | the settings page dropdowns show the spa's value and send a pick through the ESP's number controls | details below |
| `Spa - Bromine reminder` | at its Reminders time (default 08:00), from 4 calendar days (Reminders dropdown) after the last addition | Yes / No buttons; Yes also counts and logs the addition |
| `Spa - Shock reminder` | at its Reminders time (default 08:00), from 8 calendar days (Reminders dropdown) after the last Shock | Done / Not yet |
| `Spa - Stick test reminder` | at its Reminders time (default 08:00), from 10 calendar days (Reminders dropdown) after the last stick test | Tested / Not yet |
| `Spa - Filter rinse reminder` | at its Reminders time (default 08:00), from 30 calendar days (Reminders dropdown) after the last rinse | Done / Not yet |
| `spa_count_manual_shock_date` / `spa_count_manual_bromine_date` | a date typed by hand into *Last Shock* / *Last Bromine* adds one to the Shock / bromine count and is logged to `calendar.spa_log` | waits 2 minutes after the last change (restart mode), so the date and time picker counts once; changes made by automations have no user and are ignored |
| `script.spa_session_question` | started by the soak question (and again after a restart) | asks the questions and records the answer; keeps the session in `input_text.spa_pending_session` until answered |
| `script.spa_add_chemicals` | tapping *Last Chemicals* opens it: pick pH+ / pH- / Alkalinity+ / Other (typed) and the time (empty = now); logs it like the phone answer and moves Last Chemicals and the stick test date | the manual way to record a chemical |
| `spa_log_updates_the_last_dates` | an entry in the Spa Log newer than the matching Last date (added or moved by hand in the calendar) moves that date forward: Soak (end; old one to Previous Soak), Shock, Bromine, Stick test, Chemicals (with its name), Filter rinse, Filter / ClearRay bulb / Water replaced | never moves a date back; also sets the Shock / Bromine counters to the number of entries in the log (added by hand: counts; deleted: taken off); reads `sensor.spa_log_recent` |
| `spa_log_manual_stick_test_date` | a date typed by hand into *Last Stick Test* is logged to `calendar.spa_log` as *Stick test* | 2-minute wait after the last change, restart mode; automation changes are ignored |
| `spa_log_rinse_and_replacement_dates` | one `calendar.spa_log` event for each filter rinse and each real filter / ClearRay bulb / water replacement | follows the four dates, which are only set by an answer or by hand, never by a counter alone; 2-minute wait, an unset 1970 date is ignored |

### Heating plans

Plans live in `input_text.spa_plan_1…5` and are added from the **Scheduled Plans** page. A plan has
a mode, a target temperature, a time and a repeat:

- **Ready by** — the water should be at the target at the plan time. Heating starts at
  `plan time − ((target − water) / Heat Rate + margin)`. If the water is still more than 0.4° short
  at the plan time, one *Spa not ready yet* notice gives the temperature now and the expected
  minutes left.
- **Start heating** — heating starts at the plan time.
- **Repeat** — Once, Daily, or chosen weekdays. Repeating plans stay until deleted. A one-off
  plan leaves the list when its plan time has passed **and** the water has reached the target
  (whichever is later); one that never started (ESP offline) is removed 10 minutes after its time.
  A plan can be switched off without deleting it; turning it off does not stop a heating that has
  already started.
- **The heating itself** is a set point change (`climate.set_temperature`); the spa's thermostat
  does the rest. If Heater Mode is **Eco or Day**, which only let the heater run in part of the day
  (main README §11), the automation switches it to **Auto** for the plan, remembers the old mode
  in `input_text.spa_plan_previous_heater_mode`, and the question below restores it.
- **Event-driven.** The next plan within 8 days is recomputed whenever a plan changes, the water
  temperature moves (every 0.5 °C / 1 °F), the Heat Rate or margin changes, HA starts or the ESP
  comes back. The start is stored in `input_datetime.spa_plan_next_start`; a `time` trigger on
  that helper starts the heating exactly then. (An earlier version polled every 5 minutes.)
- **Heat Rate** is learned by `Spa - Record Last Heating`: after a heating of at least 20 minutes
  and 1°, `new = 0.7 × old + 0.3 × measured`. Because it covers whole runs, the thermostat
  overshoot (main README §11) is already in it.
- **Notices** (through `script.spa_notify`): *Spa heating* ("Heating from 34.5°C to 35.5°C for 15:30,
  about 25 min of heating"), *Spa not ready yet*, *Spa ready*. All use the panel unit.

**Ask what next.** When a soak is recorded after a plan (from one hour before the water should be
ready), or two hours after it should have been ready if nobody soaked, the phone asks *Back to
<previous>, keep <target>, or set a new temperature?*. "Set" opens a text field in the panel unit
(whole °F 65–104 or °C 18–40 in halves) and re-asks, up to five rounds, after an invalid value.
Not in the quiet hours (asked at 06:30); no answer within 12 h changes nothing.

**Plan form.** The form's *When* is kept at the earliest possible moment for one-off plans: now for
*Start heating*, now + (target − water) / Heat Rate for *Ready by*. An untouched form follows that
time; a later time chosen by the owner is left alone until it is overtaken.

### Settings dropdowns

The Settings page offers the discrete settings as dropdowns (not sliders): Primary Filter start
hour (00:00–23:00), Filter Change (Off, 10–180 days in tens), ClearRay (Off, 10–360 in tens and
365), Water Refresh (Off, 30–180 in steps of 30). `follow the spa` keeps each dropdown on the value
read from the spa (hourly, and on every change); a current value off the grid, such as 141 days or
`Change Now`, is put at the top of its list. `send a change` calls `number.set_value` on the
matching ESP control when the dropdown is set to a different grid value; the ESP walks the menu
(main README §10), and a failed change makes the dropdown return to the old value because it
follows the read-back. Primary Filter cycles and duration, Heater Mode and the temperature format
are plain ESP selects shown on the page.

### Locks

The Settings page has a **Lock** dropdown (`input_select.spa_set_lock`) with the same names as the ESP's Lock sensor.
`follow the spa` keeps it on `sensor.sundance_spa_lock`; `send a change` (only for a pick made by a person) calls
`select.sundance_spa_lock_setting`, and puts the dropdown back on the real lock if the spa has not taken it within 120 s.
Off releases any lock, including a Service Lock, which also ends by itself after 2 hours.
There is no confirmation question, on purpose.

While a lock is on, the controls it blocks are **greyed out** on the Hot Tub and Settings pages (a grey, non-tappable twin
of the card is shown instead, selected by the card's `visibility` on `sensor.sundance_spa_lock`): Temperature Lock — the
temperature card and −/+; Access and Service Lock — also Jet 1, Jet 2, Manual circulation and the light; Settings, Access
and Service Lock — the settings, *Sync Clock* and *Read Settings*. The ESP also refuses these commands at once
(a Decoder Notice such as `Temperature not changed: Temperature Lock is on`), and a heating plan that starts under a lock
sends a phone notice instead of failing silently. A **Temperature or Settings Lock is released when a plan's heating starts** (kept in
`input_text.spa_plan_previous_lock`) and put back by *Ready by: ask what next* after the plan; an Access or Service Lock is never
released automatically, the plan then sends the "Spa heating plan blocked" notice. After a Service Lock the filter-rinse question is asked
(`spa_after_a_service_lock_filter_rinsed`), because a Service Lock replaces switching the spa off for filter work.

### Alerts

A red banner at the top of the Hot Tub page shows while a service counter is at 0 (`Change Now` — filter, ClearRay bulb,
water); it disappears when the counter is reset. The phone notice for a counter at 0 is `spa_service_counter_reached_0`.

A second red banner, **Spa error**, shows while `sensor.sundance_spa_alert` reports a fault or `Unknown error (code N)` (not
`None` or one of the three reminders), with a sentence explaining what it means; the texts come from the 680 manual and the
Jacuzzi / Prolink error table, and only codes 1, 2 and 3 are confirmed on a real spa. The automation `spa_error_alert` sends a phone
notice when such an error appears and when it is gone (through `spa_notify`, so held in the quiet hours). The raw-decoding
automation still reports a new unknown status value once.

### Reminders

Four daily reminders, all at one time picked in the *Reminders* section of the Settings page
(`input_select.spa_reminder_time`, half-hour steps outside the spa quiet hours, default 08:00); they go out 15 seconds apart
(bromine +0 s, Shock +15 s, stick test +30 s, filter rinse +45 s), so they arrive one after the other, each with phone buttons that are their own triggers. The number of days of each is a
dropdown in the *Reminders* section of the Settings page (`input_select.spa_reminder_*_days`); the defaults are below.

| Reminder | Asks when | Buttons | Moves the date |
|---|---|---|---|
| Bromine | 4 or more calendar days after `input_datetime.spa_last_bromine` (or never) | Yes / No | Yes sets it to now, adds one to the bromine count and logs it |
| Shock | 8 or more calendar days after `input_datetime.last_shock` | Done / Not yet | Done sets it to now, adds one to the Shock count and logs it; a Shock recorded by the soak/maintenance question also moves it and clears the question |
| Stick test | 10 or more calendar days after `input_datetime.spa_last_stick_test` | Tested / Not yet | Tested sets it to now and logs it; a chemical recorded by the soak/maintenance question also moves it (chemicals are added only after a test). The reminder is the minimum: after adding a chemical you test again as needed |
| Filter rinse | 30 or more calendar days after `input_datetime.last_rinse_filter` | Done / Not yet | Done sets it to now; the power-cut rinse question and a manual edit also clear it |

Not yet, No, or no answer: asked again the next morning. The dashboard shows each *Next* date.

**Counting and logging by hand.** A date typed into *Last Shock* or *Last Bromine* on the Hot Tub page also adds one to the matching count,
2 minutes after the last change; the Today / Week / Month counters count at that moment, so a date from an earlier day is still counted as now.
**Spa Log** (optional): every Shock, chemical, stick test and bromine action, and each recorded filter rinse and real replacement
(filter, ClearRay bulb, water), is also written as an event to a Local Calendar called `Spa Log` (`calendar.spa_log`), with the date and
time as entered. The calendar is a file that is never purged, so the exact times survive the 10-day detailed history of the recorder; the
counters themselves are kept as long-term statistics (hourly, forever). Without the calendar everything else works (the calendar
actions are `continue_on_error`).

**More in the Spa Log** (needs [Spook](https://github.com/frenck/spook) for `calendar.delete_event`, used to move entries that are still ahead):
- **Settings** that held for 5 minutes: Heater Mode, Primary Filter Start / Cycles / Duration, Temperature Unit, Lock and the target
  temperature (`Spa - Log settings changes`, entry `Heater Mode: Auto → Eco` at the time of the change; a value tried and put back
  within 5 minutes is not logged; the last logged values are kept in `input_text.spa_log_settings_last`).
- **Panel messages** at the moment they appear (`Spa - Log panel messages`): `Error: <name>`, or `Panel: Change Water` for the three
  service reminders; once per appearance.
- **Coming heating plans** (`script.spa_log_sync_heating_plans`): every enabled plan for the next 31 days as an all-day entry with the
  time in the name (`Heating plan · 38° ready by 07:00`), each day of a daily plan; deleted, switched off or changed plans leave the coming days at once, past entries stay.
- **Coming service dates** (`script.spa_log_sync_due_dates`): `ClearRay bulb due`, `Water refresh due`, `Filter change due` as all-day
  entries on today + the remaining days; they move when a counter is reset.
- **Planned bromine and Shock** (`script.spa_log_sync_planned_bromine_and_shock`): all-day `Bromine due` / `Shock due` on the
  day their reminder starts; deleted when it is done (the Last date moves) and the next one written; one whose time passed
  stays until done.
All coming entries are all-day, so the calendar shows them as blocks, apart from what already happened (dots).
All three are run by `Spa - Log keeps future plans and due dates`.

### Soaking or maintenance

The point is to count real soaks, and to tell them apart from runs for adding chemicals. After a
jet run of 5+ minutes ends, the automation waits 5 minutes:

- **Follow-up runs.** Another run of any length that starts within 5 minutes belongs to the same
  session (up to 6 runs). You often stay in the water between runs, so the session lasts from
  the first start to the last end, gaps included. The 5-minute wait itself is not added.
- **Short runs.** A run under 5 minutes that is not a follow-up is not asked about.
- **"Soaking (edit time)"** opens a text field for the minutes you actually spent in the water.
  It accepts digits only, 1–300. Anything else re-asks with the same notification.
- **Maintenance** adds the minutes to the maintenance time and asks what was added: *Shock*, *Chemicals*
  (then *pH+ / pH- / Alkalinity+*) or *Other* (a text field for the name). One chemical per session.
  Shock counts and moves *Last Shock*; a chemical moves *Last Chemicals* and the stick test date. Each is
  logged to the Spa Log (`Shock`, `Chemicals: pH-`, ...); no answer to this second question logs `Maintenance`.
  A soak is logged too, as `Soak · 20 min` from its start to its end.
- **No answer within 12 h** counts the session in neither total.
- **An HA restart does not lose the question.** The session waits in `input_text.spa_pending_session`;
  at HA start `spa_resume_session_question_after_restart` sends the same notification again (after 30 s),
  and its buttons work. If *Maintenance* was already answered, only the second question comes back.
  A session older than 20 h is dropped.
- **The start time comes from the helper, not the trigger.** The trigger is "in use → off" from
  any state, and the run start is read from `spa_in_use_since`. A Wi-Fi blip just when the jets
  stop (on → unavailable → off) once made the question disappear, because a `from: on` trigger
  never fired. `spa_session_merging` stops the run that ends inside a session from asking
  separately. It has `initial: false`, so it is cleared on every HA start.

### After an ESP outage: power cut or Wi-Fi drop

When the ESP comes back after a minute or more offline, there are two possibilities. Either the
spa itself had no power, or only the Wi-Fi dropped. The ESP restarting proves nothing, because
the ESP is powered by the spa and also reboots on its own.

**How the spa clock tells them apart.** Every spa power cut resets the spa date to
**01/01/2014** and the time to 00:00. After a reconnect:

- **~80 s:** the date arrives.
- **~2 min later:** the ESP's automatic clock sync corrects the date and time. It needs HA's
  time, so it cannot run before the reconnect.

The automation waits up to 3 minutes for the date, which is long enough to read it before it is
corrected.

**Power cut (date 01/01/2014):**

- Asks *Did you rinse your filter?*, but only if the spa was off 5+ min and came back on outside
  the quiet hours.
- On Yes, `last_rinse_filter` is set to the time the spa came back on (now minus the spa clock
  reading).
- No energy is added.

**Wi-Fi drop (date correct).** Since p29 the ESP kept counting during the drop, so the *total* is
already right when it reconnects: the ESP's Energy Counter is the truth. What is wrong is only
*when* it was spent: the jump lands in the reconnect hour. The automation therefore waits for a
fresh Energy Counter, takes `x = counter now − the last 5-minute statistics row before the drop`
and spreads the part it can explain, `scale × estimate` with `scale = min(1, x / estimate)`, back
over the past hours; the rest stays in the reconnect hour. The meters for today, week, month and
year get the part before their last reset removed. The estimate is the schedule model below. (The
ESP also publishes *Energy Last 24 Hours*, which could give the real hours; see §7.) The estimate
goes minute by minute through the outage:

- controller always;
- circulation inside the Primary Filter cycles (Start, Cycles and Duration as read from the spa);
- one jet pump during the daily 1-minute cleanup at the first cycle start + 1 min;
- nothing for heating or manual use, which cannot be known.

The minutes are grouped by hour, then:

1. **Hourly statistics.** The recorder writes **no hourly row at all** while the source sensor is
   unavailable. Missing hours get a new row with `recorder.import_statistics`: the sum from the
   hour before plus the (scaled) estimate so far. Existing rows get the estimate up to their hour,
   and the last completed hour gets all of it.
2. **Meters.** `utility_meter.calibrate` moves Today, Week, Month and Year by the part that
   belongs to the time before their last reset. Step 1 alone does not stick (§6).
3. A logbook line records the outage and the kWh moved.

Not tested on a real drop since the rewrite.

The schedule is read from the spa at the time of the outage, so a changed filter schedule is
followed automatically.

### Spa audio (who is connected, what is playing)

The spa's Bluetooth audio system is powered from the controller board but reports nothing on the
RS-485 bus (and its connection is invisible to a nearby ESP32: a classic Bluetooth audio link is
not a BLE advertisement, and phones use random addresses). So the phones report it themselves,
with the Home Assistant Companion app on Android:

1. In each phone's app: *Settings → Companion app → Manage sensors* → enable **Bluetooth
   connection** (Nearby devices permission) and **Media session** (Notification access).
2. `input_text.spa_audio_bluetooth_mac` holds the **MAC address** of the spa's audio system (not the
   name, which can be renamed), e.g. `AA:BB:CC:DD:EE:FF`. The Bluetooth connection sensor lists its
   connected devices as `"AA:BB:CC:DD:EE:FF (name)"`; connect once and read the address there.
3. Two template binary sensors, one per phone (*Spa Audio Person 1 / Person 2 Connected*), are on
   when the MAC is in that phone's `connected_paired_devices`.
4. *Spa Audio* (template sensor) gives `Person 1`, `Person 2` or `Not connected` (the one that
   connected last if both are).
5. *Spa Audio Now Playing* reads that person's **Media session** sensor, which keeps one set of
   attributes per app (`title_<package>`, `artist_<package>`, `playback_state_<package>`): it takes
   the app that is playing, otherwise the first, and gives `Title – Artist` (or `Paused: …`). This
   covers any app that publishes a media session (Spotify, YouTube, YouTube Music, podcasts).

The Hot Tub page shows one row, *Spa Audio*, under *Current Status*: the person and what is playing.
While someone is connected, three buttons under it (previous, play/pause, next) call
`script.spa_audio_control`, which sends the Companion app's media command (`notify` with
`message: command_media`, `media_command: play|pause|next|previous`, `media_package_name`) to the
connected person's phone, for the app that the Media session sensor reports (the playing one,
otherwise the first). It does nothing when nobody is connected.
Replace the phone entity ids in the templates (`sensor.person1_phone_bluetooth_connection`,
`..._media_session`) with your own. iPhones have no such sensors.

## 5. Dashboard

**Requirement: the dashboard does not work without these three frontend add-ons** (install them from [HACS](https://hacs.xyz) → Frontend, then reload the browser): [Mushroom](https://github.com/piitaya/lovelace-mushroom), [ApexCharts Card](https://github.com/RomRider/apexcharts-card) and [card-mod](https://github.com/thomasloven/lovelace-card-mod). Without them the cards show "Custom element doesn't exist". There is also a **Hot Tub Setup** page (`dashboard/hot_tub_setup_view.yaml`) for the package install, see [packages/README.md](packages/README.md).

There are five pages (plus the Setup page of the package install): **Hot Tub**, **Settings** (`hot-tub-settings`), **Quiet Hours** (`hot-tub-quiet-hours`, opened from the
Settings page), **Scheduled Plans** (`hot-tub-plans`) and **Spa Log** (`hot-tub-log`, opened from the *Spa Log* row of the Maintenance section: a month calendar of
`calendar.spa_log` on wide screens, and on screens narrower than 768 px a list of the last 120 days with each action's own icon and
colour, read from `sensor.spa_log_recent` (a trigger-based template, `helpers/spa_log_recent_template.yaml`, refreshed every 2 minutes);
entries are edited by clicking them in the calendar, on a phone through the *Edit* button (`hot-tub-log-edit`, a list calendar; *Add* opens the Calendar panel)), all in one dashboard. Most rows are Mushroom template cards, one line each, with
the numbers and units in smaller type (card-mod); several are shown in °C or °F depending on
`sensor.sundance_spa_temperature_format`.

The Hot Tub view uses the *sections* layout and has these sections:

- **Control panel:** Jet 1, Jet 2, the two circulation states, and the light mode list on one
  row. A Temperature row with −/+ (one panel step), and *Current Status*, which also says
  `Heating blocked (Eco until 17:00)` when the heater mode keeps the heater off and the water is
  at least 1° under the target.
- **Alert banner:** red rows at the very top, only while a counter is at 0 or the Alert sensor reports a fault (see *Alerts*).
  Controls blocked by an active lock are greyed out (see *Locks*).
- **Next plan:** one row that appears only when an enabled future plan exists (`sensor.spa_next_plan`).
- **Temperature chart:** 24 h of water and target temperature, with heating runs in red; the
  header numbers use the raw value and `update_delay` so they follow live.
- **Energy:** today / week / month tiles.
- **Statistics:** the energy date selector, a *Show* dropdown (`input_select.spa_history_metric`) and seven statistics graphs of which one is shown
  at a time: Energy, Heater Time, Heater Runs, Pump 1 Time, Pump 2 Time, Soaks and Soaking Time; the date selector drives all of them.
- **Soaking:** last and previous session, totals and counts.
- **Maintenance:** Last Bromine, Last Shock, Last Filter Rinse, Last Stick Test (each with its *Next* date),
  Last Chemicals, and a *Spa Log* row that opens the log calendar.
- **Service:** remaining days and last replacement for water, filter and ClearRay bulb.
- **Run Time:** heater, Pump 1 and Pump 2.
- **Last Heating:** "lowest → highest · minutes · start".

**Scheduled Plans:** the plan rows (info card, on/off icon, trash icon with confirmation) and the
*Add a plan* form (mode, temperature, When, repeat, days, Add button) with the Heat Rate and margin.
A plan is deleted only with the trash icon, never by tapping its row.

**Settings:** Heating (Heater Mode with an Eco/Day explanation card, Primary Filter start / cycles /
duration — the cycles and duration are not greyed out in Eco or Day because they apply in every
mode), the three service counters as dropdowns, temperature format, the **Lock** dropdown with an explanation of the
selected lock, a separate **Notifications** section (between Power Values and Diagnostics) with the *Notifications Log* under one *Quiet hours*
card that shows the start and end and whether the quiet hours are on (icon and colour change); when messages wait during the quiet
hours a tap sends them, otherwise a tap opens the **Quiet Hours** page where the start and end are edited, the spa clock with *Sync* and *Read* buttons (hold to press), the six Power values, a full-width *Power measurement · last 24 hours* line under them (the measured
power against the setting from the optional power measurement, same text as its weekly summary;
without a house power sensor it only says "no valid measurement"), and a Diagnostics block
(Status, Wi-Fi signal, Decoder Notice).

Details worth knowing:

- **Statistics graphs.** An `energy-date-selection` card drives the `statistics-graph` cards (one per *Show* choice, shown by a visibility condition) with
  `energy_date_selection: true`. The resolution follows the picker: hours for a day, days for a
  week or month, months for a year. This gives the Energy dashboard's behaviour for the spa
  alone, without adding the spa to the Energy dashboard.
- **Water temperature line.** The water reading flips 35.0 ↔ 35.5 for seconds at a time at a
  half-degree boundary, so the line takes the last value of every 10 minutes.
- **Heating overlay.** A `data_generator` draws the water temperature only while
  `heating_run` is on.

## 6. Things learned the hard way

- **`recorder.import_statistics` is not enough to correct energy.** It rewrites the hourly rows
  only. The next hour is compiled from the 5-minute rows, so the next hour's sum undoes the
  correction:
  - A whole correction disappeared at the next hour.
  - The WebSocket command `recorder/adjust_sum_statistics` moves both tables, but automations
    cannot call it.
  - What works: correct a **utility meter** both ways. Import its hourly rows, then
    `utility_meter.calibrate` it by the same amount, which moves its 5-minute chain.
- **The recorder skips hourly rows while a sensor is unavailable.** A correction that only edits
  existing rows puts a 5-hour outage into a single hour.
- **Automation reloads cancel waits.** The first "Last Heating" version waited for the end of the
  run, and was cancelled when another automation was saved in the middle of a run.
- **Jinja turns numeric-looking text into numbers.** A variable holding `"141"` becomes the number
  141 and no longer equals the state string, so a dropdown comparison never matched and the
  *send a change* automation once sent the current values to the spa. Compare states as text
  inline (`| string`), never through a variable. Also: a variable rendered with `tojson` that
  holds booleans stays a string (use `{{ dict }}`); HA's Jinja has no `extract` filter; a
  `variables` action inside a `repeat` only changes variables that were defined outside it, so
  define the answers before the loop.
- **Saving an automation cancels every wait.** The plan and reminder logic therefore keeps its
  state in helpers and reacts to triggers. The one place that still waits inside the automation is
  the "ask what next" question (it waits for the phone answer); a reload at that moment drops it
  without an answer, which leaves the plan state at `asked`. Moving it to answer triggers, as the
  reminders do, is on the list in §7.
- **A utility meter ignores a decrease at its source.** After a source swap the first update was
  swallowed (about a minute lost); calibrate the meter once afterwards.
- **`history_stats` cannot be set by hand.** It recomputes from the recorder history of its
  source. Pointing it at a new entity starts that day from the new entity's history. To avoid a
  short day, switch the source after midnight, once the new entity has a full day of history.
- **Measured power is a moving target.** The house-load measurements of the circulation vary
  from night to night (other loads in the house never fully stop). Letting them adjust the setting
  made it wander, so the power values are fixed settings on the ESP, and the two measurement
  automations only log, for occasional review.

## 7. Ideas not built yet

Collected while building the rest; none of these is needed for the component. The first group is
automation work, the second group tests that are still open.

**Automations and helpers**

- **"Ask what next" on triggers.** It still polls every 5 minutes for the "2 h after it should have
  been ready" case and waits for the phone answer inside the automation. Exact timing (a `time`
  trigger on a stored moment) and answer triggers like the reminders would remove both.
- **Real hours for a Wi-Fi drop.** The ESP's *Energy Last 24 Hours* (24 hourly Wh values) and
  *Counters At Midnight* are published but the outage automation does not use them yet. With them
  the past hours get the real values, manual use included, and the schedule estimate is only
  needed for a drop longer than 24 hours.
- **Retire the Home Assistant-side power model.** The Spa Energy integration is already
  removed; the Spa Power template is still read by the *Power Now* tile and the circulation
  measurement. Point both at the ESP's Electrical Power, then delete the template.
- **Lock the Heat Rate.** The learned rate (`new = 0.7 × old + 0.3 × measured`) can wander after an
  odd run; an option to freeze it, or to ignore runs with a soak in the middle.
- **Shock count on the page** next to the soaking counts (the sensor exists).
- **Wrap long plan texts** on the Scheduled Plans page instead of shrinking them.
- **Statistics repair.** The *Today* time counters changed from `history_stats` (measurement) to
  utility meters (total increasing) on the same entity IDs; the old statistics rows keep the old
  type and can be repaired.
- **A "last settings read" time on the ESP** (a timestamp sensor): a good *Read Settings* leaves no
  trace in Home Assistant today (main README §14).
- **Per-person notifications.** Everything goes to one phone; the notify target is one line in
  `script.spa_notify` and each question automation.

**Rejected, on purpose**

- *Automatic power calibration.* The house-load measurements vary from night to night, so the
  Power values are fixed settings and the two measurement automations only log.
- *Writing a setting to "sync" a value.* A setting is sent only from an explicit pick or answer.

**Still to be seen on the real thing**

- Heating with Eco and the jets on, and the Heater Mode → Auto → back switch of a plan, live.
- A real Wi-Fi drop through the rewritten outage automation.
- The Back / Keep / Set answer after a soak, and the real Bromine / Shock / Stick test / Filter rinse
  notification buttons, and the Shock / Chemicals / Other question after a maintenance session.
