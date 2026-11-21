# Set album art from URL

[Home](Home) > [Devices](Devices) > [Device](Device) > [Flowcards](Device-Flowcards) > [Actions](Device-Flowcards-Actions) > Set album art from URL

Download album art from an HTTP or HTTPS URL for a virtual Speaker.

Card ID: `set_album_image_url`.

## Arguments and behavior

Enter **URL** and select a virtual Speaker. The URL must use HTTP or HTTPS. The app follows redirects, requires a successful image response, and rejects images larger than 5 MB. Use a stable direct image URL rather than a sign-in or page URL.

This action is available only for Devices paired with class **Speaker**.

## Example

Create a Speaker and enter the direct URL of an album image. Run the Flow and open the Speaker. Replace the URL if the host requires authentication or does not return a plain image response.

[More examples](Examples) · [Troubleshooting](Troubleshooting)
