# Device capability presets

[Home](Home) > [Devices](Devices) > [Device](Device) > Capability presets

These are the app's class-specific pairing suggestions. Availability depends on your Homey and its version: unsupported classes or capabilities may not appear. Initially selected capabilities are checked; other suggestions must be selected. Classes not listed here have no app preset. See [Device](Device#classes-and-capabilities) for context.

Use your browser's page search to find a class by its ID.

<a id="controls-and-appliances"></a>
<a id="sensors-and-security"></a>
<a id="media-and-other-devices"></a>

## socket

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `measure_power`, `meter_power`, `meter_power.imported`, `meter_power.exported`.

## light

- Initially selected: `onoff`, `dim`.
- Suggested: `onoff`, `dim`, `light_hue`, `light_saturation`, `light_temperature`, `light_mode`, `measure_power`.

## tv

- Initially selected: `onoff`.
- Suggested: `onoff`, `volume_set`, `volume_mute`, `volume_up`, `volume_down`.

## amplifier

- Initially selected: `onoff`.
- Suggested: `onoff`, `volume_set`, `volume_mute`, `volume_up`, `volume_down`.

## windowcoverings

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `windowcoverings_state`, `windowcoverings_tilt_down`, `windowcoverings_tilt_set`, `windowcoverings_tilt_up`, `windowcoverings_closed`, `windowcoverings_set`, `measure_battery`, `alarm_battery`.

## fan

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `measure_power`, `fan_speed`, `fan_mode`.

## heater

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `heater_operation_mode`, `measure_power`.

## kettle

- Initially selected: `onoff`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `measure_power`, `operational_state`, `progress`.

## coffeemachine

