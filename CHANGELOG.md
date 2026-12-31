# Changelog

## 27.7

- Screenshots and recordings: turn snapping to windows and the taskbar on or off with the magnet in the bar, or with S. Hold Alt to switch it for a moment
- The highlighted area is no longer covered by a pale colour, and its outline is lighter, so you see everything behind it
- The area has the same bar handles as the crop tool, instead of circles
- The corners of the crop tool no longer show a seam

## 27.6.1

- Saving a long GIF recording of your screen needs much less memory

## 27.6

- Save in the editor replaces the file you are working on. The original goes to the Recycle Bin on your PC's own drives. Ctrl+Shift+S saves a copy instead
- Set In, Set Out, splitting and cutting out a part follow exactly the frame you see. Before, a few extra frames could stay in
- GIF editor: delete all frames before (I) or after (O) the one you see, or keep only the selected ones (K)
- GIF editor: crop, turn and mirror, write text on the frames, set the length of the whole animation, join repeated frames, and choose the largest file size
- GIF editor: save as MP4, save single frames as pictures, and right-click a frame for more
- Video editor: new looks, hold \ to compare with the original colours, and any speed from 0.25× to 4×
- Photo editor: copy a look and paste it on another photo
- Raising the contrast no longer turns bright areas grey in the saved video, and very strong colours can be saved
- Flipping and the crop's shape stay right after you turn a video or photo
- Saving the frame you see in the viewer no longer saves the next one
- Photos keep their details, such as the date and camera, when you save them
- Transparent parts of a picture become white instead of black in a JPEG

## 27.5.1

- Videos in File Explorer have their border again. After updating to 27.5, those outside Desktop, Downloads, Videos, Music and Pictures could have none at all
- Previews that Windows already made now get the new look on all your drives, starting with the folders you have open. This happens once, in the background, and can take a few minutes

## 27.5

- File Explorer shows your videos inside a shiny piece of film, like the icon for videos without a preview. It takes the place of Windows' black film strip, and upright videos get upright film
- Songs with a cover show it as a sleeve, with the CD sliding out from behind it
- The small icons in lists and details have the same look
- This goes for file types that open with Slicer. Previews that Windows already made are refreshed once after the update, and videos again when you switch between light and dark mode

## 27.4.2

- The preview in the video editor no longer turns black while you drag through a video, and shows more pictures on the way
- It no longer blinks black when you cut something out, or when playback goes from one piece to the next
- Large pictures on the timeline appear once they're loaded, instead of leaving the preview empty until then
- The viewer keeps showing the video while it saves its details or turns on picture subtitles

## 27.4.1

- Files are free again as soon as you close them. FFmpeg could keep running after you closed a window or left the editor, and Windows then wouldn't let you move or delete the file
- Moving a file to the Recycle Bin in Slicer waits until the file is free, instead of sometimes failing
- Quick Look lets go of videos and music when you close it
- Closing a window while it's saving a file asks you first
- Scrolling to zoom works next to the controls at the bottom too, and so do dragging and double-clicking

## 27.4

- The drawing tools for screenshots and photos are new, and work the same in both
- The pen, highlighter, lines and arrows show a circle under the mouse, in the size and colour they will draw with
- Blur and pixelate show their box and the effect while you drag
- Drag a box for text, and it wraps inside. Or just click and type, as before
- The highlighter goes straight and level when your line is nearly straight, and you can see it on dark pictures too
- Shapes, lines, text and blurred areas stay selected after you draw them: move them, resize them, change their colour or press Delete. The Select tool picks up anything you drew earlier
- Screenshots have the Select, Line and Eraser tools too
- Each tool remembers its own colour and size. Press [ or ] to change the size, and hold Shift for straight lines
- Pixelate covers the whole area evenly. It used to leave only a few blocks
- Pressing Esc while you draw on a screenshot, or drawing next to the area, no longer throws away everything you drew
- The highlighter looks the same in the photo editor as in the saved photo

## 27.3.6

- Recording starts right after you click Record. The countdown is now off unless you choose one with the clock button, and Slicer no longer waits for slow sound devices, like some wireless headsets
- Screens that are turned upright can be recorded again
- When the mouse pointer is left out of a recording or screenshot, its button shows a crossed-out arrow
- The glow around the Record button and other lit buttons stays inside the bar they're on
- The light that follows the mouse over the glass is dimmer

## 27.3.5

- If you chose Slicer with "Open with" and "Always", File Explorer now shows the same as when you choose it in Windows' Default apps: small previews in the list, details and small icons layouts, and the CD for music without a cover
- The Slicer icon in the corner of video previews is gone for those files too, unless you turn it on in Settings

## 27.3.4

