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

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Better Logic Library must be installed and its reflection integration enabled. Enter BLL syntax and choose a saved destination field that can hold the result.

## Example

Install Better Logic Library and enable its integration. For a Text field, enter the BLL expression `"Ready"`, choose **Nothing else**, and run the Flow. The field should display Ready. See the [BLL coding guide](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Coding).

## Related

[BLL coding and expressions](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Coding) · [BLL app settings](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-Settings)
