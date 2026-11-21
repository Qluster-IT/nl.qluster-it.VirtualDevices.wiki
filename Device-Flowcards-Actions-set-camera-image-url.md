# Set camera image from URL

[Home](Home) > [Devices](Devices) > [Device](Device) > [Flowcards](Device-Flowcards) > [Actions](Device-Flowcards-Actions) > Set camera image from URL

Download a camera or doorbell image from an HTTP or HTTPS URL.

Card ID: `set_camera_image_url`.

## Arguments and behavior

Enter **URL** and select a virtual Camera or Doorbell. The URL must use HTTP or HTTPS. The app follows redirects and rejects unsuccessful responses or images larger than 5 MB.

This action is available only for Devices paired with class **Camera** or **Doorbell**.

## Example

Pair a Camera or Doorbell and enter a direct public image URL. Run the Flow and open the virtual Device to verify the image. Use a URL that remains accessible to the Homey and does not require a private sign-in session.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