- Photos, videos and music open again. On PCs with a recent version of Microsoft's WebView2, Slicer said "This file can't be shown"
- Files on network folders, and on drives you plug in while Slicer is open, open too
- Throwing a recording away with the trash button is instant. It used to say "Saving…" for a few seconds first
- When FFmpeg was installed with Chocolatey or Scoop, a recording you threw away could go on in the background, and so could an export you cancelled. Both now really stop
- Recordings with the PC's sound, the microphone and a pause could fail to save with FFmpeg 9
- If a recording ends by itself, or can't go on after a pause, what was recorded until then is saved, and the card tells you
- Pressing Stop while a recording is still starting cancels it right away
- A screenshot or recording started a few seconds after the last one no longer closes by itself
- Updating while you record saves the recording first, and Slicer warns you when other windows with files in them would close
- Edits you make while a file is being exported no longer count as saved
- Saving a copy of a file from a network folder puts it next to the original. It ended up in a wrong place
- The open file is no longer listed twice when it's at the top of a drive, like a USB stick
- If saving over a GIF, AVIF or TIFF fails, the old file stays as it was
- Removing the location from a photo also removes the copy that Lightroom and other programs store

## 27.3.3

- Quick Look and the recording bar and card are now made of the same liquid glass as the rest of Slicer: you see the windows behind them, blurred and bent at the rim, and the glass follows along smoothly when something moves there. Quick Look also follows your light or dark theme now
- The bars for choosing what to capture are liquid glass too, and follow your theme
- Rename tracks in the video and audio editor: click a track's name. The names are for you while you edit, and aren't written into the exported file
- Videos and music in the viewer now play straight to the speakers, like in other players. Before, everything went through a mixer, which could leave a video silent if it didn't start. If you turned the sound off earlier, Slicer says so when a file opens
- The recording bar and card now show up in Parsec and other programs that share your screen. Only while the bar lies over the area being recorded, or while you record a whole screen, it stays hidden from them, because it would end up in the recording too
- Cropping a photo no longer darkens the part you keep
- Photos are centred in Markup, and the tools and colours no longer cover them
- The file name in the viewer is readable over any picture, and is no longer cut short in the editors when the window is small
- Small grey text is easier to read in both themes, and Settings is tidier

## 27.3.2

- The recording bar and the card with the finished recording or screenshot now look like the rest of Slicer: the same glass, buttons, icons and font. They follow your light or dark theme, and fade in and out

## 27.3.1

- The bar that pauses and stops a recording, and the card with the finished recording or screenshot, didn't appear on some PCs. They are now drawn by Slicer itself instead of a web page
- While you record a part of the screen, everything around it is darker, instead of a red frame around it
- Choosing an area no longer shows colour codes. The magnifier only comes up while you draw or resize an area, and picking a colour is a tool of its own: press C, or use its button at the top, then click
- When another program already uses the screenshot or recording keys, Settings says which one it probably is, and suggests keys that are free
- Updating from a version that came with FFmpeg removes that copy when your PC has its own FFmpeg on PATH that can do everything Slicer needs. Otherwise Slicer keeps using it
- Settings no longer scrolls sideways

## 27.3

Slicer is rewritten from the ground up in Rust, with a real multi-track editor and a screenshot and recording tool.

**Screenshots and recording**
- Take a screenshot or record the screen from the start page, the tray menu, or with keys from anywhere (Alt+Shift+S and Alt+Shift+R, off until you turn them on in Settings, and you can choose your own)
- Point at a window, or a part of one, and click. Or drag any area, or press F for the full screen. Scroll to pick a smaller or larger part
- Exact areas: a magnifier with the colour under the mouse, handles, arrow keys, fixed shapes, snapping to windows, and the same area as last time
- Draw arrows, boxes, text and highlights, or hide things with blur and pixelate, before you copy, save, edit or pin it on the screen. Copy the text in a picture too
- Record as MP4 or GIF, with the PC's sound and your microphone, pause and go on, and a countdown. The controls aren't in the recording
- Wait 3, 5 or 10 seconds first, to capture an open menu

**Video and audio editor**
- The sound of a video is its own track: cut parts out of it, move it, or take it apart from the picture
- Put other videos and pictures between parts of your video, or on layers on top of it, and move, resize and turn them in the preview
- As many layers and sound tracks as you like, and drag pieces between them

**File Explorer**
- Even the smallest icons show a preview of your photos and videos instead of the Slicer icon
- The Slicer icon in the corner of bigger previews is gone. Turn it back on in Settings
- Audio without a cover shows a shining CD, and videos and photos without a preview get an icon in the same style
- Files without an extension are recognised by what is in them, in Slicer and in Quick Look

**Quick Look**
- Nothing is cut off any more when the window is small, and the title bar no longer covers the top of pictures

**Everything else**
- Slicer no longer needs .NET, and no longer comes with FFmpeg: it uses the one on your PC, or sets it up the first time it starts
- Opening pages and panels no longer makes the whole window lay itself out again, so animations run smoothly

