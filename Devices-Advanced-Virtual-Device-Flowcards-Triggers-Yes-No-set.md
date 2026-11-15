# Yes/No set

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Triggers index](Devices-Advanced-Virtual-Device-Flowcards-Triggers)

Start a Flow when a selected AVD Yes/No field is written or changed.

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

Select an Advanced Virtual Device and saved Yes/No field. **Set** responds to writes; **Changed** only responds when the Boolean value differs.

## Example

Create a Yes/No field named `Window open`, select **Changed**, and add a Yes/No condition. Connect the trigger’s **Value** token to the condition. Set the field to Yes; the true branch should continue.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
