# Pressed / changed

[Home](Home) > [Devices](Devices) > [Device](Device) > [Flowcards](Device-Flowcards) > [Triggers](Device-Flowcards-Triggers) > Pressed / changed

React when the selected Device control changes.

Card ID: `press`.

## Arguments, tokens and behavior

Select a Device. There are no output tokens. The listener processes control changes in a 500 ms batch and schedules this trigger after a short delay for each changed capability. It ignores an unchanged `onoff` value. Other selected controls can trigger it too, so it is not just an on event. Direct sensor-value writes should not be relied on to invoke this listener.

## Example

Add a Device with `onoff` called **Test switch** and a real light. Create a Flow with this trigger for Test switch, add a standard condition that Test switch is on, and then the light’s turn-on action. Change the virtual control from off to on; the light should turn on.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
