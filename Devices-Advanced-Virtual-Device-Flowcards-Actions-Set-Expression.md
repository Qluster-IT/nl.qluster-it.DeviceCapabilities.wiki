# Set Expression (AVD field)

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Evaluate an expression and write its result to a selected AVD field.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Expression** (*text input*) — Enter an expression that returns a value compatible with this card.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a saved field and an expression that returns a compatible value. The optional mode controls whether matching AVD When cards run. For Better Logic Library syntax, use the separate BLL expression action.

## Example

Create a Number field named `Double value`, select it, enter `21 * 2`, choose **Nothing else**, and run the Flow. Verify 42.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
