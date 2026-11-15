# Set the Name of a field

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Change the displayed name of a saved AVD field.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Name** (*text input*) — Enter the new display name.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

This changes the visible title, not the stored field ID or the Homey device name. Check selectors after renaming because a Flow may show the updated label.

## Example

Select the field shown as `Text 1`, enter `Room summary`, and run the action. Reopen a selector and verify the new name.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
