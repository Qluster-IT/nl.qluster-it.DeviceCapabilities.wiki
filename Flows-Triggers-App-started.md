# App started

[App Flowcards](Flows) · [Triggers index](Flows-Triggers)

Start a Flow when a selected Homey app starts.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **App** (*selector*) — Choose a Homey app from autocomplete.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

This can run startup steps after an integration restarts. It does not confirm that a physical device has finished starting or is ready for commands.

## Example

Select the integration app used by a device, then add a notification such as `Integration started`. During a safe test, restart that app; the Flow should run when Homey reports it starting.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
