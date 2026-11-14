# Use Cases

The examples below illustrate patterns enabled by Device Capabilities. They are starting points, not ready-made automations: adapt capability IDs, values, fields, and filters to the devices on your Homey.

## 1. Notify when a device capability changes

Use the capability listener to watch a device capability that has no suitable trigger in its own app.

1. Add **Listen (watch) from Device for Capability**.
2. Select the device and capability from autocomplete.
3. Use its value token in a condition or following action.
4. For example, when a vacuum's `bin_full` capability becomes true, send a notification.

User/client tokens are only available when Homey provides the origin information for that capability.

## 2. Control compatible devices across a zone

Use a zone action to set a capability on all matching devices in one room or zone.

For example, set a curtain position capability across the Home zone, optionally including subzones. Select the correct device class and capability, then choose a value that the device drivers accept. Use brand or device-type filters when only some devices should be affected.

## 3. Create a combined room control

Build an AVD with buttons for media or lighting, text fields for track/artist information, and number fields for curtain position or volume. Add Flows to:

- send commands when an AVD control changes;
- update the AVD when a real device changes;
- show a status on the tile.

The AVD forum tutorial demonstrates combining music controls, media information, multiple curtains, and TV/Xbox buttons on a single Living Room device.

For a complete walkthrough and more community-inspired examples, see [AVD Examples](AVD-Examples) and the [individual field guides](Devices-Advanced-Virtual-Device).

## 4. Display a compact multi-value status

Use an AVD to display values that would otherwise occupy several dashboard tiles. Create an appropriate number or text field, then update it from real-device capabilities. For textual tile status, use a Text field rather than the deprecated dedicated Status field. Where the app's reflection/calculation configuration is available, aggregate multiple numeric sources (for example, mean or maximum) and format the resulting value.

The AVD's device class and selected tile field affect how Homey displays information, so test the result in the client where you plan to use it.

## 5. Retrieve a past value and its origin

Use **Retrieve Insight Log Value** with the device, capability, and number of minutes. Pass the value and, when present, user/client tokens into a notification or log action. Use zero minutes for the most recent value.

This pattern requires the capability to have suitable Insight history. It cannot provide missing historical records.

## 6. Coordinate with an app or device's availability

Use **App started** to run setup after an integration restarts. Use the availability trigger or **All devices are available** condition to coordinate an operation that needs a set of devices online.

Availability is Homey's reported state. It may not prove that every device-specific command will succeed.

## 7. Wait for a device-reported command error

For integrations that report a useful error when a requested state is already reached, use **Set Device.Capability to True or False and wait for error**. The official forum gives a television power-on example.

Because the card retries writes while it waits for the selected error, use it only when repeated commands are safe and the expected error can be matched reliably. See [Conditions](Flows-Conditions).

## 8. Public announcement system

The linked [Public Announcement tutorial](https://community.homey.app/t/tutorial-how-to-make-a-great-public-announcement-p-a-system-with-any-device/43481) combines text-to-speech/media apps with speaker devices. It uses Device Capabilities in an example involving a TV capability monitor so playback starts after the TV is ready. The tutorial is an integration example; its other apps and device setup are separate requirements.

## More examples

- [Advanced Virtual Device tutorial](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198)
- [AVD template with Flow example](https://community.homey.app/t/advanced-virtual-device-share-your-device/68676/3)
- [Device Capabilities support topic](https://community.homey.app/t/app-pro-device-capabilities-enhance-the-capabilities-of-devices/43287)
- [AVD example gallery](AVD-Examples)
