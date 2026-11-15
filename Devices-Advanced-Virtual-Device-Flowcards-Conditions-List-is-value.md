# List is value

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Conditions index](Devices-Advanced-Virtual-Device-Flowcards-Conditions)

Check whether an AVD List field contains a selected option.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Value** (*selector*) — Select or enter the value used by this card.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

The comparison uses the option’s stored ID. A translated title can differ from that ID; use the exact option shown by the card.

## Example

Create a List option with ID `away`, select it in this condition, and place the condition after an action that sets the field. The condition is true for `away` and false for another option.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
