# Set List from text

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Set a List field from text or a text token containing an option ID.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Value** (*text input*) — Enter the exact configured option ID or connect a text token.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a saved field and supply text that exactly matches a configured option ID. The optional mode controls whether matching AVD When cards run.

## Example

Create an option with case-sensitive ID `away`, select the List field, enter `away` (or connect a token that returns exactly that ID), and choose **Nothing else**. Verify the displayed option.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
