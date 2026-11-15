# When capability has been a certain value for a period

[App Flowcards](Flows) · [Triggers index](Flows-Triggers)

Start a Flow when a capability matches a comparison for a chosen duration.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Device** (*selector*) — Choose the device this card works with.
- **Capability** (*selector*) — Choose a capability offered by the selected device.
- **Condition** (*dropdown*) — Choose how the capability value is compared.
- **Value** (*text input*) — Enter the threshold or text to compare.
- **Duration** (*number input*) — Enter how long the comparison must match.
- **Unit** (*dropdown*) — Choose seconds, minutes, hours, or days.
- **Mode** (*dropdown*) — Choose the one-time or every-time mode offered by the card.

## Output tokens

This card does not provide output tokens.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

Comparisons include equals, not-equals, contains, greater/greater-or-equal, and less/less-or-equal. Units are seconds, minutes, hours, and days. Match the comparison to the capability type. Homey must report the values for the app to track them.

**Historical screenshot note:** the linked community example is dated 24 May 2023; its Homey app interface is historical, while the example’s temperature threshold and five-minute duration are reproduced above.

## Example

For a numeric temperature capability, choose **greater than**, enter `60`, set `5` **minutes**, and select the desired one-time/every-time mode. Add a notification. A [community example posted on 24 May 2023](https://community.homey.app/t/neue-moglichkeiten-einer-trigger-karte-in-device-capabilities/81054) uses a Homey temperature above 60 degrees for five minutes; its screenshots show the interface of that time.

## Related

[Original example](https://community.homey.app/t/neue-moglichkeiten-einer-trigger-karte-in-device-capabilities/81054)
