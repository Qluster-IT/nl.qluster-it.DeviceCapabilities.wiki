# Flow Actions

Actions run in the **Then** section. They can set real-device capabilities, read Insight history, or update an AVD.

## Set capabilities in a zone

The app provides actions for setting a capability to:

- **Text**
- **Number**
- **Percentage**
- **Yes/No**
- **JSON**

Choose the device class, capability, value, and zone. Brand and device type can narrow the match; subzones can be included. A separate zone/tag input is available where supported by the card.

Only devices matching the selected class and exposing the selected capability are targeted. For JSON, enter valid JSON: text values require double quotes (for example, `"eco"`), while numeric/Boolean values do not (for example, `0.25` or `true`). Use the action type that matches the actual capability's expected value.

**Example:** set a curtain position capability to `0` in a zone and include its subzones to request that matching curtains close. Use a value confirmed by the device's own app/driver; conventions can vary between devices.

## Retrieve an Insight value from the past

The Insight retrieval actions return the value from a selected number of minutes ago. Set minutes to **0** for the latest value. Tokens can include:

- Device and capability
- Number or Boolean value
- User and client that changed the value, when Homey recorded them
- Change time and elapsed duration

One card uses device/capability selectors; an advanced card accepts device and capability names or IDs as text. The action depends on Insight history (and supports On/Off); if Homey did not record the capability, it cannot return a historical value.

## Set AVD fields

Select an AVD and configured field, then set the appropriate value:

- **Set Text**
- **Set Number**
- **Set Yes/No**
- **Set Button**
- **Set List** by selecting an option, or by supplying text where supported
- **Set Camera Image**

The field must exist in the device's repair settings. The app triggers the corresponding AVD field trigger so Flows can react to the update.

## Set AVD status

- **Set Status** sets status text.
- **Set Status with Number** sets status text and a number.

The actions include an option to refresh the mobile app display. Use the number form when the tile should show a numeric component alongside the text.

## Expressions

The app provides expression-related actions for setting an AVD field and an **Execute Expression** utility action. The BLL expression action requires Better Logic Library. Keep expression logic simple, document any custom function it depends on, and test with known inputs.

## Rename and warning actions

- **Set the Name of a field** changes the configured field's name.
- **Set Name** changes the AVD's device name.
- **Set Warning** places a warning on the AVD.
- **Clear Warning** removes the warning.

## Availability actions

- **Set Advanced Virtual Device Unavailable with message** marks the selected AVD unavailable and supplies a message.
- **Set Advanced Virtual Device Available** marks it available again.

Use these for deliberate status/control scenarios; do not use them in place of diagnosing why a device has stopped responding.

## Diagnostic and Flow-search utilities

- **Write Advanced Virtual Device in Diagnostic** writes selected AVD information to diagnostics for support.
- **Get Flows containing Object** searches for Flows containing a selected object type and filter, with an option to return a flat result.

These are utility actions rather than controls for a physical device.
