# Flow cards

[Home](Home) > Flows

These are the app's active cards. Homey may also offer standard cards for a device's selected capabilities; those are provided by Homey.


## App flowcards

### Triggers

[App trigger index](Flows-Triggers)

| Card | Purpose |
| --- | --- |
| [A virtual device changed](Flows-Triggers-device-changed) | Report a Device control change and its value. |

## Device flowcards

### Device

[Device Flowcards](Device-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Pressed / changed](Device-Flowcards-Triggers-press) | React when the selected Device control changes. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Set a numeric capability value](Device-Flowcards-Actions-set-capability-number) | Set a number. |
| [Set a yes/no capability value](Device-Flowcards-Actions-set-capability-boolean) | Set a true or false value. |
| [Set a text capability value](Device-Flowcards-Actions-set-capability-string) | Set text without numeric conversion. |
| [Set a capability choice](Device-Flowcards-Actions-set-capability-enum) | Choose an allowed value. |
| [Set a virtual sensor value (text)](Device-Flowcards-Actions-set-sensor-value) | Set a capability using its typed ID. |
| [Set a virtual sensor value (select)](Device-Flowcards-Actions-set-sensor-value-oc) | Set a capability selected from the device list. |
| [Set album art from image tag](Device-Flowcards-Actions-set-album-image-token) | Copy album art from an image Flow token to a Speaker. |
| [Set album art from URL](Device-Flowcards-Actions-set-album-image-url) | Download and set album art from an HTTP or HTTPS URL. |
| [Set camera image from image tag](Device-Flowcards-Actions-set-camera-image-token) | Copy a camera or doorbell image from an image Flow token. |
| [Set camera image from URL](Device-Flowcards-Actions-set-camera-image-url) | Download and set a camera or doorbell image from a URL. |

### Mode

[Mode Flowcards](Mode-Flowcards)

#### Triggers

| Card | Purpose |
| --- | --- |
| [Mode is on](Mode-Flowcards-Triggers-mode-on) | React when the selected Mode is switched on. |
| [Mode is off](Mode-Flowcards-Triggers-mode-off) | React when the selected Mode is switched off. |
| [Mode Changed](Mode-Flowcards-Triggers-mode-changed) | React to a change in the selected Mode. |

#### Actions

| Card | Purpose |
| --- | --- |
| [Set mode on, no trigger](Mode-Flowcards-Actions-mode-state-on) | Set a Mode on without firing the app’s custom Mode triggers. |
| [Set mode off, no trigger](Mode-Flowcards-Actions-mode-state-off) | Set a Mode off without firing the app’s custom Mode triggers. |

## Related guides

[Examples](Examples) · [Troubleshooting](Troubleshooting)
