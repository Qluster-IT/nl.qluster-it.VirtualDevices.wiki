# Device

[Home](Home) > [Devices](Devices) > Device

![Select one or more capabilities for a virtual Sensor](images/device-pairing-capabilities.png)

*The pairing capabilities screen for a Sensor initially selects Temperature, Humidity and Battery.*

## Contents

- [Add a Device](#add-a-device)
- [Classes and capabilities](#classes-and-capabilities)
- [Temperature options](#temperature-options)
- [Behavior and limitations](#behavior-and-limitations)
- [Next steps](#next-steps)

## Add a Device

1. Add a Homey device and select **Virtual Devices > Device**.
2. Enter a name, choose a built-in icon or upload an SVG, and choose a class.
3. Review the suggested capabilities and the additional list. Select the values and controls you need; deselect those you do not.
4. If temperature options appear, review them before finishing. Complete pairing, then open the device to check its controls.

![The Device pairing introduction screen](images/device-pairing-connect.png)

*The Device pairing flow starts with a confirmation screen, followed by name, icon and class choices.*

The SVG upload screen limits the encoded image to about 1,048,000 characters. Use a simple SVG and avoid personal information in it. The icon is decorative: it does not change the device's behavior.

## Classes and capabilities

The class is a Homey device category. A capability is an individual control or value such as `onoff`, `dim`, or `measure_temperature`. The app asks the installed Homey library for available classes and capabilities and filters them by minimum Homey version, so the complete list can differ between versions. You can select extra capabilities beyond the class suggestions. Not every combination is necessarily useful or supported by every Homey interface or integration.

The pairing presets are:

| Class | Initially selected |
| --- | --- |
| Socket, Light, TV, Amplifier, Window coverings, Fan, Heater, Kettle, Coffee machine, Remote | `onoff` |
| Button, Doorbell, Speaker | `button` |
| Home alarm | `homealarm_state` |
| Thermostat | `target_temperature`, `measure_temperature` |
| Lock | `locked` |
| Blinds, Curtain, Sunshade | `windowcoverings_state` |
| Solar panel | `measure_power` |
| Vacuum cleaner | `vacuumcleaner_state` |
| Camera | `alarm_motion` |
| Sensor | `measure_temperature`, `measure_humidity`, `measure_battery` |

Other classes have no app preset. The list also suggests class-specific options, including dimming, power, alarms, window controls, speaker controls and sensor measurements. The [Homey capability reference](https://apps.developer.homey.app/the-basics/devices/capabilities) explains standard capability IDs and types. A class and icon do not provide real measurements: supply values through a Flow.

See the complete [class suggestions and defaults](Device-capability-presets). They are pairing suggestions, not a promise that an integration supports every combination.

## Temperature options

When selected, pairing offers `target_temperature` minimum, maximum and step, displayed initially as **12**, **32** and **0.5**. The inputs allow minimum and maximum from -200 to 500 in 0.1 steps and step from 0 to 5 in 0.1 steps. `measure_temperature` offers **decimals**, initially **1**, from 0 to 5. These are pairing controls; Homey's own limits and display behavior still apply. The pairing UI sends edited options to the device; displayed initial values alone should not be assumed to override Homey's defaults. Choose values appropriate to the capability and check the result after pairing.

## Behavior and limitations

- When a user or Homey changes a capability through the device control listener, the app emits [Pressed / changed](Device-Flowcards-Triggers-press) and the app-wide [A virtual device changed](Flows-Triggers-device-changed). The latter includes the device name, capability ID and value as text.
- Changes are batched by the listener over 500 ms. A repeated unchanged `onoff` value is ignored. If `dim` changes and `onoff` exists, positive dimming sets on; zero sets off.
- The [sensor value actions](Device-Flowcards-Actions) directly set a capability value. Do not rely on those writes to fire the user-control triggers; use a separate Flow connection when needed.
- A virtual value does not track another device automatically. Feed it a value with a Flow, and check its units and range.

## Next steps

Try [copying a temperature](Examples#copy-a-temperature), browse the [Device Flowcards](Device-Flowcards), or see [Troubleshooting](Troubleshooting).
