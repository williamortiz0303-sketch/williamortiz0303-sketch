[Profile](README.md) / [Windows apps](applications.md)

# Codex Bridge

**Rust · Tauri · React · TypeScript · SQLite · Windows**

I built Codex Bridge so I could leave my desk while a coding task was running and still make decisions about it. The work runs on my Windows PC. A desktop app and a private web interface on my phone let me follow the same Codex conversations, answer questions, review changes and see the apps running on the PC.

[Walkthrough](#one-task-across-two-devices) · [Command Hub](#command-hub) · [Images and video](#images-and-video) · [Remote access](#seeing-the-result-from-another-device) · [Memory](#project-memory) · [How it works](#under-the-hood)

![One hub with a running conversation, one waiting for an answer and one with saved output](bridge.svg)

## One task across two devices

Suppose I’m fixing a window that jumps when a sidebar opens.

1. **At my desk**, I open a terminal in the project folder, attach a short recording and ask Codex to trace the layout change.
2. **On my phone**, I see a question about which panel should keep its width. I answer it in the conversation that asked. A second task can keep running while I do that.
3. **While the fix is in progress**, I add a requirement to preserve keyboard focus. Bridge checks that the same task is still active before delivering the correction.
4. **During review**, I read the changed lines, open the running app in ScreenView and use Remote Desktop to try the sidebar with the mouse and keyboard.
5. **Back at the PC**, I bring the original terminal window back with **Show CLI**. The discussion, files and model settings belong to the same session.

## Command Hub

I can browse sessions on an interactive globe or search a list by name, task or session. Selecting a point on the globe or a row in the list opens that terminal. The hub shows recent activity, waiting questions and saved results, with a separate indicator when status has gone stale.

| Session state | What I can do |
| --- | --- |
| Ready | Start a task or include the session in a group send. |
| Working | Follow the output, send a correction to the current task or request a stop. |
| Waiting | Read the question or approval request and respond where it belongs. |
| Disconnected | Read saved output and check delivery records. Reconnect before sending new work. |

### One message, several terminals

I can select several recipients for the same prompt from the desktop or phone. Through the agent interface I can also give up to 16 sessions separate instructions in one batch. For example, one can review a change, another can look for missing tests and a third can check the documentation.

Each recipient gets a delivery record. I can see when Bridge recorded the request, when Codex accepted it and when a final reply came back. If a connection drops at the wrong moment, I can check that record before deciding whether to retry. This matters when a second copy of a request could change files twice.

## Terminal and conversation controls

- **Start or reconnect.** Browse folders on the PC, choose a workspace, name a terminal and select its settings. I can connect an existing conversation for history only or move it into a session that can receive messages.
- **Pick up older work.** Search history, load earlier turns, reopen a saved chat, fork a conversation to try another approach or archive it. Removing a closed terminal from the list keeps the conversation in history.
- **Read and review.** Follow messages and tool activity, inspect file changes, ask for a code review, copy a response or code block and export a transcript. The phone can jump back to the newest output after I scroll through earlier work.
- **Answer questions.** Pending questions stay with their conversation. Answering in the terminal clears the matching card on the phone. Other unanswered drafts stay in place.
- **Adjust the model.** Choose an available model, reasoning effort and supported service tier. A live effort change can take effect at the next step of a running task. The picker distinguishes that from a setting saved for future turns.
- **Use the command menu.** Slash commands cover planning, reviews, conversation summaries, context management, workspace files, skills and connected tools. Available commands depend on the session and its permissions.

## Images and video

I can paste a screenshot, drop several images into a draft or attach a recording from my phone. Switching conversations keeps each draft and its attachments together.

For a visual bug, a short clip can show what happens between two screenshots. Bridge accepts MP4, MOV and WebM clips up to two minutes each. I can preview the footage and inspect a time range before sending it.

After I send, Bridge samples frames at ten per second, checks coverage and combines timestamped observations into a written report for the selected conversation. I can follow progress or cancel that analysis independently. The analysis is visual only and leaves out the audio track.

## Seeing the result from another device

**ScreenView** lets me choose up to ten windows or displays and watch them in a grid. I can keep a running app beside its output, expand one view to full screen and choose live or buffered playback where supported. The viewer tries to recover my selected sources after a connection interruption.

**Remote Desktop** is for hands-on testing. I can pair a browser, start in view-only mode and enter full-screen control to use the PC’s keyboard and mouse. If the browser loses focus, leaves full screen or loses the live picture, Bridge releases held keys and mouse buttons. A recovery control lets me request input again after an interruption.

## Project memory

History helps me find **what happened**. Memory helps me find **which decisions still apply**.

I can search categories, projects and topics in a list or explore a graph of related records. Opening a record lets me trace a decision back to its source, compare revisions and review proposed corrections. Imported notes with an unclear destination go into an inbox for review.

I can pause an import, refresh a source, inspect what a task looked up and choose material to include or exclude for the next task. For example, I can bring an earlier layout decision into a new conversation without pasting the entire old discussion.

## Usage, appearance and updates

- **Usage and history** breaks activity down by time range, worker and model. I can compare input, cached input and output tokens, inspect individual runs and see which figures are estimates.
- **Appearance** lets me preview themes and adjust the app and terminal separately, including code colors, added and removed lines, status information and editor key bindings.
- **Updates** check for stable Codex releases, prepare a compatible terminal viewer and show progress or compatibility issues. The desktop interface can restart independently of the process managing active work.

## Under the hood

Two terminals can have the same title and work in the same folder. I built Bridge around the identity of the conversation and the task currently running inside it. The Rust host checks both before delivering a follow-up. I built the desktop interface with React and TypeScript inside Tauri. That keeps a late correction from landing in a new task.

I separated the terminal viewer from the process that runs the conversation. Closing a window leaves the session running, and reopening it brings the same conversation back. The desktop and phone interfaces share the host’s session state, and a local SQLite database keeps delivery records available across restarts. A command-line interface and a Model Context Protocol (MCP) integration let authorized tools create or reopen sessions, send work, inspect attachments and read results.

I can inspect activity and pause phone and agent access while continuing to work at the PC. Disconnecting a session revokes that access, and restarting Bridge requires a fresh connection. Saved output stays available for review.

[Explore A50 Control Center](a50-control-center.md) · [Desktop and web apps](applications.md) · [Creator tools](creator-tools.md) · [Back to the profile](README.md)
