# Button pushed

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Triggers index](Devices-Advanced-Virtual-Device-Flowcards-Triggers)

Start a Flow when a selected AVD Button field is written or changed.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

- **Value** (*boolean*) — The value written to the selected AVD field.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Select an Advanced Virtual Device and saved Button field. The **Value** token is Boolean; how the Button is represented depends on its saved field settings.

## Example

Create a Button field named `Lamp control`, select **Changed**, and connect its **Value** token to a compatible Boolean input on the lamp action. Test both button states and verify the device receives the intended command.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
