# AVD Camera Fields

[Back to Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Common field settings](AVD-Field-Configuration)

A Camera field presents an image on an AVD. It can obtain a snapshot from a URL accessible to Homey or receive an image token through a Flow. It is not a general-purpose live-video player.

Camera fields have no Show as selector, field Icon selector, or real-field/default-Flowcards checkbox. Their image action is separate from the options described in [Real fields and default Flow cards](AVD-Real-Fields-and-Flow-Cards).

![Illustration comparing AVD field types](AVD-Field-Types.svg)

*Illustration, not a Homey screenshot.*

## Configure a URL snapshot

1. In the AVD repair screen select **Create Camera** and give it a name, such as `Front door`.
2. Enter the image **URL**. It must be reachable from Homey's network and return a suitable image; a browser login page or a video stream is not the same as an image snapshot.
3. Set **Interval in Seconds** to the desired refresh interval. The screen accepts 0 to 86400 seconds; **0 disables automatic refresh**.
4. Save and open the AVD to verify the image. Choose a sensible interval for the camera, Homey, and your network rather than refreshing excessively.

Keep snapshot URLs and credentials private. Avoid publicly exposing a camera just to make a URL reachable, and follow the camera vendor's guidance for secure local access.

## Set an image from a Flow

1. Create and name a Camera field, then save the AVD.
2. Create a Flow that obtains an **image token** from a compatible app or device.
3. Add **Set Camera Image**, select the AVD and camera field, and supply that image token.
4. Run the Flow and confirm that the displayed image changes.

A configured URL and a Flow-supplied image are different sources. An automatic URL refresh can subsequently replace a Flow-supplied image; choose the interval and update strategy to match the result you want.

## Example: event snapshot

Use a compatible doorbell's event as the trigger, obtain its snapshot image token, and set it on an AVD camera field. If the device/app does not supply an image token, consult its own documentation for a supported image source rather than assuming that a text URL is an image token. Set the AVD's interval to **0** if you want to avoid periodic URL refreshes, and test with a real event.

## Remove or troubleshoot a camera

- The repair screen notes that after removing a camera by clearing its name or URL, the Device Capabilities app requires a restart to remove the image from the AVD.
- If an image does not appear, verify reachability **from Homey's network**, the returned image format, the URL's authorization requirements, and the Flow's image token.
- If the image is old, check the refresh interval and whether the source itself returns a fresh snapshot. A value of `0` deliberately turns off automatic refresh.
- If the wrong image returns after a Flow, check whether a configured URL refresh is replacing it.
