# Photo/Video Organizer — Setup & Run Instructions

This runs **on your own computer**, directly against your photo folder. It does not upload your photos anywhere.

## 0. Back up first

Steps 1, 5, and 6 rename and move your original files. Before running anything, copy your entire photo folder somewhere safe (external drive, zip archive, cloud backup). This script is *not* the backup.

## 1. Install Python dependencies

Requires Python 3.9+.

```
pip install -r requirements.txt
```

`dlib` (used by `face_recognition`) can be slow/tricky to install on Windows:
- Easiest path: install [Anaconda/Miniconda](https://docs.conda.io/en/latest/miniconda.html), then `conda install -c conda-forge dlib` before `pip install face_recognition`.
- Alternative: install "Desktop development with C++" from the Visual Studio Build Tools, then `pip install dlib` should compile successfully.
- On Mac/Linux, `pip install dlib` usually works directly (make sure `cmake` is installed: `brew install cmake` or `apt install cmake`).

## 2. Install two external tools (both free, both optional but strongly recommended)

**exiftool** — reads accurate "date taken" metadata from photos and videos (far more reliable than file-modified-date, especially for videos and files copied between devices).
- Windows: download from https://exiftool.org, rename `exiftool(-k).exe` to `exiftool.exe`, and put it somewhere on your PATH.
- Mac: `brew install exiftool`
- Linux: `apt install libimage-exiftool-perl`

**ffmpeg** (includes `ffprobe`) — used to accurately measure video duration for step 4.
- Windows: download from https://ffmpeg.org/download.html and add the `bin` folder to your PATH.
- Mac: `brew install ffmpeg`
- Linux: `apt install ffmpeg`

If you skip these, the script still runs, using less-accurate fallbacks (file modified time, OpenCV frame count) — it will print a warning when it does this.

## 3. Gather reference photos for facial recognition (step 7)

Create a folder anywhere, e.g. `reference_faces/`, with one subfolder per person, containing 1-3 clear, front-facing, single-person photos of them:

```
reference_faces/
  Amanda/
    photo1.jpg
    photo2.jpg
  John/
    photo1.jpg
```

More reference photos per person (different angles/lighting) = better matches. You can skip this and set `RUN_STEP_7_FACE_RECOGNITION = False` if you don't want facial recognition yet.

## 4. Configure the script

Open `organize_photos.py` and edit the top **CONFIGURATION** section:

- `SOURCE_DIR` — your photo/video folder
- `REFERENCE_FACES_DIR` — the folder from step 3
- `BLUR_THRESHOLD` — default 100; lower = only flag very blurry photos, higher = flag more aggressively
- `MIN_VIDEO_SECONDS` — default 3
- `DRY_RUN` — **leave as `True` for your first run**

## 5. Run a dry run first

```
python organize_photos.py
```

With `DRY_RUN = True`, nothing is renamed, moved, or copied. Instead, a `_Logs` folder is created inside `SOURCE_DIR` with CSV files showing exactly what *would* happen:

- `1_rename_log.csv` — old name → new name
- `2_duplicates_log.csv` — which files are duplicates of which
- `3_blurry_log.csv` — blur score per photo
- `4_short_videos_log.csv` — duration per video
- `5_flagged_moves_log.csv` — what would move to `_Flagged`
- `6_date_sort_log.csv` — what would move to `_Sorted_By_Date`
- `7_face_recognition_log.csv` — what would be copied to `_People`

Open these in Excel and spot-check them. Adjust `BLUR_THRESHOLD` or `FACE_MATCH_TOLERANCE` and re-run the dry run if needed.

## 6. Run for real

Once the logs look right, set `DRY_RUN = False` and run again:

```
python organize_photos.py
```

## 7. Recommended: run step-by-step, not all at once

For 20,000 files, facial recognition (step 7) especially can take many hours on a normal laptop (video scanning is the slowest part). Rather than running everything in one shot, toggle the `RUN_STEP_*` flags at the top of the script to do one step at a time, confirm the result, then move to the next:

1. `RUN_STEP_1_RENAME = True`, everything else `False` → run, check `1_rename_log.csv`
2. `RUN_STEP_2_4_FLAG = True` only → run, check duplicate/blur/short-video logs
3. `RUN_STEP_5_MOVE_FLAGGED = True` only → run
4. `RUN_STEP_6_SORT_BY_DATE = True` only → run
5. `RUN_STEP_7_FACE_RECOGNITION = True` only → run last (slowest step)

The script saves progress to `_Logs/index.json` between steps, so this works cleanly, and re-running step 1 will skip files that are already correctly named.

## What ends up where

- `_Flagged/Duplicates`, `_Flagged/Blurry`, `_Flagged/ShortVideos` — moved out of the main set (a file that's both a duplicate and blurry is filed under Duplicates only, but both reasons are recorded in the log)
- `_Sorted_By_Date/YYYY-MM-DD/` — everything else, moved into date folders
- `_People/<Name>/` — **copies** (originals stay in `_Sorted_By_Date`) of any photo/video where that person's face was matched; a photo with two people gets copied into both folders

## Tuning notes

- **False "blurry" flags**: raise `BLUR_THRESHOLD`. Intentionally soft-focus/artistic shots and low-light photos often trigger this.
- **Face recognition missing people**: add more/better reference photos, or raise `FACE_MATCH_TOLERANCE` slightly (e.g. 0.65) — but this increases false matches.
- **HEIC photos**: OpenCV doesn't read HEIC natively, which affects blur detection and face recognition on iPhone photos. Install `pip install pillow-heif` and let me know if you want the script updated to use it — not included by default since it's an extra dependency.
