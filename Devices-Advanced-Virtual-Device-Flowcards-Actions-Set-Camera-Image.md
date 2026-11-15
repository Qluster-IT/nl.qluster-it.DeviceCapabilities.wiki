# Set Camera Image

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Set an AVD Camera field from an image token.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose one Camera field or **All Cameras** if offered.
- **Image** (*image token*) — Connect the snapshot/image token to this input. A text URL is not an image token.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose one saved Camera field or **All Cameras** if offered, and connect a compatible image token to the card’s image input. A text URL is not an image token. Automatic URL refresh can later replace a Flow image.

## Example

Create and save a Camera field, connect a snapshot image token, and run the action. Confirm that the snapshot changes. For an FTP sequence, see the [camera-field walkthrough](AVD-Camera-Fields#example-display-images-from-an-ftp-folder).

## Related

[Camera field setup](AVD-Camera-Fields) · [FTP image-token example](https://github.com/Qluster-IT/nl.qluster-it.FtpClient/wiki/Flow-Actions-Get-an-Image-Token)
