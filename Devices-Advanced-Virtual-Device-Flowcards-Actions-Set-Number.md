# Set Number

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Set one or all saved Number fields on an AVD.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Number** (*number input*) — Enter a number or connect a compatible numeric token.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a saved Number field or **All Numbers** if offered. Supply a numeric value or token. The optional mode controls whether matching AVD When cards run.

## Example

Create and save `Target level`, select it, enter `25`, and choose **Nothing else**. Run the Flow and verify 25. Use **All Numbers** only when the same value suits every field.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
