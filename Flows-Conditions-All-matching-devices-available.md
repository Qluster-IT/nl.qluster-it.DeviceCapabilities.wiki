# All devices are available

[App Flowcards](Flows) · [Conditions index](Flows-Conditions)

Check whether all devices matching optional brand and type filters are available.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Brand** (*selector*) — Optionally narrow the card to one owning app or brand.
- **Devicetype** (*selector*) — Optionally narrow the card to one device type.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a brand, device type, both, or neither. Every matching device must be available. If no device matches, the all-items check is true, so use filters that identify the set you need. Availability does not prove that commands will work.

## Example

Select the brand and device type used by the devices required for a task. Put this condition before its actions and verify that at least one device matches the filters.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
