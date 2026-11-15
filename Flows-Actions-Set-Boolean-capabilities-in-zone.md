# Set true/false capabilities in a zone

[App Flowcards](Flows) · [Actions index](Flows-Actions)

Set a Boolean capability to Yes or No on matching devices in a zone.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Deviceclass** (*selector*) — Optionally narrow the card to one Homey device class.
- **Brand** (*selector*) — Optionally narrow the card to one owning app or brand.
- **Devicetype** (*selector*) — Optionally narrow the card to one device type.
- **Capability** (*selector*) — Choose a capability offered by the selected device.
- **Yes/No** (*checkbox*) — Enter the value in the type expected by the selected capability.
- **Zone** (*selector*) — Choose a Homey zone.
- **Tag** (*text input*) — Alternatively, supply a zone ID as text or a Flow tag.
- **Subzones** (*dropdown*) — Choose whether matching subzones are included.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Optional device-class, brand, type, and subzone filters determine which matching devices are targeted. Check what true and false mean for each device; true is not always physically open or on.

## Example

Select one test device and its Boolean capability, choose **Yes**, and verify the reported state. Add other devices only after checking that the value means the same thing for them.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
