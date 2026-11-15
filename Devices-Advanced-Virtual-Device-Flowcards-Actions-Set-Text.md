# Set Text

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Set one or all saved Text fields on an AVD.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Text** (*text input*) — Enter text or connect a compatible text token.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a named Text field or **All Texts** if offered. The optional mode controls whether matching AVD When cards also run. A saved field is required.

## Example

Create and save `Room summary`, select it, enter `Away`, and choose **Nothing else**. Run the Flow and confirm the field displays `Away`. **All Texts** sends the same value to every selected Text field.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
