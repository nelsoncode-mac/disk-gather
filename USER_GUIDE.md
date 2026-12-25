# Disk Gather User Guide

## Overview

**Disk Gather** is a macOS utility for consolidating files between two external drives side by side — keeping folder structures intact, avoiding internal SSD staging, and leaving original source files untouched during copy.

Learn more at [nelsoncode.com/products/disk-gather/](https://nelsoncode.com/products/disk-gather/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather).

## Getting Started

1. **Connect your drives** — Attach your source and destination drives to your Mac. Disk Gather automatically detects mounted external drives for **Drive A** and **Drive B**. Click the refresh button if you attach a drive while the app is open.
2. **Browse and select items** — Expand folders lazily to choose specific subfolders or files across nested levels. Use **Select All** or **Clear** in either pane to adjust selections quickly. Overlapping parent and child selections are automatically deduplicated so items are copied only once.
3. **Choose copy options** — In the right pane:
   - **If exists**: Choose **Skip existing** (recommended for resuming interrupted transfers) or **Overwrite** (requires confirmation).
   - **Skip system files**: Automatically omits hidden clutter such as `.DS_Store` and `._*`.
   - **Verify checksum**: Optionally verifies copied files after writing and removes the destination file if a mismatch occurs.
4. **Compare or copy** — Click **Compare** to inspect metadata differences (name, size, and modification date) without reading full file contents, or click **Copy to B** / **Copy to A** to confirm and start transferring. Click **Stop** anytime to cancel safely.

## What It Does / What It Does Not Do

**What It Does**
- Copies selected folders and files in either direction between **Drive A** and **Drive B** while preserving relative folder hierarchy.
- Automatically deduplicates overlapping parent/child selections in the folder tree.
- Compares drives or selected items by metadata (name, size, and modification date) without reading full file contents.
- Streams files sequentially through a bounded memory buffer with no internal SSD staging.
- Stores detailed activity logs locally on your Mac instead of writing extra files to your destination drive.

**What It Does Not Do**
- Does not modify or delete source files during a copy operation (an explicit **Trash** button with confirmation is available if you intentionally want to move selected items to the recoverable Finder Trash).
- Does not perform global content deduplication across unrelated folders with different relative paths.
- Does not automatically mirror deletions between drives.
- Does not upload your files, folder listings, or logs to any cloud service.
- Does not guarantee recovery from physically failing or unreadable drives.

## Tips & Troubleshooting

- **Overlapping paths blocked**: If Drive A and Drive B point to the same folder or one is nested inside the other, copying is blocked to prevent infinite recursion. Choose two separate paths or drives.
- **Check free space**: Ensure the destination drive has at least 512 MiB of free reserve space. The status bar highlights selections that exceed available destination space.
- **Targeted comparison**: When items are selected on both drives, **Compare** compares those selections directly. When only one side is selected, it compares by relative path against the other drive.
- **Open folders and logs quickly**: Click **Finder** in Drive A or Drive B to reveal that folder in Finder. Open **Tools → View Latest Log** or **Open Logs Folder** to review complete transfer summaries.
- **Check for updates**: Choose **Disk Gather → Check for Updates…** in the menu bar to check for newer releases.

## Frequently Asked Questions (FAQ)

**Q: Does copying alter or remove files on my source drive?**
A: No. Copy operations only read from the source drive and write to the destination drive.

**Q: Does Disk Gather fill up my Mac's internal SSD?**
A: No. Files stream directly between the source and destination drives through memory without creating staging files on your internal SSD.

**Q: How does Skip existing decide what to skip?**
A: It skips files that already exist at the same relative destination path with matching file size and modification time. When **Verify checksum** is enabled, it also checks content checksums.

**Q: Can I resume after stopping a copy?**
A: Yes. When canceled, Disk Gather cleans up the unfinished in-progress file while keeping completed files on disk. Restart with **Skip existing** enabled to continue.

**Q: What languages are supported?**
A: Disk Gather follows your macOS system language and supports both English and Simplified Chinese.

## 7-Day Free Trial & License Activation

Disk Gather is **paid Mac software ($19.90)** with a **7-day free trial included**.

1. **Start your trial**: Open Disk Gather while connected to the internet once to start your 7-day free trial automatically. All features are unlocked during the trial.
2. **Open the License window**: Click **Disk Gather → License…** in the menu bar, or click the status badge (`Trial · X days left`, `Trial expired`, or `Licensed`) in the bottom-right footer.
3. **Activate a paid license**: Paste your license key (prefix `NC-DG-`) and click **Activate**. Spaces and dash variations are normalized automatically.
4. **Use offline**: After initial trial verification or license activation, Disk Gather continues working offline on this Mac. No restart is required after activation.

## More Help

- **Support & Guides**: [nelsoncode.com/support/disk-gather/](https://nelsoncode.com/support/disk-gather/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)
- **Send Feedback**: [nelsoncode.com/feedback/](https://nelsoncode.com/feedback/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)
- **License Terms**: [nelsoncode.com/license/](https://nelsoncode.com/license/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)
- **Refund Policy**: [nelsoncode.com/refund-policy/](https://nelsoncode.com/refund-policy/?utm_source=github&utm_medium=repo&utm_campaign=disk-gather)
