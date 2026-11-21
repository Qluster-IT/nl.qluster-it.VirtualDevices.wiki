# Getting started

[Home](Home) > Getting started

## Before you start

Install [Virtual Devices](https://homey.app/a/com.arjankranenburg.virtual/) on a compatible Homey. The app ID is `com.arjankranenburg.virtual`. You need access to Homey's device and Flow screens. A virtual device is only a Homey representation, not a sensor or a physical switch.

## Add your first switch

1. In Homey, add a device, choose **Virtual Devices**, then **Device**, and start pairing.
2. Enter a recognizable name, such as **Test switch**. Choose a built-in icon or upload an SVG icon and save it.
3. Choose a device class such as **Socket**. A class describes the kind of device Homey should display; it does not connect hardware.
4. On the capabilities screen, confirm **On/Off** is selected, then choose **Next**. Review the options and select **Add Device**. Capabilities are the controls and values a device exposes.
5. Open the new device and switch it on and off. Its displayed state should change. No physical appliance changes by itself.

![The New Device dialog with Virtual Devices listed under Your Brands](images/getting-started-add-device.png)

*In the New Device dialog, select Virtual Devices under Your Brands.*

![The Virtual Devices types in the New Device dialog](images/getting-started-virtual-devices.png)

*Choose Device for configurable capabilities or Mode for a single on/off state.*

The available classes and capabilities depend on Homey and its version. The class presets select different defaults; check them before finishing. To connect a real device, create a Flow with an appropriate trigger and a real-device action. Test the Flow with safe equipment.

## Next steps

See [Device](Device) for capability choices, [Mode](Mode) for a simple independent flag, or [Examples](Examples) for a first Flow.
