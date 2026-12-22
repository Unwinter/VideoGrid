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

## Switch languages

Starting with 1.0.2, click **EN** in the top toolbar for English or **RU** for Russian. Wait for the current operation to finish and queue any edits you want to keep. Confirm the restart. VideoGrid remembers your choice, queue and settings. Markers outside the queue are cleared on restart.

## Trim a video

1. Pick a grid from 3 × 3 to 7 × 8. The default grid is 4 × 4 unless you have saved another size. On startup, the largest files appear first.
2. Hover over a frame. Click an arrow to mark a cut up to the nearest marker or the edge of the video. Click the center to add or remove a marker.
3. Fine-tune the position with the wheel or the ±1, ±5 and ±10 second buttons. Red lines show what will be removed. Check the remaining duration.
4. Click **Cut marked sections**. Open **Queue** to review results, pause processing or remove a job.

| Mode | How it works |
| --- | --- |
| Smart Rendering | Copies compatible sections and re-encodes only the joins when possible. |
| Fast | Cuts at keyframes. The actual boundary may move. |
| Exact | Re-encodes the remaining video. This takes longer and can change file size and quality. |

Support depends on the container, codec, timestamps and extra tracks. For WMV, Smart can fall back to a suitable keyframe. For AVI, trimming the start is available for MPEG-4 Part 2 with MP3 audio or no audio. **These keyframe adjustments happen without confirmation** and can shorten or extend a cut. Check the job result for changes.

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
