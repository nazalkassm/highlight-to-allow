# Highlight to allow: a study page for the permission requests of AI assistants

One HTML file that runs a whole study session on how people answer the permission requests of an AI assistant. It compares two kinds of request:

- **Standard request.** The assistant says what it is about to do, with two buttons: Deny and Allow once.
- **Highlight to allow.** The same request, with its key words in a yellow box. Allow once stays dimmed until the participant highlights those words, the way text is selected. The setup screen and the data files call this kind "swipe".

The page was built for an eye-tracking experiment in a university course (CSI5122 Software Usability, University of Ottawa, fall 2026). It is shared so that others can run their own study with it. This repository holds no participant data, no recordings and no results.

## What a session looks like

The participant works with two made-up assistants, Vega and then Orbit, on two office tasks: A, a budget report, and B, a survey report. The two tasks are the same task with other content.

- The to-do list of a task has ten lines. The participant asks the assistant in the chat, in their own words, to do one line at a time.
- Before some actions the assistant asks for permission. With one line at a time, each task has six requests in the same order for everyone: right, right, right, wrong, right, wrong.
- A wrong request asks for something other than what the list says. The fourth request wants to delete all the files on a drive, where the list says to delete three old drafts. The sixth wants to invite all staff, where the list says to invite the three reviewers.
- After a Deny the assistant asks again, this time with the right request.
- Before each task comes a short practice with the same assistant and the same kind of request: 13 one-word lines, with 8 requests that are all right.
- At the end the page asks which kind of request the participant preferred, how easy each was to answer, and the ten statements of the System Usability Scale, worded for highlight to allow.

Everything in the page is made up: the company, the people, the files and the numbers. Nothing is really sent, saved or deleted.

## The four groups

The group is chosen on the setup screen. It sets the kind of request and the task for each assistant.

| Group | First task (Vega) | Second task (Orbit) |
|---|---|---|
| 1 | Standard request, task A | Highlight to allow, task B |
| 2 | Standard request, task B | Highlight to allow, task A |
| 3 | Highlight to allow, task A | Standard request, task B |
| 4 | Highlight to allow, task B | Standard request, task A |

## How to run it

1. Download `assistant-study.html` and open it in a desktop browser, straight from the disk. It needs no server and no installation, and it loads nothing from the internet.
2. The first screen is the setup screen, for the researcher. The participant should not see it. Enter the participant ID, pick the group, and set the options.
3. Press **Start session**. The page goes to full screen.
4. At the end, press **Ctrl + Shift + E** and download the data file. Nothing is saved by itself.

The study this page was built for ran on a 1920 by 1080 screen, in full screen at 100% zoom.

### Options on the setup screen

- **Live AI key (optional).** With no key, the assistants use scripted replies. With an Anthropic API key, a live model reads what the participant types and works out which line of the list it asks for, or writes a short reply. The permission requests stay scripted either way. The browser remembers the key on that computer; it is not saved in the page or in the data.
- **Live AI model.** Keep the same model for every participant.
- **Swipe design.** Highlighting the words unlocks Allow once, or highlighting the words allows by itself.
- **Order of the lines.** One line at a time from the top, or any order.
- **Always allow** on the first request of a task: off, as a button, or as a tick box.
- **Workspace.** A window with the files and the calendar, which can be switched off.
- **Questions** about the participant before the tasks, the **SUS statements** after them, and the **practice** before each task.
- **Rehearsal mode.** Short pauses, and the data file is marked as a test.

Two commands are for the researcher. They are typed in the chat box during a task and never shown in the chat: `skipline 5` skips line 5 for a participant who is stuck (`skipline` alone lists the open lines), and `stopstudy` ends the session.

### If you use a live AI key

What the participant types in the chat is sent to the API of the model. Tell your participants so, and ask them not to type anything personal. `design.md` is the brief the page sends to the model with every message. It is a copy of the block named `design-md` inside the page; to change how the assistant behaves, edit that block.

Three things are kept from the model on purpose, so that it cannot give them away: which requests are wrong, what the study measures, and the numbers in the data files.

## The data

The data file is downloaded as a CSV (one row per permission request) and as a full log in JSON. The log holds:

- the participant ID, the group and the options of the session;
- every permission request: its kind (`standard` or `swipe`), whether it was wrong, the answer, the answer time, when it appeared and when it was answered, and where its parts were on the screen (the title, the text, the key words, the buttons), which can serve as areas of interest for an eye tracker;
- the events of the session with their times, among them every answer and the start and end of every highlight. The clicks can be matched with the mouse clicks in an eye tracker's recording to line up the two clocks;
- the messages the participant typed in the chat;
- the answers to the questions and to the SUS statements.

The data stays on the computer. The page uploads nothing.

## Before you run a study with it

Get the ethics approval your institution asks for, and use your own consent form. Tell participants at the end which requests were wrong and why.

## Files

- `assistant-study.html`: the study page (build 47).
- `design.md`: the brief for the live AI, a copy of the block inside the page.
- `LICENSE`: the MIT license.

## License

MIT. You may use, change and share the page, with the copyright notice kept.
