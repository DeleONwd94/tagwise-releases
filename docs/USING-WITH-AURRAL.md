# Using Tagwise with Aurral

[Aurral](https://docs.aurral.org/) downloads music (Soulseek, YouTube, torrents) and Tagwise identifies, fixes and organizes it. They work well together: Aurral brings the songs in, and Tagwise puts them in your library with the right name, tags, cover and lyrics. **We recommend the combination**, but only with the setup below. Without it, Aurral can delete files that Tagwise set aside.

Tested with Aurral 3.5.x and Tagwise 1.2.0.7. Folder names are the ones Tagwise 1.2.0.9 creates in English. Installations that already have `_Revisar` and `_Substituídas` keep using them.

## Why it needs care

Aurral manages everything **inside its own folder**. Three behaviours matter:

1. **It deletes MP3/M4A files to download them again as FLAC.** With automatic quality upgrades on in the quality profile, it looks for lossy files in its folder, downloads a better version and **deletes the old one**. This applies to every subfolder, including a `_Review` or `_Replaced` folder you created there.
2. **It deletes empty folders.** An `Inbox` folder inside Aurral's folder disappears when it becomes empty.
3. **Deleting a file it downloaded by hand makes it download the file again.** On its next scan it notices the file is gone and queues it again.

Folders marked **read-only** in Aurral are left alone: it reads them but never deletes or replaces anything there.

## Recommended setup

```
music/
├── Aurral/          ← Aurral's folder (downloads)
│   └── Inbox/       ← inbox: what you want to move into the library
├── _Review/         ← OUTSIDE Aurral
└── _Replaced/       ← OUTSIDE Aurral

Library/             ← Tagwise destination, OUTSIDE Aurral
```

### In Aurral
- [ ] **Library outside Aurral's folder**, and added as a **read-only folder**. Aurral then knows the song already exists (no re-download) and never touches it.
- [ ] **Do not enable the "organizer" plugin** (or any plugin that moves files). Tagwise does the organizing.
- [ ] **Source priority:** the **lower number runs first**. To get FLAC, put Soulseek before YouTube.
- [ ] If you use torrents: torrents without seeds stall and hold up Aurral's queue. Turn that source on only if you need it.
- [ ] To discard a downloaded song, use Aurral's own delete. Deleting the file by hand makes it download again.

### In Tagwise
- [ ] **Destination:** your library, outside Aurral.
- [ ] **Source / watched folder:** the `Inbox` inside Aurral, or Aurral's folder itself if you want to take everything.
- [ ] **Settings → "Folder for review and replaced"** (server mode, 1.2.0.7 or later): a folder **outside** Aurral. It holds `_Review` (songs that need you) and `_Replaced` (old versions replaced by FLAC). If left empty, they stay inside the watched folder, where Aurral can delete them.
- [ ] **Tagwise trash:** outside those folders (Tagwise refuses otherwise).

### On the server / NAS
- [ ] **Mount the parent folder** (`music/`) in both apps, not just `Inbox`. Since Aurral deletes empty folders, a folder mounted on its own can vanish. Mounting the parent also lets Aurral and Tagwise see the same paths.
- [ ] If `Inbox` must always exist, recreate it with a scheduled task (e.g. `mkdir -p` every 5 minutes).
- [ ] **Snapshots** (ZFS, Btrfs or backups) of Aurral's folder and the library. Tagwise never deletes music, but Aurral does, and a snapshot lets you go back.

## Day-to-day flow

1. Aurral downloads into its folder.
2. You move what you want to keep into `Inbox`.
3. Tagwise identifies, checks by sound and organizes into the library:
   - what is right goes to the library;
   - what is uncertain goes to `_Review`, outside Aurral;
   - when a real FLAC arrives for a song you have as MP3/M4A, it swaps them and the old one goes to `_Replaced`.
4. Because the library is read-only in Aurral, Aurral sees the song as already downloaded and does not fetch it again.

## Windows app or server mode

- **Windows:** organizing runs when you ask for it. Pick `Inbox` (a network folder works) as the source and your library as the destination. The same rules apply: library and review folders outside Aurral.
- **Server mode (Docker):** adds the automatic organizer, which watches `Inbox` on its own, and the review-folder setting. See the [Docker instructions](https://github.com/DeleONwd94/tagwise/blob/main/server/README.md).

## If something went missing

- Look in `_Review` and `_Replaced` first.
- Every Tagwise organize run can be undone with the **Undo** button on the organize task page.
- In Aurral, the server log (`aurral.log`) shows the quality upgrades.

<sub>Aurral, Soulseek and YouTube belong to their respective owners. Tagwise is not affiliated with these services.</sub>
