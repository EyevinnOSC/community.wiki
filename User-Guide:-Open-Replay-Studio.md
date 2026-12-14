
# Open Replay Studio: User Guide

Instructions on how to run live replays with Open Replay Studio.

Open Replay Studio is the browser-based replay desk for Open Replay. You pick recorded camera streams from a TAMS store, mark moments on a shared timeline, save them as clips, put clips in playlists and play them out frame-accurately, all from one browser tab.

This guide follows the order you will actually work in: first you check your **store and outputs**, then you **create a replay**, and finally you **run the replay** from the replay page.

> Looking for how to *deploy* Open Replay? See the **[Open Replay setup page](https://github.com/EyevinnOSC/community/wiki/Service:-Open-Replay)**. This guide assumes you already have a running instance.

---

## Contents

1. [Prerequisites](#prerequisites)
2. [Opening Open Replay Studio](#opening-open-replay-studio)
3. [Getting around](#getting-around)
4. [Step 1: Check your TAMS store](#step-1-check-your-tams-store)
5. [Step 2: Add outputs (optional)](#step-2-add-outputs-optional)
6. [Step 3: Set your tags and live margin (optional)](#step-3-set-your-tags-and-live-margin-optional)
7. [Step 4: Create a replay](#step-4-create-a-replay)
8. [Step 5: Open the replay](#step-5-open-the-replay)
9. [The replay page](#the-replay-page)
10. [Two ways to work: PGM only, or PRV and PGM](#two-ways-to-work-pgm-only-or-prv-and-pgm)
11. [Cameras](#cameras)
12. [Moving through the recording](#moving-through-the-recording)
13. [Speed](#speed)
14. [Quick replay and quick clip](#quick-replay-and-quick-clip)
15. [Marks](#marks)
16. [Clips](#clips)
17. [Playlists](#playlists)
18. [The Output panel](#the-output-panel)
19. [Sound and level meters](#sound-and-level-meters)
20. [Pop-out panels](#pop-out-panels)
21. [Stopping and restarting a replay](#stopping-and-restarting-a-replay)
22. [What is kept where](#what-is-kept-where)
23. [Keyboard shortcuts](#keyboard-shortcuts)
24. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- A running Open Replay instance, with the services it needs: a CouchDB for the library, a Strom that runs the replays, and a TAMS store with recorded streams. See the [Open Replay setup page](https://github.com/EyevinnOSC/community/wiki/Service:-Open-Replay).
- A desktop or laptop browser with WebRTC support. The pictures reach the page as WebRTC video.
- Recordings in the TAMS store. Open Replay does not record anything itself. It plays back what is already in the store, so something (for example an Open Live production) has to be writing the camera streams there first.
- Popups allowed for the Studio address, if you want to pop panels out into their own windows (see [Pop-out panels](#pop-out-panels)).

> **Early product.** Open Replay is early software. On 2026-12-13 a Liivo Cloud instance read its TAMS store, opened after Liivo Cloud sign-in, and played clips and a playlist on PRV. Sending a replay to an SRT output, and running from a store that is still recording live, have not been tested yet. Check each step on your own instance before a live show.

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

You do **not** need an Output to try the Studio. A replay can run with no output, and then the program is only shown on the replay page.

---

## Opening Open Replay Studio

On Liivo Cloud, open your Open Replay instance from the Liivo console. You must be signed in to Liivo Cloud first: the Studio does not show a sign-in prompt of its own. The Studio is the first page you see. The Studio and its API are served from the same address.

![the Replays page with one replay card, showing the Running marker](images/open-replay-studio/replays-running.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->

---

## Getting around

A narrow rail runs down the left edge of the window. It has four destinations, with the logo at the top (it takes you back to **Replays**):

| Label | What it is for |
| --- | --- |
| **Replays** | The replays you can open. This is the home page |
| **Streams** | See what the TAMS store holds. Information only |
| **Outputs** | The SRT addresses a replay can send its program to |
| **Settings** | TAMS stores, tags, live margin and studio data. It sits at the bottom of the rail |

Four words are used throughout this guide:

- A **replay** is a saved list of cameras plus, optionally, an output. You open a replay to work with it.
- A **camera** is one recorded stream from the store that belongs to a replay. Camera names come from the stream names in the store.
- A **TAMS store** is the media store that holds the recordings. Open Replay reads from it and never changes it.
- The **program** is the picture a replay sends out. It is shown on the replay page and, if you chose an output, sent out over SRT.

The rail stays on every page, including the replay page, until you turn it off with **Hide menu** on the replay page (see [The replay page](#the-replay-page)).

An address that does not exist shows **That page doesn't exist** with a **Back to replays** button.

![the left rail with Replays, Streams, Outputs and Settings](images/open-replay-studio/replays-empty.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->

> **The order matters.** Outputs and stores are set up once and reused by every replay. You create them first, then pick them when you make a replay.

### The Replays page

Each replay is a card with:

- Its name, a **Running** marker with a green lamp while it runs, and **Not saved** for a replay that was started without a name (see [Step 4](#step-4-create-a-replay)).
- One line per camera: a lamp, the camera name, and its frame rate (for example `50 fps`) if it is still recording. A camera that has stopped reads **No signal**, and a camera that is no longer in the store reads **Not found**. If none of the cameras can be found the card reads **No sources found** and **Open replay** is greyed out. While the store is being read the card reads **Reading the store…**.
- **Output:** with the output name, the SRT address if no saved output has that address, or **None**.
- The buttons **Open replay**, **Edit**, and, while it runs, **Stop replay**. A bin icon deletes the replay.

Running replays are listed first. When at least one replay is running, **Stop all running (n)** appears at the top, next to **New replay**.

If you edit a replay while it runs, the card says **Changes apply the next time it starts.**

Deleting asks **Delete <name>? The recordings stay.** with **Delete replay** and **Keep**. Stopping asks **Stop this replay? Its output ends.** with **Stop replay** and **Keep**. Stopping all asks **Stop n running replays? Their outputs end.** with **Stop all** and **Keep**.

With no replays the page reads **No replays yet** and **Make one to start replaying.**

![a replay card with cameras, output and the Open replay, Edit and Stop replay buttons](images/open-replay-studio/replays-card.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->

---

## Step 1: Check your TAMS store

Go to **Settings → TAMS stores**. The store set up when your instance was deployed is listed with a **Default** tag. You can add more stores here.

Each store row shows its name, its gateway address and:

- **Showing · n streams**, on the store the Studio is currently reading.
- **Not reachable**, if the Studio cannot read that store.
- **Test**: checks the store. The result reads **Works (n ms)**, or the reason it failed.

To add a store, fill in **Name** and **Gateway address** and click **Add store**. Only a Liivo Cloud TAMS gateway address is accepted (it must be an https address), because Open Replay reads the store with the instance's own access token. Nothing secret is kept in the Studio. To remove a store, use the bin icon and confirm with **Delete store**. The Default store cannot be deleted, and a store that a replay is made on cannot be deleted until those replays are gone.

With more than one store, a store picker appears at the top of **Streams**. The store you pick is the one the Studio reads and the one new replays are made on. The choice is kept in your browser.

### Streams

Open **Streams** to see what the store holds. Use it to check that your cameras are really being recorded before you build a replay.

The heading shows how many streams are recording and which store you are looking at. Type in **Find a stream, production or flow id** to filter. The table has these columns:

| Column | Meaning |
| --- | --- |
| Lamp | Green for **Recording**, amber for **Falling behind** (the stream is a second or more behind live), grey for **Stopped** |
| **Name** | The stream's name |
| **Production** | The production the stream belongs to. Streams from the same production are grouped |
| **Format** | The stream's format |
| **Behind live** | How far the newest recorded media is behind live |
| **Recording since** | When the recording started (`HH:MM` for today, or day, month and time for an earlier day), or **Stopped** |

Click a row to open its details: **Flow id**, **Format**, **Tags**, **Recorded** (from and to), and **Used by**, which lists the replays that use the stream. The page does not change anything, you cannot create a replay from it.

If the store is empty the page says **The store holds no recordings yet. Streams appear here once something is written to it.** If it cannot be read you see **The store could not be read:** followed by the reason.

![the Streams table with one row opened to show its details](images/open-replay-studio/streams-details.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: adding and deleting a store, Test, and the store picker with more than one store were not exercised -->

---

## Step 2: Add outputs (optional)

Go to **Outputs**. An output is a named SRT address. When a replay starts with an output, its program is sent to that address over SRT, so a receiver, for example a replay input on an Open Live production, can take it as a source. A replay can also run with no output.

Two outputs are there to begin with, **Open Live replay 1** and **Open Live replay 2**. Both point at the same machine (`127.0.0.1`, ports 5030 and 5031), so on a cloud instance you will want to change them to the address your receiver listens on.

Click **Add output** to add one. Each card has a name (click it to edit) and an **SRT address**, for example `srt://receiver.example.net:5031`. If the address does not start with `srt://` the card says **Use an address starting with srt://**. Whatever receives the stream has to be ready at that address before you start the replay.

The bin icon deletes an output after **Delete <name>? Replays that use it keep the address.** (confirm with **Delete output**, or **Keep**). Outputs are kept in this browser, see [What is kept where](#what-is-kept-where).

![the Outputs page with the two default outputs](images/open-replay-studio/outputs.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->

---

## Step 3: Set your tags and live margin (optional)

Go to **Settings**. Besides the store list, it has three more panels.

### Tags for marks and clips

The list of tag buttons you can tap on a clip. A new replay starts with these:

`Trick`, `Grind`, `Air`, `Slam`

Type a name under **New tag** and click **Add tag** (or press Enter), and remove one with the x on its chip. Rename them to what your production needs, for example `Goal`, `Foul`, `Replay`. A replay copies this list when you create it, so changes here do not alter replays that already exist.

### Live margin

**Live margin (ms)** is how far behind the newest recorded media a replay plays, so that the footage is there when it is shown. The field shows the default from your instance as a placeholder (2000 ms unless your administrator changed it). Type a whole number from 0 to 10000 and click **Save**, or click **Use the default**.

The margin is read when a replay starts. A replay that is already running keeps its margin until you start it again. The panel also carries a note: with 0.5 s segments a margin under 800 ms is not recommended, and with 1 s segments not under 1500 ms. A shorter margin means a shorter delay from live, and a higher risk of the picture stalling.

### Studio data

**Clear studio data** (confirm with **Forget them**, or **Keep my data**) puts the outputs, tags and settings in this browser back to their defaults. It does not touch your replays, marks, clips, playlists or the recordings.

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: adding a tag, saving a live margin and Clear studio data were not exercised -->

---

## Step 4: Create a replay

On **Replays**, click **New replay**. A dialog opens with three steps along the top: **1. Name**, **2. Sources** and **3. Output**. You can go back to an earlier step by clicking it. **Esc** closes the dialog.

![the New replay dialog on step 2, Sources, with some cameras ticked](images/open-replay-studio/wizard-sources.png)

**1. Name.** Type a name, for example `Saturday match`. The name is optional. **Without a name, the replay runs once and is not saved.**

**2. Sources.** These are the cameras. Type in **Find a source** to filter, and use the pills (**All**, then one for each production) to narrow the list. Tick a camera to add it. Each production has **Add all** and **Clear**. A production's own program stream (the PGM recorded by Open Live) is not offered, only the camera streams. Each row shows the camera name and its frame rate, or **No signal** if it is no longer recording. The count of **n selected** is at the bottom. **Next** stays greyed out until at least one camera is ticked.

The dialog stops you in two cases:

- **A replay has at most 14 sources.**
- **These were not recorded at the same time.** All the cameras of a replay share one timeline, so they must overlap in time.

**3. Output.** Optional. Type an SRT address in **Output (optional)**, or click one of the pills to use an output from the **Outputs** page. If the address does not start with `srt://` the dialog says **Use an address starting with srt://**.

The last button depends on the name:

- With a name, it reads **Create replay**. The replay is saved and appears on **Replays**. It is not started yet.
- Without a name, it reads **Start replay**. The replay is started at once and you land on the replay page. It is listed as **Not saved** while it runs.

If the start is refused, the reasons appear at the bottom of the dialog, one line per camera that failed (see [Troubleshooting](#troubleshooting)).

### Editing a replay

Click **Edit** on a card. The same dialog opens, on the **Sources** step, and the last button reads **Save**. You can change the name, the cameras and the output. The change applies the next time the replay starts.

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: validated live only for the three steps, their labels and Create replay. Not exercised: the 14-source limit, the overlap error, Start replay for an unnamed replay, Esc and clicking a step, Edit replay -->

---

## Step 5: Open the replay

On **Replays**, click **Open replay** on the replay's card.

- If the replay is already running, the replay page opens at once.
- If it is not running, the button reads **Starting…** while Open Replay finds the cameras in the store, checks them and builds the replay. This takes a few seconds. It starts with the output saved on the replay.

If a camera fails the check, the replay is not started and the card lists the reason for each one, as `<camera>: <reason>`.

### Starting with a different output

A stopped replay's page (for example after you stop it from the replay page) shows a **Replay** panel with a **Stopped** tag. Choose an output under **Send the program to** (the list has **No output**, then your outputs) and click **Start replay**. It reads **Nothing is sent until you start.** If the chosen output has no SRT address yet you are told to set one under **Outputs**. A refused start lists each camera in a table with **OK**, **Stopped?** or **Failed** and the reason.

### The replay's detail page

Each replay also has a detail page, which shows the check of each camera: its key, an editable **Name**, an **Offset (ms)**, its **Size**, and a **Check** column with **OK**, **Stopped?** or **Failed**. **Check again** re-reads the store. You can rename the replay here. The page also carries **Open replay** and, while the replay runs, **Stop replay**.

Two things to know. The page says **The cameras are found in the store each time the replay starts. You cannot change where they come from: make a new replay for that.** It also says **Offsets are kept here but not yet sent to Strom**, so do not rely on the offset field to line cameras up yet. Nothing on the Replays page links to this page. You reach it from the link **the replay's screen** in the notice described under [Troubleshooting](#troubleshooting).

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: the stopped-replay start form, the output choice and the detail page were not exercised -->

---

## The replay page

Once the replay runs, **Open replay** takes you to the replay page. It fills the window and scales to fit it. The header, from left to right, holds:

- The replay's name.
- **PRV** and **PGM** buttons, which show or hide each screen (see [Two ways to work](#two-ways-to-work-pgm-only-or-prv-and-pgm)).
- A **Panels** button that slides out a strip with one button per panel: **Screens**, **Speed**, **Clip**, **Cameras**, **Library** and **Output**, plus **Marks** and **Hide menu**. Click a panel button to hide or show that panel. The small arrow next to each panel name pops it out into its own window. Which panels you show is kept in your browser.
- A status tag: **Connected** or **Offline**.
- **Restart replay** and **Stop replay**.
- A gear that opens **Settings**.

The panels are:

| Button | Panel name | What it holds |
| --- | --- | --- |
| **Screens** | Screens | The PRV and PGM pictures, the timeline and the transport buttons |
| **Speed** | Speed | The speed fader |
| **Clip** | Replay and clip | **Replay** and **Clip** buttons and the **Last clip** card |
| **Cameras** | Cameras | One picture of all cameras with a tile for each |
| **Library** | Clips and playlist | The **Clips**, **Playlist** and, if switched on, **Marks** tabs |
| **Output** | Output | What is cued and playing, and what happens at the end of a clip |

**Marks** adds a **Marks** tab to the Library panel. It is off until you turn it on. **Hide menu** removes the left rail on this page, to give the replay more room. The rail stays on every other page.

![the full replay page with the header, both screens, cameras strip and library panel](images/open-replay-studio/replay-page.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: Hide menu and Restart replay were not exercised -->

---

## Two ways to work: PGM only, or PRV and PGM

The replay page has two screens.

- **PGM** is the program. It is the picture that goes out to the output.
- **PRV** is the preview (the label on the page is PRV). It is a second screen, with its own playhead, speed and clip player, where you find and prepare the next moment without touching what is on air.

The **PRV** and **PGM** buttons in the header, next to the replay's name, choose which screens you see. PRV is green and PGM is red. Click a hidden one to show both. Click one while both show to hide it. The last screen showing cannot be hidden, and its button shakes (**PGM is the only screen showing**). The choice is kept in your browser, and the page opens with both screens showing and **PRV** as the active screen, so the transport and timeline drive PRV first. Click **PGM** to drive the program.

That gives you two ways of working.

### PGM only

Hide PRV. You have one screen, and everything you do happens on air.

- The transport, timeline, speed fader and keys drive PGM.
- **Cue** on a clip parks it on PGM's first frame and says **Cued <clip> on PGM. Space rolls it.** **Space** then plays it.
- **Play** on a clip plays it on air at once, at the clip's saved speed.
- There is no **Take** button, and **T** does nothing.
- A playlist plays on PGM.

Not yet checked on a live system.

Use this when you want the simplest desk and you are happy to work on air, for example for a quick replay of what just happened.

### PRV and PGM

Show both. This is the way to prepare a moment off air and then send it out.

- Click a screen to make it **active**. The timeline, transport, speed fader, shortcuts and sound all follow the active screen. Their tooltips say which, for example **PRV timeline** and **Play / pause (Space) · drives PGM**. The active screen has a frame in its colour.
- With **PRV** active, **Cue** and **Play** on a clip load it on PRV's own player, and leave PGM alone: **Cued <clip> in PRV. Space rolls it.** Double-click a clip in the Clips tab to load it on PRV, paused on its first frame. A playlist also plays on the active screen, so a playlist started with PRV active plays on PRV, off air.
- With **PGM** active, **Cue**, **Play** and playlists work as in PGM only.
- **Take** (the button under the two screens, or **T**) swaps PGM and PRV. What you prepared on PRV goes to air, and what was on air moves to PRV. It is only there while both screens show, in the main window. If someone else takes from another browser you get **PGM and PRV were swapped by a Take from somewhere else.**

Not yet checked on a live system.

A usual flow is: find the moment on PRV with the timeline, clips and cameras, check it there, then press **Take**.

If you load a clip into PRV while PRV is hidden, you see **Loaded in PRV (hidden: pick Both or PRV to see it)**. Show PRV to see it.

### PRV only

You can also hide PGM and show only PRV. Controls still drive PRV, and **Cue** still loads the clip on PRV. But **Play** on a clip plays it on PGM, on air and not shown, with the notice **Playing <clip> on PGM**, and a playlist also runs on PGM, with the notice **Playing the playlist on PGM**. To warn you, the **Play** buttons and the playing clip or playlist row turn red in this mode, PGM's colour. Use it only if you mean it.

Not yet checked on a live system.

### On each picture

- **PGM** or **PRV** in the corner.
- **LIVE**, or how far behind live the picture is, for example `Replay 50% · −00:12`, or `Cued`, `Paused`, or `Clip` followed by the speed.
- The timecode as `HH:MM:SS:FF`, or `--:--:--:--` while unknown.
- The camera and the speed, for example `Angle: Camera 2 – 0.5x`.
- The name of the open clip, with a **×** to close it (**Close the clip**). While you edit a clip it reads `Editing · <name> · <length>`.
- **Full screen** on the PGM picture.

![both screens showing with the Take button under them and PRV active](images/open-replay-studio/replay-page.png)

<!-- VALIDATED: live on extratest 2026-12-13 (both screens showing, PRV and PGM chips, Take button visible) -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: Take, PGM only, PRV only, hiding a screen and the notices above were not exercised. The PGM-only text is from ReplayPage.tsx 212-272 and ViewSwitch.tsx. -->

## Cameras

The **Cameras** panel shows all the cameras of the active screen's group side by side as one picture, with a tile over each one. The camera that is on the screen is outlined.

- Click a tile, or press the key **1** to **9** (in strip order), to cut that camera to the screen. Each tile has the camera's name and, when audio is present, a small level bar.
- The tiles dim for a moment after you change the active screen or press Take, while the strip moves to the right group of cameras.
- If a clip or a playlist entry is loaded, the click does more than switch the picture. On PRV, with a clip loaded, the clip is shown from the camera you click, from the same moment. On PGM, while a clip or a playlist entry is playing on air, the click saves the camera for that clip or entry and does not change the picture. A short notice says so, for example `<clip>: <camera>, from the next cue`.

The keys 1 to 9 cover the first nine cameras. With more than nine, use the tiles.

<!-- screenshot: cameras.png, the Cameras panel with four tiles and one outlined -->

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Moving through the recording

Under the two screens you have the timeline and, below it, the transport buttons. They drive the active screen (see [Two ways to work](#two-ways-to-work-pgm-only-or-prv-and-pgm)).

### The timeline

The bar shows the recording, with the start time at the left and the end time at the right. Click or drag on the bar to jump there. The picture goes to that point and pauses.

The **Timeline window** menu sets how much time the bar shows: **2 min**, **10 min**, **30 min** or **All**. The default is 10 minutes, and your choice is kept in the browser.

Marks and clips are drawn on the bar (see [Marks](#marks) and [Clips](#clips)).

### Jump to a time

The time at the left of the bar shows the playhead as `HH:MM:SS:FF`. Click it and type digits, hours and minutes (`1135` is 11:35) or with seconds, then press Enter. The picture goes to the first frame of that second and pauses. If the time is outside the recording, the field says **Not recorded**. Esc leaves the field without jumping.

### The transport buttons

| Button | Does |
| --- | --- |
| **-10 s**, **-1 s** | Step back 10 or 1 seconds |
| **Play / Pause** | Plays or pauses. Play goes forward at normal speed, unless a clip with a slower saved speed is open, and then it plays at that speed |
| **+1 s**, **+10 s** | Step forward. A step that would reach the live point goes live instead |
| **Back to live** | Returns to the live picture. It is greyed out when you already are live |
| ◀ ◆ ▶ | Previous mark, drop a mark, next mark (see [Marks](#marks)) |
| **Mark In**, **Mark Out** | Mark a clip (see [Clips](#clips)) |

<!-- screenshot: timeline-transport.png, the timeline with a mark and a clip bar, and the transport buttons -->

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Speed

The **Speed** panel is a vertical fader. It clicks into **0**, **25**, **50**, **100** and **200** percent, and lands on the nearest one when you let go. Hold **Shift** while dragging to set any speed in between.

The big number shows the real speed, and it follows the change smoothly when you move the fader, instead of jumping. A left arrow in front of the number means the picture plays backward.

Live cannot go faster than real time. If you try 200% while live, the fader goes back to 100% and tells you **Live can't go faster. 200% works when you play back from the recording.**

**Audio plays only at normal speed forward.** At any other speed the program is silent by design, and the level meter reads **muted**.

<!-- screenshot: speed-fader.png, the Speed panel with the fader at 50% -->

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Quick replay and quick clip

The **Replay and clip** panel is for the fast case: something just happened.

- **Replay 10 s** goes back that far from the live point and plays it. If the fader is at 100% the replay plays at 50%, otherwise at the fader's speed.
- **Clip 10 s** saves the last 10 seconds as a clip, from the camera that is on the screen. A notice reads **Saved Clip n**.
- The **Length** menu changes both buttons to **5 s**, **10 s**, **15 s** or **30 s**. It is kept in the browser.

Under the buttons the **Last clip** card shows the clip you just made. It carries the clip's name (double-click to rename it), its camera, its length, a **Saved ✓** confirmation, and a **Cue** button. **Cue** parks the program on the clip's first frame, ready to roll, and the button changes to **Cued**. Then **Space** plays it. Where it is parked depends on the active screen: PGM, or PRV when both screens show (see [Two ways to work](#two-ways-to-work-pgm-only-or-prv-and-pgm)). Under the name are two rows of buttons:

- **Tags**: the tag buttons from your settings. Click one to put the tag on the clip, and click it again to take it off. **+ Tag** adds a new tag.
- **Playlist**: one button per playlist, with a tick on those that hold the clip. Click to put the clip in or take it out. **+ Playlist** makes a new playlist and puts the clip in it.

Right-click a tag or playlist button to rename or delete it. When you click a clip in the Clips tab, the card changes its label from **Last clip** to **Selected**. Before there is a clip, the card says **Press Clip or Mark Out. The clip shows up here to tag and put in a playlist.**

![the Replay and clip panel with the Last clip card showing tags and playlists](images/open-replay-studio/last-clip.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: Replay 10 s and the length menu were not exercised; Clip 10 s was -->

---

## Marks

A **mark** is a numbered bookmark on the recording's timeline. Use it to flag a moment now and come back to it later. Marks belong to the replay, not to one camera.

- Press **M**, or click **◆** (**Drop a mark**), to drop a mark at the playhead. A notice reads **Mark n**, or **There is already a mark here** if one is close by.
- Marks show on the timeline as numbered flags. Click a flag to go there. Right-click it to delete it.
- **[** and **]**, or the ◀ and ▶ buttons, jump to the previous and next mark. The notices **No marks yet (M)** and **No more marks** tell you when there is none.

To see all marks as a list, turn on **Marks** in the panel strip. A **Marks** tab then appears next to **Clips** and **Playlist**. It lists marks with the newest first, with a number, a name, and the time (UTC, `HH:MM:SS`). Click a row to go to the mark, double-click the name to rename it and use the bin to delete it. With no marks the tab says **No marks yet. Press M or ◆ to drop one at the playhead.**

<!-- screenshot: marks-tab.png, the Marks tab with three marks -->

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Clips

A **clip** is a saved range of the recording, from an In point to an Out point, on one camera. Clips are named **Clip 1**, **Clip 2** and so on. Rename one by double-clicking its name.

### Making a clip

1. Move the playhead to where the clip should start and click **Mark In** (**I**). The button lights up and the timeline shows the **IN** flag.
2. Move to where it should end and click **Mark Out** (**O**). The clip is saved and the notice reads **Saved Clip n**.

If you press **Mark Out** before **Mark In**, you get **Set Mark In first**. The clip takes the camera that is on the screen. **Clip 10 s** in the quick panel does the same in one press.

### The Clips tab

The **Library** panel opens on the **Clips** tab. At the top is a row of tag filters: **All** and one button per tag, each with a count. Click a tag to show only those clips. The **+** makes a new tag, and a right-click on a tag offers **Rename tag** and **Delete tag**. The chevron button, **Open all**, opens the tag and playlist options of every clip at once.

Each clip is a row with its name, saved speed, camera, tags, the playlists it is in and its length. Click a row to select it. Double-click it to load it on PRV, paused on its first frame, in edit mode. The row's buttons are:

| Button | Does |
| --- | --- |
| **Audio** | Turns the clip's sound on or off when it is played on its own |
| **Play** / **Stop** | Plays the clip on the active screen, at the clip's saved speed. On PGM it goes to air at once, so use PRV to try it first. **Stop** holds the frame |
| **+** | Opens or closes a panel under the row with the playlist and tag buttons (**Add to a playlist, set tags**). Click a playlist button to put the clip in it, or a tag button to tag it |
| **Delete** | Asks **Delete "<name>"?** and **It also leaves every playlist.** |

Two menus sit in the row. The speed (`100%`, `50%` or `25%`) is the speed the clip plays at. The camera menu lets you pick another camera for the clip, and **+ Add another angle** makes a new clip of the same moment from the next camera.

Under the list, **Total**, **Played** and **Left** show the time of the clip that plays or is selected. With none, the tab says **No clips yet.**, or **No clips match.** for an empty filter.

### Editing a clip

When a clip is open (after a double-click, **Cue**, or a click on its bar on the timeline), **Mark In** and **Mark Out** move its In and Out, and a notice reads `<name>: In moved` or `<name>: Out moved`. You can also drag the **IN** and **OUT** flags on the timeline. A clip is shared by everything that uses it, so a change shows in every playlist that holds it.

Close the clip with **×** or **Esc**. Press Esc and you see **Left the clip**.

![the Clips tab with a tag filter row and one clip, no row opened](images/open-replay-studio/clips-tab.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: Mark In/Out by hand, editing and deleting a clip, and the Play button were not exercised; the + panel on a clip row was not checked again after one live attempt that did not add the clip -->

---

## Playlists

A **playlist** is an ordered list of clips that plays out one after another. Every replay starts with one playlist (called **Best tricks** or **New playlist**). Playlists belong to the replay they were made in.

Click the **Playlist** tab in the Library panel.

- At the top are the replay's playlists as buttons, each with its clip count. Click one to open it. The **+** creates a new playlist. **More** lists all of them. Double-click a name or right-click to rename or delete it.
- **Auto-play** (**Play the next clip automatically**) is a switch on the open playlist. New playlists start with it on, and this guide describes that case.
- Each row is one entry: its number, a tick box (clear it to skip the entry, with **Skip this clip** and **Play this clip again** as the tooltips), its name, a speed menu (`100%`, `50%`, `25%`), its camera, its length and an **Audio** switch. The ⋯ menu has **Remove from playlist**. A removed entry can be brought back with **Undo** for five seconds.
- Drag a row by its grip to change the order. The entry that is playing cannot be dragged or removed.
- **Total**, **Played** and **Left** show the time of the playlist. **Next:** shows which entry comes next with its length, and the two arrows make the previous or the following entry the next one.
- **Clear** empties the playlist (the clips stay under Clips). **Save as…** saves a copy under a new name and opens it.
- **Cue** parks the program on the first frame of the Next clip. **Play playlist** starts it, from the selected row if you selected one, otherwise from the first. While it plays the button reads **Stop**.

Add a clip to a playlist with the playlist buttons on the **Last clip** card (click the playlist's name, it gets a tick). The Playlist tab says **The playlist is empty. Add clips from Clips.** when there is nothing in it.

A playlist runs on the selected screen while both screens show: select **PRV** to try it, **PGM** to put it on air. With only one screen showing it runs on the screen that shows, except with PRV alone, where it runs on PGM with the notice **Playing the playlist on PGM** (see [Two ways to work](#two-ways-to-work-pgm-only-or-prv-and-pgm)). In a test with both screens showing, a playlist started with PRV selected played on PRV while PGM stayed on the live camera. The playing row is marked **PLAYING** and fills as it plays. Double-click a row to load that clip on PRV; the tab then warns **Editing <name>. Changes it everywhere it is used.**

If a run fails, the reason shows in a red note under the list, for example that a clip's stream no longer has footage.

![the Playlist tab with one entry, playing, and the Stop button](images/open-replay-studio/playlist-playing.png)

<!-- UNVALIDATED: code-read only, open-replay 550b9e1. Auto-play switched off is not described: the Studio has no control for stepping on to the next entry, see the notes file. -->

---

## The Output panel

The **Output** panel says what the program is doing and how a clip ends.

- **Cued**: the clip that is parked and ready.
- **Playing clip**: the clip or playlist entry that is on air.
- **At clip end**: what happens when a clip reaches its Out point. **Hold last frame**, **Back to live** or **Loop**. With the Playlist tab open, or a playlist running, this is the open playlist's own setting. Otherwise it is the setting for single clips, kept in your browser.
- **Seconds after**: how long a clip runs past its Out point, from 0 to 10 seconds. The default is about one second.

![the replay page, with the Output panel at the bottom right, empty because nothing is cued](images/open-replay-studio/replay-page.png)

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: changing At clip end or Seconds after was not exercised -->

---

## Sound and level meters

Under the screens are a **Sound** switch (on by default) and a **Headphone volume** slider (from -40 dB to 0 dB, default -6 dB). Both are kept in your browser. You hear only the active screen.

Each screen has a level meter beside it, PRV on the left and PGM on the right. Each camera tile in the **Cameras** panel has its own small level bar. Remember that audio plays only at normal speed forward, so the meters read **muted** at other speeds.

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Pop-out panels

Click the small arrow next to a panel name in the strip to open that panel in a window of its own, for example the **Library** on a second monitor. The panel leaves the main page and has no menu rail. The window is titled `<panel name> · <replay name>`.

A popped-out window has a small **PRV** and **PGM** switch for the screen its controls drive. It does not follow the main window's choice. If the browser blocks the window, you see **The browser blocked the new window. Allow popups for this page.**

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Stopping and restarting a replay

In the replay page header:

- **Stop replay** asks **Stop the replay?** and **The program output to <output> stops.** Confirm with **Stop replay**. The page then shows the start form for the stopped replay.
- **Restart replay** asks **Restart the replay?** and **The program output stops for about 10 seconds.** Use it after you changed the replay or its Settings, or when the page tells you the replay needs a restart.

Both calls go to Open Replay itself, so they work even while the page says **Offline**. If someone else stops or restarts the replay, the page tells you: **This replay was stopped: by someone else, or because it was restarted.** or **The replay was restarted. The page is now on the new one.**

<!-- VALIDATED: live on extratest 2026-12-13 -->
<!-- UNVALIDATED: code-read only, open-replay 550b9e1: Restart replay was not exercised; Stop replay from the card was; the Stop replay confirmation in the replay page header was not -->

---

## What is kept where

| What | Kept | So |
| --- | --- | --- |
| Replays (name, cameras, output) | Open Replay | Shared with everyone using the instance |
| Marks, clips, playlists | Open Replay | Shared with everyone on the same replay |
| Outputs | Your browser | Not shared. Each operator adds them |
| Tag buttons, live margin, end-of-clip settings | Your browser | Not shared |
| Panel layout, view mode, sound, timeline window, quick length | Your browser | Not shared |

If you move to another browser or computer, add your outputs and settings again there.

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Keyboard shortcuts

Shortcuts work on the replay page while no text field has focus and no dialog is open. They are off while **Ctrl**, **Cmd** or **Alt** is held. They drive the active screen.

| Key | Action |
| --- | --- |
| `Space` | Play or pause |
| `Shift` + `Space`, or `N` | Back to live |
| `L` | Play forward. Each press steps up from 1x to 2x to 4x |
| `J` | Play backward. Each press steps up from 1x to 2x to 4x |
| `K` | Pause |
| `K` held + `J` or `L` | Step one frame back or forward. Keep both held for 0.3 s to play at 25% in that direction. Letting go pauses |
| `←` / `→` | Step one frame |
| `Shift` + `←` / `→` | Step 10 seconds |
| `M` | Drop a mark |
| `[` / `]` | Previous and next mark (the keys to the right of `P`, on any layout) |
| `I` / `O` | Mark In, Mark Out |
| `1` to `9` | Cut to that camera |
| `T` | Take, swap PGM and PRV (both screens must show) |
| `Esc` | Leave the open clip on the active screen. Also closes the open panels in the Clips tab and any dialog |

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->

---

## Troubleshooting

### The page is blank and white

You are not signed in to Liivo Cloud. The instance answers the page and then refuses its scripts and API calls, so the browser shows nothing and no sign-in prompt. Sign in to Liivo Cloud, open the instance from the Liivo console, and the Studio loads.

### The Replays page says "The replays could not be read:"

The Studio cannot reach the Open Replay API or its database. Check that the instance and its CouchDB are running, then reload the page.

### Streams says "The store could not be read:"

Go to **Settings → TAMS stores** and click **Test** on the store. If it says **Not reachable**, check the gateway address and that the Liivo Cloud access token on the instance is valid.

### The card says "No sources found", or a camera says "Not found" or "No signal"

- **Not found**: the stream is no longer in the store. **Edit** the replay and pick the cameras again.
- **No signal**: the stream was recorded, and is not being written now. You can still replay what it holds.
- **No sources found**: none of the streams can be found. Check that you are looking at the right store (Streams, store picker).

### "The replay was not started: a camera failed the check."

Under it each failed camera is listed with its reason. **Stopped?** next to **OK** means the check passed but the stream may have stopped recording. Open the replay's detail page and click **Check again** once the problem is fixed.

### "These were not recorded at the same time."

The cameras you ticked do not overlap in time. All cameras of a replay share one timeline, so pick streams that were recorded together.

### Starting says the Strom is too old, or the replay routes answer 503

The start is refused with a message that names what the Strom lacks, and nothing is created. Ask your administrator to update Strom. If the Strom address is not set on the instance, the replay routes answer 503 until it is (see the [setup page](https://github.com/EyevinnOSC/community/wiki/Service:-Open-Replay)).

### The page says "Offline", or a picture shows "Connecting…", "Retrying…" or "Signal lost"

The page cannot talk to the running replay. A picture goes through **Connecting…**, then **Retrying in n s (try n of 5)**, and then **Signal lost: <reason>. Trying again every 30 s.** **Stop replay** and **Restart replay** still work. Restart the replay if it does not come back.

### "This replay was started with an older version of the desk" or "This replay runs on a Strom that has only the first replay API"

The replay page cannot drive this replay. The first message has a **Restart replay** link. For the second, update Strom, or stop the replay from the link **the replay's screen** (the detail page) and start it again.

### A clip will not play: "Clip … cannot play"

Playing or cueing checks the recording first. You see **Clip "<name>" cannot play: its stream … no longer exists or has no footage**, or **its range is outside what stream … holds**. Its footage is no longer in the store (for example it was deleted). Nothing is sent to the program.

### A clip cannot be deleted, or a playlist cannot be opened

While a playlist plays, its clips and entries are locked: **The clip is playing in a playlist. Stop the playlist or wait until the clip has played.** Another playlist is locked from opening with `"<name>" is playing. Stop the playlist first.`

### The program has no sound

Audio plays only at normal speed forward. At any other speed the meter reads **muted** and nothing is heard. Also check the **Sound** switch and the **Headphone volume**.

### "Taken, but could not read the new state."

The Take went through, but the page could not read the new state. Reload the page if the screens look wrong. Do not press Take again, as it would swap them back.

<!-- UNVALIDATED: code-read only, open-replay 550b9e1 -->
