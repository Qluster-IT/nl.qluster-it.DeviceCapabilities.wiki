# Zone active changed

[App Flowcards](Flows) · [Triggers index](Flows-Triggers)

Start a Flow when a Homey zone becomes active or inactive.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Active** (*dropdown*) — Choose both zone states, activation, or deactivation.

## Output tokens

- **Zone ID** (*string*) — The ID of the zone that changed.
- **Zone Name** (*string*) — The name of the zone that changed.
- **Active** (*boolean*) — Whether the zone is now active.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose **Both**, **Active**, or **Inactive**. Tokens identify the zone and its new active state. Zone activity is not a sensor reading or device-availability check.

## Example

Choose **Active**, then add a notification and connect **Zone Name** to its text. When a zone becomes active, the message should name it.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
