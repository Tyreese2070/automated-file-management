# Automated File Management

A small Python script that tidies a messy folder by moving each file into a subfolder for its type. It uses only the standard library, so there is nothing to install.

```text
Before                  After
Downloads/              Downloads/
├── backup.zip          ├── Archives/backup.zip
├── notes.txt           ├── Documents/notes.txt
├── photo.JPG           ├── Images/photo.JPG
├── script.py           ├── Scripts/script.py
└── song.mp3            └── Audio/song.mp3
```

## Run it

You need Python 3.

```bash
git clone https://github.com/Tyreese2070/automated-file-management.git
cd automated-file-management
python file-organisation.py
```

Enter the path of the folder to organise when asked:

```text
Enter path to a folder you want to organise: C:\Users\me\Downloads
Moved: backup.zip to Archives
Moved: notes.txt to Documents
Moved: photo.JPG to Images
```

> **Files are moved straight away and there is no undo.** If a subfolder already has a file with the same name, it is replaced. Try it on a copy first.

## Categories

| Folder | File types |
|---|---|
| Documents | .doc .docx .pdf .txt .xls .xlsx .csv .ppt .pptx |
| Images | .jpg .jpeg .png .gif .bmp .svg .tiff |
| Audio | .mp3 .wav .aac .flac |
| Video | .mp4 .avi .mkv .mov |
| Archives | .zip .rar .tar .gz .7z |
| Scripts | .py .sh .bat .js |
| Executables | .exe .bin .dll |
| Others | .iso .log .cfg .ini and anything not listed above |

To change them, edit `FILE_CATEGORIES` at the top of `file-organisation.py`.

## Good to know

- Only files directly inside the folder are moved. Existing subfolders are left alone.
- All eight category folders are created, even if some stay empty.
- Capital letters in file extensions do not matter.

## Licence

All rights reserved. The code is public to view, not open source. See [LICENSE](LICENSE).
