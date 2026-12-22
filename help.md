# Capsh help

Capsh turns the speech in your videos into word-by-word captions on your own
computer. The full guide is the [user guide](user-guide.md). This page covers
the first steps and the most common questions.

## First steps

1. Install Capsh from the Microsoft Store (search for *Capsh*). It's free.
2. Open **Settings** (gear, top right) and download a **speech model**.
   *Balanced* is a good start. Also download **Speech detection** (under 1 MB):
   it makes the captions skip music and silence.
3. In **Projects**, type a name and create a project, then click **Import video**.
4. Choose the language (or *Detect automatically*) and click **Generate captions**.
5. Pick a look in the **Style** tab and correct words in the **Captions** tab.
6. **Export**: an MP4 with the captions in the picture, or SRT/VTT subtitle
   files for YouTube and video editors.

## Common questions

**Is my video uploaded?** No. Speech recognition, translation and export run
on your computer. Only the optional Google Translate sends caption text (never
video or sound), and only after you set it up. See the [privacy policy](privacy.md).

**Captions are slow.** Settings → System shows whether your graphics card is
used. Update the graphics driver, or choose a faster model (*Fast*) in
Settings → Speech models.

**Some words are wrong.**
- Choose the language instead of *Detect automatically*.
- Try *Maximum accuracy*.
- Before generating, list names and technical words in **Names and terms**.

You can correct any word; your corrections are never overwritten without
asking.

**A video won't import.** The message says why: an unsupported format,
damaged file or playlist. Re-export it as MP4 from the app it came from.

**Japanese, Chinese, Korean or emoji captions show boxes.** Download the
caption font the app offers (Settings → Caption fonts).

**Where are my projects?** In *Documents\Capsh*, unless you moved them
(Settings → Storage). Your original videos are never changed or moved.

**How do I update?** The Microsoft Store updates Capsh: Store → Library →
Get updates. Your projects and settings stay.

**How do I uninstall?** Windows Settings → Apps → Installed apps → Capsh →
Uninstall. Your project folders stay until you delete them.

## Still stuck?

- **Ask a question or share an idea:**
  [Discussions](https://github.com/moubelkacem/capsh/discussions).
- **Report a problem:** [open an issue](https://github.com/moubelkacem/capsh/issues/new/choose).
  Include your Capsh version (Settings → Updates) and Windows version, plus
  what you did and what happened. If you can, attach the latest log file; its
  folder is shown in Settings → System. Log files contain file and folder
  names, so look through one before posting it publicly.

Capsh is free. If it helps you, you can
[support its development](https://paypal.me/moubelkacemPayMe) (PayPal).
