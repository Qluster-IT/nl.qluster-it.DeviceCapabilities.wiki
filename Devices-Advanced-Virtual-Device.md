# Advanced Virtual Device

An **Advanced Virtual Device (AVD)** is a configurable virtual Homey device. Use its fields to represent useful information or controls, then connect them to real devices with Flows. The AVD driver is the only device type currently listed for Device Capabilities.

## Create one

1. Add a device in Homey and select the Device Capabilities virtual-device driver.
2. Choose an icon or a template if you want to start from an existing design.
3. Name the device and place it in a Homey zone.
4. Open the device's **Repair/Settings** screen to configure its fields and behavior.

## Configure fields

The repair screen lets you name and configure fields, order them, and choose icons where supported. The current Homey listing describes these field types:

| Field | Typical use |
| --- | --- |
| **Text** | Labels, messages, names, or formatted information. |
| **Number** | Measurements, counters, percentages, and numeric controls. |
| **Yes/No** | Boolean state, such as open/closed or active/inactive. |
| **Button** | A control that a Flow can treat as a button press or persistent indicator. |
| **List** | A selectable value from a configured set of choices. |
| **Camera** | A camera image field that can be updated by a Flow. |
| **Status** | Text (and optionally a number) intended for the device tile's status indicator. |

The Homey listing describes fields as addable without a fixed count. The Homey client may display different field types in different places.

### Names and capabilities

Give each field a clear name. The name is used to identify the field in the device UI and Flow-card selectors. Only configured fields are available to their corresponding field actions and triggers. If a Flow cannot find a field, check that it has been added and saved in the repair screen.

### Device class and energy

Choose a device class that matches how you intend to use the AVD. Changing the class can change Homey's standard behavior and cards associated with that class; the repair screen warns that existing Flows may be affected. Use the cumulative-energy option only when the represented energy value is cumulative rather than instantaneous.

### Ordering and icons

Use the field-order controls to arrange fields after they have been saved. The app supports choosing app-provided and custom icons; custom icons can also be managed from [App Settings](App-Settings). If you change an icon that is already in use and the change is not immediately visible, restart the Device Capabilities app and check again.

## Status indicator and tile controls

An AVD can display a textual status on its device tile. Configure a status field and select it as the status indicator from the device settings in the Homey mobile app. The **Set Status** action can set the text; **Set Status with Number** can set text and a numeric value together.

An AVD button can also be used as a tile control. A Flow can set its light/dark state as a status, so the button can act as a control while continuing to indicate the state of the system it represents. The app also allows the device-tile button to be hidden from the device itself when that is preferable.

## Reflect values from other sources

Where the repair screen offers a **Reflect** source, you can configure a field to update from a selected device property or supported app source instead of writing a periodic polling Flow. Multiple device properties can be selected for supported fields. The UI offers calculations such as sum, mean, median, minimum, and maximum; BLL expressions are available when Better Logic Library is installed.

Reflection is useful for combining values or showing them on a single AVD. Validate that the source property has the expected type and that any formatting, unit, or calculation matches the displayed value. Optional integrations do not make basic AVD operation unavailable.

## Connect the AVD to devices

The AVD's fields do not automatically control other Homey devices. Add Flows such as:

- AVD button changed → turn a real device on/off.
- AVD list changed → select a mode on a real device.
- Real device capability changed → set a matching AVD field.
- Several real-device values changed → update an AVD status or aggregate field.

For reliable state, reflect real-device changes back to the AVD. Be careful to avoid a loop where the reflected update triggers a second command.

## Flow cards for AVD fields

- **When:** Text set, Number set, Yes/No set, Button pushed, List set, or Status set.
- **And:** List is value.
- **Then:** set a field, status, camera image, name, or warning; set a field from an expression; or set the device available/unavailable.

See [Triggers](Flows-Triggers), [Conditions](Flows-Conditions), and [Actions](Flows-Actions) for details.

## Share and import

Use the AVD's repair screen to open **Share Your Device** and create a TEF. Depending on the export options, the file can include the AVD, icons, and associated Flows. A template can be selected while adding a device or imported through the app settings/repair workflows. Read [Templates and The Exchanger File](Templates-and-Exchanger) before importing.

## Advanced API examples

The AVD discussion includes examples for updating a field through the Device Capabilities app API:

```js
const dcApp = await Homey.apps.getApp({ id: 'nl.qluster-it.DeviceCapabilities' });

await dcApp.apiPost('setvalue', {
  device: 'Day-Amount',
  field: 'number1',
  value: 21,
});

await dcApp.apiPost('setfieldname', {
  device: 'Day-Amount',
  field: 'number1',
  name: 'Day-More',
});
```

These are advanced examples from the community discussion, not a substitute for the Flow-card UI. Device and field identifiers must match the target AVD. Review the [AVD forum topic](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198) and test changes on a non-critical device before using API calls in an automation.
