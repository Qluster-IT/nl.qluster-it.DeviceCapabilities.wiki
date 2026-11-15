# Set Warning

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Show a warning message on a selected AVD.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Text** (*text input*) — Enter text or connect a compatible text token.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

The warning is separate from the value stored in a field. Use Clear Warning when the condition has ended.

## Example

Select a test AVD, enter `Check the filter`, and run the action. Confirm the warning appears, then clear it with the companion action.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
