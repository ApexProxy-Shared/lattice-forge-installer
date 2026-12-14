# Lattice Forge changelog

One short line per change. Newest first. From 0.9.21, each version lists changes from user feedback, fixes from error reports, and other changes.

## 0.9.22 (2026-12-14)

### From user feedback

- Signing in the old way now moves you to the secure sign-in by itself; you don't sign in again.
- New Projects ▸ Project Manager… opens, renames, moves and archives projects.
- Renaming a project also renames its folder.
- Archive packs a project into one compressed file; Unarchive brings it back.
- Each project can have its own model settings.
- Project Manager ▸ Settings… changes a closed project's session settings.
- New Sessions ▸ Transcripts… lists saved transcripts with a five-word summary.
- A project keeps its own transcripts, and they move with it when a session becomes a project.
- Compress… shortens a project's context to 16K, 32K, 64K or 128K tokens.
- Every Context window has a Compress… button.
- Claude Code and Codex on this computer can be the summarizer.
- The model can suggest a change to the Rehydrate, End session or system prompt document; you review it side by side.
- A suggested change can apply to this project only or everywhere.
- A project can add to those documents with a *.additions.md file.
- The UI menu is now called Settings.
- Log transcripts locally is now in the Sessions menu.
- The Server menu lists your signed-in servers for a quick switch.
- Default settings moved to the Sessions menu.
- Every tab has Session Overrides.
- Mode is now under Send.
- Clear also empties the Reasoning panel.
- The global system prompt is kept next to the program with the other documents.
- Finish Check is now called the Classifier.
- Starter roles are now Code writer, Code editor, Reviewer, Planner, Rewriter, Summarizer and Extractor.
- New Account ▸ Remote control… lets your phone drive this app, with each action approved as you set.
- New look: graphite and indigo.

### Fixes from error reports

- A lost answer to a device certificate request no longer leaves the device without one.
- A build missing its built-in certificate now says so.
- A locked phone start no longer reports a critical error.

### Other changes

- Online Setup and the Lite downloader use the secure sign-in.
- The keep-alive channel runs inside the secure sign-in.
- When the server can check commands, it checks every command that isn't a plain read.
- Warnings before a command read the same whichever check raised them.
- The command check catches more ways of writing commands that change files outside the working folder.
- Shell commands no longer read from the app's input.
- Splitters are easier to grab.

## 0.9.21 (2026-12-07)

### From user feedback

