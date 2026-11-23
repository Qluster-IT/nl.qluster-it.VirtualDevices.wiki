# Device settings and Repair

[Home](Home) > [Devices](Devices) > [Device](Device) > Settings and Repair

## Contents

- [Edit with Repair](#edit-with-repair)
- [Capability options](#capability-options)
- [Energy](#energy)
- [Camera and speaker media](#camera-and-speaker-media)

## Edit with Repair

Open the Device's settings in Homey and select **Repair**. Choose its class and capabilities and optionally change its icon, then select **Next**. Review the capability, Energy and media options that apply, and select **Save**.

Changing the class or removing capabilities can break existing Flows. Check those Flows before confirming the change. Keep at least one capability selected. If saving fails, some changes may already have been applied: inspect the Device before retrying.

An editable icon can be replaced with a built-in icon or an SVG. Restart Homey to see the new icon. Some older devices use a built-in icon that cannot be changed in Repair; recreate the device to change that icon.

## Capability options

Expand a capability to edit its name. For numeric capabilities, you can also set minimum, maximum, step and decimals. Leave a field empty to use Homey's default. See [pairing options](Device#capability-options) for temperature defaults.

## Energy

Energy controls appear when relevant to the selected class and capabilities; availability depends on the Homey version. You can mark a supported Battery, Car or EV charger as the corresponding Energy device. The cumulative option identifies a whole-home meter; cumulative energy readings should only increase.

Where supported, select separate `meter_power` capabilities for imported and exported readings. Do not select the same capability for both directions. `measure_power` can be marked as an approximation; `target_power` offers exclusion limits where available. Values between those limits become zero, and the range must include zero.

Virtual readings can duplicate real devices in Homey Energy. Use Homey's exclusion setting when needed and check the totals. A virtual meter needs a Flow or another source to update its values.

![Energy options with the whole-home meter checkbox, import and export selectors, Previous and Add Device buttons](images/device-energy-options-current.png)

*The Energy section offers a whole-home meter option and separate import and export selectors.*

## Camera and speaker media

For a Camera or Doorbell, pairing and Repair accept an HTTP or HTTPS snapshot URL. On supported Homeys, they also accept a video URL using HTTP, HTTPS, RTSP, RTMP, HLS, DASH, or another supported stream type. Homey must be able to reach the source. Use direct URLs and avoid exposing credentials in shared screenshots.

The [image actions](Device-Flowcards-Actions) can set a Camera or Doorbell image, or Speaker album art, from a URL or image tag. Images are limited to 5 MB. Repair can remove a Flow-provided camera image. After clearing a snapshot or video, Homey may show an empty camera panel until the app restarts.

![Camera pairing options with blank Snapshot URL and Video URL fields and the Previous and Add Device buttons](images/device-media-current.png)

*The Camera options show where to enter optional snapshot and video URLs. Keep them blank when no external source is needed.*

Next: [Device Flowcards](Device-Flowcards) · [Troubleshooting](Troubleshooting).
