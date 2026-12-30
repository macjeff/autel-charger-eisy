# Autel Charger

NEW in 0.4: Now supports UD Mobile and Alexa direct alerts (requires the [Alexa Devices plugin](https://github.com/macjeff/alexa-devices-eisy)).

**Did your car really finish charging last night? Watch and control your Autel EV charger from your eisy while the Autel app keeps working.**

A relay between an Autel EV charger and Autel Cloud using OCPP 1.6J. The charger connects to this plugin on your own network, and the plugin connects to Autel Cloud. Messages between the charger and the cloud are passed through unchanged, so the Autel app keeps working.

Start Charging, Stop Charging and Restart Charger are the only messages the plugin adds. They are sent only when you or a program use those commands, and the charger's answers to them are not passed to Autel Cloud. The plugin does not set charging limits.

While the charger points at this plugin, the Autel app depends on this plugin running. To go back, choose Autel Cloud in the app's OCPP Server list.

The connection from the charger to the plugin is not encrypted and stays on your local network. The connection from the plugin to Autel Cloud is encrypted and its certificate is checked. A small record of recent messages is kept in the plugin's persist folder; it can include card or tag IDs.

This plugin is not made or endorsed by Autel.

The relay design is adapted in part from ha-ocpp-relay, MIT License, Copyright (c) 2025 Michael Adler.

## Settings (configuration page)

This plugin sits between your Autel charger and Autel Cloud. It passes the app's messages through unchanged, so the Autel app keeps working, and shows what it sees on the system. It sends its own message to the charger only when you or a program use Start Charging, Stop Charging or Restart Charger, and it keeps the charger's answer to that message to itself.

- **charger_ip**: the charger's address on your network. Give it a fixed address in your router. When set, other devices are refused.
- **charger_id**: the charger ID that the Autel app shows at the end of the server address. When set, other IDs are refused.
- **listen_port**: the port this plugin listens on. Default 9220.
- **cloud_url**: the Autel Cloud server address that the app showed before you changed it, without the charger ID.
- **full_charge_kwh**: how many kWh a complete charge of your car takes, from empty, measured at the charger. For example 12.5. Leave it blank if you do not know yet. To find it, start with an empty battery, use Battery Empty Reset Total before charging, and when the car shows full use Mark Charge As Full or copy Energy Since Reset into this setting. A value here takes priority over Mark Charge As Full.

### Restart Charger

The Restart Charger command is on the plugin's controller node. It asks the charger to restart itself. It is refused while the car is charging, and also while the charger shows Waiting for Status just after reconnecting. The answer shows in Last EISY Command on the charger node. It only works while the charger is connected.

### Autel app setup

Write down the current setting first. In the Autel Charge app open OCPP Server, choose Custom, and enter ws://, then this system's address, a colon, the listen port and a final slash. Leave Charger ID and Authorization Key empty.

**To go back:** choose Autel Cloud in the OCPP Server list.

**Important:** while the charger points at this plugin, the plugin must be running for the Autel app to reach the charger.

### Full charge tracking

Energy Since Reset adds up energy across stops and starts. When you know the battery was empty before charging, use Battery Empty Reset Total before that charge. A later charge that also started from empty shows Possibly Ended Early if the car stops drawing below 90 percent of the full charge amount. Charges that start part full cannot be judged this way.

Tested on one Autel home charger.

## Plugin notices

The messages this plugin shows on its own page about a problem (a failed sign-in, a lost connection and the like) can also alert you. Each is a separate setting, off until you add it: add a custom parameter named `Alert on plugin problem to UD Mobile` with the value `yes`, and/or one named `Alert on plugin problem to Alexa` with the value `yes`, then Save. Optional: `notice_group` sends the UD Mobile ones to another group than `alert_group`. Each problem is sent once, when it first appears. Alexa speaks on the Echo or speaker group set in `alexa_device` (empty or 0 is All Devices) and needs the Alexa Devices plugin.

## Changelog

### 0.4.2 - 2026-12-30
- New: the Echo for Alexa alerts can be chosen by its name or its number, and the Alexa instructions are rewritten step by step.

### 0.4.0 - 2026-12-27

- New: direct UD Mobile alerts and Alexa alerts, off until you turn them on
- New: Send Test Alert command on the controller node

### 0.3.4 - 2026-12
- First release.
- Relay between the charger and Autel Cloud: the Autel app keeps working.
- Charger state, car plugged in, current, voltage, power, session energy and energy since reset.
- Start Charging, Stop Charging and Restart Charger commands.
- Last Charge Result for "charge is done" alerts.

## Phone alerts (UD Mobile)

Supports direct UD Mobile alerts, with no program to write: car finished charging, charge possibly ended early, charger error, charger disconnected, Autel Cloud refusing the charger, and a start, stop or restart command that was rejected or got no reply. Off until you turn them on.

1. On your phone, install the UD Mobile app, sign in to this eisy and allow notifications.
2. In this plugin's Configuration, add a custom parameter named `phone_alerts` with the value `yes`, and Save.
3. Optional: to alert one UD Mobile group only, add `alert_group` with the group's name exactly as UD Mobile shows it.
4. Optional: add `alert_skip` with the alerts you do not want, separated by commas: charge, error, link, cloud, command.
5. Reload the eisy page, open the Autel Charger Controller node and press **Send Test Alert**.

## Alexa alerts

Supports Alexa alerts (requires the Alexa Devices plugin): your Echo or speaker group says the same alerts. Off until you turn them on.

1. Install **Alexa Devices**, version 2.2 or newer (2.1 works with Echo numbers only), from the eisy plugin store, and sign it in to Amazon. Page: https://github.com/macjeff/alexa-devices-eisy Forum: https://forum.universal-devices.com/topic/47873-alexa-devices-21-speaks-for-other-plugins/
2. In this plugin's Configuration, add `alexa_alerts` with the value `yes`, and Save.
3. Choose the Echo (optional): see **Pick which Echo speaks** below. Leave `alexa_device` empty and every Echo speaks.
4. Optional: `alexa_message` for your own wording, with {what} where the alert goes. Start it with `[announce]` for a chime.
5. Press **Send Test Alert**. The Echo says it within a few seconds.

- **alexa_device**: which Echo or speaker group speaks. Leave it empty and every Echo speaks. To use one, type its **name** (for example `Kitchen`) or its **number** (for example `5`). Capitals, spaces and apostrophes do not matter: `Jeffs office` finds Jeff's office. Names need Alexa Devices 2.2 or newer. See "Pick which Echo speaks" below for how to find the name and the number.

### Pick which Echo speaks

By default every Echo speaks. To use just one:

1. In eisy-ui, open the **Alexa Devices** plugin and click its **Announcements** node.
2. Press **Set Target**. The list shows every Echo and speaker group with its number, like **Kitchen (5)** or **Jeffs office (11)**. Do not choose one; just read it and close the list.
3. Open this plugin's **Configuration** page, add the setting **alexa_device**, and type the name (`Kitchen`) or the number (`5`). Press **Save**.
4. Press **Send Test Alert** on this plugin's controller node and listen. The Echo you picked should speak.

Good to know:
- A name or a number both work. Names are easier to read; numbers are shorter.
- If two Echos have similar names, type the whole name. A name that fits two Echos is refused, and the log says so.
- If the name matches no Echo, nothing is spoken and the log says "no Echo called ...". Check the spelling against the Set Target list.
- Speaker groups work too, so one group can reach many Echos.
- If you ever delete and reinstall Alexa Devices, names keep working, but numbers might change. Check the Set Target list again.
- To pick the Echo for one message only, start `alexa_message` with `[device Kitchen]` or `[device 5]`. Start it with `[announce]` for the announcement chime. You can use both: `[device Kitchen] [announce] Heads up. {what}`.

`alert_skip` applies to both. Alerts are checked once a minute, starting a few minutes after the plugin starts. They are extra notice only.
