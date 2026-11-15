# Set percentage capabilities in a zone

[App Flowcards](Flows) · [Actions index](Flows-Actions)

Set a percentage capability on matching devices in a Homey zone.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Deviceclass** (*selector*) — Optionally narrow the card to one Homey device class.
- **Brand** (*selector*) — Optionally narrow the card to one owning app or brand.
- **Devicetype** (*selector*) — Optionally narrow the card to one device type.
- **Capability** (*selector*) — Choose a capability offered by the selected device.
- **%** (*range input*) — Enter the value in the type expected by the selected capability.
- **Zone** (*selector*) — Choose a Homey zone.
- **Tag** (*text input*) — Alternatively, supply a zone ID as text or a Flow tag.
- **Subzones** (*dropdown*) — Choose whether matching subzones are included.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a percentage capability and zone. Optional device and subzone filters narrow or expand the target set. Confirm the capability’s scale and direction; integrations can represent percentages differently.

## Example

Select one test device and its percentage capability, enter a safe sample such as `25`, and verify how the device interprets it before including other devices.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
