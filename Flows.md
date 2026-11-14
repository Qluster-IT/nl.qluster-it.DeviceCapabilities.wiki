# Flows

Device Capabilities adds **When**, **And**, and **Then** cards. Use the appropriate card group for the job:

| Group | Documentation | Typical purpose |
| --- | --- | --- |
| **Triggers (When)** | [Triggers](Flows-Triggers) | Start a Flow when a device capability, AVD field, app, zone, or device availability state changes. |
| **Conditions (And)** | [Conditions](Flows-Conditions) | Check app state, device availability, list values, or wait for a capability-set error. |
| **Actions (Then)** | [Actions](Flows-Actions) | Set capabilities, read Insight history, update AVD fields, and use utility actions. |

## Using capability selectors

Many cards provide autocomplete fields for devices, capabilities, apps, zones, and AVD fields. Select the intended object from the suggested results rather than relying on a similarly named item. A capability ID may differ from its display title.

## Typical patterns

- **React to a capability:** capability listener → inspect the value token → notify or run another action.
- **Operate a room:** choose the capability action matching the value type → select a device class and zone → optionally include subzones and filters.
- **Build an AVD control:** AVD field trigger → send a command to a real device → mirror the real device's state to the AVD.
- **Use recent history:** retrieve an Insight value from a selected number of minutes ago → use the returned value and origin tokens in later cards.

Not every device capability supports every operation. A command still depends on the underlying device app/driver accepting the selected capability and value.
