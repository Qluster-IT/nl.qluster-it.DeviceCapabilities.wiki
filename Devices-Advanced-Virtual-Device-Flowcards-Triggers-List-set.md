# List set

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Triggers index](Devices-Advanced-Virtual-Device-Flowcards-Triggers)

Start a Flow when a selected AVD List field is written or changed.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

- **Value** (*string*) — The value written to the selected AVD field.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Select an Advanced Virtual Device and saved List field. The **Value** token contains the selected option ID, which can differ from its translated display label.

## Example

Create a List option with ID `home`, select **Changed**, and connect the trigger’s **Value** token to a notification. Choose `home`; the output should contain `home`.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
