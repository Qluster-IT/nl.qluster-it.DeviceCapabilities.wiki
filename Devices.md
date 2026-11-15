# Devices

Device Capabilities currently adds one device type: the **Advanced Virtual Device (AVD)**. It is a user-configured virtual device; its fields and behavior are defined in the device settings and in the Flows you create.

## Device type

| Device | Purpose |
| --- | --- |
| [Advanced Virtual Device](Devices-Advanced-Virtual-Device) | Create a custom Homey device with configurable fields, controls, icons, and optional reflected values. |

## Important distinction

An AVD is not a proxy that automatically takes over a real device. It stores and displays the values you set. To make it operate real devices, connect its Flow triggers to the real devices' actions. To keep it accurate, create Flows that update its fields when the real devices report changes.

## Set up an AVD

See [Getting Started](Getting-Started) for the pairing flow and [Advanced Virtual Device](Devices-Advanced-Virtual-Device) for field configuration, tile text, reflection, and maintenance. Its [Flowcards](Devices-Advanced-Virtual-Device-Flowcards) page links to each device-specific card group.
