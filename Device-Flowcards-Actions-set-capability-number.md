# Set a numeric capability value

[Home](Home) > [Devices](Devices) > [Device](Device) > [Flowcards](Device-Flowcards) > [Actions](Device-Flowcards-Actions) > Set a numeric capability value

Card ID: `set_capability_number`.

Select a Device and a numeric **Capability** from that device, then enter a number or insert a numeric token in **Value**. The card has no output tokens. Homey may reject values outside the capability's supported range. This writes the virtual value directly, not a physical sensor, and does not guarantee that the Device control triggers run.

For example, select `measure_temperature` on a Sensor and set **Value** to `21.5`. Run the Flow and open the Device to check the reading. To copy a real sensor, insert its temperature token instead; see [Examples](Examples#copy-a-temperature).