- Roles can work through a queue of tasks while you keep chatting; answers go to the chat model when ready.
- You can add, reorder and cancel tasks in the new Tasks panel.
- Each server has a Tasks at once setting in the Server Manager.
- Tasks at once has no upper limit.
- Up to 50 tasks can wait in a tab.
- A failed task can be retried from the Tasks panel.
- When adding a task, you can keep its answer for yourself instead of giving it to the chat model.
- The chat model can reorder waiting tasks; it asks you before stopping a task you added.
- The Tasks panel shows what each task cost.
- The Tasks panel says why a task is waiting (maintenance or a spending limit).
- The Tasks panel marks a task with no progress for 10 minutes.
- Roles no longer have a time limit; a role is never stopped or hurried by a timer.
- A role with no progress for 10 minutes is marked as stalled until it makes progress again.
- Claude Code and Codex tasks no longer stop after 30 minutes.
- A Claude Code or Codex task from the Agents menu with no progress for 10 minutes is marked in the status bar.
- Roles end their answers with a short summary.
- The chat model gets a long task answer as its summary, and can read the rest.
- Hand-offs show as one line with the role's summary; click to see the answer.
- You can export your settings to a file and import them on another computer (UI menu).
- When a task you added fails, it waits for you instead of going to the chat model.
- The chat model can ask to see more of a task's progress.
- A finish check makes sure the model finished your request before it stops (Project and Code tabs).
- When your server has its own finish check, it is used instead of the check model.
- The terminal chat has the finish check too (/finishcheck).
- In auto mode, the app now asks before a command writes outside the working folder.
- That check now also covers fsutil, dotnet and 7-Zip.
- An interrupted reply shows in an amber box that says why it stopped.
- Stop keeps what the model already wrote and did; before anything arrives, your message goes back into the box.
- A reply cut off at its length limit is marked, with a Continue link.
- Retry after a dropped connection gets the server's finished answer when it has one.
- The terminal's /help shows the bracketed parts of each command again ([dir], [url], [on|off]).
- The status bar says when the server is loading the model, reading your message, or holding it in its queue.
- Picking a model starts loading it on the server right away.
- When an update can't be installed because another program is using the app's folder, a message now says so.
- Shorter tooltips for the status squares, token counts, Help pop-out and Passive.
- Maintenance now shows as a banner, like the update banner.
- The bar above the tabs says plainly where you are in line and who else is online.
- Each tool call in the chat has a short title, such as "Reading notes.md"; chained commands list each step.
- Removed Concede, Ask for priority and Propose this model.
- About no longer shows the line about checking updates.
- Switching away from a busy tab no longer asks to stop it; the tab shows a dot while it works.
- Text size also applies to the reasoning panel and the Queue tab.
- Help opens the way you left it: popped out at the same size and place, or beside the chat.
- New setting UI ▸ Minimize to tray when minimized.
- A × after each attached file removes just that file.
- Closing a tab with an unsaved conversation offers to save it as a project first.
- After you edit the context and click Save, the chat shows the edited conversation.
- New UI ▸ Folders… sets the default project folder and the transcript folder.
- After an update restarts the app, an API Relay that was on comes back on with the same server and port.
- The model must read a file before it can replace it; new files are not affected.
- Changing a procedure document still asks first, but ordinary work that only mentions one no longer does.
- Deny now ends the reply; the model waits for your next message.
- With Internet on, the model can download a file into the working folder; it asks first in default mode.
- A model that can see pictures can look at a picture file without you attaching it.
- When the server asks you to wait, the reply shows its reason and the app tries again once by itself.
- Click the bar at the bottom of the window to see and copy its recent messages.
- Some notices that needed no answer show in the bottom bar instead of a pop-up.
- Click a tool call's title to show or hide its full details; default mode shows them, auto mode shows titles.
- A reply that starts with a line of dashes is shown in full; before, most of it could be hidden.
- A line of dashes under text now shows as a line, not as a big heading.
- Tables right under a line of text now show as tables.
- Sub-items indented by one space now show nested.
- Long choices in a model's Settings are no longer cut off; hover to see the full text.
- Each reply keeps the name of the model that wrote it, even after you switch models.
- New Queue button while a reply is being written replaces Batch; queued messages are sent together, each request marked.
- With Internet off, a command that plainly uses the internet asks first, even in auto mode.
- Send feedback can include the current chat if you tick This chat.
- When the model guesses the wrong path for a large attached file, it is told the right name.
- The online setup can update an installed Lattice Forge, even one too old to update itself.
- The online setup can find old copies of Lattice Forge and move each one you choose to the Recycle Bin.
- Versions 0.9.7 to 0.9.17 can update to this version again.
- When a role fits the work, the chat model now hands it over; a role can write code for the chat model to check and apply.

### Fixes from error reports

- Choosing a summarizer no longer crashes.
- A broken character in a message, file name or tool output no longer stops a reply.
- The Servers dialog says what is missing before you add a server.
- A damaged project list is repaired automatically.
- If the project list cannot be repaired, a banner offers to rebuild it from your project folders.
- A server you cannot reach is logged once per outage, with how long it lasted.
- Normal fallbacks, such as a default model a server does not have, are no longer reported as errors.
- The API Relay waits up to 20 minutes for a slow server.

