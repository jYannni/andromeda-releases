<!-- sparkle-sign-warning:
IMPORTANT: This file was signed by Sparkle. Any modifications to this file requires updating signatures in appcasts that reference this file! This will involve re-running generate_appcast or sign_update.
-->
## Fixed

- Hover over the info icon to read the shared disk space note. The icons, Show in Finder buttons, and Review move to cloud buttons line up across large-item rows.
- What changed? now groups items under What used more space and What used less space.
- GitHub sign-in returns to the Andromeda build that started it when multiple copies are installed.
- Centered the download glyph inside the blue update button in both sidebar layouts.
- GitHub Check Health scans large project folders without a file-count limit and fetches individual GitHub subtrees when a recursive listing is incomplete.
- Open System Settings takes you directly to Full Disk Access. Drag the Andromeda icon from the floating panel into the app list.
- Choose writable local folders outside your home folder. Google Drive’s My Drive is recognized when selected through macOS’s alternate startup disk path. Offline AI can use already downloaded files from recognized sync folders when copying to a local destination.

## Added

- Connect GitHub from the sidebar through GitHub’s browser authorization, choose the repositories Andromeda can read, and link a repository to a local folder. Check which files are recoverable and include external archives when you want to compare them.
- Use Archive & Remove in GitHub to verify a whole project on a separate APFS (Encrypted) drive, then move the original on your Mac or an external drive to Trash.
- Review Project explains what to push, preserve, or review for cleanup using verified Git and file evidence and an optional local Ollama model.
- Organise Google Drive folders with Metadata only or Read file contents using local Ollama. Import a Google Desktop OAuth client for each mode, preview the changes, then apply or undo the moves.
- The menu bar dropdown shows the Trash total when Trash contains items. Above 2 GB, a separate announcement offers Ignore and Empty. More than five items appear in a scrollable list. Empty permanently deletes the reviewed items in one click.
- Draft Organize rules in plain language. Settings accepts downloaded MLX folders, GGUF files, and installed Ollama models. Inference runs offline.
- Opt in to document excerpts from Word documents and PDFs, including scanned PDFs. Review files from multiple drives in one plan or copy matches to a shared local folder.
- The bundled local MCP server drafts rules for one or more approved folders.
- Deep Scan proposes a folder hierarchy across your Mac and connected drives. Choose destinations directly under Home or a writable drive, select individual files, and review exact source and destination paths before applying.
- Deep Scan checks the paths it can identify in scripts registered with Folder Automation and flags conflicts before applying changes.

## Changed

- The GitHub tab shows linked projects separately from repositories that still need a folder.
- GitHub project and Check Health headers respond across the full row. Expanded details are indented, and long file lists scroll within the project.
