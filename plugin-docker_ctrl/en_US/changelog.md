---
layout: default
title: Docker Ctrl — Changelog
lang: en_US
pluginId: docker_ctrl
icon: /plugin-docker_ctrl/images/docker_ctrl_icon.png
---

# Changelog Docker management

>**IMPORTANT**
>
>As a reminder, if there is no information on the update, it is because it concerns only the update of documentation, translation or text.


# 04/12/2026

- AI assistant: with the MCP Server plugin, two read-only tools (containers, known updates), without logs, environment variables or host configuration

# 13/10/2026

- Container stats fetched in parallel (~10x faster: 19 s -> 2 s for 10 containers)
- Network/disk rates computed from exact byte counters (no more 0.1 GB rounding)
- A start/stop/restart action taking more than 15 s is no longer replayed through the CLI
- Update check: the result is no longer cleared on the second run
- Backup/restore: `tar` errors are now reported (no more false success)
- Discovery "Add all": a single sync per host instead of one per container
- Zoo panel access link: case-insensitive `#internal#` replacement
- Temporary compose file created with 0600 permissions

# 16/02/2026

- Bug fixes

# 01/09/2024

- Improved backup function
- Fixed an issue with the access link (no replacement of #internal#)

# 05/06/2022

- Fixed installation issue on Raspberry Pi
- Added Smart compatibility
