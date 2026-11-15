# Set Expression with Better Logic Library

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

Evaluate a Better Logic Library expression and write its result to an AVD field.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*device selector*) — Choose the device this card works with.
- **Field** (*selector*) — Choose a field configured and saved on the selected AVD.
- **Expression** (*text input*) — Enter an expression that returns a value compatible with this card.
- **Mode** (*dropdown*) — Choose whether the matching AVD When card also runs.

## Output tokens

This card does not provide output tokens.

## How it works and limits

Better Logic Library must be installed and running. Enter a bare BLL expression, without `{[ ]}`, and choose a saved destination field that can hold the result. Enabling a reflection source is a separate setting for following that source's values, not a requirement for this action.

## Example

Install Better Logic Library. For a Text field, enter the BLL expression `"Ready"`, choose **Nothing else**, and run the Flow. The field should display Ready. See [BLL coding](BLL-Coding) for the different expression formats.

## Related

[BLL coding and expressions](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Coding) · [BLL app settings](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-Settings)
