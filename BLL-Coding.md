# BLL coding

[Home](Home) · [Advanced Virtual Device](Devices-Advanced-Virtual-Device) · [Examples](AVD-Examples)

Better Logic Library (BLL) adds expressions to selected Advanced Virtual
Device (AVD) text inputs and reflection settings. Basic virtual devices,
ordinary Flow tokens and plain-text fields do not need BLL.

## Before you start

Install [Better Logic Library](https://homey.app/a/net.i-dev.betterlogic/)
and [create an AVD](Getting-Started). Create and save the field you want to
update. For reflection from BLL variables, enable the BLL source in
[app settings](App-Settings#reflection-sources).

## Choose the right expression format

| Where you enter the expression | Format |
| --- | --- |
| **Set Text** action's Text input | Text containing `{[ ... ]}`. |
| **Set List from text** action's Value input | Text containing `{[ ... ]}` that produces an option ID. |
| **Set Expression with Better Logic Library** action | A bare expression, without `{[ ]}`. |
| A field's reflected-value **BLL expression** | A bare expression using the context shown in the repair screen. |

The separate JavaScript **Set Expression** card is not the BLL expression
card. Other inputs, such as numeric fields or option dropdowns, are not
automatically decoded as BLL text.

## Show the current time in a Text field

1. Create and save a Text field named `Last update`.
2. Add the AVD's [Set Text](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Text)
   action to a test Flow. Select that device and field.
3. Enter this in **Text**:

   ```text
   Updated at {[date("HH:mm")]}.
   ```

4. Choose **Nothing else** if you only want to update the field, then run the
   Flow. The field should show the current time.

This changes the text when the Flow runs; it is not a continuously updating
clock.

## Set a field from a BLL expression

Use [Set Expression with Better Logic Library](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Expression-with-BLL)
and select a saved Text field. Enter this bare expression:

```text
"Ready"
```

Run the Flow. The field should display `Ready`. Choose a result type that
matches the destination field. This action writes the field and does not
provide a result token.

For a List field, the evaluated value must match an option's case-sensitive
ID, not its displayed title. See [Set List from text](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-List-text)
and [custom lists](App-Settings#custom-lists).

## Format a reflected value

Reflection can supply context such as `$value` for one source or `$values`
for several sources. Use only the variables shown for your selected source.
For example, a reflected fraction of `0.35` can become `35` with:

```text
$value * 100
```

Do not put `{[ ]}` around a bare reflection expression. Check the source's
type and unit before applying the calculation; not every device reports a
percentage as a fraction.

Follow [reflection and React](AVD-Reflection-and-React) and
[field configuration](AVD-Field-Configuration#formatting-and-excluding-old-values)
for setup, multiple-source calculations and missing readings.

## If the result is unexpected

Check that BLL is installed and running, the field is saved, the correct
card is selected, and you used the format shown above. Try plain text first
to verify the destination. Expression evaluation, writing the AVD field
and controlling a real device are separate steps.

See [BLL's Device Capabilities examples](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/App-Device-Capabilities)
and [BLL coding](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Coding)
for more expressions and formatting options.