### Other changes
- Sign-in now uses a secure sign-in that encrypts everything sent to your server.
- Setting up a computer, recovering an account and getting a new recovery code use the secure sign-in too.
- New Secure sign-in settings for each server in the Server Manager.
- When the Administrator stops a reply, the reply says so.
- Error reports say which server the problem was with.
- In auto mode, your server can check commands the app can't judge on its own.
- The changelog shows one release per page.
- A model's tooltip in the Model list shows its model code when the server sends one.
- Roles have a new Task type setting.
- Setting top_k to 0 in a model's settings shows a speed warning.
- All error reports and feedback now go to one main server when you're enrolled with it, including errors about another server.
- The summarizer on this computer can also double-check commands in auto mode (optional, off by default).
- The summarizer on this computer can be removed from the Summarizer model menu; this deletes its files.
- The program that runs the summarizer on this computer is downloaded only when you turn it on.
- The summarizer on this computer needs more than 12 GB of memory; you can choose to use it anyway.
- The API Relay offers only the model list and chat requests.
- The API Relay never lists or uses embedding or rerank models.
- Each tab can use its own summarizer, from the Folder menu.
- Each tab can have its own roles, from the Folder menu: change, add or remove any role, and revert to the defaults.
- New Server Manager in the Server menu: your servers, their status, and defaults for new tabs.
- Most Server and Account menu items moved into Server Manager.
- Each server has its own spending limit, including your own servers.
- A spending limit can be set to Unlimited.
- A spending limit can reset by itself: daily, weekly, every 2 weeks, every few days, monthly, quarterly or yearly.
- Your own servers can have model prices for their spending limit.
- New Claude project mode: the model reads a project's CLAUDE.md and memory files.
- Each server answers one message at a time; tabs on the same server take turns.
- New Queue tab beside Reasoning shows every waiting message.
- A waiting message shows in its tab with its place in line and how long it has waited.
- In a project or saved chat, waiting messages are kept when you close the app and come back paused.
- Closing a tab asks first only if waiting messages would be lost.
- New per-tab setting in the Folder menu: Write outside folder.
- A reply whose connection drops mid-stream reconnects instead of waiting 10 minutes and failing.
- Other programs can no longer control the app. They can still reach your server through the API Relay.

## 0.9.20 (2026-11-20)

- Long lines in code blocks wrap in the chat.
- Add any OpenAI-compatible server with its own API key.
- The Servers list and Connection status show your username.
- Forget also deletes a server's saved API key.

## 0.9.19 (2026-11-15)
- New context mode Private: nothing is kept on the server. New chats start in Private.
- Raw is now kept on the server and can be found later; the model can search past chats in it.
- Summarizer Disabled is now part of Raw.
- Conversations saved on Raw by earlier versions open on Private.
- The API Relay always uses Private.
- The API Relay removes any mode setting a program sends.
- When the server needs a newer version, the app stops its background checks and only looks for the update.
- Background checks pause after 6 hours without use and resume when you click or type.
- A failing background check retries less often (at most every 5 minutes).

## 0.9.18 (2026-11-12)
- The programs are now named LatticeForgeDesktop.exe (the app) and LatticeForgeTerminal.exe (the terminal command).
- Shortcuts to the old program names are updated automatically.
- The update download is about 15% smaller.
- Install from file also accepts an update zip with the version in its name.

## 0.9.17 (2026-11-12)
- New: the Assistant, a chat that remembers you between conversations (Sessions ▸ New assistant chat).
- The Assistant keeps its memories and conversations in its own folder in your user folder.
- The Assistant can only use files in its own folder unless you allow more.
- When a conversation ends, the Assistant saves anything it missed remembering.
- Turning Private off asks whether to purge or keep what you wrote.
- Private mode: nothing from the conversation is saved, here or on the server.
- Choose the Assistant's context mode on its tab.
- The Assistant looks like a chat app.
- Turn the Internet on or off for each conversation.
- Re-roll a reply, or edit a message and send it again; earlier versions are kept.
- Conversations are saved automatically.
- Open an earlier conversation, or delete the ones you no longer need.
- Editing the context of a conversation keeps the earlier version.
- New: Help ▸ What's new.
- Change the text size and the app size (UI menu).
- Save the current session as a project (Projects menu).
- New session lets you pick the server.
- Send becomes Stop while a reply is being written.
- Ctrl+Enter queues a message.
- Big tasks continue in parts automatically.
- Big text attachments are read in parts instead of pasted.
- The model can read a whole file into notes.
- The context meter is more accurate.
- New: API Relay lets programs on this computer use your server (Server ▸ API Relay…).
- New: Minimize to tray.
- Start with --relay and --minimize.
- lattice run is replaced by the API Relay.
- Each computer gets its own security certificate for its server.
- Model settings say what each setting does.
- Model settings show the model's own default values.
- No reasoning setting on models that don't offer one.
- The online setup shows which version it will install.
- Update problems are reported automatically.
- Fixed: line breaks in messages.
- Fixed: reading some text files showed twice as many lines.
- Fixed: Send feedback promised attachments it could not add.
- The online setup identifies itself as an installer, not as the app.
- An out-of-date online setup says so and tells you what to do.

