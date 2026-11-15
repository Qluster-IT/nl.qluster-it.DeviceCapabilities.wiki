# Get Flows containing any objects

[App Flowcards](Flows) · [Actions index](Flows-Actions)

Find standard or Advanced Flows that contain selected devices, apps, variables, or zones.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Object Type** (*dropdown*) — Choose devices, apps, variables, or zones.
- **Filter** (*text input*) — Enter a name or ID; a trailing `*` performs a name-prefix search. JSON can specify several objects.
- **Flat** (*checkbox*) — Choose whether matching Flow names are returned as flat text.

## Output tokens

- **Flows (json)** (*string*) — JSON text describing matching objects and the Flows that contain them.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Enter an exact name or ID; a trailing `*` matches names beginning with that text. The Filter can also be JSON containing several names or IDs. **Flows** is JSON text. With **Flat** selected, each object’s matching Flow names become comma-separated text.

## Example

Choose **Variables**, enter the exact name `Laundry state`, leave **Flat** off, and connect the **Flows** output to a notification. Run the Flow; the token should contain JSON for matching objects and the Flows that reference them.

## Related

[Community guide to finding objects in Flows](https://community.homey.app/t/a-homey-script-to-find-any-items-devices-zones-apps-variables-in-any-flow/69904)
