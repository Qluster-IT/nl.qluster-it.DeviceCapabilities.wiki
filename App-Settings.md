# App Settings

Device Capabilities settings include app-level tools as well as entry points to templates and the Flow Exchange(r). Exact labels can change between app versions.

## The Flow Exchange(r)

The Flow Exchange(r) is the app's export/import area for TEF files. Depending on the selected template, it can be used to browse templates, read a shared Flow file, map objects from another Homey to local objects, and generate Flow creation content.

See [Templates and The Exchanger File](Templates-and-Exchanger) for a complete export/import workflow and compatibility notes.

## Icons

The app's icon settings let you manage icon names and choose from available icons or upload custom icons. AVD fields can then use available custom icons. The community topic notes that a changed icon may require a Device Capabilities app restart if it is already in use.

## Functions and expressions

The app's expression-related features can use functions configured in the app settings. The AVD forum includes an example of defining an `average` function and using it in a Flow to calculate a value from multiple device tags. Treat custom expressions as an advanced feature: test a function with known inputs before using it in a dashboard or control Flow.

BLL expressions are separate and require Better Logic Library. Standard fields and ordinary Flow cards remain usable without BLL.

## Templates

The app can retrieve and select shared templates in supported app settings and AVD workflows. A template may include Flow references or rely on other apps installed on the creator's Homey. Inspect its description and dependencies before selecting it.

## Support and diagnostics

Use the app's diagnostic Flow action only when needed to collect information about an AVD for support. When reporting an issue, include the app version, Homey model/software version, relevant Flow-card settings, and the exact error text; do not include account credentials or other secrets.

For official defect reports, use the [GitHub issue tracker](https://github.com/Qluster-IT/nl.qluster-it.DeviceCapabilities/issues). For usage questions, use the [community support topic](https://community.homey.app/t/app-pro-device-capabilities-enhance-the-capabilities-of-devices/43287).
