# AVD Text Fields

[Back to Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Common field settings](AVD-Field-Configuration)

Text fields hold words or formatted text: a song title, a message, the name of the current mode, or a summary for a device tile. They are also the recommended way to create a tile status indicator.

> **The dedicated AVD Status field and its special Flow cards are deprecated.** For a new setup, add a regular Text field, choose that field as the tile's status indicator in Homey's mobile device settings, and update it using **Set Text**. This does not deprecate Homey's tile status indicator itself.

![Illustration of the six AVD field categories](AVD-Field-Types.svg)

*Illustration, not a Homey screenshot.*

## Create a Text field

1. Open the AVD's repair screen and choose **Create Text Field**.
2. Enter a **Name**, such as `Room summary` or `Track`.
3. Under **Show as**, use **Sensor (Default)** for general text. The standard media options are **Artist (media, speaker_artist)**, **Album (media, speaker_album)**, and **Track (media, speaker_track)** in English.
4. For the default sensor you can choose a field icon. For applicable other representations, decide whether to create Homey's default Flow cards.
5. Optionally select a source with **Reflect**, or leave it empty to set the value with a Flow. Enable **Create Tag** if another Flow needs the current text.
6. Save, reopen the device, and test with a **Set Text** action. Select the desired action mode: **Nothing else** updates without executing AVD When cards; **Execute flowcards (When)** also executes them.

Some configurations offer **Create Hidden Fields** when creating a tag. Read the trade-offs in [common field settings](AVD-Field-Configuration).

Standard media representations offer **Create real field and Default Flowcards**; the generic Text sensor does not. The option and its migration risks are explained in [Real fields and default Flow cards](AVD-Real-Fields-and-Flow-Cards).

The field **Icon** selector is shown for the generic Text sensor, not for standard media representations. Switching to a media representation clears the field-icon selection. See [When each control is shown](AVD-Field-Configuration#when-each-control-is-shown).

See the [complete Text Show as options](AVD-Show-As-Reference#text), including capability IDs and version information. Labels are localized, and future library releases may add options.

## Example: tile summary

1. Create a Text field named `Room summary` with **Sensor (Default)** and save.
2. In the Homey mobile app's device settings, select `Room summary` as the tile's status indicator.
3. Create a Flow triggered by a relevant event, such as a room mode changing.
4. Add **Set Text** for this AVD and field, with a value such as `Movie night`.
5. Set another value for a different event, such as `Lights off`, and verify both the tile and the device details.

Use the Text field's tag if another Flow needs the summary. A static text field stays at its last value until a Flow or configured source changes it.

## Example: music dashboard

The [Living Room AVD tutorial](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198) shows Artist, Album, Track, volume, and media controls on one virtual device. For a similar design:

1. Add three Text fields called `Artist`, `Album`, and `Track`; select the matching **Show as** representation for each.
2. If the player exposes compatible text properties, configure each field's **Reflect → Devices**, selecting the player and corresponding property. Otherwise use the player's change triggers and **Set Text** actions.
3. Add a [Number](AVD-Number-Fields) field for volume and [Buttons](AVD-Button-Fields) for play and next. Connect controls separately; text fields alone do not control the player.
4. Change tracks and check that all fields update. Decide what your Flow should show when playback stops or a source sends an empty value.

The tutorial's older dedicated Status examples should be adapted to a regular Text field.

## Combine or format sources

With **Reflect → Devices**, select a compatible device and property. Text accepts text/enum sources directly; other types may need formatting. When selecting multiple properties, the screen offers a BLL calculation, with `$values.join(',')` as an example. This joins the values with commas and requires Better Logic Library. Check ordering, missing values, and whether the resulting text is actually useful before using it as a tile indicator.

Optional Chronograph and BLL sources may provide additional properties and formatting; follow the source-specific prompts in repair. Without those apps, use ordinary Homey Flow tokens and **Set Text** instead.

## Example: alternating plant readings

The [community plant-sensor example](https://community.homey.app/t/teilen-sie-ihr-gerat-erweiterte-virtuelle-gerate-aus-den-geratefahigkeiten/69583/4) cycles several readings on one tile. For a current approach, create one Text field, select it for the tile, and use timed Flow actions to set short descriptions such as `Plant 1: 45%` and `Plant 2: 52%` from the actual sensor tokens. The historical example uses the deprecated dedicated Status field; substitute **Set Text**.

Keep the schedule modest, and ensure the cycling Flow cannot start repeated overlapping runs. Separate Number fields may be better if the values also need history or calculation.

## Troubleshooting

- **No value:** Check that the field is saved and that its Reflect source or Set Text Flow has actually run.
- **Tile shows something else:** Select the intended Text field as the tile indicator in mobile device settings.
- **Unexpected command Flow:** Check whether the Set Text action uses **Execute flowcards (When)** and whether a Text set trigger listens for every set or only changes.
- **Missing expression or app source:** Check that the optional integration is installed and ready; it is not necessary for a basic text field.
