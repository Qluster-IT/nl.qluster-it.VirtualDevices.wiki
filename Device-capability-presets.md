# Device capability presets

[Home](Home) > [Devices](Devices) > [Device](Device) > Capability presets

These are the app's class-specific pairing suggestions. Homey's available classes and additional capabilities depend on its library and version. A default is initially checked; other suggestions must be selected. Classes not listed here have no app preset. Capability IDs are the exact identifiers used by the typed sensor action. See [Device](Device#classes-and-capabilities) for context.

## Contents

- [Controls and appliances](#controls-and-appliances)
- [Sensors and security](#sensors-and-security)
- [Media and other devices](#media-and-other-devices)

## Controls and appliances

### socket

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `measure_power`.

### light

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `light_hue`, `light_saturation`, `light_temperature`, `light_mode`, `measure_power`.

### windowcoverings

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `windowcoverings_state`, `windowcoverings_tilt_down`, `windowcoverings_tilt_set`, `windowcoverings_tilt_up`, `windowcoverings_closed`, `windowcoverings_set`.

### fan

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `measure_power`.

### heater

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `measure_power`.

### kettle

- Initially selected: `onoff`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`, `measure_power`.

### coffeemachine

- Initially selected: `onoff`.
- Suggested: `onoff`, `target_temperature`, `measure_temperature`.

### thermostat

- Initially selected: `target_temperature`, `measure_temperature`.
- Suggested: `target_temperature`, `thermostat_mode`, `measure_temperature`.

### blinds

- Initially selected: `windowcoverings_state`.
- Suggested: `onoff`, `windowcoverings_state`, `windowcoverings_tilt_down`, `windowcoverings_tilt_set`, `windowcoverings_tilt_up`, `windowcoverings_closed`, `windowcoverings_set`.

### curtain

- Initially selected: `windowcoverings_state`.
- Suggested: `onoff`, `windowcoverings_state`, `windowcoverings_closed`, `windowcoverings_set`.

### sunshade

- Initially selected: `windowcoverings_state`.
- Suggested: `windowcoverings_state`, `windowcoverings_closed`, `windowcoverings_set`.

### solarpanel

- Initially selected: `measure_power`.
- Suggested: `meter_power`, `measure_power`.

## Sensors and security

### button

- Initially selected: `button`.
- Suggested: `button`.

### homealarm

- Initially selected: `homealarm_state`.
- Suggested: `homealarm_state`, `onoff`, `button`, `alarm_motion`, `alarm_contact`.

### sensor

- Initially selected: none.
- Suggested: `measure_temperature`, `measure_co2`, `measure_pressure`, `measure_humidity`, `measure_pm25`, `measure_co`, `measure_current`, `measure_gust_angle`, `measure_gust_strength`, `measure_luminance`, `measure_noise`, `measure_rain`, `measure_ultraviolet`, `measure_voltage`, `measure_water`, `measure_wind_angle`, `measure_wind_strength`, `measure_battery`, `meter_power`, `meter_gas`, `meter_water`, `meter_rain`, `measure_power`, `alarm_motion`, `alarm_contact`.

### lock

- Initially selected: `locked`.
- Suggested: `locked`, `lock_mode`.

### doorbell

- Initially selected: `button`.
- Suggested: `button`.

### camera

- Initially selected: `alarm_motion`.
- Suggested: `alarm_motion`, `alarm_battery`, `alarm_tamper`.

## Media and other devices

### tv

- Initially selected: `onoff`.
- Suggested: `onoff`, `volume_set`, `volume_mute`, `volume_up`, `volume_down`.

### amplifier

- Initially selected: `onoff`.
- Suggested: `onoff`, `volume_set`, `volume_mute`, `volume_up`, `volume_down`.

### vacuumcleaner

- Initially selected: `vacuumcleaner_state`.
- Suggested: `onoff`, `vacuumcleaner_state`.

### remote

- Initially selected: `onoff`.
- Suggested: `onoff`, `dim`, `volume_set`, `volume_up`, `volume_down`, `volume_mute`, `channel_up`, `channel_down`, `windowcoverings_state`, `windowcoverings_closed`.

### speaker

- Initially selected: `button`.
- Suggested: `button`, `volume_set`, `volume_mute`, `volume_up`, `volume_down`, `speaker_playing`, `speaker_next`, `speaker_prev`, `speaker_shuffle`, `speaker_repeat`, `speaker_artist`, `speaker_album`, `speaker_track`, `speaker_duration`, `speaker_position`.

[Return to Device](Device) · [Sensor example](Examples#copy-a-temperature)
