# Mode Changed

[Home](Home) > [Devices](Devices) > [Mode](Mode) > [Flowcards](Mode-Flowcards) > [Triggers](Mode-Flowcards-Triggers) > Mode Changed

React to a change in the selected Mode.

Card ID: `mode_changed`.

## Arguments, tokens and behavior

Select a Mode. There are no output tokens. The control listener schedules this trigger after a short delay; it may run for either on or off. The no-trigger actions do not explicitly fire it.

## Example

Add a Mode named **Holiday**. Create a Flow with this trigger for Holiday and a notification action with text “Holiday changed”. Toggle Holiday; expect the notification. Use a standard on/off condition if the action should run only in one state.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
