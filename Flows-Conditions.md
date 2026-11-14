# Flow Conditions

Conditions determine whether a Flow continues through its **And** section. Device Capabilities provides the following conditions.

## Advanced Virtual Device list is value

Checks whether the selected list field currently equals a selected list option. Select the AVD, configured list field, and option. If the field or option is missing, verify that the list is configured and saved on the AVD.

## Set a Boolean capability and wait for an error

This condition sets a selected device capability to **true** or **false** and waits for a matching error. It is intended for device integrations that report a meaningful error when a command is issued, such as "already on", so the Flow can synchronize with the device's response.

**Use carefully:** the app retries the capability write at short intervals while waiting for the configured error, for up to about 20 seconds. Choose a capability for which repeated writes are safe, use the exact error identifier/text your device actually returns, and test the behavior on the target device. This is not a generic delay or a general-purpose "wait until on" card.

The community example recommends first running the device's ordinary action and inspecting the returned error so the matching value can be entered in this condition.

## App running

Checks whether the selected Homey app is currently running. If the app is not found or is not running, the condition returns false.

## All devices are available

Checks whether devices matching the optional brand and device-type filters are available. Use it as a readiness check before a sequence that relies on a group of devices.

## Design tips

- Conditions query current state; triggers respond to events.
- A capability condition does not guarantee that the device will accept every possible value.
- For a value that must remain valid over time, consider the [capability-duration trigger](Flows-Triggers) and a separate action/condition design.
- Use a [zone action](Flows-Actions) for bulk setting rather than creating duplicate actions for each matching device.
