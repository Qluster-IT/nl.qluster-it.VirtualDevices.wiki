# Set camera image from image tag

[Home](Home) > [Devices](Devices) > [Device](Device) > [Flowcards](Device-Flowcards) > [Actions](Device-Flowcards-Actions) > Set camera image from image tag

Copy an image from a Flow image token to a virtual Camera or Doorbell.

Card ID: `set_camera_image_token`.

## Arguments and behavior

Select a virtual Camera or Doorbell and drop an image token into the card. The source stream must contain image data. Images larger than 5 MB are rejected.

This action is available only for Devices paired with class **Camera** or **Doorbell**.

## Example

Pair a Camera or Doorbell Device. Create a Flow with a card that supplies an image token, add this action, select the virtual Device, and run the Flow. Open the virtual Device to confirm that the image updates.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