## 0.9.16 (2026-11-01)
- See and remove the accounts saved on this computer (Account ▸ Saved sign-ins…).
- Fixed: Account ▸ Enroll this computer… closed the app.
- Fixed: Account ▸ Devices… wrongly said "ID does not match".

## 0.9.15 (2026-10-21)
- Long replies no longer lose the connection.
- If a reply is lost, the app says so plainly and offers Retry.
- Roles can work in the background while you keep chatting.
- Check on or cancel a role's background work.
- Roles can read files in your project.
- The app stops a model that keeps repeating the same actions.
- Claude Code and Codex can be used as roles.

## 0.9.14 (2026-10-15)
- The terminal chat and lattice run use tools only with models that support them.
- Pause and Resume are more reliable.
- A paused chat resumes only on the server, account and chat it came from.
- Send waits while a chat is being saved.

## 0.9.13 (2026-10-10)
- Use Claude or OpenAI with your own API key (Server ▸ API keys and spending…).
- Set a spending limit for each API key.
- Hand tasks to Claude Code or Codex on this computer (Agents menu).
- Claude Code and Codex only read your files unless you allow changes.
- Pause a long chat and resume it later, on servers that offer it.
- Roles: the chat model can hand work to other models, on any of your servers (Server ▸ Roles…).
- A model on another server can write the summaries of long chats.
- The setup program passes your enrollment straight to the app.
- Feedback the server can't accept now tells you why.
- Clearer Help, including the getting-started guide.

## 0.9.12 (2026-10-08)
- Shorter, plainer text throughout the app.
- Press F1 on any control or menu to open its Help page.
- A one-time tip about F1 for new accounts.

## 0.9.11 (2026-10-07)
- Write your own system prompt for every session.
- Give a project its own system prompt.
- An online installer that sets up the newest version with your enrollment code.
- Show or change the system prompt in the terminal chat with /prompt.

## 0.9.10 (2026-10-06)
- The app can shorten long conversations by itself.
- Choose which model writes conversation summaries (Server ▸ Summarizer model).
- Leaving Raw mode asks whether to keep its messages.
- Updates are more reliable.
- American spelling throughout.
- Choose each session's context mode: Normal, Summarizer Disabled or Raw (Server ▸ Context mode).
- Switching to or from Raw keeps the conversation.
- The Settings menu is now called UI.
- Unlock your saved sign-ins from the Account menu.
- Opening a session no longer asks to stop a busy one.
- A command that runs out of time now stops everything it started.
- Fixed: a batch sent while a reply was being written lost that reply.

## 0.9.9 (2026-10-04)
- A sharper connection indicator on each session's top row.

## 0.9.8 (2026-10-04)
- The app keeps the connection alive during long replies.
- A dropped connection is explained, with Retry.
- A status indicator shows each step of a reply.

## 0.9.7 (2026-10-02)
- Renamed to Lattice Forge, with a new icon.
- A setup program comes with every release.
- Settings moved to their own Lattice Forge folder.

## 0.9.6 (2026-10-01)
- Built-in Help with topics, search and links.
- A Getting started PDF.
- Plainer menu names and wording.
- The app offers setup when it starts with no server.
- Set up a second computer with a code from your first one.
- Fixed: updating from the terminal failed on some Windows computers.

