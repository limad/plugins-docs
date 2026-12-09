---
layout: default
title: Modbus Monitor — Changelog
lang: en_US
pluginId: ModbusMonitor
---

# Changelog Modbus Monitor

## Version under development

### 09/12/2026

- **Security and reliability**: a register refused by the device no longer loses the whole reading, only the command concerned gets no new value; an incomplete answer is rejected instead of giving a wrong value; a badly set command (no register, unknown function) is skipped with a message in the log; the connection to the gateway stays open between two readings.
- **New features and fixes**: texts show without stray characters and follow the byte reversal setting; on/off inputs (functions 01 and 02) are 0 or 1; reading input registers (function 04) works with all devices; the "None" smoothing chosen on an energy index is kept.

### 07/12/2026

- **New features and fixes**: translations updated.

### 05/12/2026

- **Security and reliability**: the daemon no longer freezes when the gateway drops the connection (restart, inactivity), it reconnects by itself; an unreachable gateway no longer holds up reading for two minutes; a brief database outage no longer stops the daemon; fewer requests per cycle, as neighbouring registers are read together whatever their format.
- **Energy**: consumption rounded to 0.1 kWh; index history keeps the highest value instead of an hourly average.
- **Interface**: a single command table, titled with the equipment name; tooltips on the command and toolbar buttons; summary line removed, clearer layout.

### 04/12/2026

- **Security and reliability**: the reading daemon really starts and comes back after a Jeedom restart; the reading cycle set on the equipment is followed (reading otherwise happened every minute).

### 03/12/2026

- **Energy**: new "Energy index" box on a numeric info command; the plugin creates the consumption of the day, the day before, the month, the previous month and the year, computed from the index and its history, and removes them when the box is unchecked.
- **Interface**: reworked command table: Display, Historize and Invert visible in compact mode, grouped buttons, Modbus settings in edit mode.

### 22/11/2026

- **New features and fixes**: iso widgets update as soon as a new pack is published, without waiting for a new plugin version.

### 16/11/2026

- **Miscellaneous**: lighter plugin icon, so Jeedom's Plugins menu shows up faster (same look).

### 09/11/2026

- **Security and reliability**: widgets installed with the plugin come from a fixed version and are checked before installation.

### 08/11/2026

- **Security and reliability**: widgets are only downloaded when they have changed; your custom widgets are never overwritten; clearer log message when the download fails.

### 29/10/2026

- **Interface**: "Management - Modbus Monitor" title on the plugin page; Documentation and Community tiles moved to the end.

### 23/10/2026

- **New features and fixes**: translations updated.

### 17/10/2026

- **Security and reliability**: the plugin page works with the browser's strengthened protections.

### 15/10/2026

- **New features and fixes**: default widget applied to new commands; "Default config" button to reapply it to all commands of an equipment.

### 20/09/2026

- **New features and fixes**: reading cycle adjustable per equipment (30 s to 5 min); import and export of a complete equipment (configuration and commands); "Raw information" button; compact command table with edit mode; Scan and Tester windows reworked, with command creation from the tester; neighbouring registers read in a single request.
- **Security and reliability**: import and export only apply to Modbus Monitor equipment; imported files are deleted after import; a write command shows an error instead of a false success.

## Previous versions

### 27/02/2023

- **New features and fixes**: first version of the plugin.

[See the documentation](./)
