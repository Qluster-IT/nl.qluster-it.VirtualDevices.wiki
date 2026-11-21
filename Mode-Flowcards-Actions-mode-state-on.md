# Set mode on, no trigger

[Home](Home) > [Devices](Devices) > [Mode](Mode) > [Flowcards](Mode-Flowcards) > [Actions](Mode-Flowcards-Actions) > Set mode on, no trigger

Set a Mode on without firing the app’s custom Mode triggers.

Card ID: `mode_state_on`.

## Arguments, tokens and behavior

Select a Mode. There are no output tokens. If already on, this does nothing. Otherwise the app waits for the `onoff` write without explicitly firing its custom Mode triggers. A failed write fails the action.

## Example

Add a Mode called **Holiday**. Create a manually runnable Flow with this action selecting Holiday. Turn Holiday off first, then run the Flow and open the device to check that it becomes on. A Flow using the app’s Mode is on trigger is not explicitly started by this action.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
