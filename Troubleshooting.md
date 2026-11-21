# Troubleshooting

[Home](Home) > Troubleshooting

## Sensor value does not update

1. Open the target Device and verify that the intended capability was selected during pairing.
2. In the action, select that exact virtual device. For the text version type the capability ID, for example `measure_temperature`, not a device name or a token. For the autocomplete version select the capability from the list.
3. Put the source reading token in **Value** and verify that the source trigger actually runs. Test once with a simple compatible number such as `21.5`.
4. Check type, range, units and temperature step. Homey can reject an incompatible value. Check the Flow's error and then retry.

Prefer the numeric capability action for numbers. For the sensor-value actions, use plain decimal values with a dot, for example `21.5`, without units. Blank values are rejected; unusually formatted numeric text can still be converted unexpectedly.

A [community discussion](https://community.homey.app/t/virtual-device-problem-value-from-solar-battery-not-updating/116799/2) illustrates this mix-up; its suggested spelling is not authoritative. Select the actual capability ID from Homey.

## A Flow does not start

Make sure the trigger is for the intended Device or Mode and the control actually changes. An unchanged Device `onoff` value is ignored. The Mode no-trigger actions intentionally do not fire the app's custom Mode triggers. Sensor actions write values directly, so do not depend on the Device control listener firing. Try the device control manually and inspect the Flow's test result.

## Temperature is rejected or rounded

Check whether you selected measured temperature or target temperature. They are different capabilities. Review target minimum, maximum and step in pairing or Repair and use a value inside the supported range and aligned with its step. A 0.5 step may require values such as 21.0 or 21.5. Measured-temperature decimals affect presentation; do not assume they change the underlying sensor's precision. See [Device capability options](Device#capability-options).

## Repair reports an error

Check the selected capabilities and option values. Keep at least one capability selected. A failed save can have applied some changes already: reopen the device and inspect its class, capabilities and options before trying again. After changing an editable icon, restart Homey to see it. See [Device settings](Device-Settings).

## Camera image or video is missing

Check that the Device uses the Camera or Doorbell class and that Homey can reach the source URL. Image URLs require HTTP or HTTPS and images must not exceed 5 MB. Video availability depends on the Homey. After clearing a snapshot or video, Homey may show an empty camera panel until the app restarts. See [Device settings](Device-Settings#camera-and-speaker-media).

## A real device does not respond

The virtual state alone does not control hardware. Add explicit actions for your real device, check that device works in Homey, and test both directions if needed. Avoid feedback loops when connecting two-way Flows.

## Missing control or integration

Check the selected class and capabilities and the Homey version. Available options come from Homey's library. External integrations may only expose certain classes or capabilities; rediscover the device in the other service and consult its current documentation. Old forum posts about voice-assistant compatibility do not guarantee current behavior.

Need more help? Include the Homey version, app version, device class, selected capabilities, the Flow cards and the exact error in the [community topic](https://community.homey.app/t/virtual-devices/1723) or [issue tracker](https://github.com/Qluster-IT/nl.qluster-it.VirtualDevices/issues). Do not share private information.
