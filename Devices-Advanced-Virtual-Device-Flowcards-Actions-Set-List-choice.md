# Set List (choose an option)

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Set a List field by selecting one of its configured options.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Value** (*selector*) — Choose one of the configured list options.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a saved List field and one of its options. The selected option ID is written to the field; the optional mode controls whether matching AVD When cards run.

## Example

Create a List option with ID `home` and title `Home`. Select it, choose **Nothing else**, and run the Flow. The field should show Home and store the ID `home`.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
