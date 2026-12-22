# Capsh — User Guide

Capsh turns the speech in your videos into
word-by-word captions, lets you style and correct them, and exports a new
video with the captions in the picture. Everything runs on your computer:
your videos and words are never uploaded. The one exception is optional and
off until you turn it on: **Google Translate drafts** (section 6) send the
caption text — never the video or the audio — to Google.

**Layout.** The bar at the top holds **Projects**, the open project's name
and **Import video**, and **Settings** (gear, right). Settings has a list of
sections on the left: click one to jump to it. **Settings → Appearance**
switches between **Dark Studio** (default), **Light** and **Match
Windows**. The video area stays dark in every theme, so colours are judged
the same way.

## 1. First start

Install Capsh from the **Microsoft Store** (search for *Capsh*, then **Get**).
It is free. Then:

1. Open **Settings** (gear icon, top right; **← Back** or **Esc** returns
   to your project) and download a **speech model**. *Balanced* is a good start; *Maximum accuracy* is slower but
   better and can also translate to English; *Fast* suits short English or
   European-language clips on slower computers.
2. Also download **Speech detection** (recommended, under 1 MB): it skips
   silence and music, so fewer words are invented.
3. Your projects are stored in *Documents\Capsh*. The
   original videos are never changed.

## 2. Make captions

1. **Create a project**, then **Import video** (or drag files onto the
   window). MP4 (H.264/AAC) works best; MOV, MKV, WebM and AVI also work.
   Videos the preview cannot play are converted to a preview copy
   automatically.
2. Select the video, open the **Captions** tab and press **Generate
   captions**. Choose the language if automatic detection gets it wrong
   (short or noisy videos).
3. While playing, the spoken word is highlighted. Click a word to jump to it;
   double-click to correct it. Words with a dotted underline have uncertain
   timing or text: check them.
4. Fix timing by selecting a word and using the start/end controls under the
   transcript, or nudge with the buttons.
5. **Layout** chooses how many words each caption shows (two lines, short
   lines for vertical video, or one to three words at a time).

### Names, terms and noisy recordings

Before generating captions you can:

- Open **Names and terms** and list names, brands or technical words, one
  per line. Speech recognition is told to expect them. To fix a word the
  recognizer keeps getting wrong, write `heard => written` (for example
  `clawed => Claude`); it is corrected after recognition. The list is kept
  for all your projects.
- Tick **Clean up the sound first** for quiet speech, background noise or
  music. Only the copy used for recognition is cleaned; your video is not
  changed.

### Editing the transcript

- **Undo / Redo** above the words (or Ctrl+Z and Ctrl+Shift+Z) take back any
  change to words, timing, speakers or caption breaks.
- **Find & replace** changes a word everywhere (for example a misspelled
  name). Timing is kept.
