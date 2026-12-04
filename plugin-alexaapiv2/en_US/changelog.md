---
layout: default
title: Alexa Premium — Changelog
lang: en_US
---

[Limad44 Jeedom Home Automation](https://limad.github.io/plugins-docs)

# Changelog — Alexa Premium

<a href="https://limad.github.io/plugins-docs/plugin-alexaapiv2">
  <img src="https://market.jeedom.com/filestore/market/plugin/images/alexaapiv2_icon.png" alt="alexaapiv2 icon" width="120px">
</a>

- [Presentation](https://limad.github.io/plugins-docs/plugin-alexaapiv2#presentation)
- [Documentation](https://limad.github.io/plugins-docs/plugin-alexaapiv2#documentation)
- Changelog
- [Dedicated forum](https://community.jeedom.com/tags/plugin-alexaapiv2)

---

## Version in development

### 04/12/2026

- **New features and fixes**: with the **MCP Server** plugin, an AI assistant can read the upcoming alarms, reminders and timers of each Echo and the list of your Alexa routines

### 02/12/2026

- **New features and fixes**: new "Exclude from the SmartHome cron" option on a SmartHome device page: the device is no longer refreshed automatically but still receives its states in real time, and its Refresh command can still be used (for example from a scenario)

### 30/11/2026

- **New features and fixes**: the Frida skill is now called Nova everywhere in the plugin; new "Screen after a reply" option (Skills and AI tab) to choose what an Echo Show displays after a Nova reply: the skill screen, the page that was open, or nothing (redeploy Nova to apply it); redeploying now finds the existing skill instead of creating a second one; the "Transcribe" widget now uses the iso widget style

## Stable version

### 29/11/2026

- **New features and fixes**: new "Force direct read" option in the configuration of a SmartHome equipment, for sensors whose value only reaches Jeedom when the Alexa app displays the device (e.g. Govee thermometer); slower, only use it for devices that need it; the per-equipment "Auto-refresh" setting, which was no longer applied, is removed: only the frequency set in the plugin configuration applies; the page of a SmartHome equipment shows its manufacturer, category and dates (added to Alexa, last scan) again

### 25/11/2026

- **New**: new "Transcrire" (transcribe) command on Alexa System: a short audio file (under 8 seconds) is turned into text by Alexa, without triggering anything in the house; the text arrives in the "Transcription" command (requires the Frida skill); a microphone button on the widget also lets you dictate directly (browser microphone over HTTPS, otherwise pick an audio file)
- **Frida skill**: Frida is now invoked as "nova assistant" ("Alexa, open nova assistant", "Alexa, ask nova assistant …"), a name Alexa recognises better; redeploy Frida from the plugin page to get it
- **Fixes**: an Echo linked to an ai_assistant (MCP) client now knows the date and time ("What time is it?" used to answer that no clock was available)

### 23/11/2026

- **Alexa+**: in "Chat with Alexa", PDF and Word documents and text files can be sent in addition to images; after a file is sent, the following questions take it into account; new "Alexa+ files" window to review and delete the files sent to Alexa+; new "Alexa+ history" window to read the full conversations of the last 30 days (app, website, plugin)
- **Miscellaneous**: the new windows are translated into all the plugin languages

### 22/11/2026

- **Alexa+**: automatic detection of Alexa+ on the account; home modes (Home, Away, Night) can be viewed and set from Jeedom, once created in the Alexa app; new "Chat with Alexa" window to ask written questions and read or listen to the answers; send an image to Alexa+ to have it described; new "Analyze an image" command (camera, web address or file) whose answer goes to an info command
- **Fixes**: the "Chat answer" command now gets Alexa+'s full answer (not only the first sentence); iso widgets are updated according to the installed pack date

### 21/11/2026

- **JeeViewer**: the homeDash app can be opened on Echo screens (whole home, idle screen or a room); the deployment window shows the address actually sent

### 18/11/2026

- **Fixes**: audio-only answers from third-party skills now show up in the Alexa chat; the daemon starts with any Node 22 version and restarts without losing the Amazon connection; clearer error messages when Amazon rejects the authentication; translations updated

### 16/11/2026

- **Miscellaneous**: lighter plugin icons, so Jeedom's Plugins menu shows up faster (same look).

### 12/11/2026

- **New features and fixes**: new Echo devices are recognized with their name and picture (Echo Dot Max, Echo Dot, Echo Time, Echo Studio, Echo Studio with Home Camera, Echo Show 8, 11, 15 and 21, Echo Hub…) as well as many Fire TV, Fire tablets, soundbars and Alexa-enabled TVs; Alexa devices show a realistic picture and smart home devices a consistent icon

### 10/11/2026

- **Fixes**: Amazon cookie generation no longer stops on an invalid redirect from Amazon
- **Security and reliability**: other devices on the local network can no longer control the plugin or read your Amazon connection without the plugin API key; Amazon credentials and tokens are masked in the logs; dependencies are installed by Jeedom itself, with no download from a third-party repository

### 09/11/2026

- **Fixes**: Alexa calls and messages automatically use a household profile where Alexa Communication is enabled; info commands linked to an action command keep their value
- **Security and reliability**: the iso widget pack is verified before being installed

### 08/11/2026

- **New**: Repairs tab, "Old Amazon connections" window to find the connections left on the account by successive sign-ins, rename them, deregister them and remove the matching equipment
- **Fixes**: more reliable voice skill test; the list of your skills follows the account's country; the status (online, last communication) of disabled equipment is updated
- **Security and reliability**: more reliable iso widget installation

### 07/11/2026

- **Alexa skills**: the deployment window (voice skill, JeeViewer, Frida) no longer reports success before Amazon has actually finished deploying; deploying and managing skills no longer stops on an Amazon authorisation error ("Unauthorized") seen on some accounts
- **Amazon sign-in**: generating the cookie no longer logs you out of Jeedom; the sign-in tab shows a countdown before closing
- **Security and reliability**: lighter deployment logs; the skills list is read less often, which limits Amazon refusals

### 06/11/2026

- **Generic types**: plugs and switches are recognised as plugs (no longer as lamps) by apps and Matter / Alexa bridges; thermostats: heating on / off; on / off states and detections (motion, smoke, glass break, presence) as 0 / 1, temperature and setpoint as numbers in °C; "Set colour" becomes a colour picker; "Connected" and "Volume" use Jeedom's types, and the plugin's own types are offered in the command configuration; a type chosen by hand is no longer overwritten by the synchronisation. Automatic migration on update

### 01/11/2026

- **New features and fixes**: plugin configuration page reorganised into tabs (General, Skills and AI, SmartHome, Repairs); shutters, blinds, Velux and lamps with modes: position and mode commands now work and no longer cause an error when created; the AI assistant can set the Echo volume again; the delay before unreachable devices are disabled is pre-filled with 7 days on a new installation
- **Alexa skills**: deployment installs your Jeedom language (and its variants); a skill deleted in the Amazon console is recreated instead of a deployment wrongly reported as successful; Frida: an Echo can be disabled (Frida then refuses its requests); "Account Linking" section removed from the configuration
- **Security and reliability**: lighter logs (a repeated SmartHome error is reported only once)

### 31/10/2026

- **JeeViewer skill (Echo Show screen)**: the screen shows the Jeedom dashboard again (it stopped on an alert); new "Default page" setting in the plugin configuration to choose which object dashboard, view or design opens with "Alexa, ouvre afficheur jeedom"

### 30/10/2026

- **Alexa skill (voice control)**: in French, the skill is now called "ma jeebox" ("Alexa, demande à ma jeebox…"); free-form questions are much better understood and passed to the AI, including questions about times or durations; answers in the Echo's language (French, English, Spanish); when Alexa is not sure which command it understood, it asks for confirmation before acting ("Did you mean…?"); a command is no longer run twice when Jeedom answers slowly; Jeedom interaction answers are easier to understand. Redeploy the skill from the plugin to benefit from these changes
- **Security and reliability**: the AI is no longer wrongly set aside after a slightly slow answer; API key hidden in command logs

### 28/10/2026

- **New features and fixes**: the "Run scene" and "Stop scene" commands of Alexa scenes actually trigger the scene again (they could report success without any effect); a failure is now reported as an error; voice history is retrieved reliably (it failed every other time)

### 16/10/2026

- **New features and fixes**: "Last dialog" and "Last response" update again after every exchange with Alexa (they could stay frozen); the History window now shows Alexa's answer, and a missing answer is fetched automatically when Amazon has recorded it

### 15/10/2026

- **New features and fixes**: SmartHome states (plugs, lights, sensors, thermostats) updated in real time within seconds; more stable Alexa connection (interruptions are recovered automatically); voice history: fewer missing sentences; History window without duplicates and up to 80 entries displayed (instead of 10); no more repeated alerts when Amazon Music playlists are unavailable
- **Security and reliability**: unreachable devices automatically disabled after 7 days without any answer (configurable, 7 minimum) and re-enabled as soon as they answer again

### 14/10/2026

- **Voice Query (AI)**: new "Choose devices" window to decide what the AI can see and control; number of commands and context size adjustable for large installations; alarm, lock, gate, garage and siren can never be controlled by the AI; faithful answers (a failed action is no longer confirmed); with no device selected, Voice Query does nothing and warns you in the message center
- **New features and fixes**: third-party scenes (TaHoma, Somfy…) and disabled scenes displayed correctly; works on Jeedom installations without jQuery (Account Linking, skill management, interaction wizard, widgets); translations completed (English, German, Spanish, Italian, Portuguese)
- **Security and reliability**: authentication renewed more safely (fewer interruptions and "429" errors); "Speak" button more reliable; "Vendor ID is required" error fixed; no more false alerts on restart *(thanks Neurall)*; API key and session cookies hidden from logs

### 06/06/2026

- ASK flow improvement: question state isolated per Echo device to avoid multi-device collisions.
- Added protection against late answers: an ASK answer is ignored if it no longer matches the expected event or device.
- Added the `alexaAskSilent` command to chain multi-turn ASK dialogs without triggering a new voice announcement.
- Cleanup of the old `reponseASK` paths and removal of divergent legacy code.
- Fixed the ASK Skill model on the `VoiceQuery` slot and improved the related tests.
- Improved internationalization of scenario and widget HTML templates, with the translation workflow now triggered on `.html` files.
- Documented the internal behavior of the ASK flow and added unit tests on the ASK state.

### 30/05/2026

- Added automated deployment of the Alexa Premium ASK Skill from Jeedom.
- Added the JeeViewer Skill to display Jeedom on compatible Alexa screens.
- Added a voice interaction creation wizard.
- Added VoiceQuery mode to query Jeedom in natural language.
- Added an Alexa Skill health panel.
- Added an Alexa Skills management screen.
- Added OAuth support for Alexa / Jeedom account linking.
- Improved Amazon / Alexa authentication.
- Improved management of devices, routines, reminders, alarms and notifications.
- Improved SmartHome scan and GraphQL commands.
- Improved management windows: reminders, routines, history, health, requests and speak.
- Improved multilingual translations.
- Fixes on Alexa commands, voice interactions and SmartHome feedback.
- Security fixes on logs and protection of sensitive information.
- Internal plugin cleanup and removal of obsolete files.

## April 2026 — Major overhaul

> This version is a deep rewrite of the plugin (~80% of the code). It lays new foundations that are more stable, safer and better suited to Amazon's evolutions.

### Authentication

- **New proxy-free authentication method**: the connection to Amazon no longer goes through an intermediate proxy — authentication is now direct and independent of the daemon
- **Dual profile**: a second authentication profile can be created, giving better resilience against Amazon throttling (429 error)
- The daemon is now only used for some authentication information; its code no longer depends on the usual external libraries
- Support for **19 Amazon countries**, detected automatically (fr, de, uk, it, es, jp, com…) — no more hard-coded values

### SmartHome

- **Full migration to Amazon's new endpoints** (GraphQL API): better reliability and compliance with Amazon's current infrastructure
- **Grouped refresh**: several devices are updated in a single request (4× fewer Amazon calls, lower throttling risk)
- New: support for **robot vacuums** — Dock, Clean and room selection actions
- New: support for **instance switches** (ToggleController)
- Enriched scan: supported modes, value ranges and states are detected and configured automatically
- Fixed an error when scanning devices with a mode controller (washing machine, air conditioner…)

### Voice history

- History acquisition is now **disabled by default** — it is strongly recommended to leave it disabled if you have no regular use for it (significant performance impact)

### Interface

- **Complete modal overhaul**: Alarms, Routines, History, Speak, Reminders — each fully rewritten
- jQuery removed: the whole interface moves to native JavaScript (Jeedom 4.4+)
- Routines modal: resizable table, reorganized columns, per-routine configuration button
- Reminders/Alarms modal: device filter, edit button, tab navigation
- History modal: translated voice command types, optimized display
- Speak modal: fixed test bar, 40+ SSML examples, copy by double-click
- Improved dark theme (native Jeedom CSS variables)
- Configuration page: Amazon country selector replaces the free text field

### Security

- Logs no longer contain any token, cookie or password in clear text
- CSRF protection, XSS fixes, hardened system calls

### Optimization

- Massive code cleanup: removal of dev files, dead code and runtime data committed by mistake
- Full PHP, JS and daemon audit: 80+ bugs fixed
- Daemon response format standardized across all routes
