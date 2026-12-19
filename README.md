# SCRIPTORIUM

**Offline dialogue viewer and editor for Warhammer 40,000: Rogue Trader.** Find a conversation, follow its branches, compare changes and export a text mod. Everything runs in a single HTML file.

[Download Scriptorium.html](https://github.com/Rongarah/Scriptorium/raw/refs/heads/main/Scriptorium.html) · [Getting started](#getting-started) · [Compare a mod](#comparing-a-whole-mod) · [Export](#import-save-and-export)

![Dialogue viewer showing the folder tree, related lines and the original and edited text side by side](docs/images/editor.jpg)

*The screenshots use fictional dialogue written for this demonstration.*

## Getting started

Choose **English**, **Deutsch**, **Español**, **Français**, **日本語**, **Русский**, **Türkçe** or **简体中文** on the start screen or in the top toolbar. Scriptorium remembers the interface language in your browser. The translation target is a separate setting.

1. Open [Scriptorium.html](./Scriptorium.html) on GitHub and click **Download raw file**. Alternatively, download the repository ZIP and extract it.
2. Open the saved HTML in a current desktop browser. Chrome, Brave or Edge are good starting points. No server, extensions, build tools or packages are required.
3. Click **Choose Rogue Trader folder** and select the installation root containing both `Modding` and `WH40KRT_Data`. If direct access fails, click **Use compatibility picker**. Browsers without direct folder access use it automatically.
4. Let the first scan finish. Scriptorium reads the local modding archive in chunks and loads English plus available translations. Leave **Remember this index** checked to reuse the results in the same browser.

The installation must contain `Modding/WhRtModificationTemplate.tar` and `WH40KRT_Data/StreamingAssets/Localization/enGB.json`. Additional languages are loaded from that same localisation directory. After a game update, select **Game folder** and index the installation again.

## Finding and editing lines

Select **Guided tour** beside the search bar for a walkthrough of the visible controls. Use **Back** and **Next** or the arrow keys to navigate. **Skip tour** or Escape closes it at any time. Select a line first to include the editing steps.

- Search by text, folder, string ID or available speaker identifier. Use **Show folder** to see a result in context.
- **Dialogue links** show possible previous and next lines. Checks, conditions, sequences and shared strings can produce alternatives. Scriptorium does not evaluate save data or simulate cutscenes. A shared ID affects every scene using it.
- Edit in **Game tags preview**. Use **String display style** to inspect male and female variants. These previews are read-only. The **String comparison** switch beside the selector turns highlights on and off.
- Drag a brass divider to resize adjacent panes. The arrow keys work when the divider has focus. Double-click to reset the widths.
- Switch on **Translation mode** next to **String comparison**, then choose a language from the selector that appears. The translation appears beside the English fields when space permits, or underneath on smaller displays. The translation is manual. Missing references are labelled.
- Native spellcheck depends on installed browser dictionaries and settings. The editor also offers limited offline writing hints. Check formatting tags and intended character voice before accepting any suggestion.

## Comparing a whole mod

Select **Compare mod** beside the search bar to see the original and modified text side by side. The report covers the whole project, regardless of the folder or search on the desk. Each language version counts as one line. Filter by language or enable **Include unchanged imports** to check every entry in an imported file.

![Mod comparison showing three edits, with removed words in red and additions in green](docs/images/comparison.jpg)

**Copy text** and **Save as TXT** include all pages of the filtered report with paths, IDs and both texts. Use these for review or pasting into a document. The report contains original game text, so check what you can share before posting it publicly.

If an older project lacks the language of unchanged imports, reopen the original localisation JSON in a fresh project for an exact comparison.

## Import, save and export

Use **Import / Open** to merge a mod’s localisation JSON or reopen a project. Check the language before importing. The **Imported** tab includes unchanged lines. **Edited** shows actual changes across languages. Unknown IDs appear under **Unmapped**.

**Save project as a file** or **Ctrl+S** downloads a portable project backup. Opening a project restores its metadata and edits. The editor accepts earlier Librarium project files. Browser drafts are best effort, so keep separate backups.

Set a unique folder name, display name, author, version and description under **Mod details**. **Export mod** creates a ZIP with an Owlcat manifest, settings, folder structure and one file per changed language. You can also download a single localisation JSON. Original lines that match the loaded reference are omitted. If a translation reference is missing, supplied translations count as edits.

Extract the mod folder into your Owlcat modifications directory and enable it with your mod manager. Keep your original game files intact.

## Privacy and distribution

The source is the self-contained HTML file. The repository includes no game dialogue, extracted indexes, artwork, binaries or third-party libraries. The editor reads files locally and makes no network requests. The main picker requests read-only access and opens the archive and supported language files directly. The compatibility picker gives the page a list of files in the selected folder and its subfolders. The browser may call this “Upload” and count every file. Scriptorium filters that list locally and reads content only from the same archive and language files. Your browser’s own writing services and extensions are controlled separately.

With index caching enabled, a compressed copy of the parsed text and links is stored in this browser’s IndexedDB. **Game folder → Clear index** removes that cache. The current session stays usable until closed. Drafts and layout preferences use local storage. Browser storage may be cleared or unavailable, especially in private windows.

This is a community tool. Game names and trademarks belong to their respective owners. Share only content you have permission to distribute.

