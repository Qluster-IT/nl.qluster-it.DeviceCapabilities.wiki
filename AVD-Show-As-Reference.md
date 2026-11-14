# AVD Show as Reference

[Advanced Virtual Device](Devices-Advanced-Virtual-Device) | [Common field settings](AVD-Field-Configuration)

This reference lists the Show as options from Device Capabilities app version **3.1.2**, using its bundled `homey-lib` version **2.52.0** and its own built-in choices. It is a snapshot, not a promise that every option appears on every Homey: app or library updates can change the list.

The repair screen combines app-defined options with the standard Homey capabilities matching the field type. Standard entries are included only when their `minCompatibility` is satisfied by the running Homey version. The app rebuilds the list after detecting an app version or Homey version increase, or a Homey language change. The options actually shown in your repair screen are authoritative.

For standard entries, the app displays the localized capability title followed by the UI component and capability ID, for example `Temperature (sensor, measure_temperature)`. The tables use English titles; other languages can differ. `-` means the library specifies no minimum Homey version for that capability; the app compatibility requirements still apply. The Homey writable column describes the standard capability, not whether an AVD Flow can set its field. The UI component is Homey metadata, not a guarantee of placement or control behavior on every client.

Button 1 includes three extra app-defined tile options. Yes/No standard entries are restricted to non-settable Boolean capabilities; Buttons use settable Boolean capabilities. Number, Text, and List include matching library capabilities regardless of settable status. A field does not connect to a physical device by choosing a representation. See [field configuration](AVD-Field-Configuration) for reflection, React, and Flows.

For capability identity, duplicate fields, the per-type checkbox, and Homey default versus AVD-specific cards, see [Real fields and default Flow cards](AVD-Real-Fields-and-Flow-Cards).

