# Set Expression: evaluate and return a value

[App Flowcards](Flows) · [Actions index](Flows-Actions)

Evaluate an expression and return its text, number, or Yes/No result as a token.

## Before you start

Select the exact device, app, zone, capability, or saved AVD field that the card should use. When a card changes device state, test it on a non-critical device first.

## Card settings

- **Expression** (*text input*) — Enter an expression that returns a value compatible with this card.

## Output tokens

- **Text** (*string*) — The result when the expression returns text.
- **Number** (*number*) — The numeric Insight value, when the recorded value is numeric.
- **Yes/No** (*boolean*) — The Yes/No Insight value, when the recorded value is Boolean.

A **token** is a value produced by a Flow card. Connect it from this card to the matching input on a later card instead of copying a live value by hand.

## How it works and limits

The result goes in the matching output token. This card does not set an AVD field. Results outside text, number, or Boolean do not produce one of these typed values.

## Example

Enter `21 * 2`, connect **Number** to a later numeric input, and run the Flow. The receiving card should get 42. For text, enter `"Ready"` and connect **Text**.

## Related

[General Flow guide](Flows) · [Troubleshooting](Troubleshooting)
