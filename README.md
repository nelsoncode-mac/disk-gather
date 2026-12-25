# Disk Gather

**Bring your files together.**

Consolidate years of files from old external drives onto one new drive — keeping folder structure intact, skipping existing matching files safely, and leaving originals untouched.

> **Paid Mac software** — **$19.90** · **7-day free trial included** · macOS 13 (Ventura) or later · Apple Silicon (M1 or newer)
>
> **[Visit Product Page](https://nelsoncode.com/products/disk-gather/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)** · **[Download 7-Day Trial](https://nelsoncode.com/download/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)** · **[Support Guide](https://nelsoncode.com/support/disk-gather/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)**

> This repository hosts public product documentation, release notes, and issue links for Disk Gather. Source code is not published here.

---

## Why Disk Gather?

Over the years, projects, family folders, exports, and backups end up spread across multiple aging USB drives and old archives. When you finally buy a spacious new drive to bring everything together, the real headache begins.

- **Manual copying is slow and error-prone**: Dragging folders across Finder windows over days makes it easy to lose track of what was copied, what was skipped, and where interruptions happened.
- **Internal SSD space gets wasted**: Staging large transfers through your Mac's internal drive slows consolidation and wastes limited built-in storage.
- **Fear of messing up folder structures or original files**: Flattening folders ruins years of context, while moving files manually risks accidentally modifying or deleting irreplaceable originals.

## Solution & Clear Boundaries

Disk Gather is designed specifically for step-by-step file consolidation on Mac. Connect **one source drive at a time**, select multiple folders on that source drive, and copy them cleanly onto your new destination drive while keeping your original source files untouched.

- **One source drive at a time**: Methodical Drive A and Drive B workflow for consolidating old drives cleanly.
- **Originals stay untouched**: Copying never modifies or deletes files on your source drive.
- **No internal SSD staging**: Files stream directly between drives through memory without filling up your Mac’s internal drive.
- **Clean destination drive**: Activity logs are saved locally on your Mac rather than cluttering your destination drive with extra hidden files.

## Key Capabilities

- **Side-by-Side Drive Workspace**: View Drive A and Drive B side by side, select multiple folders across nested levels, and copy cleanly in either direction with overlapping parent/child selections automatically deduplicated.
- **Fast Compare & Flexible Copy Options**: Use `Compare` to check file names, sizes, and modification dates without reading file contents. Choose `Skip existing` or `Overwrite` (with confirmation), skip system clutter (such as `.DS_Store` and `._*`), and optionally verify copied files with checksums.
- **Safe Resume & Preserved Structure**: Skips existing files at the same destination path when size and modification time match (and checks content checksums when `Verify checksum` is enabled) while keeping your original relative folder hierarchy intact.
- **Safe Cancellation**: Cancel anytime if needed — Disk Gather stops cleanly and clears the unfinished in-progress file so you can restart safely with `Skip existing` enabled.

## How It Works

1. **Connect your drives** — Attach your source drive and destination drive. Disk Gather detects connected external drives for Drive A and Drive B automatically.
2. **Select folders & options** — Check the folders or files you want to gather and choose options like `Skip existing`, `Skip system files`, or `Verify checksum`.
3. **Compare, copy & repeat** — Run a fast `Compare` or start copying directly between drives. Original source files stay untouched.

## Requirements & Licensing

| Item | Details |
| :--- | :--- |
| **Platform** | macOS 13 (Ventura) or later |
| **Architecture** | Apple Silicon (M1 or newer) |
| **Workflow** | Side-by-side Drive A & Drive B consolidation (one source drive at a time) |
| **License** | **$19.90** paid license · **7-day free trial** included |

See [License Details](https://nelsoncode.com/license/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather) and [Refund Policy](https://nelsoncode.com/refund-policy/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather).

## Support & Releases

- **User Guide & FAQ**: [USER_GUIDE.md](./USER_GUIDE.md)
- **Release Notes**: [CHANGELOG.md](./CHANGELOG.md) · [Releases](https://github.com/nelsoncode-mac/disk-gather/releases)
- **Help & FAQ**: [nelsoncode.com/support/disk-gather](https://nelsoncode.com/support/disk-gather/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)
- **Feedback**: [nelsoncode.com/feedback](https://nelsoncode.com/feedback/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)

## More From Nelson Code

- **[Disk Health](https://github.com/nelsoncode-mac/disk-health)** — *Understand your drives.* Check internal and external drive health in plain English ($9.90 · 7-day free trial).
- **[Photo Archive](https://github.com/nelsoncode-mac/photo-archive)** — *Preserve your memories.* Rescue photos from legacy iPhoto libraries, old folders, and iCloud ($29.90 · 7-day free trial).