## 0.9.5 (2026-10-01)
- The model can read part of a file, and search files.
- A turn too large for the server is explained instead of retried.
- The app tries the server's other addresses when one fails.
- Settings show one row per setting.
- Reasoning can be turned off on models that allow it.
- The reasoning panel can be set to Auto, Always show or Never show.
- After a dropped connection, the app rejoins a reply still in progress for up to a minute.
- A reply cut off at its length limit no longer runs a tool.
- The window no longer opens wider than the screen.
- Model names in the list no longer carry a tools tag; hover a model for details.

## 0.9.4 (2026-09-24)
- Each computer gets its own sign-in.
- Automatic error reports.
- Send feedback from the app.
- Stop also cancels the work on the server.
- Procedure documents for Rehydrate, End session and standing rules.
- Sign in from the terminal.
- See the computers on your account (Account ▸ Devices…).
- A reply lost to a dropped connection is picked up again instead of starting over.
- A failed reply keeps what already arrived, with Retry.
- The app remembers server addresses and retries a failed connection.
- Each message shows its time beside the name.
- Show model reasoning: a live panel beside the chat.
- Each model's Settings show the options its server offers.
- The model can make up to 40 rounds of tool calls, then asks whether to keep going.
- Queued messages show at the bottom of the chat; click one to edit it.
- The status bar shows live activity, each tab's token count and the reply speed.
- Help ▸ Updates… holds every update action.
- Check for updates and Update now are separate buttons.
- Commands that touch the app's own files always ask first.
- The model can change the procedure documents only with your approval.

## 0.9.3 (2026-09-21)
- Security fixes for updates, saved sign-ins and file tools.
- Setting up a computer is done in the desktop app only.
- Menus regrouped into Server, Account, Settings and Help.
- Approvals given in one tab no longer apply to other tabs.
- Update and maintenance notices follow the server of the active tab.
- The shared-priority bar's buttons show whether they are on.

## 0.9.2 (2026-09-20)
- A banner offers new versions without blocking the app.
- Help ▸ About shows the version, build and server.
- Each tab names its server.
- Install an update from a file, without a network connection.

## 0.9.1 (2026-09-20)
- The app can update itself.
- The app says when the server needs a newer version.
- A banner with a countdown warns of upcoming server maintenance.
- New setting Skip summarizer/recall, for each session (Settings menu).

## 0.9.0 (2026-09-14)
- First release.
- The desktop app and the terminal chat.
- Set up a computer with an enrollment code.
- Raw context mode.
- The shared-priority bar.
- Connect to several servers at once.
- Saved sign-ins are encrypted.
- A recovery code gets you back in after your sign-in is reset.
- Each session has a name.
- A black theme for OLED screens.
- Batch sends several messages at once, each answered from the same conversation.
- Keeping transcripts on this computer is optional.
- When the app can't connect, the chat says why.
- The model can look up earlier parts of a long conversation.

## Before 0.9.0 (2026-07-14 to 2026-09-13)
- A desktop app that shows replies as they are written.
- A terminal chat with the same features.
- Pick a model from a list that shows its size and whether it can see pictures.
- Choose a default model.
- The model can read and write files and run commands in your working folder.
- Default mode asks before each change; auto mode does not.
- Internet: the model can search the web and read pages (off by default).
- Changing the mode or the Internet setting takes effect during a reply.
- Attach files, or drop in pictures for models that can see them.
- Projects, each in its own tab, keep their conversation between runs.
- Pick a working folder for each tab.
- View and edit the conversation the model sees.
- Long conversations are summarized automatically; Summarize does it when you want.
- Rehydrate starts a session from your project notes; End session wraps it up.
- Clear starts a fresh conversation.
- Type while a reply is being written; your message waits its turn.
- Esc stops a reply.
- The app stops a model that repeats the same tool call over and over.
- Messages are colored by who wrote them.
- Copy a reply as plain text.
- Dark mode.
- Connect to a server on another computer.
- Runs as a standalone program.
- Each chat is saved as a transcript.
