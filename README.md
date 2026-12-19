# SCRIPTORIUM

An unofficial offline dialogue and localisation editor for Warhammer 40,000: Rogue Trader. Browse the script by folder, follow possible replies, compare edits and export a standalone text mod.

## Getting started

1. Open [Scriptorium.html](./Scriptorium.html) on GitHub and click **Download raw file**. Alternatively, download the repository ZIP and extract it.
2. Open the saved HTML in a current desktop browser. Chrome, Brave or Edge are good starting points. No server, extensions, build tools or packages are required.
3. Click **Choose Rogue Trader folder** and select the installation root containing both `Modding` and `WH40KRT_Data`. If your browser does not support direct folder access, use the alternative folder picker.
4. Let the first scan finish. Scriptorium reads the local modding archive in chunks and loads English plus available translations. Leave **Remember this index** checked to reuse the results in the same browser.

The installation must contain `Modding/WhRtModificationTemplate.tar` and `WH40KRT_Data/StreamingAssets/Localization/enGB.json`. Additional languages are loaded from that same localisation directory. After a game update, select **Game folder** and index the installation again.

## Finding and editing lines

- Search by text, folder, string ID or available speaker identifier. Use **Show folder** to see a result in context.
- **Dialogue links** show possible previous and next lines. Checks, conditions, sequences and shared strings can produce alternatives. Scriptorium does not evaluate save data or simulate cutscenes. A shared ID affects every scene using it.
- Edit in **Game tags preview**. Use **String display style** to inspect male and female variants. These previews are read-only. **String comparison** turns highlights on and off.
- Drag a brass divider to resize adjacent panes. The arrow keys work when the divider has focus. Double-click to reset the widths.
- Enable **Translation mode** and choose a language. The translation appears beside the English fields when space permits, or underneath on smaller displays. The translation is manual. Missing references are labelled.
- Native spellcheck depends on installed browser dictionaries and settings. The editor also offers limited offline writing hints. Check formatting tags and intended character voice before accepting any suggestion.

## Import, save and export

Use **Import / Open** to merge a mod’s localisation JSON or reopen a project. Check the language before importing. The **Imported** tab includes unchanged lines. **Edited** shows actual changes across languages. Unknown IDs appear under **Unmapped**.

**Save project as a file** or **Ctrl+S** downloads a portable project backup. Opening a project restores its metadata and edits. The editor accepts earlier Librarium project files. Browser drafts are best effort, so keep separate backups.

Set a unique folder name, display name, author, version and description under **Mod details**. **Export mod** creates a ZIP with an Owlcat manifest, settings, folder structure and one file per changed language. You can also download a single localisation JSON. Original lines that match the loaded reference are omitted. If a translation reference is missing, supplied translations count as edits.

Extract the mod folder into your Owlcat modifications directory and enable it with your mod manager. Keep your original game files intact.

## Privacy and distribution

The source is the self-contained HTML file. The repository includes no game dialogue, extracted indexes, artwork, binaries or third-party libraries. The editor reads files locally and makes no network requests. Some browsers call folder selection “Upload” even when a local page reads the files. Your browser’s own writing services and extensions are controlled separately.

With index caching enabled, a compressed copy of the parsed text and links is stored in this browser’s IndexedDB. **Game folder → Clear index** removes that cache. The current session stays usable until closed. Drafts and layout preferences use local storage. Browser storage may be cleared or unavailable, especially in private windows.

This is a community tool. Game names and trademarks belong to their respective owners. Share only content you have permission to distribute.

