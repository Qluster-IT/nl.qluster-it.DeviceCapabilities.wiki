# Music Url Converter integration

[Home](Home) · [Button fields](AVD-Button-Fields)

An AVD button can optionally start Music Url Converter to play a sound on
Homey's supported built-in speaker. Creating the button alone does not play
audio or connect it to a device.

## Set up and test

1. Install Music Url Converter and make its [first playback test](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Getting-Started#play-your-first-sound)
   work with a short audio URL.
2. Create and save an AVD push Button field.
3. Follow [Play a URL on a speaker](AVD-Button-Fields#play-a-url-on-a-speaker):
   connect **Button pushed** to Music Url Converter's **Play URL** action.
4. Enter the tested URL or supply a text URL token, then press the button.

Homey must support the speaker feature, and the downloaded response must
meet the converter's [formats and limits](https://github.com/Qluster-IT/nl.qluster-it.MusicUrlConverter/wiki/Formats-and-Limits).
Completion of a split-MP3 action is not confirmation that the entire sound ended.
