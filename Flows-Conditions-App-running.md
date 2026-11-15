# App running

[App Flowcards](Flows) · [Conditions index](Flows-Conditions)

Check whether a selected Homey app is currently running.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **App** (*selector*) — Choose a Homey app from autocomplete.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

The condition is false if Homey cannot find the app or its state is not `running`. It does not check whether a particular device is ready.

## Example

Select the integration app needed by a later action and place this card before that action. Test while the app is running and, during safe maintenance, when it is stopped.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
