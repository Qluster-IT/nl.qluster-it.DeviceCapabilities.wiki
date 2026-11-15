# Retrieve Insight Log Value

[App Flowcards](Flows) · [Actions index](Flows-Actions)

Read a device capability’s recorded Insight value from a chosen number of minutes ago.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*selector*) — Choose the device this card works with.
- **Capability** (*selector*) — Choose a capability offered by the selected device.
- **Numberof** (*number input*) — Enter the minutes to look back; `0` requests the latest recorded value.

## Output tokens

- **Device** (*string*) — The device name used for the Insight lookup.
- **Capability** (*string*) — The capability ID used for the Insight lookup.
- **User** (*string*) — The Homey user who changed the value, when Homey records it.
- **Client** (*string*) — The app/client that changed the value, when Homey records it.
- **Number** (*number*) — The numeric Insight value, when the recorded value is numeric.
- **Yes/No** (*boolean*) — The Yes/No Insight value, when the recorded value is Boolean.
- **Changed on (UTC)** (*string*) — The recorded change time in UTC.
- **Changed on (UTC tick)** (*number*) — The recorded time as a UTC tick value.
- **Duration till now (Milliseconds)** (*number*) — Elapsed time since the recorded change, in milliseconds.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a device and capability with an Insight log. Enter `0` for the latest recorded value or another number of minutes to look back. Output tokens include the value and, when recorded, who or what changed it and when. Missing history cannot be recreated.

## Example

Select a device and capability with an Insight log, set minutes to `0`, and connect the matching **Number** or **Yes/No** token to a later card. Compare the result with that capability’s Insight history.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
