---
layout: default
title: ai_assistant — Changelog
lang: en_US
---

[Limad44 Jeedom Home Automation](https://limad.github.io/plugins-docs)

# Changelog — ai_assistant

<a href="https://limad.github.io/plugins-docs/plugin-ai_assistant">
  <img src="https://market.jeedom.com/filestore/market/plugin/images/ai_assistant_icon.png" alt="ai_assistant icon" width="120px">
</a>

- [Presentation](https://limad.github.io/plugins-docs/plugin-ai_assistant)
- [Documentation](https://limad.github.io/plugins-docs/plugin-ai_assistant#documentation)
- Changelog
- [Dedicated forum](https://community.jeedom.com/tags/plugin-ai_assistant)

---

## 02/01/2027

### New features

- **Fully translated plugin**: English, German, Spanish, Italian and Portuguese. The whole interface follows the Jeedom language: configuration, devices, panel, mini-chat, mobile app, Vigie alerts and error messages.
- **AI answers**: the daily summary, diagnostics, the analysis of an attachment and Vigie alerts reviewed by an AI are written in the Jeedom language.
- **Conversation mode**: "yes" and "no" are also understood in German, Spanish, Italian and Portuguese.
- **Command names**: if Jeedom is not in French, the commands of an existing device take their translated name the next time it is saved. Scenarios are not affected.

Simple actions without AI ("allume le salon") still only understand French.

### Fixes

- **Wrong translations**: several common texts were badly translated, mostly in German, Spanish and Italian ("On", "Address", "Active"…).

## 01/01/2027

### New features

- **Vigie — security alerts on your phone**: a new administrator, an account promoted to administrator or two-factor authentication being removed triggers an immediate notification, even during quiet hours. A re-enabled administrator, a device remembered from an address never seen before or a new open port triggers one too, but after quiet hours. The "Security" source and the "Mobile notification" channel must be checked in the Vigie tab.
- **Vigie — forgotten restarts**: Vigie reports a box that has not been restarted after a system update, or Apache still using the old PHP version. The alert closes by itself once the restart is done.
- **Vigie — "Test alerts"**: this button in the Vigie tab sends a message on each checked channel and shows the result of each one.
- **Vigie — broken mobile notifications**: if this channel is checked but disabled, without any subscribed device or refused, Vigie shows it in the tab and warns you through another channel, once a day at most.
- **Vigie — secposture plugin**: if it is installed, Vigie reports the new critical problems of its latest audit and any increase in the number of modified files. Vigie stays silent if secposture already notifies you itself.

### Fixes

- **Mobile app — tapped alert**: tapping a Vigie notification now opens the alert, with its details and buttons. Before, only a text was shown, and a message being written was lost.
- **Mobile app — empty notifications**: after an update of the app, notifications arrived without content until it was reopened.
- **Vigie — truncated text**: the details of an alert are shown in full, with the advice on what to do.
- **Vigie — AI review**: it can no longer drop a security alert.

## 31/12/2026

### Cost optimization

- **Vigie — cheaper goals**: on each wake, the AI only receives the tools useful for the follow-up. About a third fewer tokens and a cost about 10% lower, with the same findings.

## 27/12/2026

### Fixes

- **Claude — forgotten answers**: when an answer was not displayed as it was being written, Claude did not remember the answers it had given by checking the home, for example a temperature it had just read. These exchanges were also removed from the conversation's memory. Claude now remembers them. Exchanges already lost cannot be recovered.

## 24/12/2026

### Fixes

- **Claude — error 400 from the 2nd question**: with the Jeedom assistant and a recent Claude model (Haiku 5.5 for example), the conversation could get stuck on "HTTP 400" from the second question on. Conversations already stuck work again without clearing them. A request such as "what is scheduled?" could cause the same error.
- **Claude — clearer errors**: when Claude refuses a request, the reason is shown with the error code.
- **Whitelist — missing sensor values**: without the mcp_jeedom plugin and in strict mode, the assistant saw a checked device but not its values, and there was no way to allow them. Checking the device is now enough.
- **Displayed cost**: the estimate uses the price of the chosen model instead of a single price per provider (the cost of Claude Haiku 5.5 was about 30 times too high). A price entered by hand still takes priority. Costs already recorded are not recalculated.

## 20/12/2026

### Fixes

- **Models that refuse the temperature setting**: some models (for example the latest OpenAI reasoning models) only accept their default temperature. The chat already adapted, but Vigie alert triage, scenario actions and question templates failed on every call, with recurring errors on the provider's platform. The plugin now retries without this setting and remembers it: no more errors on later calls.

## 07/12/2026

### New features

- **Whitelist from the chat**: ask "add this device to the whitelist" in the panel or the mini-chat, and the assistant prepares the addition to the mcp_jeedom whitelist. A "Confirm / Cancel" card is shown: nothing changes before your click. The request is understood even with a common typo ("whitlist", "withlist").
- **Mini-chat — open device**: on a device page, the mini-chat knows which device is shown: "add this device" no longer asks "which one?".

## 04/12/2026

### New features

- **Vigie — goals**: give Vigie a long-running follow-up ("watch the water heater while I'm on holiday"). On each wake, every N hours or after a Vigie alert from the chosen sources, the selected MCP client checks the house read-only, keeps a notebook and only writes to you when there is something new. The follow-up stops by itself at its end date or when the goal is reached. A daily wake cap is shared between goals. Settings: plugin configuration, Vigie tab, "Objectifs" (Goals).
- **Goals — action proposals** (option): a goal can propose a useful action (command or scenario) with a button in the alert. Nothing runs without your click, and a sensitive target (alarm, lock, gate…) is never proposed.
- **Goals from the chat**: ask for example "watch the water heater for 7 days" to the Jeedom assistant or to an MCP client. A confirmation card is shown; the goal is created only after your click. Administrators only.
- **Goals — question and answer**: a goal can ask you a question. Answer directly in the alert (Jeedom bar or mobile app); the answer is taken into account at the next wake. "Continue in the chat" opens the conversation on that goal, with its notebook.
- **Goals — watched commands**: up to 3 info commands per goal, each with a condition (`> 30`, `== 1`, `contains open`…) and a minimum duration. The goal wakes up when the condition becomes true and holds for that duration, at most once an hour.

### Cost optimization

- **Goals — cheaper wakes**: the agent keeps the useful commands in its notebook to read them directly at the next wake, and thinks less at length with recent Claude models. A wake costs about a quarter less and answers twice as fast, with the same quality of checks.

### Fixes

- **Goals — sources inactive in Vigie**: a goal could follow a source that Vigie does not watch, and then never woke up on an alert, without any warning. In the form, these sources are now greyed out with "(inactive in Vigie)", and update as soon as you tick a Vigie source above. An affected goal is flagged in the list, and a warning is shown when saving. The source stays saved on the goal: it resumes as soon as you enable it in Vigie.
- **Goals — lost wakes**: when two goals had to wake at the same time (for example on the same Vigie alert), the second one was dropped. The same happened to a wake from a watched command, to the check after an accepted action and to the "wake" button. These wakes are now resumed at the next Vigie pass, with their reason.
- **Goals — watched commands**: after a pause or a condition change, the condition becoming true again could be ignored once. With several watched commands that have a minimum duration, one of them firing no longer cancels the wait of another.
- **Goals — AI answers**: an answer that quoted a value between braces, or ended with a brace, was considered unreadable. It is now read correctly.
- **Goals — end of a follow-up**: a goal's end date is announced by an alert, instead of a silent stop.
- **Goals — reliability**: two wakes can no longer run at the same time. An interrupted wake (forced stop, goal deleted during its wake) no longer blocks the other goals for 10 minutes and is counted in the daily cap.

### Security

- **Goals — "Continue in the chat"**: the goal's notebook, written from the house logs and states, is passed to the assistant as plain information, never as an instruction to follow.
- **Configuration — choosing a watched command**: a command name containing HTML code can no longer run a script in the configuration page.

## 03/12/2026

### New features

- **ChatGPT subscription: tools as MCP client**: an MCP client linked to an OpenAI provider connected with a ChatGPT subscription (instead of an API key) now answers questions and uses the Jeedom tools (read a temperature, find a device…). It used to refuse every question.
- **ChatGPT subscription: tools in the Jeedom assistant**: with a ChatGPT subscription, the Jeedom assistant now uses the tools during the conversation too, as with an API key.
- **Diagnostic triggers: notification only when useful**: the analysis starts with a verdict, NORMAL, ANORMAL (abnormal) or URGENT. A NORMAL result no longer sends a notification. An abnormal result during Vigie's quiet hours (when Vigie is enabled) is sent when they end. An URGENT result (leak, smoke, intrusion) is sent at once, at any time.

### Fixes

- **Diagnostic triggers are read-only**: a Diagnostic trigger analyses and advises, but can no longer run an action (command, scenario), even if a text it reads suggests it. Standard triggers keep their rights.
- **File deletion by the AI**: it now requires the equipment's "Allow destructive actions" option, like the other deletions. It used to go through without it.
- **MCP client with Claude**: a question that needs no tool ("what time is it?") no longer triggers a needless tool call; the answer comes about twice as fast.

## 01/12/2026

### New features

- **Unlock: service re-enabled automatically**: when Android removes the unlock service from the AIA Voix app (after a force stop), the app turns it back on by itself at its next start, when its screen opens or when the phone restarts. The service must have been enabled once and the `WRITE_SECURE_SETTINGS` permission granted. A service turned off by hand in the accessibility settings is not re-enabled.

## 30/11/2026

### New features

- **Voice device: "Unlock" command**: a voice device (phone running the AIA Voix app) has a new "Unlock" command, usable on the dashboard and in scenarios. It unlocks the phone screen by entering its code or drawing its pattern. The code stays on the phone, the "Allow Jeedom to unlock this phone" option is off by default, and an order not run within one minute is dropped.
- **Unlock: result shown in Jeedom**: two new info commands on the voice device, "Unlock result" (Pending, Succeeded, Failed, Refused, or Expired when the phone does not answer) and "Last unlock".
- **Misheard scenario name**: when "lance le scénario …" matches no name but clearly sounds like one ("et ses vocales" for "Essai vocal"), the assistant asks "Did you mean the scenario « Essai vocal »?" without running anything or calling the AI. Answer "oui" within 2 minutes to run it, "non" to drop it. Sensitive scenarios (alarm, gate…) are never suggested.

### Fixes

- **Dictation and voice mode**: a noise, a chime or silence no longer adds a made-up word to the message ("you", "Спасибо.", text in another alphabet than your language). A speaker that chimes before asking a question no longer leaves "you" in front of it.
- **Claude 5 (Sonnet 5, Opus 5.5, Haiku 5.5…)**: an answer could come back empty after a long wait, the model's reasoning having used the whole length allowed. It now has enough room, and if the limit is still reached, the assistant says so instead of answering nothing.
- **Claude Sonnet 5.5 and Opus 5.5 as MCP client**: the first request no longer fails (these models refuse forced tool calls; the assistant switches to free tool calls and remembers it).
- **Voice devices and push notifications**: a storage file that became unreadable (permissions) is no longer replaced by an empty file; paired devices and subscriptions are kept.

## 29/11/2026

### New features

- **Run a scenario without AI**: "lance le scénario Bonne nuit" (or exécute, déclenche, démarre) runs the scenario directly, without calling the AI (0 tokens, instant reply). The sentence must contain the word "scénario" and the full name of a single active scenario allowed in the whitelist; a partial name, two scenarios with the same name or an alarm scenario go through the AI as before.
- **Simple actions without AI**: "arrête", "coupe" and "stoppe" switch a device off, like "éteins".
- **Simple actions without AI from another plugin**: requests sent to the default MCP client by another plugin (a voice assistant, for example) also use simple actions without AI. "Allume la lumière du salon" or "lance le scénario Bonne nuit" run directly, without calling the AI and without waiting for the one-request-every-2-seconds limit.
- **Simple actions without AI: more natural reply**: the reply reuses your words ("C’est fait, j’ai allumé la lumière du séjour.") instead of the technical device and command names, nicer to hear on a voice assistant. The exact device is still shown in the panel and the audit.

## 25/11/2026

### New features

- **MCP client called by another plugin**: an instruction can be added to the request (used by Wyoming Bridge for short spoken replies and the language of the request).
- **Try Jeedom interactions first**: a sentence recognized by an interaction is no longer subject to the one-request-every-2-seconds limit for other plugins (quick voice commands are never refused); only AI calls remain limited.

### Fixes

- **Resetting the history of an MCP client**: the history is now really erased (it was reported as reset but stayed in place).
- **Questions asked from another plugin (Alexa voice assistant, Wyoming Bridge…)**: the AI now knows the date and time ("What time is it?" used to answer that no clock was available).

## 20/11/2026

### New features

- **MCP client with MCP Jeedom**: the assistant now offers the AI the right tools to:
  - rename a device or move it to another room;
  - change the house mode (away, night, holidays…) and create, rename or delete a room;
  - ask the cameras about unknown people;
  - delete a file, only when you ask for it explicitly ("delete the file …").

### Fixes

- **Recent Claude models (Haiku 5.5, Sonnet 5, Opus 4.7 and later) through ai_proxy or OpenRouter**: no more wasted request on the first message. The `temperature` parameter, refused by these models, is no longer sent (about 5 seconds saved).
- **"MCP tools limit" help**: it is a ceiling; only the tools useful for the sentence are sent. Empty or 0 uses the cost profile (8, 20 or 40), not "no limit".

## 16/11/2026

### New features

- **Faster panel and mobile app**, especially away from home:
  - on each opening, about 4 times less data downloaded and a noticeably faster full display;
  - picking devices for the Dashboard downloads 14 times less data;
  - code highlighting only loads when the first code block is displayed.
- **Panel side bar**: it now only shows tool calls. Follow your device values in the Dashboard.

### Fixes

- **Gemini 4**: the reasoning level set on the device is respected again. The model always reasoned at the maximum, slower and more expensive.
- **"Ask AI" command run by a scenario or another plugin**: when the assistant used a tool, the answer could be taken for an error.

### Miscellaneous

- Lighter plugin icon, so Jeedom's Plugins menu shows up faster (same look).

## 12/11/2026

### New features

- **Guided creation** (formerly "Wizard"): clearer for a first install.
  - A link under the key field leads to the provider's page where you can create it.
  - A key already entered in the plugin configuration is reused: leave the field empty.
  - The key is tested right after creation: ✔ it works, ✖ it is rejected, with the provider's message.
  - The **Try it now** button opens the panel on the new assistant.
  - For an "Assistant Jeedom", it tells you whether MCP AI Server is installed, and recommends installing it if missing.
  - Larger text and a slightly wider window.
- **Vigie**: each alert shows the name of the box that raised it (badge, Jeedom message, notification title). Useful with several boxes.
- **Documentation**: new [Quick start](quick_start.md) page, in two steps and without jargon.

### Fixes

- **Guided creation**: the "Assistant Jeedom" description promised "full access to home automation". The assistant only sees and controls the devices allowed in the whitelist.

## 10/11/2026

### New features

- **Answers read aloud by default** (panel and app) on devices able to read. A typed question still gets a normal answer; the short answer without formatting is kept for questions asked out loud. The option can be unticked in the Options menu.
- **Phone in landscape**: the input fits on one line and the conversation keeps its room. The installed app can now rotate.
- **More room for the conversation on phones**: the input area is more compact and an empty margin at the bottom of the screen is gone. The conversation gains about 55 px in portrait and 25 px in landscape.
- **The app follows Android's text size** for messages.
- **New input prompt**: "Ask Ai-Assistant...", in a more discreet grey.

### Fixes

- **Equipment list on phones (app)**: the bottom of the list is no longer hidden under the edge of the screen.
- **Microphone denied**: the button no longer stays stuck listening. Error messages stay on screen long enough to be read and no longer pile up.
- **Options menu** more compact, each label on one line; it fits on a phone screen.

### Miscellaneous

- "End" button of the conversation mode easier to see (round, icon only).
- "Reading speed" option removed: answers are read at normal speed.
- Lighter panel to load.

## 08/11/2026

### New features

- **Voice conversation mode (panel and PWA)**: headset button next to the microphone. Speak: the question is sent when you stop talking, the answer is read while it is written, then the assistant listens again. The screen shrinks to a status pill ("Listening…" with what was heard, "Thinking…", "Answering") and an "End" button: no input area, so no keyboard covering the phone screen. Tapping the pill stops the reading. A confirmation request is answered by saying "yes" or "no". Free (browser dictation and voice); Chrome, Edge, Android. Not offered in the installed iPhone/iPad app, where browser dictation does not work.
- **Short spoken answers**: when the answer will be read aloud, the assistant is told and answers briefly, without formatting. Measured on the Jeedom Assistant: answers 2 to 3 times shorter, with no quality loss.
- **The assistant knows the context of the question**: day and time, device (phone, PC, browser), page you are writing from. "What time is it?" no longer gets "I have no tool for that". As an option (off by default), the distance to home, never your exact position.
- **Reminders and actions at a set time**: "remind me at 6 pm to close the gate" sends a notification at that time; "turn on the living room at 6 pm every day" offers to create a scheduled scenario.

### Fixes

- **Voice reading on Android**: an answer could stay silent. Fixed.

### Miscellaneous

- **Cheaper Claude**: the Anthropic cache now also covers the steps of the tool loop and calls going through ai_proxy or OpenRouter.
- **OpenAI-compatible servers**: a model that refuses the temperature setting is no longer retried on every question (one wasted request less).

## 07/11/2026

### New features

- **Read answers aloud (panel and PWA)**: 🔊 button under each answer, optional automatic reading (Options menu: voice, speed). The text read is cleaned (no symbols, units spoken in words) and a long answer stops cleanly ("The rest is on screen"). A Google or "natural" voice is picked first when available. Free, using the browser or phone voice; Esc or a new question stops reading.
- **New "AI task" command for scenarios**: give an instruction (with scenario tags), get back a text or a choice from a list (`choix:oui,non`) in "Task result", ready to test in a condition. A single short call, without history or home context: about 50 times fewer tokens than a question to the assistant.
- **"Yes / No" buttons**: when the assistant ends with a closed question ("Do you want me to…?"), two buttons let you answer in one click (panel, PWA, mini-chat). No extra tokens.

### Fixes

- **Gemini — truncated answer**: an answer could stop mid-sentence ("The kitchen temperature is currently"). The full answer is now received.
- **Mini-chat**: the confirmation card, the result of an action and the suggestion to remember a fact did not appear. Fixed.
- **Equipment page**: the "choose a command" buttons (TTS command, summary commands) did nothing. They now open the command picker.
- **Confirmation card**: an error message could show HTML code. Plain text only.

## 06/11/2026

### New features

- **Panel — model choice**: with ai_proxy, an OpenAI-compatible server or Ollama, the menu shows the server's models with a readable name, grouped by account (Claude, Codex, Gemini…), and flags those without tools or with an exhausted quota. Reasoning effort is no longer offered for a model that does not reason.
- **Panel — "Show AI providers only"**: new option in the Options menu, next to "Show MCP clients only", to list only AI connectors in the equipment choice.

### Fixes

- **Panel — chosen model lost**: a model picked from the server's list went back to "Automatic" on click or reload. It is now kept.
- **Panel and PWA — widths**: the header, the conversation and the input area now share the same edges at every screen width. The input area is capped at 800 px and centered.
- **Creating an equipment**: a double click on "Create" created two equipments. The button is locked while saving.
- **Vigie**: browsing pages quickly (or with several tabs) filled the error log with "Too many requests". Only the page you stop on is reported, without error.
- **"Status" generic type**: the command now uses the "Connected" type, known to Jeedom and apps, instead of an unknown value. Older equipments lose the "Electricity" family and the Energy category, set by mistake. Fixed automatically on update.

### Miscellaneous

- Clearer network error messages (the same message is no longer repeated twice).

---

## 01/11/2026

### New features

- **More accurate Jeedom Assistant answers**: it now only receives the devices the question is about. Answers are better (batteries, gas consumption, last camera detection) and each question costs about a third less.
- **Follow-up questions**: "And in the bedroom?" or "And its setpoint?" after a home automation question read the devices again, instead of answering from memory.
- **"Auto" mode of MCP clients**: a diagnosis question (failure, logs, scenario, script…) switches to Agent mode.
- **Vigie — available updates**: ordinary updates are reported like the other alerts, from the first one (at most once a day). Before, nothing showed below 21 pending packages.
- **PWA**: confirming an alert action happens inside the alert itself (Confirm / Cancel), without a browser dialog.

### Fixes

- **ChatGPT subscription lost**: saving the plugin configuration replaced the subscription (and any equipment-specific key) with the provider's global API key. The global key now only fills an equipment that has no key. If your subscription was lost, sign in once again.
- **AI connectors**: an AI connector could control the home as soon as a question contained a home automation word. It now only converses, as intended; the Jeedom assistant and MCP clients remain in charge of the home. Its answers also use fewer tokens.
- **Action safety**: the AI could run, with no value, an action that expects one (setpoint, slider, message…), for instance to "read" a temperature. Such an action is now refused and the AI is told it cannot read a state this way.
- **DeepSeek**: an answer could come back empty when the model spent all its answer time thinking. Worse, the following home automation questions then failed with an error. The plugin now asks again without thinking, and these errors are gone.
- **Panel**: an error from another plugin during an answer is now shown, instead of an empty answer.
- **"Stop" button**: the answer kept being generated (and billed) to the end. Stopping now cancels the request, with no retry or action afterwards.
- **Vigie — "What Vigie watches"**: saved sources were shown unchecked, and checking a box erased the others. The boxes now show the saved setting. Same fix for "Where to send alerts".
- **Vigie — security alerts**: an administrator account named by an e-mail address was unreadable. It is now partly shown ("l…@gmail.com"). The "new remembered device" alert groups the devices of one sign-in, gives a readable date, says whether the address is already known and where to remove the device.
- **MCP clients — checking a scenario**: "check whether this scenario is valid" never offered the AI mcp_jeedom's validation tool (until now kept for create or edit requests), so the AI judged the scenario itself. It is now offered to check a scenario, without saving anything.
- **"Test connection" button**: it now comes after all connection settings (model, ai_proxy gateway, server URL), no longer under the API key.
- **MCP clients**: the word "Array" could appear in the instructions sent to the model. Fixed.
- **Panel**: the token counter matches real usage in a long conversation, and the history is summarized correctly again.
- **Panel**: the conversation follows the answer to the end, even when it arrives fast.
- **Plugin configuration**: two lists ("Action when exceeded", mini-chat interval) were blank until saved once.

### Miscellaneous

- Panel: clearer mode menu with an explanation of each mode, sidebar button highlighted correctly, more compact header.
- PWA on large screens: the conversation is as wide as the header, with no empty band under the input.

## 29/10/2026

### Fixes

- **Jeedom Assistant**: scenarios placed in a group could not be started or scheduled. Fixed.
- **"Confirm before execution"**: with some providers (OpenAI, Claude, OpenAI-compatible), the command ran without a confirmation card. The card now shows, in the mini-chat too. An authorized non-admin user can approve it, and it shows the device concerned ("Gate — on").
- **MCP clients with mcp_jeedom**: in the default tools mode, the equipment rights and the confirmation of sensitive targets (gate, alarm, lock) were not applied. They are now. Two clients on the same server with different rights no longer mix up their tools.
- **MCP clients**: "Retry with account 2" really uses account 2; "Tools mode: Never" sends no tools at all; mcp_jeedom house conventions are passed to the AI.
- **Fallback to another AI connector**: the fallback used the address and key of the original equipment. It now uses its own.
- **Response cache**: a request that controlled a device could be served from the cache, and then do nothing. Only answers without an action are cached, and never a question with an image.
- **AI connector page**: opening the page replaced the saved model with the default one. Fixed. Settings inherited from the parent AI connector are locked on linked equipment.
- **"Chat model (panel)"** now applies when the panel model selector is on "Auto".
- **Whitelist**: if mcp_jeedom is disabled or uninstalled, ai_assistant uses the last mcp_jeedom list instead of allowing unchecked devices.
- **Vigie**: "Analyze" is reserved for administrators; passwords and tokens in watched logs are hidden in more formats; an alert meant for specific users can only be acted on by them or an administrator.
- **AI connectors**: the model knows today's date; the equipment instructions are read correctly.

### Miscellaneous

- Panel and PWA: lighter header, "Export conversation" and "Notifications" in the Options menu (export available on mobile).
- Phone and tablet: Options menu easier to tap, no more automatic iOS zoom on fields.
- PWA: content centered on large screens; "Remove this device from notifications" moved to the notifications pane, with a confirmation, and the removal is lasting.
- Panel: message times ("3 minutes ago") update when you come back to the tab.

## 28/10/2026

### New features

- **Images sent to every provider**: OpenAI, Mistral, Groq, DeepSeek, xAI, OpenRouter, Perplexity, Ollama and OpenAI-compatible servers now receive attached images. They used to be ignored silently.
- **Camera analysis**: also works with Netatmo and Eufy cameras and any camera providing a snapshot or an image URL.

### Fixes

- Calls outside the panel (scenarios, other plugins, camera analysis) to recent Claude models failed. Fixed.
- Temporary image analysis files are always deleted.

## 27/10/2026

### New features

- **Vigie — system updates**: reports pending packages, uninstalled security fixes, stopped automatic updates and a required reboot. Nothing is ever installed.
- **Vigie — security**: reports repeated failed sign-ins, banned addresses, a new administrator, two-factor authentication removed, a new remembered device on an administrator account and a new open port on the network.
- **Vigie — simpler settings**: an enable switch, one explanation per source, advanced settings folded. Options that call an AI are flagged.
- **Vigie — AI choice**: "Review alerts with" and "Analyze an alert with" list your active equipment.
- **ChatGPT subscription**: model list read live, plan and quota shown by the connection test, Free plan recognized.
- **MCP clients**: tools forbidden by the equipment rights are no longer offered to the AI.

### Fixes

- **Vigie**: several alerts (trend, correlation, logs) were never sent; a charging battery no longer raises an alert.
- **ChatGPT subscription**: no more error on "Available models"; the chosen reasoning effort is passed on; clear message for a model that is not accepted.
- **Chat**: non-streamed answers and the confirmation card work again; "turn on" / "turn off" always sends the command.
- **Models**: the "Available models" list follows your selection; changing provider picks its default model.

### Security

- The AI can no longer use a tool it was not offered, and "confirm" no longer unlocks dangerous tools.
- Panel for non-admin users: only whitelisted values can be read.

## 25/10/2026

### New features

- **Always up-to-date model list**: it comes from a shared catalog updated every week and downloaded automatically, without waiting for a new plugin version.
- **Choose the offered models**: in the plugin configuration, "Choose models" lists models per provider with context, price and capabilities. New models can be added automatically or left for you to check.

### Fixes

- "List models" no longer offers models that cannot be used for chat (voice, images, transcription…).

## 14/10/2026

### New features

- **Up-to-date model catalog**: GPT-6 (OpenAI), Gemini 3.8 and 4 Argon, Claude 5.5, new OpenRouter, DeepSeek and Mistral models. Retired or outclassed models (o1/o3/o4, Gemini 2.0 and 1.5, Claude 3.5 Sonnet…) are removed: every model kept is recent or has a cost advantage.
- **Automatic equipment migration**: on update, an equipment configured on a retired model is switched to its successor (explicit table; hand-typed models, Ollama and OpenAI-compatible are left alone). Each replacement is logged.
- **Filtered "Check catalog"**: dated snapshots, variants (`:free`, `:batch`), older versions and outdated generations are no longer suggested; a line separates each provider. The list drops from hundreds of identifiers to a few dozen.
- **Plugin description and quick start** rewritten, in six languages.

### Fixes

- **Gemini — 503 error**: with or without streaming, a persistent 429/5xx falls back to the next model (3.8 Flash, then 3.6 Flash) instead of failing; dedicated "model overloaded" message.
- **Gemini — reasoning while streaming**: the reasoning budget was not applied when streaming; it now matches the non-streaming mode, with a safety net if the model rejects that setting.
- **Panel and navbar enabled by default**: at install (the panel stayed hidden and the navbar "Enable" box showed unchecked) and on update as long as the choice was never saved.

### Miscellaneous

- Documentation: the Vigie and "subscription instead of an API key" pages join the published documentation.

## 25/09/2026

### New features

- **Stronger generic MCP client**: the `instructions` field returned by an MCP server at `initialize` was captured by the transport (`McpClient`) but never used — it is now injected into the system prompt and cached alongside `tools/list` (same key/TTL). `resources/list` / `resources/read` (already in `McpClient`) are now wired through a new local tool `read_mcp_resource(uri)`, memoized within the agentic turn. Generic to any MCP server (Jeedom, Home Assistant…), not just mcp_jeedom.

### Fixes

- **Failing tool results cached as successes**: `isError` (MCP spec — a tool that fails server-side without raising a JSON-RPC exception) was never checked; the result was audited `'ok'` and memoized, replaying a transient error for the rest of the agentic turn. It now records `status='tool_error'` and is no longer cached.
- **MCP pagination ignored**: `tools/list` and `resources/list` did not follow `nextCursor` — a paginating MCP server was silently truncated to its first page.
- 19 obsolete images removed from `core/img/` (badges + `_32x32.png` provider icons, long replaced by the `_96x96.png` variants) — no references in the code.

### Miscellaneous

- CI: PHP floor raised to 8.2 (Debian 12, now the version recommended by Jeedom) — the lint matrix no longer includes PHP 7.4.

## 31/08/2026

### New features

- **Vigie — proactive monitoring**: the plugin no longer just waits for a question, it watches the box and alerts you. Six probes, all deterministic with no AI call at all: the message center (where Jeedom already collects every plugin's errors, deduplicated), system health checks (memory, swap, disk, load, disk errors, database), unstable daemons, predictable failures through trend analysis, log files, and the page you are viewing. **Everything is disabled at install**: nothing turns on without your consent, source by source, and the plugin's emergency trigger kill-switch also stops Vigie.
- **A filter before anything else**: normalized signature, occurrence threshold, per-pattern cooldown, per-plugin and global quotas, quiet hours. On a real installation, a day's 1,655 error lines boil down to a handful of readable alerts.
- **Optional AI review**: a model — local or online — can drop an alert, lower its severity or reword it in plain language. It can never add one or raise one. If it is unreachable, alerts go out anyway. Vigie has its own call counter, separate from your conversations, with automatic pause and a single notification when exceeded.
- **Action buttons in alerts** (disabled by default): restart a daemon, mute a pattern. The browser sends only two identifiers; the server re-checks the alert, the whitelist and your Jeedom rights before acting, and sensitive actions ask for confirmation.
- **Scenario review**: in the editor, after a long pause, Vigie flags referenced commands that no longer exist, loops where a scenario acts on its own trigger, variables never defined and scenarios triggered without a trigger. Fully local analysis; code only goes to an AI if you ask.
- **The assistant knows what is wrong**: open alerts and the viewed page enrich the chat context. Asking "why is my box slow?" now goes out with the answer at hand.
- **Dedicated configuration tab** with a simulation button: it really collects and filters, but sends no alert and uses no quota — the way to tune thresholds without triggering anything.

### Security

- Proactive alerts are reserved for administrators by default, with **server-side** filtering of the notification badge: an alert containing a log excerpt can no longer reach a non-administrator.
- Secrets found in logs (API keys, tokens, passwords, e-mail addresses, public IP addresses) are masked **before** being stored, not at display time.
- Running an action re-checks the calling user's Jeedom rights, on top of the plugin whitelist.

## 29/08/2026

### New features

- **PWA push notifications**: the plugin's PWA can now receive push notifications (Web Push / VAPID). New AJAX endpoints (`pwaVapidKey`, `pwaSubscribe`, `pwaDevices`, `pwaRevoke`, `pwaTestPush`, `pwaRegenerateVapid`), subscriptions stored in `data/push_store.json` (gitignored), multi-device management and VAPID key regeneration from the plugin config.
- **Contextual push**: per-trigger *Notify* option; the result of a scheduled action (success or failure) is pushed automatically to the requester.
- **Scheduled actions — `list` / `cancel`**: parity between MCP mode (`mcp_client`) and the native Jeedom assistant. The AI can now list (`list_scheduled_actions`) and cancel (`cancel_scheduled_action`) scheduled actions, not just create them. `read` ACL to list, `execute` to schedule / cancel. FR / EN / ES prompts updated.

### Bug fixes

- **MCP servers modal — stuck buttons**: *Test* / *Save* / *Refresh tools/list* stayed on an infinite spinner when the MCP server did not answer. `domUtils.ajax()` now accepts an `always` callback run on both success **and** failure.
- **MCP error detail** shown directly in the modal console (HTTP code, body excerpt, RPC message) instead of a plain "see notification".
- **MCP token field**: native Jeedom pattern (`input-group` + `bt_showPass` eye). The saved token is returned to the admin and actually revealed by the eye — it no longer "disappears" after saving. Trash button visible only when a token is set.
- **`testMcpServer`**: returns up to 250 tool names (instead of 30); the UI reports "+N others not shown".

---

## 23/08/2026

### New features

- **Reasoning control (`reasoning_effort`)**: new opt-in field (empty by default) sent in the payload for OpenAI, Groq, DeepSeek, xAI, OpenRouter, Mistral and Perplexity. Free-text field because the accepted vocabulary varies by provider / model (`low`/`medium`/`high`, `none`/`default`…). Shown only for the relevant providers.
- **"Check catalog" button** (plugin config, admin): compares the live provider catalogs against `ai_models.json` and shows a report — never modifies the file.

### Bug fixes

- **Ollama — forced reasoning**: switched to the native `/api/chat` API (instead of `/v1/chat/completions`) with `think:false`. The compatibility API ignored `reasoning_effort` / `think`, so hybrid models (Qwen3…) kept reasoning by default — latency cut from 18–28 s to ~1–2 s.
- **Gemini — reasoning budget not applied**: the `thinkingConfig` / `thinkingBudget` meant to cap reasoning on Gemini 2.5 models was commented out and never sent. Fixed and extended to Gemini 3.x models. Also fixed the `generationConfig` merge that overwrote the temperature.
- **Model catalog refreshed** (verified live against real API keys): Groq (4 models were 404 → replaced), Mistral (`open-mistral-nemo` → `ministral-8b-latest`, added `magistral-small-latest`), OpenRouter (`claude-haiku-4.5`, `gemini-3.5-flash`), Gemini (`gemini-2.5-pro` removed, 404).

---

## 19/08/2026

### Bug fixes

- **Ollama — configured model ignored**: `askAi` (and the streaming fallback) sent an empty model to the provider, which fell back to the hardcoded default (`llama3.2`) instead of the model actually configured on the device.
- **Ollama — URL not inherited from the parent Provider**: the Ollama URL was read only on the current device, ignoring the parent Provider for linked Assistant / MCP devices (silent fallback to `localhost:11434`). New `_resolveOllamaUrl()` helper (local → parent → default cascade).

### New features

- **Chat panel — dynamic Ollama model list**: the model selector now queries `/api/tags` live on the configured Ollama server, falling back to the static catalog if the server is unreachable.
- **Model catalog** (`ai_models.json`): added `qwen3`, `llama3.3` and `gpt-oss` for Ollama.

---

## 06/06/2026

### AI models

- **Claude Opus 4.8** added to the Anthropic catalog.
- **OpenRouter**: added `anthropic/claude-opus-4.8` and `anthropic/claude-opus-4.8-fast` variants.
- **Claude Sonnet 4.6**: context adjusted to 1M tokens in the catalog.
- **Anthropic compatibility**: unsupported sampling parameters are automatically omitted for Opus 4.7 / 4.8 models.

### Quality audit

- Added a general plugin **audit report** (`AUDIT_REPORT.md`): security, consistency, caches, logs, dead code, panel JS.
- Defensive casts harmonized on strict `getConfiguration()` comparisons.
- Silent catches replaced with targeted debug logs; several persistent failures now logged as warnings.

---

## 29/05/2026

### Cost optimization (token economy)

- **`tools/list` cache** per MCP server (`mcp_tools_cache_ttl`, default 6 h): the tool list is no longer reloaded on every message. *Refresh tools/list* button in the MCP modal.
- **Relevance-based tool selection + compact catalog** (`mcpMaxTools`, default 28): only tools useful to the question are sent, with truncated descriptions — now on **all** providers (not just Gemini).
- **Tool-less mode** (`mcp_tools_prompt_mode = auto|always|never`): a conversational question sends no tools and no `tools/list` call; a home-automation request keeps the tools.
- **Filtered Jeedom context** in jeeAssist (`jeedom_context_mode = auto|full`): only devices related to the request are injected; global requests get the full context.
- **Prompt cache tracking**: the share of tokens served from the provider cache is tracked (`cached_tokens`) in the `[tokens]` debug logs.

> `always` / `full` / TTL `0` escape hatches restore the original behavior.

### Documentation

- **Enriched presentation**: "At a glance", *When to use it (vs a classic AI client)* table and concrete examples.
- **Detailed MCP security**: tool **ACL** (`read`/`write`/`execute` levels), **destructive guard** (denied by default), sensitive-action **confirmation**, real-time **preview** (SSE) and **audit** (`tool_call_audit.json`).

---

## 19/04/2026

### Chat panel — New features

- **Adaptive display**: the panel automatically adjusts to screen size (mobile, tablet, desktop). No more overflowing bars or cut-off buttons.
- **Voice dictation**: speak instead of typing. A menu lets you choose which microphone to use if you have several.
- **File attachments**: attach an image, PDF, text file, CSV or DOCX to your message for the AI to analyze.
- **Image display**: when the AI sends back an image (camera photo, chart, visual...), it is displayed directly in the conversation.

---

## 18/04/2026

### New features

- **Native tool calling (function calling)** for OpenAI, Mistral, Groq, DeepSeek, xAI, OpenRouter and Claude: the AI directly calls 4 structured tools (`execute_jeedom_command`, `run_jeedom_scenario`, `snapshot_camera`, `schedule_action`). Results are re-injected into the conversation, up to 5 consecutive agentic turns (180 s budget). Automatic fallback to legacy JSON protocol if the provider is not supported.
- **Automatic retry for scheduled actions** on error: backoff 60 s → 120 s → 240 s (3 attempts), then user notification and `abandoned` status in audit. Whitelist `denied` refusals are not replayed.

### Bug fixes

- Model and endpoint inconsistencies fixed across all 9 providers — single source of truth.
- Non-atomic JSON writes fixed (tmp + rename) for scheduled actions, audit, and whitelist files.
- Claude model list now derived from `ai_models.json` — no more stale hardcoded entries.

---

## 17/04/2026

### New features

- **Inter-plugin API**: other Jeedom plugins can now query the configured AI via `ai_assistant::askDefault()` and `askDefaultMcp()`.
- **Default Provider / MCP configuration**: dropdowns in the plugin page to designate default devices for inter-plugin calls.
- **Dedicated info commands per action**: each action type (`askAi`, `askWithContext`, `useTemplate`, `analyzeImage`, `analyzeCamera`) now has its own `question<Xxx>` + `reponse<Xxx>` command pair — avoids mutual overwriting.
- **Token/cost rollup info commands**: `usageTokensToday`, `usageCostToday`, `usageTokensMonth`, `usageCostMonth` — auto-reset at midnight and month start.
- **`apiHealth` info command** (provider only): updated by `cronHourly` which pings the API key once every 23 h.
- **Claude prompt caching**: `cache_control` ephemeral on the system prompt — ~90% savings on repeated system tokens.
- **Home conventions**: *Instructions* field unlocked for MCP client devices. Global conventions defined once in `mcp_jeedom → Configuration → Home conventions` and propagated to the system prompt.

### Bug fixes

- **testConnection**: missing cases for deepseek, xai, openrouter, perplexity added.
- **AI response truncated at 120 chars**: fixed — responses now stored up to 8000 chars.
- **MCP tools cache**: deny-list against false positives (11 mutation markers detected).

---

## 27/03/2026

- Panel and pan_light: added floating "Scroll to bottom" button.
- Panel: restored provider device selection in the main select.
- JSON runtime/config paths refactored: from `data/*.json` to `core/config/*.json`.

---

## 22/03/2026

- Support for the new Jeedom API.

---

## 20/03/2026

- MCP support added.

---

## 31/12/2025

- Beta version released.