**Fixes**
- Removing the location from a photo could damage data next to it
- Exporting could stop with an error when a piece was shorter than a thousandth of a second
- Undo and redo lost added audio
- The photo editor could think unsaved changes were saved
- Drawings on photos had a different shadow in the exported file than in the preview
- The preview of a fade was wrong at other speeds
- Videos with non-square pixels were shown stretched in the editor
- Cropping a video darkened the whole window
- Opening a file while another one was still opening did nothing
- A video that couldn't be converted while playing was tried again without end
- TypeScript files (.ts) were taken for videos in Quick Look

## 27.2.1

You can now view different photos, videos and audio in separate Slicer windows.

- Files opened from File Explorer open in their own window. An empty Slicer window is used first
- Ctrl+N opens a new window, and Ctrl+Shift+O opens a file in a new window
- Ctrl+click or middle-click a file in Recent to open it in a new window
- Choose whether files from File Explorer open in a new window or the same window in Settings
- New window in the tray menu when Quick Look is on

## 27.2

Videos and audio in any format now play within about a second, HDR is handled properly everywhere, and subtitles are here.

**Playback**
- HDR videos, HEVC videos on PCs without the HEVC extension, AVI, WMV, MPEG and other formats start playing almost straight away instead of after the whole file is converted, and you can seek anywhere
- HDR videos play in real HDR at full resolution when Windows HDR is on, and switch over on their own if you turn HDR on or off while one is playing
- With HDR off, HDR videos show natural colours that closely match the SDR version instead of looking grey and washed out
- Subtitles: pick any subtitle track in the file, or an .srt, .vtt or .ass file next to it, with the new CC button (or press C). Forced subtitles come on by themselves, and DVD and Blu-ray picture subtitles are drawn into the video
- Old interlaced video (DVDs, TV recordings) plays smoothly instead of with comb lines
- Dolby Vision videos without an HDR fallback play with the right colours instead of green and purple
- Long WMA, ALAC, APE and other audio files start playing straight away instead of after a wait
- Extra audio tracks start in a moment, and actually play: they were silent before, as was the sound of videos with AC-3 or DTS audio
- When a video or recording is converted as it plays, the seek bar and the editor timeline show which parts are ready, so you can see where seeking is instant. More of what you have watched stays ready
- Long videos and recordings pick up where you left off, with a Start over button
- Quick Look plays every format Slicer does, instead of showing a still frame or staying silent
- Opens more formats: MXF, RealMedia, DV, DivX, Monkey's Audio, WavPack, DTS, M4B audiobooks, PSD, JPEG 2000, QOI and more

**HDR photos**
- HDR photos (AVIF, JPEG XL, HEIC, PNG) show in real HDR when Windows HDR is on, and with natural colours otherwise

**Editing and export**
- Exporting an HDR video no longer gives a washed-out file: it is converted to normal colours that look right everywhere, or kept as real HDR with the new Keep HDR option (HEVC, AV1, VP9 or ProRes). Keep HDR is on by default when you're using an HDR screen
- Subtitles are kept when you export, moved to match your cuts and speed changes (text subtitles, in MP4, MOV, MKV and WebM)
- Keep HDR exports carry the video's brightness information, so HDR screens show them as intended, and normal exports no longer carry it by mistake
- Interlaced videos are deinterlaced when exported
- Long videos and audio in formats like WMV, AVI, WMA or ALAC open in the editors straight away instead of after converting the whole file, and every audio track is ready in about a second
- Saving without re-encoding into another file type no longer fails when the video has subtitles
- Saved frames, thumbnails and seek-bar previews of HDR videos have the right colours

**Speed and reliability**
- The first file opened after Windows starts opens faster
- Photos and videos start loading while Slicer reads the file's details
- TIFF, HEIC and other converted photos open about twice as fast
- If Slicer crashes or is ended from Task Manager, its conversions stop too, and leftover temporary files are cleaned up the next time it starts
- The zoom percentage for videos is correct when they first open

**Layout**
- In a small window the editor toolbar shows icons only instead of buttons covering the tool switcher
- With display scaling above 100 %, the window can no longer be made smaller than the layout fits, and opens at a sensible size on large screens
- Album art no longer runs under the title bar in a short window, and is square in the audio editor
- The GIF frame strip's scrollbar no longer covers the frame numbers
- Settings descriptions have more room instead of wrapping onto many short lines
- The Settings icon is no longer lopsided

## 27.1

Slicer can now update itself.

- Slicer checks for new versions once a day and offers to install them in one click
- Check for updates any time in Settings, or turn automatic checks off
- Install from file in Settings installs a Slicer zip you downloaded

## 27.0.1

This update adds Windows 10 support and includes bug fixes and improvements.

- Windows 10 support
- Slicer offers to install the WebView2 Runtime if it's missing
- Video previews in Recent no longer appear black
- Compress to size shows when MP3 can't reach the target and how big the file will be
- M4A and Opus exports can use higher bitrates for large targets
- Fixed dropdown arrows sliding when hovering on the export page
- Smoother hovering over the editor timeline
- Pressing Space while typing in File Explorer's search box no longer opens Quick Look

## 27.0

First release.