- Initially selected: `onoff`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`.

## button

- Initially selected: `button`.
- Suggested: `button`.

## homealarm

- Initially selected: `homealarm_state`.
- Suggested: `homealarm_state`, `onoff`, `button`, `alarm_motion`, `alarm_contact`.

## thermostat

- Initially selected: `target_temperature`, `measure_temperature`.
- Suggested: `target_temperature`, `thermostat_mode`, `measure_temperature`, `measure_humidity`, `measure_battery`, `alarm_battery`.

## sensor

- Initially selected: `measure_temperature`, `measure_humidity`, `measure_battery`.
- Suggested: `measure_temperature`, `measure_co2`, `measure_pressure`, `measure_humidity`, `measure_pm25`, `measure_co`, `measure_current`, `measure_gust_angle`, `measure_gust_strength`, `measure_luminance`, `measure_noise`, `measure_rain`, `measure_ultraviolet`, `measure_voltage`, `measure_water`, `measure_wind_angle`, `measure_wind_strength`, `measure_battery`, `meter_power`, `meter_power.imported`, `meter_power.exported`, `meter_gas`, `meter_water`, `meter_rain`, `measure_power`, `alarm_motion`, `alarm_contact`.

## lock

- Initially selected: `locked`.
- Suggested: `locked`, `lock_mode`, `button`, `alarm_contact`, `alarm_tamper`, `alarm_battery`, `measure_battery`.

## blinds

- Initially selected: `windowcoverings_state`.
- Suggested: `onoff`, `windowcoverings_state`, `windowcoverings_tilt_down`, `windowcoverings_tilt_set`, `windowcoverings_tilt_up`, `windowcoverings_closed`, `windowcoverings_set`, `measure_battery`, `alarm_battery`.

## curtain

- Initially selected: `windowcoverings_state`.
- Suggested: `onoff`, `windowcoverings_state`, `windowcoverings_closed`, `windowcoverings_set`, `measure_battery`, `alarm_battery`.

## doorbell

- Initially selected: `button`.
- Suggested: `button`, `alarm_motion`, `alarm_tamper`, `alarm_battery`, `measure_battery`.

## sunshade

- Initially selected: `windowcoverings_state`.
- Suggested: `windowcoverings_state`, `windowcoverings_closed`, `windowcoverings_set`.

## solarpanel

- Initially selected: `measure_power`.
- Suggested: `meter_power`, `measure_power`, `measure_voltage`, `measure_current`, `meter_power.exported`, `target_power`, `target_power_mode`.

## vacuumcleaner

- Initially selected: `vacuumcleaner_state`.
- Suggested: `onoff`, `vacuumcleaner_state`, `vacuumcleaner_job_mode`, `operational_state`, `measure_battery`, `battery_charging_state`, `alarm_problem`.

## camera

- Initially selected: `alarm_motion`.
- Suggested: `alarm_motion`, `alarm_battery`, `alarm_tamper`.

## remote

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `volume_set`, `volume_up`, `volume_down`, `volume_mute`, `channel_up`, `channel_down`, `windowcoverings_state`, `windowcoverings_closed`.

## speaker

- Initially selected: `speaker_playing`, `volume_set`, `volume_mute`.
- Suggested: `button`, `volume_set`, `volume_mute`, `volume_up`, `volume_down`, `speaker_playing`, `speaker_next`, `speaker_prev`, `speaker_shuffle`, `speaker_repeat`, `speaker_artist`, `speaker_album`, `speaker_track`, `speaker_duration`, `speaker_position`.

## airconditioning

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `thermostat_mode`, `target_humidity`, `measure_humidity`, `fan_speed`, `swing_mode`, `measure_power`.

## airfryer

- Initially selected: `onoff`, `target_temperature`, `progress`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `cooking_time`, `progress`, `operational_state`, `power_level`.

## airpurifier

- Initially selected: `onoff`, `fan_speed`, `measure_aqi`.
- Suggested: `onoff`, `fan_speed`, `fan_mode`, `target_humidity`, `measure_humidity`, `measure_aqi`, `level_aqi`, `measure_pm25`, `measure_co2`, `measure_hepa_filter`, `measure_carbon_filter`, `measure_power`.

## airtreatment

- Initially selected: `onoff`, `fan_mode`, `measure_humidity`.
- Suggested: `onoff`, `fan_speed`, `fan_mode`, `target_humidity`, `measure_humidity`, `measure_aqi`, `measure_power`.

## battery

- Initially selected: `measure_battery`, `battery_charging_state`.
- Suggested: `measure_battery`, `battery_charging_state`, `measure_voltage`, `measure_power`, `meter_power.imported`, `meter_power.exported`, `target_power`, `target_power_mode`.

## bicycle

- Initially selected: `locked`, `measure_battery`.
- Suggested: `locked`, `measure_battery`, `battery_charging_state`, `measure_speed`, `measure_distance`.

## boiler

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `hot_water_mode`, `measure_power`.

## bridge

- Initially selected: `onoff`, `alarm_connectivity`.
- Suggested: `onoff`, `button`, `alarm_connectivity`, `alarm_problem`.

## car

- Initially selected: `locked`, `measure_battery`, `ev_charging_state`.
- Suggested: `onoff`, `locked`, `measure_battery`, `battery_charging_state`, `ev_charging_state`, `measure_distance`, `measure_speed`.

## cooktop

- Initially selected: `onoff`, `target_temperature`, `cooking_time`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `cooking_time`, `operational_state`, `power_level`, `measure_power`.

## dehumidifier

- Initially selected: `onoff`, `target_humidity`, `measure_humidity`.
- Suggested: `onoff`, `target_humidity`, `measure_humidity`, `fan_mode`, `fan_speed`, `alarm_tank_empty`, `measure_power`.

## diffuser

- Initially selected: `onoff`, `fan_speed`.
- Suggested: `onoff`, `dim`, `fan_speed`, `target_humidity`, `measure_humidity`.

## dishwasher

- Initially selected: `onoff`, `dishwasher_program`, `progress`.
- Suggested: `onoff`, `dishwasher_program`, `operational_state`, `progress`, `measure_water`, `alarm_water`, `measure_power`.

## dryer

- Initially selected: `onoff`, `laundry_dryer_dryness`, `progress`.
- Suggested: `onoff`, `laundry_dryer_dryness`, `operational_state`, `progress`, `measure_power`.

## evcharger

- Initially selected: `onoff`, `evcharger_charging`, `evcharger_charging_state`.
- Suggested: `onoff`, `evcharger_charging`, `evcharger_charging_state`, `target_power`, `target_power_mode`, `measure_power`, `measure_voltage`, `measure_current`, `meter_power`, `meter_power.imported`, `meter_power.exported`.

## faucet

- Initially selected: `onoff`, `valve_position`, `alarm_water`.
- Suggested: `onoff`, `valve_position`, `measure_water`, `measure_pressure`, `alarm_water`.

## fireplace

- Initially selected: `onoff`, `dim`.
- Suggested: `onoff`, `dim`, `target_temperature`, `measure_temperature`, `measure_power`.

## freezer

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `alarm_freeze_risk`, `alarm_contact`, `measure_power`.

## fridge

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `refrigerator_mode`, `alarm_freeze_risk`, `alarm_contact`, `measure_power`.

## fridge_and_freezer

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `refrigerator_mode`, `alarm_freeze_risk`, `alarm_contact`, `measure_power`.

## fryer

- Initially selected: `onoff`, `target_temperature`, `progress`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `cooking_time`, `progress`, `operational_state`, `power_level`.

## gameconsole

- Initially selected: `onoff`.
- Suggested: `onoff`, `button`, `measure_power`.

## garagedoor

- Initially selected: `garagedoor_closed`.
- Suggested: `garagedoor_closed`, `button`, `alarm_contact`, `alarm_generic`, `alarm_tamper`, `measure_battery`.

## grill

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `cooking_time`, `operational_state`, `progress`, `measure_power`.

## heatpump

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `thermostat_mode`, `fan_mode`, `fan_speed`, `measure_power`.

## hood

- Initially selected: `onoff`, `fan_speed`, `light_mode`.
- Suggested: `onoff`, `fan_speed`, `fan_mode`, `light_mode`, `measure_power`.

## humidifier

- Initially selected: `onoff`, `target_humidity`, `measure_humidity`.
- Suggested: `onoff`, `target_humidity`, `measure_humidity`, `fan_speed`, `fan_mode`, `measure_power`.

## lawnmower

- Initially selected: `mower_state`, `operational_state`, `measure_battery`.
- Suggested: `onoff`, `mower_state`, `operational_state`, `measure_battery`, `battery_charging_state`, `alarm_problem`.

## mediaplayer

- Initially selected: `onoff`, `speaker_playing`, `volume_set`.
- Suggested: `onoff`, `speaker_playing`, `speaker_next`, `speaker_prev`, `volume_set`, `volume_mute`, `speaker_artist`, `speaker_track`, `audio_output`.

## microwave

- Initially selected: `onoff`, `cooking_time`, `operational_state`.
- Suggested: `onoff`, `microwave_mode`, `target_temperature`, `cooking_time`, `progress`, `operational_state`, `power_level`.

## mop

- Initially selected: `onoff`, `vacuumcleaner_state`, `measure_battery`.
- Suggested: `onoff`, `vacuumcleaner_state`, `vacuumcleaner_job_mode`, `operational_state`, `measure_battery`, `alarm_water`, `alarm_problem`.

## multicooker

- Initially selected: `onoff`, `target_temperature`, `cooking_time`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `cooking_time`, `progress`, `operational_state`, `power_level`.

## networkrouter

- Initially selected: `onoff`, `alarm_connectivity`, `measure_signal_strength`.
- Suggested: `onoff`, `measure_data_rate`, `measure_data_size`, `measure_signal_strength`, `alarm_connectivity`.

## oven

- Initially selected: `onoff`, `oven_mode`, `target_temperature`.
- Suggested: `onoff`, `oven_mode`, `target_temperature`, `measure_temperature`, `cooking_time`, `progress`, `operational_state`, `measure_power`.

## oven_and_microwave

- Initially selected: `onoff`, `oven_mode`, `target_temperature`.
- Suggested: `onoff`, `oven_mode`, `microwave_mode`, `target_temperature`, `measure_temperature`, `cooking_time`, `progress`, `operational_state`.

## other

- Initially selected: `onoff`, `button`.
- Suggested: `onoff`, `button`, `alarm_generic`, `alarm_problem`, `measure_power`, `measure_temperature`.

## petfeeder

- Initially selected: `onoff`, `operational_state`, `alarm_tank_empty`.
- Suggested: `onoff`, `button`, `operational_state`, `progress`, `measure_battery`, `alarm_tank_empty`.

## radiator

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `thermostat_mode`, `measure_power`.

## scooter

- Initially selected: `onoff`, `locked`, `measure_battery`.
- Suggested: `onoff`, `locked`, `measure_battery`, `battery_charging_state`, `measure_speed`, `measure_distance`.

## service

- Initially selected: `onoff`, `operational_state`.
- Suggested: `onoff`, `button`, `operational_state`, `alarm_problem`, `alarm_connectivity`.

## settopbox

- Initially selected: `onoff`, `speaker_playing`, `volume_set`.
- Suggested: `onoff`, `speaker_playing`, `channel_up`, `channel_down`, `volume_set`, `volume_mute`, `media_input`.

## shutterblinds

- Initially selected: `windowcoverings_state`, `windowcoverings_set`.
- Suggested: `windowcoverings_state`, `windowcoverings_set`, `windowcoverings_closed`, `windowcoverings_tilt_up`, `windowcoverings_tilt_down`, `windowcoverings_tilt_set`.

## siren

- Initially selected: `onoff`, `alarm_generic`.
- Suggested: `onoff`, `alarm_generic`, `alarm_problem`, `volume_set`, `measure_battery`.

## smokealarm

- Initially selected: `alarm_smoke`, `alarm_battery`.
- Suggested: `alarm_smoke`, `alarm_fire`, `alarm_heat`, `alarm_battery`, `alarm_tamper`, `measure_battery`, `button`.

## sprinkler

- Initially selected: `onoff`, `operational_state`, `progress`.
- Suggested: `onoff`, `operational_state`, `progress`, `valve_position`, `measure_water`, `meter_water`, `alarm_water`.

## vehicle

- Initially selected: `locked`, `measure_battery`, `ev_charging_state`.
- Suggested: `onoff`, `locked`, `measure_battery`, `battery_charging_state`, `ev_charging_state`, `measure_distance`, `measure_speed`.

## washer

- Initially selected: `onoff`, `laundry_washer_program`, `progress`.
- Suggested: `onoff`, `laundry_washer_program`, `laundry_washer_cycles`, `laundry_washer_speed`, `operational_state`, `progress`, `measure_water`, `measure_power`.

## washer_and_dryer

- Initially selected: `onoff`, `laundry_washer_program`, `progress`.
- Suggested: `onoff`, `laundry_washer_program`, `laundry_washer_cycles`, `laundry_washer_speed`, `laundry_dryer_dryness`, `operational_state`, `progress`, `measure_water`, `measure_power`.

## waterheater

- Initially selected: `onoff`, `target_temperature`, `measure_temperature`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `hot_water_mode`, `measure_power`.

## waterpurifier

- Initially selected: `onoff`, `measure_water`, `alarm_water`.
- Suggested: `onoff`, `measure_aqi`, `measure_pm25`, `measure_co2`, `measure_water`, `alarm_water`, `measure_content_volume`.

## watervalve

- Initially selected: `onoff`, `valve_position`, `alarm_water`.
- Suggested: `onoff`, `valve_position`, `alarm_water`, `measure_water`, `meter_water`.

## pump

- Initially selected: `onoff`, `pump_mode`, `operational_state`.
- Suggested: `onoff`, `pump_mode`, `pump_setpoint`, `operational_state`, `measure_power`, `measure_pressure`, `measure_water`, `alarm_pump_device`, `alarm_pump_supply`.
