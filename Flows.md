# Flows

Device Capabilities provides **app-level Flowcards** for capabilities, zones, app/device state, and utilities, plus **device Flowcards** for Advanced Virtual Devices (AVDs).

A **token** is a value produced by a Flow card, such as a device name or reading. Connect it to a matching argument on a later card. A **trigger** starts a Flow, a **condition** decides whether it continues, and an **action** performs a task.

## Contents

- [App Flowcards](#app-flowcards)
- [Device Flowcards](#device-flowcards)
- [Related guides](#related-guides)

## App Flowcards

These cards work with Homey apps, devices, capabilities, and zones rather than a particular AVD. Open a card page for its settings, tokens, behavior, limits, and example.

### Triggers

| Card | Purpose |
| --- | --- |
| [Capability listener](Flows-Triggers-Capability-listener) | Start a Flow when a selected device capability changes. |
| [When capability has been a certain value for a period](Flows-Triggers-Capability-has-held-value) | Start a Flow when a capability matches a comparison for a chosen duration. |
| [App started](Flows-Triggers-App-started) | Start a Flow when a selected Homey app starts. |
| [Zone active changed](Flows-Triggers-Zone-active-state) | Start a Flow when a Homey zone becomes active or inactive. |
| [Device available changed](Flows-Triggers-Device-availability-changed) | Start a Flow when a matching device becomes available or unavailable. |

### Conditions

| Card | Purpose |
| --- | --- |
| [Capability listener](Flows-Conditions-Capability-set-and-wait-for-error) | Write true or false to a device capability and wait for a matching error. |
| [App running](Flows-Conditions-App-running) | Check whether a selected Homey app is currently running. |
| [All devices are available](Flows-Conditions-All-matching-devices-available) | Check whether all devices matching optional brand and type filters are available. |

### Actions

| Card | Purpose |
| --- | --- |
| [Set text capabilities in a zone](Flows-Actions-Set-text-capabilities-in-zone) | Write the same text value to matching devices in a Homey zone. |
| [Set number capabilities in a zone](Flows-Actions-Set-number-capabilities-in-zone) | Write a number to matching devices in a Homey zone. |
| [Set percentage capabilities in a zone](Flows-Actions-Set-percentage-capabilities-in-zone) | Set a percentage capability on matching devices in a Homey zone. |
| [Set true/false capabilities in a zone](Flows-Actions-Set-Boolean-capabilities-in-zone) | Set a Boolean capability to Yes or No on matching devices in a zone. |
| [Set json as value for capabilities in a zone](Flows-Actions-Set-JSON-capabilities-in-zone) | Send a JSON value to a matching capability across a zone. |
| [Retrieve Insight Log Value](Flows-Actions-Retrieve-Insight-value) | Read a device capability’s recorded Insight value from a chosen number of minutes ago. |
| [Retrieve Insight Log Value (device/capability text)](Flows-Actions-Retrieve-Insight-value-by-text) | Read Insight history when device and capability names or IDs are supplied as text or Flow tags. |
| [Set Expression (returns a token)](Flows-Actions-Evaluate-expression) | Evaluate an expression and return its text, number, or Yes/No result as a token. |
| [Write in Diagnostic](Flows-Actions-Write-AVD-diagnostic) | Write diagnostic details for a selected AVD to the app log. |
| [Get Flows containing any objects](Flows-Actions-Find-Flows-containing-objects) | Find standard or Advanced Flows that contain selected devices, apps, variables, or zones. |

## Device Flowcards

### Advanced Virtual Device

#### Triggers

| Card | Purpose |
| --- | --- |
| [Text set](Devices-Advanced-Virtual-Device-Flowcards-Triggers-Text-set) | Start a Flow when a selected AVD Text field is written or changed. |
| [Number set](Devices-Advanced-Virtual-Device-Flowcards-Triggers-Number-set) | Start a Flow when a selected AVD Number field is written or changed. |
| [Yes/No set](Devices-Advanced-Virtual-Device-Flowcards-Triggers-Yes-No-set) | Start a Flow when a selected AVD Yes/No field is written or changed. |
| [Button pushed](Devices-Advanced-Virtual-Device-Flowcards-Triggers-Button-pushed) | Start a Flow when a selected AVD Button field is written or changed. |
| [List set](Devices-Advanced-Virtual-Device-Flowcards-Triggers-List-set) | Start a Flow when a selected AVD List field is written or changed. |

[AVD Triggers index](Devices-Advanced-Virtual-Device-Flowcards-Triggers)

#### Conditions

| Card | Purpose |
| --- | --- |
| [List is value](Devices-Advanced-Virtual-Device-Flowcards-Conditions-List-is-value) | Check whether an AVD List field contains a selected option. |

[AVD Conditions index](Devices-Advanced-Virtual-Device-Flowcards-Conditions)

#### Actions

| Card | Purpose |
| --- | --- |
| [Set Text](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Text) | Set one or all saved Text fields on an AVD. |
| [Set Number](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Number) | Set one or all saved Number fields on an AVD. |
| [Set Yes/No](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Yes-No) | Set one or all saved Yes/No fields on an AVD. |
| [Set Button](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Button) | Set one or all saved Button fields on an AVD. |
| [Set List (choose an option)](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-List-choice) | Set a List field by selecting one of its configured options. |
| [Set List (text/tag)](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-List-text) | Set a List field from text or a text token containing an option ID. |
| [Set Camera Image](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Camera-Image) | Set an AVD Camera field from an image token. |
| [Set Expression (AVD field)](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Expression) | Evaluate an expression and write its result to a selected AVD field. |
| [Set Expression (Better Logic Library)](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Expression-with-BLL) | Evaluate a Better Logic Library expression and write its result to an AVD field. |
| [Set the Name of a field](Devices-Advanced-Virtual-Device-Flowcards-Actions-Rename-field) | Change the displayed name of a saved AVD field. |
| [Set Warning](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Warning) | Show a warning message on a selected AVD. |
| [Set Unavailable](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Unavailable) | Mark a selected AVD unavailable and show a message. |
| [Clear Warning](Devices-Advanced-Virtual-Device-Flowcards-Actions-Clear-Warning) | Remove the warning from a selected AVD. |
| [Set Available](Devices-Advanced-Virtual-Device-Flowcards-Actions-Set-Available) | Mark a selected AVD available again. |

[AVD Actions index](Devices-Advanced-Virtual-Device-Flowcards-Actions)

## Related guides

- [Getting Started](Getting-Started) — install the app and create an AVD.
- [App Settings](App-Settings) — manage custom functions, lists, icons, and optional integrations.
- [Advanced Virtual Device](Devices-Advanced-Virtual-Device) — configure fields, reflection, and controls.
- [AVD field configuration](AVD-Field-Configuration) — field types, tags, Insights, and shared settings.
- [Reflection and React](AVD-Reflection-and-React) — connect AVD values and real-device properties.
- [AVD examples](AVD-Examples) — reproducible projects adapted from community posts.
- [Use Cases](Use-Cases) — common automation patterns.
- [Troubleshooting](Troubleshooting) — ordered checks by symptom.
- [Templates and The Exchanger File](Templates-and-Exchanger) — share and import AVDs and Flows.

## A safe first test

Start with a test device or AVD, one card, and a harmless action such as a notification. Confirm the selected device, field, capability, value type, and token connection before using a Flow to control important equipment. For an AVD feedback loop, select **Nothing else** on the Set field action unless you intentionally want the AVD’s When cards to run too.
