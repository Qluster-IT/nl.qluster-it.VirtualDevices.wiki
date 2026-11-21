# Set a capability choice

[Home](Home) > [Devices](Devices) > [Device](Device) > [Flowcards](Device-Flowcards) > [Actions](Device-Flowcards-Actions) > Set a capability choice

Card ID: `set_capability_enum`.

Select a Device and a choice-based **Capability** on it, then select one of the offered **Value** choices. The choices depend on the capability. The card has no output tokens. The write is direct and does not guarantee that Device control triggers run.

For example, add `thermostat_mode` to a Thermostat, select it in this action and choose **Heat**. Run the Flow and check the virtual thermostat's mode. This does not control a real heater without a separate Flow.
