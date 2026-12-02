<p align="center">
  <img src="assets/readme/icon.png" width="128" alt="Code[Mark] app icon">
</p>

<h1 align="center">Code[Mark]</h1>

<p align="center">
  <b>Open Markdown like a document. Save it like you never touched the rest.</b><br>
  A Markdown editor for the Mac, iPhone, and iPad that edits only what you change.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6839596700"><img src="https://img.shields.io/badge/Download_on_the-App_Store-black?style=for-the-badge&logo=appstore" height="40" alt="Download on the App Store"></a>
  &nbsp;
  <a href="https://github.com/miguelriotinto/codemark-app/releases"><img src="https://img.shields.io/badge/Download_for_Mac-notarized_DMG-black?style=for-the-badge&logo=apple" height="40" alt="Download for Mac"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-26%2B-black" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/iOS%20%26%20iPadOS-26%2B-black" alt="iOS and iPadOS 26 or later">
  <img src="https://img.shields.io/badge/data%20collected-none-green" alt="No data collected">
</p>

<p align="center">
  <img src="assets/readme/iphone.png" alt="Code[Mark] on iPhone: formatted Markdown, diagrams and math, task lists, and the source view">
</p>

---

**Code[Mark]** opens a `.md` file already formatted and ready to edit — headings,
lists, tables, diagrams and equations, with the Markdown symbols out of the way.
Change a sentence, tick a task, close it: the original file now contains exactly
that change, and every other byte is as it was. It stays an ordinary Markdown file,
wherever you keep it.

Built for two jobs: **reading** a technical document without reading its markup,
and **editing** a file that someone else — or some tool — wrote, without
reformatting it behind their back.

## What it does

|  |  |
|---|---|
| **Formatted, editable, at once** | No preview pane and no edit mode. The document opens formatted; tap and type. |
| **Your file stays your file** | Edits change only what you changed. Line endings, indentation, list markers, front matter, comments and reference links are kept byte for byte. |
| **Diagrams and math** | Mermaid diagrams and LaTeX equations render in place, on device, even offline. |
| **Tables, tasks and lists** | Edit table cells, add rows and columns, tick checkboxes, nest lists with Tab. |
| **Source is one tap away** | Switch to the raw Markdown and back at the same spot. Switching never changes a byte. |
| **Images inside the file** | Paste a photo and it travels with the `.md` file — no folder of attachments. |
| **Safe with other apps** | If another app changes the file while you have unsaved edits, Code[Mark] keeps both versions and asks which to keep. Nothing is overwritten silently. |
| **Print and PDF** | Export the formatted document to a paginated PDF: full tables, diagrams and equations. |
| **Opens files where they live** | Files, iCloud Drive, Finder, any folder. No library, no import, no account. |

<p align="center">
  <img src="assets/readme/ipad.png" width="720" alt="Code[Mark] on iPad with a hardware keyboard">
</p>

## Install

### iPhone and iPad

**[Code[Mark] on the App Store](https://apps.apple.com/app/id6839596700)** — free. Requires iOS or iPadOS 26 or later.

### Mac

**[Download from Releases](https://github.com/miguelriotinto/codemark-app/releases)** — `CodeMark-<version>.dmg` under *Assets*.

Open the DMG and drag **Code[Mark]** to **Applications**. It is signed with
Developer ID and notarized by Apple, so it opens without a Gatekeeper warning.
Requires macOS 26 or later on Apple silicon or Intel. Mac releases are currently betas, so they're listed under
[Releases](https://github.com/miguelriotinto/codemark-app/releases) as pre-releases.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/mac-dark.png">
    <img src="assets/readme/mac-light.png" width="760" alt="Code[Mark] for Mac">
  </picture>
</p>

<details>
<summary><b>Verify a download</b></summary>

Every release lists its version, build number and SHA-256. To check yours:

```bash
shasum -a 256 ~/Downloads/CodeMark-*.dmg          # compare with the release notes
spctl --assess --type open --context context:primary-signature -v ~/Downloads/CodeMark-*.dmg
```

`spctl` should say `accepted` and `source=Notarized Developer ID`.
</details>

## Markdown support

CommonMark plus the GitHub flavour most technical documents use: tables, task
lists, strikethrough, autolinks, footnotes and alerts (`> [!NOTE]`), with Mermaid
diagrams and `$…$` / `$$…$$` math as extensions. YAML front matter, HTML comments
and anything Code[Mark] can't edit safely are kept untouched and shown as source.
Raw HTML is never executed.

## Keyboard

| | Mac and iPad keyboard |
|---|---|
| Bold, italic, code | ⌘B · ⌘I · ⌘E |
| Link | ⌘K |
| Heading 1–3 · paragraph | ⌥⌘1–3 · ⌥⌘0 |
| Bulleted · numbered · task list | ⇧⌘8 · ⇧⌘7 · ⇧⌘9 |
| Indent · outdent list item | Tab · ⇧Tab (or ⌘] · ⌘[) |
| Show source | ⌥⌘U |
| Find | ⌘F |
| Print | ⌘P |

## Privacy

Code[Mark] collects nothing. No account, no analytics, no tracking, no network
access to your documents. Files stay where you put them. Read the full
[Privacy Policy](PRIVACY.md).

## Questions

<details>
<summary><b>Will Code[Mark] reformat my file?</b></summary>

No. Only the text you change is rewritten. Line endings, indentation, list markers, front matter, comments and
reference definitions stay exactly as they were. Opening a file, switching to Source and back, or exporting a PDF
never changes it at all.
</details>

<details>
<summary><b>Images next to my document don't show on iPhone or iPad</b></summary>

iOS lets an app read only the file you opened. Tap **Allow Access to Folder…** on the missing image and choose the
document's folder once; Code[Mark] remembers it.
</details>

<details>
<summary><b>Another app changed the file while I was editing</b></summary>

If you had no unsaved edits, Code[Mark] shows the new version. If you did, a bar offers *Keep Other Version*,
*Keep My Version* or *Save Mine As…*; until you choose, nothing is written and both versions are kept.
</details>

More answers are on the [Support page](SUPPORT.md).

## Support

Questions, problems, or ideas? Write to **[miguel.rio.tinto@gmail.com](mailto:miguel.rio.tinto@gmail.com)**, see the
[Support page](SUPPORT.md), or [open an issue](https://github.com/miguelriotinto/codemark-app/issues/new). Release
notes are in [Releases](https://github.com/miguelriotinto/codemark-app/releases).

---

<p align="center">
  <sub>Part of the Code[] family:
  <a href="https://github.com/miguelriotinto/codewhisper-app">Code[Whisper]</a> ·
  <a href="https://github.com/miguelriotinto/CodeRelay">Code[Relay]</a> ·
  <a href="https://github.com/miguelriotinto/homebrew-codeproxy">Code[Proxy]</a> ·
  <a href="https://github.com/miguelriotinto/codemark-app">Code[Mark]</a> ·
  <a href="https://github.com/miguelriotinto/codelock-app">Code[Lock]</a> ·
  <a href="https://github.com/miguelriotinto/codegrid-app">Code[Grid]</a> ·
  <a href="https://github.com/miguelriotinto/codedock-app">Code[Dock]</a></sub>
</p>