- **Versions**: save the transcript under a name (for example "Before
  client review") and go back to it later.
- **Shift all** moves every caption earlier or later when they are all off
  by the same amount.
- Click a word to select it. Under its timing you can **add a missing
  word** before or after it, **delete** it, or choose where captions break:
  **Split here** starts a new caption at this word, **Join previous** keeps
  it with the caption before.

**Keywords and moving a caption.** Select a word, then:

- **Emphasize** makes it a keyword: it shows in the keyword color and size
  set in Style → Highlight and emphasis (bold in the transcript). Click
  again to remove.
- **Move row** −0.5 / −0.1 / +0.1 / +0.5 s moves the whole caption the word
  is in. It stops at the words before and after it.

### After exporting

The app checks each exported video: if the picture is mostly black, or the
captions did not draw, a note appears under the finished export.

Emoji need the emoji font: download it once from the warning in the Style
tab or in Settings → Caption fonts (1.9 MB). Until then they are left out of
burned-in captions; subtitle files always keep them.

### Project storage

The **Details** tab shows how much space the project uses. **Free up
space** removes leftovers and temporary render files; your videos,
captions, exports and backups are kept.

### Places to check

When the app finds something worth a second look, an amber bar above the
words says how many places there are. Use ◀ and ▶ to jump to each one:

- **Speakers may talk over each other**: speakers change very quickly. Check
  who says what. Turn on **Style → Layout → Crosstalk** to keep the previous
  speaker's caption on screen, dimmed, while the next one talks.
- **Words overlap in time**: drag the word edges on the timeline.
- **Timing past the end of the video**: fix or delete those words.
- **Unclear words**: the speech was hard to hear; check the text.

Flagged words have a wavy amber underline, and the timeline marks them in
amber under the time ruler.

### Timeline

Under the video is the **timeline**: a time ruler, the sound waveform, your
captions and, when you zoom in, each word. Parts you cut in the Edit tab are
hatched in red.

- Click or drag on the waveform to move through the video. Click a caption
  to jump to it; double-click to hear it.
- **Ctrl + mouse wheel** zooms (or use the magnifier buttons, or the **+**
  and **−** keys). The mouse wheel scrolls. The frame button shows the whole
  video. **Follow** keeps the playhead in view while the video plays.
- To fix when a word is shown, click **Show words** (or press **W** in the
  timeline) so single words appear, then drag the word's left or right edge
  (or the whole word). Edges snap to the next
  word. The waveform shows where the word is really spoken.
- Drag the left or right edge of a caption block to change when the whole
  caption starts or ends. When speakers are detected, each caption shows
  its speaker's colour.
- The header arrow folds the timeline away to give the video more room.

## 3. Style

The **Style** tab has ready-made templates (Classic, Karaoke, Word box,
News…) and every detail: font, size, colors, outline, background box,
position, highlight of the spoken word, and animation. **Save as template**
keeps your look; **Save template to file…** / **Import…** share it.

**Your own fonts**: Settings → Caption fonts → **Add a font…** adds a .ttf or
.otf file from your computer. It is checked, copied into the app, and then
listed under **Font** here and in Speakers (marked "added"). It has one
weight; letters it lacks (for example Cyrillic or Arabic) use Noto Sans.
A project opened on a computer without that font uses Noto Sans and says so.
Only use fonts whose license allows them in videos.

Hover a template to see it move. Newer ones show the motion tools: **Neon**
(glow), **Pill** and **Bubble** (rounded boxes), **Punch** and **Sticker**
(the spoken word grows or pulses; Sticker has a double outline),
**Cascade** (words appear one after another) and **Focus pull** (comes into
focus from a blur).

The sections work like layers in a motion-graphics tool:

- **Text**: font, size, color, a **Gradient** (the text fades to a second
  color toward the bottom of each line), letter and line spacing, and **Text
  direction** (Automatic follows the words, so Arabic reads right to left;
  force Left to right or Right to left for mixed text).
- **Highlight and emphasis**: how the spoken word is marked (word color,
  word box with **Box corners**, karaoke, reveal, typewriter, or **Sentence
  color**, which colors the whole sentence being spoken), the **Keywords**
  size and color, and a **word
  animator** (*Grow* or *Punch*) with its size. It is off with karaoke fill
  and with reduced motion.
- **Stroke**: outline and a **second outline** outside it.
- **Glow**: soft light around the text (size, color, opacity).
- **Shadow** and **Background** (padding, and **Corners** from square to
  fully round).
- **Position**: margins, and **Show safe area on the video** to see the
  caption margins and the 90 % title-safe frame.
- **Animation**: entrance (Fade, Pop, Slide, Zoom, Focus, Swing), duration,
  **easing** (Linear, Ease out, Overshoot) and **word stagger**. Animations
  never delay a word: each word is fully shown when it is spoken.
- **Text formatting**: write numbers as digits or words, drop commas and
  periods (or all punctuation), and leave out filler sounds like "um" and
  "euh". Only the captions change; the transcript keeps every word.
- **Layout**: lines per caption, words and characters, **Crosstalk**, the
  longest and **shortest time on screen** (Auto picks one from the reading
  speed), and **Fill short pauses**: a caption stays up through a silence
  up to that long instead of blinking off between phrases.

The preview and the export use the same renderer, so what you see is what
you get.

A warning appears when the text would be hard to read (small, low contrast,
too long lines). Japanese, Korean and Chinese need a font download (button in
the warning, or Settings → Caption fonts).

**Video preview** (Style tab): if the video disappears when captions appear
on your computer, choose *Exact (compatible)* or *Simplified*.

### Watermark

At the bottom of the **Style** tab, **Watermark** adds your name or logo to
every exported video of the project:

- **Text** (font, weight, colour, outline) or **Logo** (**Choose logo…**: a
  PNG, JPEG or WebP picture; PNG with transparency works best). The logo is
  copied into the project, so moving the original file does not matter.
- **Size**, **Opacity** and **Edge distance**.
- **Motion**:
  - *Fixed position*: one of nine places (corners, edges, centre).
  - *Diagonal ↗*: glides from the bottom-left to the top-right corner,
    again and again; *Diagonal ↙* does the reverse.
  - *Diagonal back and forth*: ↗ then ↙.
  - *Bounce*: drifts and bounces off the edges.
  - *Corner hop*: fades from corner to corner.
  - *Scrolling ticker*: right to left along the top or bottom edge.
  - *Tiled pattern* (text only): repeated over the whole picture at an angle.
  - *Fade in and out*: appears and disappears at one place.

  **One pass** / **Every** sets the speed.
- **Show from … to …** limits it to part of the video (seconds of the
  exported video; 0 = until the end).
- **Keep clear of the captions** keeps it out of the caption area.
- **Leave it off this video** skips the watermark for the selected video
  only.

The preview shows the watermark exactly as it will be exported. It is drawn
even when nothing else is burned in (*Burn in: Nothing*).

## 4. Edit the video

The **Edit** tab trims the start and end, removes parts in the middle,
rotates, flips and crops, applies color filters and adjustments, and sets
fades, volume, noise reduction and voice clarity. Edits never change the
original file and can be undone at any time. **E** switches the preview
between the edited and original picture. Captions follow the edit
automatically.

To trim, set **Start** and **End** (type a time or click **At playhead**),
then click **Apply trim**; **Cancel** keeps the previous trim.

Colour and picture tools, in the order they are applied:

| Section | Controls |
|---|---|
| **Profile and look** | Presets (Warm, Cinematic, Black & white…) with an amount; **Look (LUT)**: import a `.cube` 3D LUT (from DaVinci Resolve, Premiere, a LUT pack…) and set its amount |
| **Light** | Live histogram (with pure-black/white warnings), **Auto**, Exposure, Contrast, Highlights, Shadows, Whites, Blacks; *More*: Brightness, Midtones, Faded blacks |
| **Color** | **Pick white balance** (then click something white or grey in the video), Temperature, Tint, Vibrance (boosts muted colours, spares skin), Saturation |
| **Tone curve** | RGB, Red, Green, Blue curves: click to add a point, drag it, double-click to remove it |
| **Color mixer** | Hue, Saturation and Luminance of 8 colour ranges (e.g. bluer skies, calmer greens) |
| **Color grading** | Tint wheels for shadows, midtones and highlights (drag in the wheel; the slider under it changes brightness) and the balance between them |
| **Effects** | Clarity (local contrast), Vignette, Grain |
| **Detail** | Sharpening, Noise reduction, Blur |

Double-click any slider to reset it; each section has a **Reset** when
changed. The preview shows the colours exactly as the export applies them
(both use the same colour table). Noise reduction is seen in the exported
video only, and grain moves only in the exported video.

### Sound, music and transitions

- **At each cut** (Edit tab, *Trim and remove parts*): a straight cut, or a
  short dip to black or white where a part was removed.
- **Replace sound**: use another recording (for example from a separate
  microphone) instead of the video's own sound. Move **Starts at** until the
  lips and the sound match. The captions still come from the video's speech.
- **Background music**: choose a music file, set its level and fade, and
  keep **Lower under speech** on so words stay clear. **Repeat** loops short
  music to the end of the video.
- **Sound only** (Export tab): save the edited sound as M4A or WAV.

### Projects

On the Projects page you can **Duplicate** a project, save a **backup** file
(transcripts, captions, styles, looks and sounds — not the videos), and
**Restore a backup** as a new project. If a video was moved or renamed, open
its **Details** tab and choose **Find file…**.

## 5. Speakers

**Captions → Speakers → Detect speakers** (needs a 27 MB model, downloaded
once) finds who is speaking from the voice. It is an estimate: rename
speakers, **Merge into…** when one person was split in two, and correct a
sentence by selecting its first word and choosing **Who**. Corrections are
kept when you detect again. **Color captions by speaker** and **Show names**
change the captions.

**Captions at** (under each speaker) gives that speaker its own place on the
screen: for example the host at the top and the guest at the bottom, or one
person on the left and the other on the right. *Default* follows the Style
tab.

**Text** (under each speaker) gives that speaker a different font or size,
for example a smaller size for an off-screen interviewer.

## 6. Translations and extra subtitles

**Captions → Translations**:

- **New translation…** — pick the language and how to start:
  - **A copy of the captions**: every line starts as the original text, to
    overwrite with its translation.
  - **Empty lines**: type each translation yourself.
  - **A Google Translate draft** (needs your API key, see below): Google
    proposes every line, then you review them.
  - **A draft made on this computer** (needs a translation model, see
    below): Gemma 4 proposes every line, offline, then you review them.

  The **translation editor** opens next to the video: the original line on
  the left, your translation on the right, each line keeping the caption's
  timing. Changes are saved as you type and shown on the video.
  *Enter* saves and goes to the next line (it also accepts a draft as it
  is), *Shift+Enter* goes back, *Esc* undoes the change, ▶ plays the line.
  Filters show lines **Not translated** or **To check** (Google or Gemma
  drafts you have not kept or changed yet; each shows a small "Google
  draft" / "Gemma draft" label). **Accept all** keeps every draft as it is
  in one step, and can be undone. Arabic, Hebrew, Persian and Urdu
  are written right to left.
- **Speakers**: when speakers were detected, each translated line keeps the
  colour and name of who says it (found from the timing). The dot under
  the line's time shows who; pick another name there if it is wrong.
- **Translate elsewhere and bring it back.** In the editor, **Export…**
  saves the lines to a file: choose *Original lines* (to translate them in
  DeepL, ChatGPT, Word or with a translator) or *Current translation* (to
  review it), as:
  - **Numbered text (.txt)**: one line per caption, `[001] text`. Keep the
    numbers; replace the text after them.
  - **Excel (.xlsx)**: columns #, Start, End, Original, Translation. Fill
    the *Translation* column (columns can be moved; the # and Translation
    headers are what count).
  - **Subtitles (.srt)**: for subtitle tools; keep the same lines and times.

  **Import…** reads the file back and first shows what will change: how
  many lines, the old and new text, and any lines missing from the file or
  numbers that do not exist. Nothing changes until you click **Apply**.
  Imported lines count as done (they are your own translation), and
  **Undo** puts everything back. An empty line in the file never
  erases a translation.
- **Import SRT/VTT…** adds a subtitle file, for example a translation made
  elsewhere. **Open editor** corrects any translation.
- **Preview** shows a translation over the video instead of the captions.

### Two languages on screen

**Captions → Second language** (appears once the video has a translation)
shows a translation together with the captions, in the preview and in the
exported video:

- **Translation**: which translation is the second language.
- **Position**: *Opposite edge* (top when the captions are at the bottom,
  and the other way round), *Just above the captions* or *Just below the
  captions* (the captions move up to make room).
- **Look**: *Matched* (same font and colours, smaller) or *Subtle* (lighter,
  no box or effects). **Size** sets how big it is next to the captions.
- Untick **Second language** to turn it off for this video. When exporting,
  **Languages** can also choose *Main language only* for one export.

Subtitle files (**Save SRT… / Save VTT…**, or the file saved next to an
exported video) then hold both languages: each subtitle has the main line
and, under it, the second language.

Scripts without a bundled font (for example Hindi, Thai, Hebrew, Greek,
Tifinagh) show as boxes in the picture: the editor warns you. Such translations
are best exported as subtitle files or switchable subtitles.

### Local translation (optional, offline)

**Settings → Local translation** lists three Gemma 4 models (by Google,
Apache 2.0 licence). Download one:

| Model | Download | Notes |
|---|---|---|
| Translation, standard (E4B) | 4.6 GB | Recommended |
| Translation, light (E2B) | 2.8 GB | For computers with 8 GB of memory or less |
| Translation, best (E4B, 8-bit) | 8.0 GB | Slightly better, slower, needs ~10 GB of memory |

Then **New translation… → A draft made on this computer**. The video's
captions are translated sentence by sentence on your computer; nothing is
sent anywhere. With an NVIDIA graphics card it takes about a minute for a
10-minute video; on the processor alone, several minutes. You can keep
working meanwhile, or cancel it in the task list. When it finishes, the
editor opens on the draft: each line shows a small "Gemma draft" label until
you change it or press Enter (or click **Accept all**). Names under **Don't translate** (Settings → Google Translate)
are kept as they are here too.

Machine translations can be wrong, especially for idioms, names and short
lines without context: always review them.

### Google Translate (optional)

1. In Google Cloud, create a project, enable the **Cloud Translation API**,
   set up billing, and create an **API key** (restrict it to the Cloud
   Translation API).
2. In **Settings → Google Translate**, paste the key and **Save key**, then
   **Test**. The key is kept in Windows Credential Manager, never in your
   projects.
3. Set a **monthly limit** in characters (default 500,000, Google's usual
   free monthly allowance). The app refuses a translation that would go over
   it. Beyond the free allowance Google charges about $20 per million
   characters (check your Google Cloud billing).
4. Add names and brands under **Don't translate**, one per line.

Each time, the app shows how much text will be sent and the estimated cost,
and asks you to agree. **Privacy:** the caption text of that video is sent to
Google and handled under Google's terms and privacy policy; the video and the
audio are never sent. Everything else stays on your computer.

## 7. Export

The **Export** tab:

- **Burn in**: which captions are drawn into the picture (captions, a translation,
  or nothing).
- **Switchable subtitles**: tracks stored inside the MP4 that viewers can
  turn on and off (VLC, phones, TVs).
- Shape (16:9, 9:16, 1:1, 4:5 or a custom size), resolution, fit (bars or
  crop), frame rate, quality and sound.
- **Export video…** asks where to save. Exports run in the background; the
  graphics card is used when possible, with automatic fallback.
- **Languages** (when a second language is on): *Main + second language* or
  *Main language only*.
- **Save SRT… / Save VTT…** save the captions alone (YouTube, editors);
  with a second language, both languages.

**Caption all** and **Export all…** (under Videos) process every video in the
project.

## 8. If something goes wrong

- **The app closed during a task**: open it again. Interrupted tasks are
  listed as *Interrupted* with **Retry**; unfinished files are cleaned up.
- **"Not enough disk space"**: free some space or export to another drive.
- **A video will not import**: the message says why (unsupported, damaged,
  or a playlist rather than a video). Re-export it from its source as MP4.
- **Words are wrong**: choose the right language, try a more accurate model,
  or correct the words; your corrections are never overwritten without
  asking.
- **Logs** for support: Settings shows the log folder.

## 9. Updates

New versions come from the Microsoft Store: it updates Capsh by itself, or
open **Store → Library → Get updates**. Your projects and settings are kept.
**Settings → Updates** shows the version you have.

## 10. Help, feedback and donations

**Settings → Help & feedback** opens, in your web browser:
- **Help**: first steps and common questions.
- **Discussions**: ask a question or share an idea.
- **Report a problem**: include your Capsh and Windows versions.
- **Privacy policy**, **Terms of use** and **Open-source licences**.

Capsh is free. The **Donate** button (top bar, next to Settings, and in Help &
feedback) opens PayPal in your browser; donating is optional and changes nothing in
the app.

## 11. Keyboard

The speaker button and slider next to the playback speed set how loud the
preview plays on your computer; the exported video keeps its own volume
(Edit → Sound).

**Storage** (Settings → Storage): where downloads (speech and translation
models, caption fonts) and projects are kept. **Change…** picks another
folder or drive; the files are copied, checked, and only then removed from
the old place (with progress and Cancel). Moving downloads restarts the app.
Moving projects closes the open project first; your videos are never copied
or moved. If your system drive is almost full when you download the first
model, the app offers another drive once. The Microsoft Store decides where
the program itself is installed (Windows Settings → Apps → Installed apps can
move it to another drive).

**FFmpeg** (Settings → System): Capsh includes FFmpeg (LGPL). **Use my own
FFmpeg…** picks a folder with *ffmpeg.exe* and *ffprobe.exe* of another
build; **Use the included build** goes back.

**Processing** (Settings → System): *Automatic* uses the graphics card when
there is one; you can pick a card, or *Processor only* if the card is busy
or causes problems. It applies to caption generation and translation on
this computer.

| Key | Action |
| --- | --- |
| Space or K | Play / pause |
| ← / → | Previous / next frame |
| Shift + ← / → | Back / forward 1 second |
| Home | Back to the start |
| E | Edited / original picture |
| M | Mute / unmute the preview (only how loud it plays here, not the export) |
| W (timeline) | Zoom in to single words |
| Enter | Save a word you are correcting |
| Esc | Cancel a correction |
