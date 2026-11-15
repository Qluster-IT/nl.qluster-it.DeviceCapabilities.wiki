# Set Available

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Mark a selected AVD available again.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Advanced Virtual Device** (*selector*) — Choose the device this card works with.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

This changes Homey’s availability state; it does not confirm that an external source or physical device is working.

## Example

After testing Set Unavailable, choose the same AVD and run this action. Confirm Homey reports it available.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
