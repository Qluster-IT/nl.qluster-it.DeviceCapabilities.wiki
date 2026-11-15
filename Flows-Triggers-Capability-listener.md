# Capability listener

[App Flowcards](Flows) · [Triggers index](Flows-Triggers)

Start a Flow when a selected device capability changes.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*selector*) — Choose the device this card works with.
- **Capability** (*selector*) — Choose a capability offered by the selected device.

## Output tokens

- **User** (*string*) — The Homey user who changed the value, when Homey records it.
- **Client** (*string*) — The app/client that changed the value, when Homey records it.
- **Device ID** (*string*) — The device ID reported for this event.
- **Device Name** (*string*) — The device name reported for this event.
- **Text 1** (*string*) — Text value reported by the selected capability, when applicable.
- **Number 1** (*number*) — Numeric value reported by the selected capability, when applicable.
- **Yes/No 1** (*boolean*) — Yes/No value reported by the selected capability, when applicable.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Choose a device and one of its capabilities. The app can only notice changes the device integration reports. Use the value token that matches the capability type; user and client details depend on information Homey provides.

## Example

Select a device and changing Boolean capability, such as a bin-full sensor if your vacuum exposes one. Add a Yes/No condition, connect **Yes/No 1** to its value, then send a notification when true.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
