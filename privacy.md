# Capsh privacy policy

_Last updated: 22 December 2026. Applies to Capsh for Windows, version 0.1 and later._

Capsh makes captions for your videos on your own computer. It has no account,
no advertising and no analytics. The developer does not collect, sell or share
personal information.

## What stays on your computer

- Your videos, their sound, and the transcripts, captions, translations and
  exported files made from them. Capsh never uploads them.
- Your projects, in the folder shown in **Settings → Storage** (by default
  *Documents\Capsh*).
- Settings, downloaded models and log files, in the app's data folder. Log
  files record what the app did, for troubleshooting. They are never sent
  anywhere. Their folder is shown in **Settings → System**.
- Your Google Cloud API key, if you enter one. It is kept in Windows
  Credential Manager.

## When Capsh connects to the internet

Only when you start one of these actions:

- **Downloading a model or a font.**
  - Speech recognition, speaker recognition and local translation models come
    from Hugging Face (huggingface.co) or GitHub (github.com).
  - Caption fonts for Japanese, Korean, Chinese and emoji come from GitHub
    (raw.githubusercontent.com).

  Each file is checked against a fingerprint built into the app. Like any
  download, the request carries your IP address and the app's name and
  version. These services handle that under their own privacy policies.
- **Google Translate** is optional and stays off until you set it up. When you
  translate captions with Google, only the caption text of that translation
  is sent to Google Cloud Translation. No video or sound is sent. It goes
  through your own Google Cloud account and API key. Capsh shows how much
  text it is about to send and asks first. Google's privacy terms apply to
  that text.
- **Links in the app** open in your web browser: Help, Discussions, Report a
  problem, Privacy and Terms go to GitHub, and Donate goes to PayPal. Their
  privacy statements apply there. Capsh doesn't receive any payment details.

The Microsoft Store installs and updates Capsh under the
[Microsoft Privacy Statement](https://www.microsoft.com/privacy/privacystatement).

## Your choices

- You can use Capsh without Google Translate and translate on your computer
  instead.
- You can delete projects in the app, remove models in **Settings → Speech
  models**, and remove your Google key in **Settings → Google Translate**.
- Uninstalling Capsh removes its settings, logs and models. Models you moved
  to another folder in **Settings → Storage** stay there. Your project folders
  stay until you delete them.

## Children

Capsh is a general-audience tool. It does not collect information from
anyone, children included.

## Changes and contact

If this policy changes, the new version is published here with a new date,
and the history stays visible in this repository. For questions, open a
discussion: <https://github.com/moubelkacem/capsh/discussions>.
