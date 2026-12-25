[Русский](README.md) · **English**

![VideoGrid — preview and trim videos frame by frame](assets/banner-en.png)

[![Download VideoGrid.exe](https://img.shields.io/badge/Download-VideoGrid.exe-1674d1?style=for-the-badge)](https://github.com/Unwinter/VideoGrid/releases/latest/download/VideoGrid.exe)
[![Latest release](https://img.shields.io/github/v/release/Unwinter/VideoGrid?style=for-the-badge)](https://github.com/Unwinter/VideoGrid/releases/latest)

# VideoGrid for Windows x64

Select a video to see a grid of evenly spaced frames from the entire clip. Mark sections to remove and move on to the next file while edits run in the background.

**Try your first edit on a copy.** After verifying the result, VideoGrid replaces the file at its original path and tries to move the original to the Recycle Bin. If that fails, check the job result for a backup next to the video.

## Get started

1. [Download VideoGrid.exe](https://github.com/Unwinter/VideoGrid/releases/latest/download/VideoGrid.exe) and save it in a writable folder. Python is already bundled.
2. For all editing modes, install [FFmpeg](https://ffmpeg.org/download.html) and add the folder containing `ffmpeg.exe` and `ffprobe.exe` to PATH.
3. Launch VideoGrid. Choose a folder or paste its path into the address bar.

To verify the download, run `Get-FileHash .\VideoGrid.exe -Algorithm SHA256` in PowerShell and compare the result with [SHA256SUMS.txt](https://github.com/Unwinter/VideoGrid/releases/latest/download/SHA256SUMS.txt).

## Playback and file menu

Press Enter in the video list or frame grid to open the video in your default player. Ctrl+Enter opens the containing folder in Explorer with the file selected. Right-click for both commands and Delete file. This menu command recycles only the targeted file, even in a multiple selection. The Delete key in the file list still recycles the entire selection.

## Pinned folders

Downloads is pinned by default. Open a folder and click ☆ Pin, or Ctrl-select several folders, right-click and choose Pin to top. Click a shortcut to open the folder. Delete on a shortcut only unpins it. Use the arrow beside FOLDERS to collapse the list. Shortcuts and the collapsed state persist across restarts.

## Switch languages

Click **EN** in the top toolbar for English or **RU** for Russian. Starting with 1.0.4, the interface switches immediately in the same window. Your selection and markers stay in place, active edits continue, and VideoGrid remembers your language.

## Trim a video

1. Pick a grid from 3 × 3 to 7 × 8. The default grid is 4 × 4 unless you have saved another size. On startup, the largest files appear first.
2. Hover over a frame. Click an arrow to mark a cut up to the nearest marker or the edge of the video. Click the center to add or remove a marker.
3. Fine-tune the position with the wheel or the ±1, ±5 and ±10 second buttons. Red lines show what will be removed. Check the remaining duration.
4. Click **Cut marked sections**. Open **Queue** to review results, pause processing or remove a job.

| Mode | How it works |
| --- | --- |
| Smart Rendering 2.0 | Copies compatible sections and re-encodes only the joins when possible. |
| Fast | Cuts at keyframes. The actual boundary may move. |
| Exact | Re-encodes the remaining video. This takes longer and can change file size and quality. |

### WMV and AVI

Smart re-encodes only the regions around cuts for compatible WMV1 and WMV2 without B-frames and constant-rate MPEG-4 Part 2 AVI with MP3 or no audio. Support depends on headers, timestamps and keyframe placement. Incompatible AVI files are left untouched.

In Smart mode, when an exact WMV join is unavailable, VideoGrid automatically starts the retained segment at the nearest usable keyframe. The cut may move several seconds earlier or later. The queue reports the actual offset. For frame accuracy, select Exact before editing. Full WMV2 encoding may change quality and file size. Fast mode for AVI supports trimming the beginning.

When joining multiple WMV sections with a single supported mono or stereo WMA Pro track, VideoGrid copies the video and converts audio to WMA 2. Audio quality and file size may change. A single continuous section keeps WMA Pro audio.

## Smart Rendering 2.0

For compatible H.264 and HEVC files in MP4, MOV, M4V and MKV containers, VideoGrid verifies frame counts, video timestamps and audio packets. It also checks audio decoding at the start, near cuts and at the end. Verification reads the finished file again, which can add time on slow drives or large files.

If verification fails, VideoGrid can retry twice with the same markers. It first rebuilds decode timestamps. It can then expand the re-encoded region around joins when suitable keyframes are available. The stage indicator shows the retry number. If Smart fails, the original stays intact. Switching to a full re-encode in Exact mode requires confirmation.

AV1, WMV and AVI use separate editing paths. Sync checks use the source timestamps and cannot repair pre-existing lip-sync issues.

## Shortcuts

| Keys | Action |
| --- | --- |
| F1 | Show keyboard shortcuts |
| Ctrl + L / Ctrl + F | Focus the address bar / search by name |
| Ctrl + A | Select all visible files |
| Ctrl / Shift + click | Toggle selection / select a range |
| Del | Recycle selected files immediately. Folders require confirmation. |
| Ctrl / Shift + wheel | Move a marker by 24 / 48 frames |
| `\` | Queue the edit |
| Esc | Clear markers or close help |

## Sessions and updates

VideoGrid stores the last folder, grid, panel sizes, appearance, language and unfinished queue in `%LOCALAPPDATA%\VideoGrid`. Failed jobs may retry on startup. Session savings include cuts and deleted files. Files in the Recycle Bin still use disk space.

Click **Updates** (**Version** in narrow windows) to check GitHub, review changes and download a release. In the Russian 1.0.1 interface these buttons are **Обновления** and **Версия**. VideoGrid verifies the file size and SHA-256. Pause the queue, wait for the current job to finish, then click **Install** and confirm the restart. The previous executable stays beside the app as a `.bak` file. For 1.0.0, close VideoGrid and replace the EXE manually once.
