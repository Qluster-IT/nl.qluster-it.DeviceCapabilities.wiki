# Set Unavailable

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Mark a selected AVD unavailable and show a message.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Advanced Virtual Device** (*selector*) — Choose the device this card works with.
- **Text** (*text input*) — Enter text or connect a compatible text token.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

This changes Homey’s reported availability for the virtual device; it does not diagnose the data source. Use Set Available to restore it.

## Example

Select a test AVD, enter `Waiting for a source update`, and run the action. Confirm Homey marks it unavailable with that message, then restore it.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
