# Flow Triggers

Triggers start a Flow when their selected event occurs. The app's current listing includes these groups.

## Advanced Virtual Device field triggers

Select an AVD and configured field:

- **Text set**
- **Number set**
- **Yes/No set**
- **Button pushed**
- **List set**

Most field triggers offer modes for **Set** and **Changed**. Use **Set** to react whenever the field is written; use **Changed** when the new value must differ from the previous one. The deprecated **Status set** trigger can target text, number, or either part of a legacy Status field.

These triggers only work for fields configured on the selected AVD. If the field is missing from autocomplete, add and save it in the device's repair settings first.

Homey's default capability triggers are separate from these AVD-specific triggers. A reflected update can execute an AVD field trigger, and a field value change may also affect a Homey default trigger. See [Real fields and default Flow cards](AVD-Real-Fields-and-Flow-Cards) and [Reflection and React](AVD-Reflection-and-React) when diagnosing duplicate Flows.

**Deprecated:** the dedicated **Status set** trigger is a legacy card. For new configurations, use a regular Text field for tile text and trigger from **Text set**.

## Device capability listener

The **Listen (watch) from Device for Capability** trigger monitors a chosen device capability and starts the Flow when it changes. Use this for capabilities that the device's own app does not expose as a dedicated trigger, if Homey reports the change to the app.

The new value is available as a token. User/client or related device tokens are available only when Homey has that information; the app listing specifically calls out On/Off and capabilities with Insights.

## Capability has held a value

The duration trigger fires when a device capability has matched a selected comparison/value for a specified duration. It supports comparisons such as equals, not-equals, contains, greater/greater-or-equal, and less/less-or-equal, and time units from seconds through days. The card also offers one-time/every-time trigger modes.

Use this to model sustained conditions, for example a sensor remaining above a threshold for several minutes. Confirm that the capability type supports the comparison you choose.

## App started

Starts when the selected Homey app starts. Use this for startup coordination or to run an initialization sequence after an app restart.

## Zone active/inactive

Starts when a zone becomes active or inactive. The trigger provides the zone ID, zone name, and active-state tokens.

## Device available/unavailable

Starts when a matching device becomes available or unavailable. You can filter by availability direction and optionally by brand and device type. Tokens include device identity, availability, an unavailable message where supplied, and zone information.

## Choosing the right trigger

- Use the **AVD field trigger** for a value or control on your virtual device.
- Use the **capability listener** for state changes on a real device.
- Use the **duration trigger** when the state must persist, rather than merely occur.
- Use **availability** triggers to respond to Homey's reported connection state, not as a substitute for device-specific health checks.

See [Conditions](Flows-Conditions) and [Actions](Flows-Actions) for the next steps in these patterns.
