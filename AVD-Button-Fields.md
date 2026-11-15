# AVD Buttons

[Back to Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Common field settings](AVD-Field-Configuration)

A Button field can be a momentary command, an on/off control, or an indicator, depending on **Show as**. A button can trigger a Flow, or a compatible reflected writable property can use React. Creating the button alone does not operate a real device.

![Illustration of the command path and state-feedback path](AVD-Control-and-Reflection.svg)

*Illustration, not a Homey screenshot.*

## Pick a button behavior

- **One-off command:** **Push Button (Default)**. A press is an event, not necessarily a lasting state.
- **Persistent switch:** **On/Off** or **On/Off (Button Tab)**. Its value represents state and can be synchronized.
- **Visual status:** **Indicator Only**, where offered. Treat the displayed state as feedback, not automatically as a real-device command.
- **Command with separate indication:** **Pushbutton and separate Indicator**, where offered. Configure command and indicator paths separately.
- **Standard device control:** a relevant capability such as `speaker_playing`, `speaker_next`, `locked`, or `windowcoverings_closed`. Match the representation to the real command or state and verify its cards.

The first Button field offers extra tile-oriented modes not offered for later buttons, including **Indicator Only**, **Pushbutton and separate Indicator**, and **On/Off (Hidden)**. Available controls and placement also depend on Homey.

The [complete Button Show as reference](AVD-Show-As-Reference#buttons) lists the app-defined modes and all currently bundled settable Boolean capabilities, including their UI components and minimum Homey versions.

Some Button modes offer **Create real field and Default Flowcards**. Button 1 and later Buttons are handled differently for certain app-defined modes; selecting the option does not guarantee every Button has the same unsuffixed standard capability. See [Real fields and default Flow cards](AVD-Real-Fields-and-Flow-Cards).

For explicitly selected **Push Button (Default)** and **On/Off**, the field **Icon** selector is available only while that checkbox is off. Enabling it clears the selected field icon. **On/Off (Button Tab)** has an Icon selector but no real-field checkbox; the first-Button indicator/hidden modes and standard Homey Button capabilities have no field Icon selector. See the [full availability table](AVD-Field-Configuration#when-each-control-is-shown).

## Create and connect a button

1. In repair choose **Create Button**, enter a name, and choose the desired **Show as** behavior.
2. Where offered, decide whether to create Homey's default capability Flow cards. Choose a field icon only if the resulting combination offers the Icon selector.
3. Save. Create an AVD **Button pushed** trigger for this field and connect the appropriate real-device action. For persistent controls, choose the trigger's set/changed and value options intentionally.
4. If the real device can also be operated elsewhere, add a separate feedback Flow that updates the button or use compatible reflection.
5. In a feedback **Set Button** action, choose **Nothing else** if the state update should not execute button When cards. Test on, off, repeated presses, and direct changes on the real device.

Where **Reflect** and **React** are offered, a suitable writable property may provide a direct connection instead of a command Flow. Avoid configuring both mechanisms to issue the same command unless that is intentional.

## Example: one tile for several lights

The [shared three-light AVD example](https://community.homey.app/t/share-your-device-advanced-virtual-devices-from-device-capabilities/68676/3) combines buttons and associated Flows. To build a similar layout:

1. Create an AVD and add one named on/off-style button per light.
2. For each button, create separate on and off command paths to its corresponding light, using the button state/trigger options offered by Homey.
3. Add feedback from each light's actual state to the matching AVD button, with **Nothing else** for the feedback Set Button actions.
4. Turn a light on from the AVD, then turn it off using its physical control or own Homey tile. Verify that the indicator follows in both cases.
5. Review the shared example's template and screenshots for layout ideas; remap its devices and Flows if importing rather than assuming they match yours.

For a single group button, first decide whether its state means **any light on** or **all lights on**. Use an appropriate aggregate [Yes/No](AVD-Yes-No-Fields) reflection or explicit Flow logic; one light's state is not necessarily the group's state.

## Example: media and room controls

The [Living Room tutorial](https://community.homey.app/t/app-pro-advanced-virtual-device-device-capabilities-app-with-unique-text-status-indicator/68198) shows media, TV, Xbox, and curtain controls together. Create a `speaker_next` (**Next (media, speaker_next)** in English) or push button for a one-off next-track command, and a separate playing/on-off representation if a persistent playback state is needed. Add [Text](AVD-Text-Fields) fields for track information and a [Number](AVD-Number-Fields) field for volume.

### Play a URL on a speaker

You can use a push button to start an audio URL through the [Music URL Converter app](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound):

1. Install Music URL Converter and check that the target device supports Homey's **speaker** feature.
2. Add a push Button field to the AVD, then create a Flow with its **Button pushed** trigger.
3. Add Music URL Converter's [Play URL action](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Flow-Actions-Play-URL). Enter a URL that the speaker can reach, or connect a compatible URL token from an earlier card. Test the Flow with a short sample first.

The converter checks the response's **Content-Type** header—the server's label for the file type—and requires the exact supported audio type; a filename extension alone is not enough. See its [formats and limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits): WAV files must be no larger than 900,000 bytes. For MP3, the 15,000,000-byte limit applies to the advertised `Content-Length`; it is not a hard cap on downloaded bytes. A split-MP3 card finishing means its request completed, not necessarily that the full track finished playing.

## Non-clickable indicators

Some button representations offer **Non-Clickable**. The repair screen says to restart the Device Capabilities app after changing this setting. Where offered, **Checked** determines the light/dark appearance of a non-clickable button. Verify the resulting appearance in your Homey client; do not use a disabled control as the only means of operating a critical device.

## Troubleshooting

- **Button does nothing:** Confirm its Flow is enabled, listens to the right field and state, and has an actual device action; or check the selected writable React property.
- **Indicator does not follow the real device:** Add a feedback Flow or supported reflection; a command is not proof of the physical device's final state.
- **Repeated toggling:** Check set-versus-changed trigger mode, feedback action mode, and whether both React and a command Flow are active.
- **Expected option is missing:** Check whether it is available only on the first Button or on a different representation.
