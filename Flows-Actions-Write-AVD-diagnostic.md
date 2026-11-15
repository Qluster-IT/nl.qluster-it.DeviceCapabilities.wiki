# Write in Diagnostic

[App Flowcards](Flows) · [Actions index](Flows-Actions)

Write diagnostic details for a selected AVD to the app log.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Advanced Virtual Device** (*selector*) — Choose the Advanced Virtual Device to inspect.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Use this when support needs the device configuration and state recorded in diagnostics. The data may contain private names, settings, and values; review and redact it before sharing.

## Example

Select a non-sensitive test AVD, run the action, and check Device Capabilities diagnostics for the entry. Review logs before sharing them.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
