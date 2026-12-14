![Lighthouse Presenter · Live production](assets/header.svg)

# Lighthouse Presenter

On any given Sunday, we might have a PowerPoint presentation, a video, a PDF, and another PowerPoint presentation to get through. If the video needs to play first, I’d like to be able to move it to the top of the list and carry on.

That’s how Lighthouse Presenter started.

## Version 1 / One playlist for the entire service

I built a Windows app that lets me see the playlist and playback controls on my laptop while the projector shows only the current slide or video.

The playlist also accepts still images. To change the order, we drag a file into place and sync the change.

<a href="assets/demo.png"><img src="assets/demo.png" alt="Version 1 operator window with a video between two presentations and playback controls below the playlist" width="960"></a>

*Sample playlist with simulated playback. The video plays between the two presentations without anyone having to open a separate player.*

I gave some thought to what happens when a video ends. The person speaking next may still be making their way to the front of the room, so the projector holds the last frame until we’re ready to move on.

Videos start muted. We can set the playback speed in advance, pause, restart, or skip to a particular point. The app also handles looping announcements, countdowns, and timed breaks. It works offline, and we can rehearse on a single screen without connecting a projector.

## Version 2 / Separate controls for the livestream

If the speaker walks away from the lectern, I may want to switch to a wider camera angle on the livestream. The people in the room still need to see the slide.

I built a second version with an optional control panel for OBS Studio. Once the scenes are set up in OBS, we can switch between the cameras, slides, countdown, and closing screen without changing what’s on the projector.

<a href="assets/production.png"><img src="assets/production.png" alt="Version 2 production panel showing the Wide camera scene, an offline stream, and the current slide number" width="960"></a>

*Simulated OBS connection. The panel shows which scene is selected, whether we’re live, and where we are in the presentation.*

We can start a countdown before we put it on air or add a speaker’s name to the broadcast. Starting or stopping the stream requires confirmation.

<a href="assets/production.png"><img src="assets/broadcast.png" alt="Simulated OBS wide camera selection with slide 4 still active" width="560"></a>

<a href="assets/projector.png"><img src="assets/in-room.png" alt="Room projector showing the demonstration community lunch slide" width="560"></a>

## How it works

![Version 1 sends playlist items to the projector. Version 2 controls the presentation and OBS scenes separately.](assets/workflow.svg)

Both versions use Electron and JavaScript. Electron’s main process handles files and communication between windows. The app converts presentation pages to images and caches them locally. Depending on the file, it uses LibreOffice, Ghostscript, or a PowerPoint converter.

In Version 2, the projector and OBS browser sources read the same slide, timer, and overlay information. A separate WebSocket connection sends commands to OBS, which handles the cameras, audio, video mixing, and streaming.

**Availability** · Both versions run on Windows. Version 1 includes the video controls shown above. Version 2 is a separate build and can run the projector without OBS.

---

[Chad Ruppert](https://www.chadruppert.com) · [More projects](https://github.com/sirchad89)
