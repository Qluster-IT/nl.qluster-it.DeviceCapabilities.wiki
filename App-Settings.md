# App Settings

Device Capabilities settings include app-level tools as well as entry points to templates and the Flow Exchange(r). Exact labels can change between app versions.

## The Flow Exchange(r)

The Flow Exchange(r) is the app's export/import area for TEF files. Depending on the selected template, it can be used to browse templates, read a shared Flow file, map objects from another Homey to local objects, and generate Flow creation content.

See [Templates and The Exchanger File](Templates-and-Exchanger) for a complete export/import workflow and compatibility notes.

## Icons

**Custom Icons** manages the icon slots available to supported AVD fields: double-click a name to give it a description, use the upload button to replace a slot with an SVG, or use the search button to choose a default icon. The **Your virtual devices** section separately lets you select or upload an icon for an AVD itself where its editing controls are available.

To use a field icon, open that AVD's **Repair/Maintenance** screen and choose **Icon** on a named field where the selector is offered. Managing an icon here does not make the selector available for every representation: for example, a Number **Sensor (Default)** offers it, whereas a standard temperature field does not. Some Button modes lose the selector when the real-field checkbox is enabled. See [When each control is shown](AVD-Field-Configuration#when-each-control-is-shown) for the full matrix.

The app settings instruct you to restart Device Capabilities after changing an icon so the new image is applied. Changing a field's selected icon can also change its underlying capability, so review dependent Flows and tags before saving the field.

## Functions and expressions

> **Deprecated / legacy:** The **Functions** section in Device Capabilities app settings is the old function system. For new calculations and reusable functions, prefer **Better Logic Library (BLL) coding, expressions, and Functions** instead.

The [historical AVD tutorial](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198) creates an `average` function in Device Capabilities settings. Treat that part as legacy guidance rather than the recommended way to build a new setup.

BLL supports custom functions and expressions in its own app settings and in supported Device Capabilities inputs, including the BLL field-expression action and AVD reflection. See the [Better Logic Library user documentation](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876) and its [supported-apps overview](https://community.homey.app/t/app-pro-better-logic-library-for-users/71876/4) for current syntax and examples.

### Moving an existing function

1. Identify the old function and every Flow or expression that calls it. Keep the existing function in place while migrating: removing it can break those Flows.
2. Install and configure Better Logic Library if you choose to use BLL, then recreate the desired calculation using BLL's documented expressions or custom Functions.
3. Update the relevant Flows or AVD reflection settings to use a supported BLL input. Do not assume the old function's syntax, arguments, or return type can be copied unchanged.
4. Compare old and new results using known inputs, including edge cases, and test the complete automation. Remove the old function only after all dependent uses have been migrated and verified.

BLL is optional for basic AVDs and ordinary Flow cards. Install it when you want its coding, expressions, Functions, or another feature explicitly requiring it; a straightforward numeric aggregate may also be available directly in the field's reflection settings.

## Templates

The app can retrieve and select shared templates in supported app settings and AVD workflows. A template may include Flow references or rely on other apps installed on the creator's Homey. Inspect its description and dependencies before selecting it.

## Support and diagnostics

Use the app's diagnostic Flow action only when needed to collect information about an AVD for support. When reporting an issue, include the app version, Homey model/software version, relevant Flow-card settings, and the exact error text; do not include account credentials or other secrets.

For official defect reports, use the [GitHub issue tracker](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/issues). For usage questions, use the [community support topic](https://community.homey.app/t/app-pro-device-capabilities-enhance-the-capabilities-of-devices/43287).
