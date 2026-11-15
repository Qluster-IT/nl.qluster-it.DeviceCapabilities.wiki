# Set Button

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Set one or all saved Button fields on an AVD.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Boolean** (*checkbox*) — Choose Yes/true or No/false, or connect a Boolean token.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a saved Button field or **All Buttons** if offered. Its meaning depends on the Button representation. The optional mode controls whether matching AVD When cards run.

## Example

Create and save `Lamp control`, select it, choose the intended state, and run the action. Verify the Button. Configure any real-device command and feedback path separately.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
