# Chronograph integration

[Home](Home) · [Reflection and React](AVD-Reflection-and-React)

Chronograph is an optional source of timer and stopwatch values for an AVD.
The AVD displays the selected source; it does not create a timer merely
because a field is named after one.

## Set up and test

1. Install Chronograph and [create a timer or stopwatch](https://github.com/Qluster-IT/nl.qluster-it.Chronograph/wiki/Getting-Started).
2. Enable its [reflection source](App-Settings#reflection-sources).
3. Create a suitable AVD field and choose **Reflect → Chronograph**, then
   select the source and the available duration property.
4. Follow [field configuration](AVD-Field-Configuration#reflect-a-device-property),
   start the chronograph and compare the displayed value.

BLL is another optional integration for formatting a reflected duration.
See [BLL coding](BLL-Coding) and
[the countdown examples](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-Device-Capabilities#show-a-chronograph-countdown-or-stopwatch).
Check units: a numeric reading and a formatted text duration are different.
