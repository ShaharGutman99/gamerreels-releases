<p align="center">
  <a href="https://gamerreel.com"><img src=".github/banner.png" alt="GamerReel. Save the play. Get the Short." width="760"></a>
</p>

<p align="center">
  <a href="https://gamerreel.com"><b>gamerreel.com</b></a> ·
  <a href="https://gamerreel.com/#join">Join the beta</a> ·
  <a href="https://gamerreel.com/pricing/">Pricing</a> ·
  <a href="https://gamerreel.com/privacy/">Privacy</a> ·
  <a href="https://gamerreel.com/terms/">Terms</a> ·
  <a href="https://github.com/ShaharGutman99/gamerreels-releases/issues/new/choose">Report a problem</a>
</p>

<p align="center">
  <a href="https://github.com/ShaharGutman99/gamerreels-releases/releases/latest"><img alt="Latest beta" src="https://img.shields.io/github/v/release/ShaharGutman99/gamerreels-releases?label=beta&color=4cc9f0"></a>
  <img alt="Windows 10 and 11, 64-bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011-8b5cf6">
  <img alt="Captions in 99 languages" src="https://img.shields.io/badge/captions-99%20languages-0c1222">
</p>

# GamerReel

**GamerReel turns the gameplay clips you already save into captioned vertical
Shorts, cut on your own PC.** Point GamerReel at your recorder's folder once.
Every clip you save after that comes out as a 9:16 Short with word-by-word
captions, one click from your YouTube channel.

GamerReel publishes its Windows installer and automatic updates in this
repository. The app's source code is private.

> [!NOTE]
> **GamerReel is in a closed beta.** Every feature is free during the beta, and
> new testers get in a few at a time.
> [Join at gamerreel.com](https://gamerreel.com/#join), and the installer comes
> to you by email when there is a place for you.

## What you get

- **Cutting that starts at the save hotkey.** Each new clip is cut as it lands
  in the folder. GamerReel works with NVIDIA App, AMD ReLive, Xbox Game Bar,
  OBS, Medal, or anything else that saves MP4 or MKV.
- **The plays, without the menus.** Sound, speech and motion score every second
  of the recording. Each kept moment shows its score and the reason it was kept.
- **Word-by-word captions** in 99 languages, transcribed on your PC and never
  translated. Pick from four caption styles.
- **A frame made for a phone.** The 9:16 crop keeps your HUD in view. Rust,
  Escape from Tarkov, Valorant and Counter-Strike 2 come with framing of their
  own, and you can set up any other game in Profiles.
- **The final say on every cut.** Drag an edge, drop a moment or put one back on
  the timeline, then render again.
- **A Short on your channel in one click.** The title, tags and privacy are
  filled in. Uploads go up private or unlisted, and only you can make a Short
  public, in YouTube Studio.

## Your footage stays on your PC

Cutting, transcription and captions all run on your computer. Your recordings
are never uploaded to be cut, and GamerReel never moves, changes or deletes
them: each Short is written to a folder of its own.

Three things leave your PC, and only when you choose them:

- a Short you upload, which goes from your PC straight to YouTube;
- the transcript text, if you turn on the optional AI pass;
- daily usage counts, if you turn on **Settings → About → Help the beta with
  counts**. They are numbers only, never file names, titles or transcripts.

Details are in the [privacy policy](https://gamerreel.com/privacy/).

## What you need

| | |
|---|---|
| **Windows** | 10 or 11, 64-bit |
| **Graphics** | Any card. With NVIDIA, the GPU encodes the video, and a five-minute recording takes about a minute. With AMD or Intel graphics, the processor encodes it, which takes longer. |
| **Download** | About 300 MB, plus a speech model GamerReel downloads once |
| **Internet** | Only to download the speech model, to upload to YouTube, and for the AI pass if you turn it on. Cutting and captions work offline. |

## Installing (beta testers)

Your invite email has the download link. This beta build isn't signed yet, so
Windows warns you before it runs:

1. **Edge says the file "isn't commonly downloaded":** click **…**, then
   **Keep**, then **Show more**, then **Keep anyway**.
2. **Windows says "Windows protected your PC":** click **More info**, then
   **Run anyway**.
3. Accept the beta licence, then pick the folder your recorder saves to.

**Signing in to YouTube.** Google hasn't finished reviewing GamerReel yet, so
its sign-in page warns that Google "hasn't verified this app". Click
**Advanced**, then **Go to GamerReel (unsafe)**. GamerReel asks for one
permission only, uploading videos, so your videos, comments and channel
settings stay out of its reach.

## Updates

GamerReel checks this repository for a newer beta when it starts, downloads the
update in the background, and installs it when you quit. Each beta build stops
working 90 days after it was built, and warns you during its last 14 days.
Installing updates keeps you on a build that works. What changed in each build
is on the [Releases](https://github.com/ShaharGutman99/gamerreels-releases/releases)
page.

## Found a problem? Have an idea?

[Open an issue](https://github.com/ShaharGutman99/gamerreels-releases/issues/new/choose)
and pick the form that fits:

- **Something is broken:** an error, a crash, or a clip that never finishes.
- **The cut kept the wrong part:** the Short missed the play, or kept a menu.
  This is the feedback the beta needs most.
- **An idea:** something you wish GamerReel did.

Issues are public. A log shows your Windows user name and the names of your
clips, so read it before you paste it, and never post a licence key. For
anything private, email **support@gamerreel.com**. You can write in English,
Spanish, Portuguese, German or French.

To report a security problem, follow [SECURITY.md](SECURITY.md) and don't open
an issue for it.

## Legal

GamerReel is proprietary software, not open source; see [LICENSE](LICENSE).
During the beta it is free to use under the
[beta licence](https://gamerreel.com/terms/), which the installer shows before
it installs anything. GamerReel includes open-source software, listed in
`resources\THIRD-PARTY-NOTICES.txt` in its install folder.

GamerReel is not affiliated with or endorsed by YouTube or Google. YouTube is a
trademark of Google LLC.
