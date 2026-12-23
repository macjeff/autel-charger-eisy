# Autel Charger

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

## Changelog

### 0.3.4 - 2026-12
- First release.
- Relay between the charger and Autel Cloud: the Autel app keeps working.
- Charger state, car plugged in, current, voltage, power, session energy and energy since reset.
- Start Charging, Stop Charging and Restart Charger commands.
- Last Charge Result for "charge is done" alerts.
