# Mode

[Home](Home) > [Devices](Devices) > Mode

![Mode pairing artwork](images/mode.png)

*The app's Mode artwork, not a screenshot of the current pairing screens.*

## Add a Mode

1. Add a Homey device and choose **Virtual Devices > Mode**.
2. Give it a name such as **Holiday**, then choose a built-in icon or upload and save an SVG.
3. Finish pairing. Open the device and turn it on and off to check the toggle.

A Mode has one `onoff` capability. Each Mode is independent; turning Holiday on does not automatically turn Away off. Use a Flow if you want to coordinate them. The icon is decorative.

## Use it in Flows

Use Homey's standard on/off device conditions or actions when available. The app's [Mode triggers](Mode-Flowcards-Triggers) react to control changes. The two [no-trigger actions](Mode-Flowcards-Actions) set the state without explicitly firing those custom triggers. They only write when the requested state differs, and the write is asynchronous; do not assume completion ordering or use a custom Mode trigger as confirmation of a no-trigger action.

For a practical holiday switch see [Examples](Examples#use-a-holiday-mode). See also the [historical mode guide](http://blog.arjankranenburg.com/virtual-devices/mode), noting that Homey labels may have changed.
