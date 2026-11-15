# Set mode off, no trigger

[Home](Home) > [Devices](Devices) > [Mode](Mode) > [Flowcards](Mode-Flowcards) > [Actions](Mode-Flowcards-Actions) > Set mode off, no trigger

Set a Mode off without firing the app’s custom Mode triggers.

Card ID: `mode_state_off`.

## Arguments, tokens and behavior

Select a Mode. There are no output tokens. If already off, this does nothing. Otherwise the app starts an asynchronous `onoff` write without explicitly firing its custom Mode triggers. The action returns before the write completes and logs write errors, so do not use the action result as proof that the state has already changed.

## Example

Add a Mode called **Holiday**. Create a manually runnable Flow with this action selecting Holiday. Turn Holiday on first, then run the Flow and open the device to check that it becomes off. A Flow using the app’s Mode is off trigger is not explicitly started by this action.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
