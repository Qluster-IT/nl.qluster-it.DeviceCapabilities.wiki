# Overview

Device Capabilities is a Homey app for working with device capabilities that are not conveniently exposed by a device's own Flow cards, and for creating configurable virtual devices. It does not replace the integration app that owns a real device: the integration still communicates with the hardware, while Device Capabilities provides additional Flow tools and AVDs.

## Main features

### Listen to capabilities

Use the capability listener to trigger a Flow when a selected device capability changes. This can be useful for values such as a filter/bin-full flag when the device's own app does not provide a matching trigger. The listener can expose the new value and, where Homey has the necessary information, the user and client that changed it.

### Retrieve recent Insight values

An action can read a device capability's Insight value from a requested number of minutes ago. Use zero minutes to request the latest value. The action also provides tokens for the value, the recorded time, and the user/client information when available. It is intended for capabilities with Insight history, including On/Off; it cannot reconstruct history that Homey did not record.

### Set capabilities in a zone

Zone actions can set a selected capability across matching devices in a zone, with optional subzones and filters such as device class, brand, or device type. They cover text, number, percentage, Boolean, and JSON values. This is useful for a group operation such as opening or closing compatible window coverings in a room.

### Build Advanced Virtual Devices

An AVD is a configurable virtual device with text, number, Yes/No, button, list, and camera fields. Flows can set those fields, react to changes, and use an AVD as a compact dashboard or an automation control surface. The official listing describes the field types as addable without a fixed count.

### Exchange Flows and AVD templates

The Flow Exchange(r) provides a workflow for exporting/importing Flows and AVD templates. A TEF can include an AVD definition and, when selected by the exporter, associated icons and Flows. Review [Templates and The Exchanger File](Templates-and-Exchanger) before importing shared content.

## Optional integrations

The app can integrate with Better Logic Library (BLL) and Chronograph for supported field reflections and expressions. These integrations are optional: basic AVDs and the app's ordinary Flow cards do not require them. Features explicitly labeled as BLL expressions require the Better Logic Library app.

## What the app does not do

- It does not discover or control hardware independently of the Homey app/driver that added the real device.
- An AVD does not automatically mirror or operate another device. Create Flows to connect the virtual fields and real-device capabilities.
- Historical Flow tokens are only as complete as the underlying Homey Insight data.

## Explore

- [Getting Started](Getting-Started)
- [Advanced Virtual Device](Devices-Advanced-Virtual-Device)
- [Flows](Flows)
- [AVD Flowcards](Devices-Advanced-Virtual-Device-Flowcards)
- [Community and official references](References)
