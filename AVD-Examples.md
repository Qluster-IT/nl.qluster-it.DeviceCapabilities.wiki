# AVD Examples and Projects

[Back to Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Common field settings](AVD-Field-Configuration)

These projects illustrate different ways to combine AVD fields, Flows, reflection, and other apps. They are adapted from community examples, not promises that every device exposes the same capabilities. Follow each source link for the original posts, screenshots, and, where provided, templates.

![Illustration of the paths for controlling a device and displaying its actual state](AVD-Control-and-Reflection.svg)

*Illustration, not a Homey screenshot.*

## Contents

- [Living room: music, curtains, TV, and console](#1-living-room-music-curtains-tv-and-console)
- [Three-room light switch](#2-three-room-light-switch)
- [Plant moisture and air-quality rotation](#3-plant-moisture-and-air-quality-rotation)
- [Compact mower dashboard](#4-a-compact-mower-dashboard)
- [Solar dashboard from MQTT](#5-solar-dashboard-from-mqtt)
- [Heat-pump monitoring](#6-heat-pump-monitoring)
- [Power station or sprinkler overview](#7-a-power-station-or-sprinkler-overview)
- [Mode picker](#8-mode-picker)
- [Solar azimuth sensor](#9-solar-azimuth-sensor)
- [Two lights or several relays](#10-two-lights-or-several-relays)
- [Display images from an FTP folder](#11-display-images-from-an-ftp-folder)
- [Before using a community project](#before-using-a-community-project)

## 1. Living room: music, curtains, TV, and console

The [original Living Room tutorial](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198) demonstrates building a room controller in stages. Its forum post contains device and Flow screenshots.

### Plan the fields

- **Current track, artist, and album:** three [Text fields](AVD-Text-Fields) using the matching media representations. Feed them from player state.
- **Playback:** a [Button](AVD-Button-Fields) with a suitable playing representation. Connect its AVD command to the player, and reflect the player's reported state back.
- **Previous/next:** one-off media buttons. A press sends a command to the player.
- **Volume:** a [Number](AVD-Number-Fields), using `volume_set` where suitable. Connect commands and player feedback.
- **Curtain positions:** one Number field per curtain, using `windowcoverings_set` where suitable. Connect each curtain's command and position feedback separately.
- **TV and console:** separate on/off-style Buttons, with commands and feedback where supported.
- **Room summary:** a regular Text field. A source or Flow updates the AVD tile.

### Build and test in stages

1. Pair an empty AVD, choose a room-appropriate icon, name it `Living Room`, and open repair.
2. Add the three media Text fields and save. For each one, either reflect the player's matching property or create a Flow that sends its current token with **Set Text**. Start playback and change tracks to verify the fields.
3. Add a playing button and previous/next buttons. Connect each button to the matching player action. For playing state, also provide feedback from the player's actual state. A momentary next-track command does not need to be treated as a persistent on/off state.
4. Add a volume field. Verify the player's supported range; connect changes to its set-volume action or a compatible React property. Provide feedback so changing volume elsewhere is also visible.
5. Add one curtain-position field, connect its command and feedback, and test open, closed, and an intermediate position. Repeat for the other curtains only after confirming the first works. Device drivers can use different ranges or directions.
6. Add TV and console buttons and connect only actions supported by their integrations. Create feedback when those devices report state.
7. Add a Text field called `Room summary`, select it as the tile's status indicator, and update it from a Flow or suitable source. Reorder the saved fields to suit your Homey client.

For feedback Flows, select **Nothing else** in the AVD set-field action when the update should not execute its When cards. This does not disable a separately configured React connection; avoid a second write path when one is sufficient.

### One control for all curtains

The forum tutorial also adds a main curtain button whose indicator is light when at least one curtain is open. Keep its two jobs distinct:

1. **Command:** button event → actions that open or close the intended curtains. Check each curtain's correct position values.
2. **State:** collect the reported positions or open/closed states of all curtains, then derive whether **any** is open. A suitable reflected Boolean any/all calculation can help when compatible Boolean sources exist; numeric positions may require explicit Flow logic.
3. Update the button's indicator from that derived state. Test all closed, one open, and several open, including a change made outside the AVD.

Do not treat an average position as automatically equivalent to every possible definition of `any open`; decide what partly open or unavailable means for your devices.

For a custom calculation, use a built-in reflection aggregate when it fits, or use Better Logic Library where the field supports its expressions. See [App Settings](App-Settings) for the optional reflection integration.

## 2. Three-room light switch

The [shared Light Switch example](https://community.homey.app/t/share-your-device-advanced-virtual-devices-from-device-capabilities/68676/3) includes an AVD, associated Flows, screenshots, and a TEF.

1. Create on/off Buttons named after the lights or rooms.
2. Map each button's on and off events to its real light's actions.
3. Map each light's actual state back to the corresponding button. Use the appropriate feedback action mode, and check any React configuration.
4. Test switching from both the AVD and the original light tile.

If importing the example, use the mapping screen to replace its devices and other references with yours. Review the created Flows before enabling them. See [Templates and The Exchanger File](Templates-and-Exchanger).

## 3. Plant moisture and air-quality rotation

The [German sharing topic's four-sensor example](https://community.homey.app/t/teilen-sie-ihr-gerat-erweiterte-virtuelle-gerate-aus-den-geratefahigkeiten/69583/4) rotates plant-moisture readings, and later CO2 readings, on one tile. It includes screenshots, animations, and templates.

1. Add a regular Text field called `Sensor summary` and choose it as the tile indicator.
2. Build a Flow that sets the text using the first sensor's name and current value, then the second, and so on. Add suitable delays if using a sequence.
3. Arrange the next run so it does not overlap an unfinished sequence. Use a sensible schedule rather than creating a rapid or uncontrolled loop.
4. Test what happens when a sensor's token is unavailable or stale. For graphing or numeric comparisons, also create individual Number fields or use the real sensors' own values.

The original post predates the current Text-field approach; follow the current field guide when adapting its idea.

## 4. A compact mower dashboard

A [German Device Capabilities discussion](https://community.homey.app/t/device-capabilities-alles-rund-um-die-dc-app/67934/2) shows a mower tile combining state, battery, temperature, and voltage.

1. Add a Text field for a concise summary and select it as the tile indicator.
2. Use available mower status and sensor tokens in a Flow's **Set Text** value, with clear labels and units. Trigger the Flow when relevant values change.
3. Optionally add separate Number fields for battery, temperature, and voltage when you need tags or Insights for individual values.
4. Confirm each value and unit against the real mower. Decide how the display should indicate that a source is unavailable instead of assuming the last reading is current.

The forum screenshots show an earlier interface; use a Text field for a current tile label.

## 5. Solar dashboard from MQTT

The [OpenDTU tutorial](https://community.homey.app/t/tutorial-pro-how-to-integrate-hoymiles-microinverters-via-opendtu-and-mqtt/126892) uses a solar-class AVD and MQTT-triggered Flows. It contains screenshots of its field setup and data paths.

1. Identify which incoming topic represents current power and which represents cumulative production. Inspect the units supplied by your particular source.
2. Create a Number field shown as `measure_power` for current power and another as `meter_power` for accumulated energy. Set units to match the values actually sent.
3. Create an incoming-message trigger for each topic and **Set Number** on the matching AVD field. Use **Nothing else** when the action is only displaying data.
4. Enable Insights for the series you want to inspect and check the values against the original system.

The integration's broker, client, and device are separate requirements. Review any example script or broker configuration for current security and compatibility. Missing messages should not be mistaken for a fresh zero reading.

## 6. Heat-pump monitoring

The [Eplucon/Ecoforest community tutorial](https://community.homey.app/t/tutorial-advanced-virtual-device-for-eplucon-ecoforest-th-touch-heatpump/107082) uses HomeyScript and a portal API to obtain readings, exposes them as tags, and displays selected values on an AVD. Its author describes the example as read-only.

1. Start with a few meaningful measurements, such as indoor temperature, water temperature, and current power. Configure compatible Number fields and units.
2. Use a trusted integration to obtain each value and feed it to the matching AVD field with a Flow. Verify field names, value types, units, and update frequency.
3. Enable Insights where history is useful; compare recorded values with the source.
4. If data is unavailable, report the failure or display a clearly stale/unavailable state instead of writing a plausible zero.

The example's HomeyScript and external portal are separate dependencies and can change. Protect credentials and tokens, review scripts before running them, and do not rely on an AVD as a replacement for the heat pump's own safety controls.

## 7. A power station or sprinkler overview

- The [Bluetti community example](https://community.homey.app/t/how-to-advanced-virtual-device-for-bluetti-devices-need-an-esp32/112609) uses an ESP32 Bluetooth-to-JSON bridge, HomeyScript, and an AVD to show selected power and battery readings. It is an example of a **read-only bridge**, not an inherent Bluetooth feature of Device Capabilities.
- The [Orbit B-Hyve community example](https://community.homey.app/t/how-to-advanced-virtual-device-for-orbit-b-hyve-sprinkler/112608) uses HomeyScript and account data for battery, connected state, type, status, and zone count. It is likewise described as reading information.

For either pattern, first establish a working, trusted source. Create Number, Yes/No, and Text fields matching its data, then map each source token to the corresponding field. Check units, unavailable values, privacy, credentials, and source reliability. A template is a starting point, not proof of current device or API compatibility.

## 8. Mode picker

The [picker request topic](https://community.homey.app/t/request-custom-picker-for-advanced-virtual-devices-from-the-device-capabilities-app/79440) includes examples such as `Open / Stop / Close`, presence modes, and appliance states.

Create your own list in **App Settings → Custom lists**, add stable IDs and readable titles, and choose it in a List field. Map each selection to its intended Flow actions. If the underlying device uses different option identifiers, translate explicitly. For three-button ternary representations, check which predefined lists are available. See [List fields](AVD-List-Fields).

## 9. Solar azimuth sensor

The [community azimuth example](https://community.homey.app/t/create-a-new-device-by-extracting-information-from-another-device/133634/7) demonstrates a generic Number sensor populated from a Sun Events Flow, with screenshots of the Flow, tile, and Insights. The current checkbox for **Sensor (Default)** is called **Create Default Flowcards**. For a current step-by-step adaptation, see [Real fields and default Flow cards](AVD-Real-Fields-and-Flow-Cards#example-a-generic-azimuth-sensor).

## 10. Two lights or several relays

- The [two dimmable lights example](https://community.homey.app/t/share-your-device-advanced-virtual-devices-from-device-capabilities/68676/46) groups on/off and dimming while preserving individual controls. Decide explicitly how to calculate a group state and deal with different brightness values.
- A [relay discussion](https://community.homey.app/t/new-zooz-app-and-zen17-universal-relay/99861/9) proposes separate buttons mapped to individual relay properties. It is a theoretical suggestion; first verify the properties are exposed and writable.

See [Reflection and React](AVD-Reflection-and-React) for detailed adaptations and a warning about combining direct React with duplicate command Flows.

## 11. Display images from an FTP folder

The [FTP Client community example](https://community.homey.app/t/70876/62)
uses JSON Handler to loop over file paths, obtains an FTP image token for
each item, and updates an AVD camera field. See the
[camera-field walkthrough](AVD-Camera-Fields#example-display-images-from-an-ftp-folder)
for requirements, card connections, and path handling.

## Before using a community project

- Review dependencies, permissions, source availability, and compatibility with your devices.
- Read TEFs and generated import content, map references to your own Homey, and test before using them on important equipment.
- Do not publish passwords, tokens, private URLs, or personal device information.
- Treat screenshots as historical illustrations: interface labels, features, and Flow cards can change.
- See [References](References) for more English, German, and HCS discussions.
