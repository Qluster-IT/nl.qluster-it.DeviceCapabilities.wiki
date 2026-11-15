# Set text capabilities in a zone

[App Flowcards](Flows) · [Actions index](Flows-Actions)

Write the same text value to matching devices in a Homey zone.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Deviceclass** (*selector*) — Optionally narrow the card to one Homey device class.
- **Brand** (*selector*) — Optionally narrow the card to one owning app or brand.
- **Devicetype** (*selector*) — Optionally narrow the card to one device type.
- **Capability** (*selector*) — Choose a capability offered by the selected device.
- **Text** (*text input*) — Enter the value in the type expected by the selected capability.
- **Zone** (*selector*) — Choose a Homey zone.
- **Tag** (*text input*) — Alternatively, supply a zone ID as text or a Flow tag.
- **Subzones** (*dropdown*) — Choose whether matching subzones are included.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a capability and zone; optional device class, brand, and device type narrow the target set. Select a zone or supply its tag; subzones are optional. Only devices with the capability are changed, and their integrations decide which values they accept.

## Example

Select a zone and text capability, enter `Away`, and run the Flow. Check one matching device. For regular use, choose a value accepted by the device’s own app and add the necessary filters.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