Choosing a Show as option also determines whether the real/default Flowcards checkbox and field Icon selector appear. See [When each control is shown](AVD-Field-Configuration#when-each-control-is-shown) before choosing a representation for an existing field.

## Text

See [Text fields](AVD-Text-Fields).

### App-defined options

| Option | ID | Availability |
| --- | --- | --- |
| Sensor (Default) | `sensor` | All fields of this type |

### Standard Homey capabilities

| English title | Capability ID | UI component | Homey writable | Minimum Homey |
| --- | --- | --- | --- | --- |
| Artist | `speaker_artist` | `media` | No | - |
| Album | `speaker_album` | `media` | No | - |
| Track | `speaker_track` | `media` | No | - |

## Number

See [Number fields](AVD-Number-Fields).

### App-defined options

| Option | ID | Availability |
| --- | --- | --- |
| Sensor (Default) | `sensor` | All fields of this type |
| Slider | `slider` | All fields of this type |

### Standard Homey capabilities

| English title | Capability ID | UI component | Homey writable | Minimum Homey |
| --- | --- | --- | --- | --- |
| Dim level | `dim` | `slider` | Yes | - |
| Hue | `light_hue` | `color` | Yes | - |
| Color saturation | `light_saturation` | `color` | Yes | - |
| Color temperature | `light_temperature` | `color` | Yes | - |
| Target temperature | `target_temperature` | `thermostat` | Yes | - |
| Temperature | `measure_temperature` | `sensor` | No | - |
| CO | `measure_co` | `sensor` | No | - |
| CO₂ | `measure_co2` | `sensor` | No | - |
| PM2.5 | `measure_pm25` | `sensor` | No | - |
| Humidity | `measure_humidity` | `sensor` | No | - |
| Pressure | `measure_pressure` | `sensor` | No | - |
| Noise | `measure_noise` | `sensor` | No | - |
| Rain | `measure_rain` | `sensor` | No | - |
| Wind strength | `measure_wind_strength` | `sensor` | No | - |
| Wind angle | `measure_wind_angle` | `sensor` | No | - |
| Gust strength | `measure_gust_strength` | `sensor` | No | - |
| Gust angle | `measure_gust_angle` | `sensor` | No | - |
| Battery | `measure_battery` | `battery` | No | - |
| Power | `measure_power` | `sensor` | No | - |
| Voltage | `measure_voltage` | `sensor` | No | - |
| Current | `measure_current` | `sensor` | No | - |
| Luminance | `measure_luminance` | `sensor` | No | - |
| Ultraviolet | `measure_ultraviolet` | `sensor` | No | - |
| Water flow | `measure_water` | `sensor` | No | - |
| Energy | `meter_power` | `sensor` | No | - |
| Water meter | `meter_water` | `sensor` | No | - |
| Gas meter | `meter_gas` | `sensor` | No | - |
| Rain meter | `meter_rain` | `sensor` | No | - |
| Set volume | `volume_set` | `slider` | Yes | - |
| Window coverings tilt set | `windowcoverings_tilt_set` | `slider` | Yes | - |
| Position | `windowcoverings_set` | `slider` | Yes | - |
| Duration | `speaker_duration` | `media` | No | - |
| Position | `speaker_position` | `media` | No | - |
| Fan speed | `fan_speed` | `slider` | Yes | 12.2.0 |
| HEPA Filter | `measure_hepa_filter` | `sensor` | No | 12.2.0 |
| Air Quality Index | `measure_aqi` | `sensor` | No | 12.2.0 |
| Carbon Filter | `measure_carbon_filter` | `sensor` | No | 12.2.0 |
| Formaldehyde | `measure_ch2o` | `sensor` | No | 12.2.0 |
| Volume | `measure_content_volume` | `sensor` | No | 12.2.0 |
| Data Rate | `measure_data_rate` | `sensor` | No | 12.2.0 |
| Data Size | `measure_data_size` | `sensor` | No | 12.2.0 |
| Distance | `measure_distance` | `sensor` | No | 12.2.0 |
| Frequency | `measure_frequency` | `sensor` | No | 12.2.0 |
| Moisture | `measure_moisture` | `sensor` | No | 12.2.0 |
| Monetary value | `measure_monetary` | `sensor` | No | 12.2.0 |
| NOx | `measure_nox` | `sensor` | No | 12.2.0 |
| Ozone | `measure_o3` | `sensor` | No | 12.2.0 |
| Odor | `measure_odor` | `sensor` | No | 12.2.0 |
| pH level | `measure_ph` | `sensor` | No | 12.2.0 |
| PM1 | `measure_pm1` | `sensor` | No | 12.2.0 |
| PM0.1 | `measure_pm01` | `sensor` | No | 12.2.0 |
| PM10 | `measure_pm10` | `sensor` | No | 12.2.0 |
| Radon | `measure_radon` | `sensor` | No | 12.2.0 |
| Rain Intensity | `measure_rain_intensity` | `sensor` | No | 12.2.0 |
| Rotation | `measure_rotation` | `sensor` | No | 12.2.0 |
| Signal Strength | `measure_signal_strength` | `sensor` | No | 12.2.0 |
| SO₂ | `measure_so2` | `sensor` | No | 12.2.0 |
| Speed | `measure_speed` | `sensor` | No | 12.2.0 |
| TVOC | `measure_tvoc` | `sensor` | No | 12.2.0 |
| TVOC index | `measure_tvoc_index` | `sensor` | No | 12.2.0 |
| Weight | `measure_weight` | `sensor` | No | 12.2.0 |
| Pump setpoint | `pump_setpoint` | `slider` | Yes | 12.2.0 |
| Maximum target humidity | `target_humidity_max` | `slider` | Yes | 12.2.0 |
| Minimum target humidity | `target_humidity_min` | `slider` | Yes | 12.2.0 |
| Target Humidity | `target_humidity` | `slider` | Yes | 12.2.0 |
| Target power | `target_power` | `slider` | Yes | 12.13.0 |
| Maximum target temperature | `target_temperature_max` | `slider` | Yes | 12.2.0 |
| Minimum target temperature | `target_temperature_min` | `slider` | Yes | 12.2.0 |
| Valve position | `valve_position` | `slider` | Yes | 12.2.0 |
| Cooking Time | `cooking_time` | `sensor` | Yes | 12.11.0 |
| Power level | `power_level` | `slider` | Yes | 12.11.0 |
| Progress | `progress` | `sensor` | No | 12.11.0 |

## Yes/No

See [Yes/No fields](AVD-Yes-No-Fields).

### App-defined options

| Option | ID | Availability |
| --- | --- | --- |
| Sensor (Default) | `sensor` | All fields of this type |
| Alarm (Custom) | `alarm` | All fields of this type |

### Standard Homey capabilities

| English title | Capability ID | UI component | Homey writable | Minimum Homey |
| --- | --- | --- | --- | --- |
| Generic Alarm | `alarm_generic` | `sensor` | No | - |
| Motion Alarm | `alarm_motion` | `sensor` | No | - |
| Contact Alarm | `alarm_contact` | `sensor` | No | - |
| CO Alarm | `alarm_co` | `sensor` | No | - |
| CO₂ Alarm | `alarm_co2` | `sensor` | No | - |
| PM2.5 Alarm | `alarm_pm25` | `sensor` | No | - |
| Tamper Alarm | `alarm_tamper` | `sensor` | No | - |
| Smoke Alarm | `alarm_smoke` | `sensor` | No | - |
| Fire Alarm | `alarm_fire` | `sensor` | No | - |
| Heat Alarm | `alarm_heat` | `sensor` | No | - |
| Water Alarm | `alarm_water` | `sensor` | No | - |
| Battery Alarm | `alarm_battery` | `battery` | No | - |
| Night Alarm | `alarm_night` | `sensor` | No | - |
| Bin Full Alarm | `alarm_bin_full` | `sensor` | No | 12.2.0 |
| Bin Missing Alarm | `alarm_bin_missing` | `sensor` | No | 12.2.0 |
| Cleaning Pad Missing Alarm | `alarm_cleaning_pad_missing` | `sensor` | No | 12.2.0 |
| Cold Alarm | `alarm_cold` | `sensor` | No | 12.2.0 |
| Connectivity Alarm | `alarm_connectivity` | `sensor` | No | 12.2.0 |
| Door Fault Alarm | `alarm_door_fault` | `sensor` | No | 12.2.0 |
| Gas Alarm | `alarm_gas` | `sensor` | No | 12.2.0 |
| Light Alarm | `alarm_light` | `sensor` | No | 12.2.0 |
| Lost Alarm | `alarm_lost` | `sensor` | No | 12.2.0 |
| Moisture Alarm | `alarm_moisture` | `sensor` | No | 12.2.0 |
| Noise Alarm | `alarm_noise` | `sensor` | No | 12.2.0 |
| Occupancy Alarm | `alarm_occupancy` | `sensor` | No | 12.2.0 |
| PM0.1 Alarm | `alarm_pm01` | `sensor` | No | 12.2.0 |
| PM1 Alarm | `alarm_pm1` | `sensor` | No | 12.2.0 |
| PM10 Alarm | `alarm_pm10` | `sensor` | No | 12.2.0 |
| Power Alarm | `alarm_power` | `sensor` | No | 12.2.0 |
| Presence Alarm | `alarm_presence` | `sensor` | No | 12.2.0 |
| Problem Alarm | `alarm_problem` | `sensor` | No | 12.2.0 |
| Pump Device Fault Alarm | `alarm_pump_device` | `sensor` | No | 12.2.0 |
| Pump Supply Fault Alarm | `alarm_pump_supply` | `sensor` | No | 12.2.0 |
| Running Alarm | `alarm_running` | `sensor` | No | 12.2.0 |
| Safety Alarm | `alarm_safety` | `sensor` | No | 12.2.0 |
| Stuck Alarm | `alarm_stuck` | `sensor` | No | 12.2.0 |
| Tank Empty Alarm | `alarm_tank_empty` | `sensor` | No | 12.2.0 |
| Tank Missing Alarm | `alarm_tank_missing` | `sensor` | No | 12.2.0 |
| Tank Open Alarm | `alarm_tank_open` | `sensor` | No | 12.2.0 |
| Vibration Alarm | `alarm_vibration` | `sensor` | No | 12.2.0 |
| Docked | `docked` | `sensor` | No | 12.2.0 |
| Freeze Risk Alarm | `alarm_freeze_risk` | `sensor` | No | 12.11.0 |
| Rain Alarm | `alarm_rain` | `sensor` | No | 12.11.0 |
| Open Alarm | `alarm_open` | `sensor` | No | 12.11.0 |

## Buttons

See [Button fields](AVD-Button-Fields).

### App-defined options

| Option | ID | Availability |
| --- | --- | --- |
| Push Button (Default) | `button` | All Button fields |
| Indicator Only | `indicatoronly` | Button 1 only |
| Pushbutton and separate Indicator | `pushbutton_indicator` | Button 1 only |
| On/Off (Hidden) | `onoff_hide` | Button 1 only |
| On/Off (Button Tab) | `onoff_buttontab` | All Button fields |
| On/Off | `onoff` | All Button fields |

### Standard Homey capabilities

| English title | Capability ID | UI component | Homey writable | Minimum Homey |
| --- | --- | --- | --- | --- |
| Volume up | `volume_up` | `button` | Yes | - |
| Volume down | `volume_down` | `button` | Yes | - |
| Volume muted | `volume_mute` | `button` | Yes | - |
| Channel up | `channel_up` | `button` | Yes | - |
| Channel down | `channel_down` | `button` | Yes | - |
| Locked | `locked` | `toggle` | Yes | - |
| Closed | `garagedoor_closed` | `toggle` | Yes | - |
| Window coverings tilt up | `windowcoverings_tilt_up` | `button` | Yes | - |
| Window coverings tilt down | `windowcoverings_tilt_down` | `button` | Yes | - |
| Closed | `windowcoverings_closed` | `toggle` | Yes | - |
| Playing | `speaker_playing` | `media` | Yes | - |
| Next | `speaker_next` | `media` | Yes | - |
| Previous | `speaker_prev` | `media` | Yes | - |
| Shuffle | `speaker_shuffle` | `media` | Yes | - |
| Oscillating | `oscillating` | `toggle` | Yes | 12.2.0 |
| Stop | `speaker_stop` | `media` | Yes | 12.2.0 |
| Charging | `evcharger_charging` | `toggle` | Yes | 12.4.5 |
| Power Boost | `power_boost` | `toggle` | Yes | 12.11.0 |

## Lists

See [List fields](AVD-List-Fields).

### App-defined options

| Option | ID | Availability |
| --- | --- | --- |
| Picker (Default) | `picker` | All fields of this type |
| Custom list | `customlist` | All fields of this type |
| Ternary | `ternary` | All fields of this type |

### Standard Homey capabilities

| English title | Capability ID | UI component | Homey writable | Minimum Homey |
| --- | --- | --- | --- | --- |
| Light mode | `light_mode` | `color` | Yes | - |
| Vacuum cleaner state | `vacuumcleaner_state` | `picker` | Yes | - |
| Thermostat mode | `thermostat_mode` | `picker` | Yes | - |
| Home alarm state | `homealarm_state` | `picker` | Yes | - |
| Lock mode | `lock_mode` | `picker` | Yes | - |
| Window coverings state | `windowcoverings_state` | `ternary` | Yes | - |
| Repeat | `speaker_repeat` | `media` | Yes | - |
| Audio Output | `audio_output` | `picker` | Yes | 12.2.0 |
| Battery charging state | `battery_charging_state` | `sensor` | No | 12.2.0 |
| Dishwasher program | `dishwasher_program` | `sensor` | No | 12.2.0 |
| Fan Mode | `fan_mode` | `picker` | Yes | 12.2.0 |
| Heater Operation Mode | `heater_operation_mode` | `picker` | Yes | 12.2.0 |
| Hot water mode | `hot_water_mode` | `picker` | Yes | 12.2.0 |
| Laundry washer cycles | `laundry_washer_cycles` | `picker` | Yes | 12.2.0 |
| Laundry washer program | `laundry_washer_program` | `sensor` | No | 12.2.0 |
| Laundry washer speed | `laundry_washer_speed` | `picker` | Yes | 12.2.0 |
| Air quality level | `level_aqi` | `sensor` | No | 12.2.0 |
| Carbon filter level | `level_carbon_filter` | `sensor` | No | 12.2.0 |
| Formaldehyde Level | `level_ch2o` | `sensor` | No | 12.2.0 |
| CO level | `level_co` | `sensor` | No | 12.2.0 |
| CO₂ Level | `level_co2` | `sensor` | No | 12.2.0 |
| NOx level | `level_nox` | `sensor` | No | 12.2.0 |
| Ozone Level | `level_o3` | `sensor` | No | 12.2.0 |
| PM1 level | `level_pm1` | `sensor` | No | 12.2.0 |
| PM0.1 level | `level_pm01` | `sensor` | No | 12.2.0 |
| PM10 level | `level_pm10` | `sensor` | No | 12.2.0 |
| PM2.5 Level | `level_pm25` | `sensor` | No | 12.2.0 |
| Radon Level | `level_radon` | `sensor` | No | 12.2.0 |
| SO₂ Level | `level_so2` | `sensor` | No | 12.2.0 |
| TVOC Level | `level_tvoc` | `sensor` | No | 12.2.0 |
| HEPA filter level | `level_hepa_filter` | `sensor` | No | 12.2.0 |
| Media Input | `media_input` | `picker` | Yes | 12.2.0 |
| Mower state | `mower_state` | `picker` | Yes | 12.2.0 |
| Operational state | `operational_state` | `sensor` | No | 12.2.0 |
| Pump mode | `pump_mode` | `picker` | Yes | 12.2.0 |
| Refrigerator Mode | `refrigerator_mode` | `picker` | Yes | 12.2.0 |
| Swing mode | `swing_mode` | `picker` | Yes | 12.2.0 |
| Target power mode | `target_power_mode` | `picker` | Yes | 12.13.0 |
| Target temperature level | `target_temperature_level` | `picker` | Yes | 12.2.0 |
| Vacuum cleaner job mode | `vacuumcleaner_job_mode` | `picker` | Yes | 12.2.0 |
| Charging state | `ev_charging_state` | `sensor` | No | 12.4.5 |
| Charging state | `evcharger_charging_state` | `sensor` | No | 12.4.5 |
| Oven Mode | `oven_mode` | `picker` | Yes | 12.11.0 |
| Microwave Mode | `microwave_mode` | `picker` | Yes | 12.11.0 |
| Laundry dryer dryness | `laundry_dryer_dryness` | `picker` | Yes | 12.11.0 |

### Built-in prefixed lists

These are choices within **Picker (Default)** or **Ternary**, not additional Show as options. Select a prefixed list after choosing its matching representation. **Custom list** instead uses a list created in app settings.

| Display name | Representation | List ID |
| --- | --- | --- |
| Up, Idle, Down | ternary | `devicecapabilities_ternary-up-idle-down_list` |
| Up, Idle, Down | picker | `devicecapabilities_picker-up-idle-down_list` |
| Schedule, Until, Manual, Off Until, Off | picker | `devicecapabilities_picker-schedule-until-manual-offuntil-off_list` |
| Auto, On, Off | picker | `devicecapabilities_picker-automatic-on-off_list` |
| Heating, Cooling, Off | picker | `devicecapabilities_picker-heating-cooling-off_list` |
| Automatic, Electricity, Gas, Off | picker | `devicecapabilities_picker-automatic-electricity-gas-off_list` |
| Auto, Low, Medium, High, Turbo | picker | `devicecapabilities_picker-auto-low-medium-high-turbo_list` |
| EVCC.io | picker | `devicecapabilities_picker-EVCC_list` |
| Automatic, Always-on | picker | `devicecapabilities_picker-automatic-alwayson` |
| Open, Stop, Close | picker | `devicecapabilities_picker-open-stop-close` |
| Auto, Cool, Dry, Fan | picker | `devicecapabilities_picker-auto-cool-dry-fan` |
| Off, Running, Finished (Not emptied), Finished | picker | `devicecapabilities_picker-off-running-finished_not_emptied-finished` |
| Present, Away, Coming Soon | picker | `devicecapabilities_picker-present-away-comingsoon` |
| Home, Away, Sleep, Vacation | picker | `devicecapabilities_picker-home-away-sleep-vacation` |
| Bright, Regular, Mood, Colour, TV, Cinema | picker | `devicecapabilities_picker-bright-regular-mood-colour-tv-cinema` |
| Automatic, Manual, Off | picker | `devicecapabilities_picker-automatic-manual-off` |
| Bright, Regular, Mood, Night | picker | `devicecapabilities_picker-bright-regular-mood-night` |
| EV Charge, Compressor, Machines, Workbench | picker | `devicecapabilities_picker-evcharge-compressor-machines-workbench` |

## Camera fields

Camera fields do not have a Show as selector. Configure the image URL or a Flow image token as described in [Camera fields](AVD-Camera-Fields).
