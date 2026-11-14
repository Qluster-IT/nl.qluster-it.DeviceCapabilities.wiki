# Advanced Virtual Device

An **Advanced Virtual Device (AVD)** is a configurable virtual Homey device. Use its fields to represent useful information or controls, then connect them to real devices with Flows. The AVD driver is the only device type currently listed for Device Capabilities.

> **Deprecated for new setups:** Do not use the dedicated **Status** field and its special status-indicator Flow cards for new AVDs. Use a regular **Text** field instead, select that Text field as the tile's status indicator in the Homey mobile device settings, and update it with **Set Text**. The dedicated Status field/cards are documented below only for existing AVDs.

## Create one

1. In Homey, choose **Add device**, select **Device Capabilities**, and select the Advanced Virtual Device.
2. Choose **Creating an empty AVD**, **Selecting from a Template**, or **Importing a TEF**. An empty AVD is the best starting point when following the field guides below. For an imported template, review its dependencies and map any included Flows as explained in [Templates and The Exchanger File](Templates-and-Exchanger).
3. For an empty AVD, enter a name and choose a built-in icon or upload an SVG device icon. Finish pairing and assign the device to a zone.
4. Open the device's **Repair/Maintenance** screen. This is the AVD's configuration screen; Homey's ordinary device settings are also used for options such as choosing a tile status indicator.
5. Add one or two fields, name them, configure them, and save. Return to the device to check the result before adding the rest.

![Illustration of the AVD creation and configuration workflow](AVD-Creation.svg)

*Illustration: the configuration workflow, not an actual Homey screenshot. The [original Living Room tutorial](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198) shows the process in Homey; its older screenshots and status-field instructions may differ from the current interface.*

The repair screen warns that enabling many fields at once may take time. Changes to a device class or field's representation can affect Homey capabilities and existing Flows. Review dependent Flows and tags before modifying an established AVD; export a template first if you need a reference copy.

## Configure fields

The repair screen lets you name and configure fields, order them, and choose icons where supported. The current Homey listing describes these field types:

| Field | Typical use |
| --- | --- |
| [**Text**](AVD-Text-Fields) | Labels, messages, track information, or tile text. |
| [**Number**](AVD-Number-Fields) | Measurements, counters, percentages, and numeric controls. |
| [**Yes/No**](AVD-Yes-No-Fields) | Boolean state, such as open/closed or active/inactive. |
| [**Button**](AVD-Button-Fields) | A control that a Flow can treat as a button press or persistent indicator. |
| [**List**](AVD-List-Fields) | A selectable value from a configured set of choices. |
| [**Camera**](AVD-Camera-Fields) | An image from a URL or an image token supplied by a Flow. |
| **Status** | **Deprecated.** Legacy text (and optional number) for the tile. Use a regular Text field instead. |

The Homey listing describes fields as addable without a fixed count. The Homey client may display different field types in different places.

For settings shared by several field types, including **Show as**, **Create Tag**, **Create Insights**, **Create Hidden Fields**, **Reflect**, and **React**, see [Field configuration and reflection](AVD-Field-Configuration). These options are conditional: the settings screen only shows options relevant to the selected field and representation.

The [Show as reference](AVD-Show-As-Reference) lists the app's custom choices and compatible Homey capabilities by field type and minimum version.

For complete room-control, monitoring, and device-integration examples, see [AVD Examples](AVD-Examples).

### Names and capabilities

Give each field a clear name. The name is used to identify the field in the device UI and Flow-card selectors. Only configured fields are available to their corresponding field actions and triggers. If a Flow cannot find a field, check that it has been added and saved in the repair screen.

### Device class and energy

Choose a device class that matches how you intend to use the AVD. Changing the class can change Homey's standard behavior and cards associated with that class; the repair screen warns that existing Flows may be affected. Use the cumulative-energy option only when the represented energy value is cumulative rather than instantaneous.

### Ordering and icons

Use the field-order controls to arrange fields after they have been saved. The app supports choosing app-provided and custom icons; custom icons can also be managed from [App Settings](App-Settings). If you change an icon that is already in use and the change is not immediately visible, restart the Device Capabilities app and check again.

## Tile status and controls

To show text on an AVD tile, configure a regular **Text** field and select that field as the tile's status indicator in the Homey mobile device settings. Update it with the **Set Text** action. This is the recommended approach for new AVDs.

The dedicated **Status** field, **Set Status** / **Set Status with Number** actions, and **Status set** trigger are deprecated legacy options. Keep them only when maintaining an existing AVD that already depends on them; use a Text field and the **Text set** trigger for new or revised setups.

An AVD button can also be used as a tile control. A Flow can set its light/dark state, so the button can act as a control while continuing to indicate the state of the system it represents. The app also allows the device-tile button to be hidden from the device itself when that is preferable.

## Reflect values from other sources

Where the repair screen offers a **Reflect** source, you can configure a field to update from a selected device property or supported app source instead of writing a periodic polling Flow. Multiple device properties can be selected for supported fields. Available calculations depend on field type: numeric fields offer sum, mean, median, minimum, and maximum; Boolean fields offer any/all variants. BLL expressions require Better Logic Library.

Some writable reflected device properties can also be configured with **React** to send field changes back to those properties. This is an alternative to creating a command Flow, not a requirement. See [Field configuration and reflection](AVD-Field-Configuration) for setup, limitations, and loop prevention. Basic AVD operation does not require Better Logic Library or Chronograph.

## Connect the AVD to devices

Unless you explicitly configure a supported **React** connection, an AVD field does not automatically control another Homey device. Add Flows such as:

- AVD button changed → turn a real device on/off.
- AVD list changed → select a mode on a real device.
- Real device capability changed → set a matching AVD field.
- Several real-device values changed → update an AVD status or aggregate field.

For reliable state, reflect real-device changes back to the AVD. Be careful to avoid a loop where the reflected update triggers a second command.

## Flow cards for AVD fields

- **When:** Text set, Number set, Yes/No set, Button pushed, or List set. **Status set** is deprecated; use **Text set**.
- **And:** List is value.
- **Then:** set a field, camera image, name, or warning; set a field from an expression; or set the device available/unavailable. The **Set Status** actions are deprecated; use **Set Text** for tile text.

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
