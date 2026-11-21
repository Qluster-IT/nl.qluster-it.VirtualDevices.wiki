# Set album art from image tag

[Home](Home) > [Devices](Devices) > [Device](Device) > [Flowcards](Device-Flowcards) > [Actions](Device-Flowcards-Actions) > Set album art from image tag

Copy an image from a Flow image token to a virtual Speaker.

Card ID: `set_album_image_token`.

## Arguments and behavior

Select a virtual Speaker and drop an image token into the card. The app copies the image stream into the Speaker's album-art image, replacing the current art. The source stream must contain image data. Images larger than 5 MB are rejected.

This action is available only for Devices paired with class **Speaker**.

## Example

Create a virtual Device with class **Speaker**, then create a Flow that receives an image token from another app or Flow card. Add this action and select the virtual Speaker. Run the Flow and open the Speaker to verify the album art.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
