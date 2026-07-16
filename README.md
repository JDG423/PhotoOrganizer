# PhotoOrganizer

Two scripts, meant to run in order on your Windows PC.

## 1. Install Python
If you don't already have it: download from python.org (check "Add to PATH" during install).

## 2. Install dependencies
Open PowerShell in this folder and run:

```
pip install pillow imagehash opencv-python piexif tqdm deepface tensorflow
```

`deepface` + `tensorflow` are only needed for the face-grouping script and are the
largest install (~1-2 GB). Skip them if you only want dedup/blur/sort for now.

## 3. Step one: dedupe, flag blur, sort by date

```
python organize_photos.py --source "C:\Photos\AllPhotos" --dest "C:\Photos\Sorted" --dry-run
```

Run with `--dry-run` first to see counts without touching files. Drop `--dry-run`
once you're happy, and add `--move` if you want files moved instead of copied
(copy is safer -- your originals stay put).

## 4. Step two: group photos of your kids

Create a small reference folder first:

```
known_faces/
    Emma/
        photo1.jpg
        photo2.jpg
    Noah/
        photo1.jpg
        photo2.jpg
```

2-4 clear, front-facing photos per kid is plenty. Then run:

```
python group_faces.py --known "C:\Photos\known_faces" --source "C:\Photos\Sorted" --dest "C:\Photos\Grouped_By_Person" --dry-run
```

This is the slow step on a big library (CPU-only, roughly 0.5-2 sec per photo per
person) -- run it overnight for a large collection. Drop `--dry-run` once the log
looks right.

## Tips
- Run organize_photos.py first, then point group_faces.py at the `Sorted` folder
  so you're not also scanning duplicates/blurry shots.
- Everything is copy-based by default -- nothing gets deleted from your original
  library until you manually clean it up afterward.
- Check `duplicates_log.csv` and `face_match_log.csv` before trusting the results
  on a first run; adjust `--hash-distance` / `--threshold` if you see too many
  false positives or missed matches.
