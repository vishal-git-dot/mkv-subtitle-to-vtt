# MKV Subtitle Extractor to WebVTT

Extract text subtitle tracks from Matroska (`.mkv`) video files and convert them into **WebVTT (`.vtt`)** files using FFmpeg. The notebooks are designed for Google Colab with video files stored in Google Drive, including large files that you do not want to copy into the Colab runtime.

## Repository contents

| Notebook | What it does |
|---|---|
| `mkv-subtitle-extractor-english-to-vtt.ipynb` | Extracts English subtitle tracks by default. It recognizes common English language tags (`eng` / `en`) and track titles containing `English`. It also supports manual stream selection and an all-language mode. |
| `mkv-subtitle-extractor-all-text-tracks-to-vtt.ipynb` | Extracts all supported text subtitle tracks found in each MKV and converts them to WebVTT. |

Both notebooks can optionally keep the intermediate/extracted SubRip (`.srt`) files alongside the `.vtt` files.

## Features

- Finds `.mkv` files in a selected Google Drive folder.
- Optionally searches subfolders or processes only explicitly listed files.
- Uses `ffprobe` to inspect subtitle streams and their metadata.
- Uses FFmpeg to extract selected text subtitle streams.
- Converts extracted SRT subtitles to WebVTT.
- Creates language-suffixed output names, such as `Example.Movie.en.vtt`.
- Can keep or remove the SRT files after conversion.
- Avoids overwriting existing VTT files by default.
- Extracts all selected tracks for a video in one FFmpeg pass.
- Does not re-encode the video or intentionally copy the full MKV into Colab storage.

## Requirements

- A Google account with access to Google Colab and Google Drive.
- A Google Drive folder containing `.mkv` files.
- FFmpeg and `ffprobe` (the first notebook setup section installs them if they are missing).
- A modern browser and an active Colab runtime.

No GPU is required.

## Quick start

1. Open the notebook you want to use in Google Colab. You can upload the `.ipynb` file to Colab or open it from your GitHub repository.
2. Run the **Install / verify FFmpeg** section.
3. Run the **Mount Google Drive** section and approve Google's access prompt.
4. In the settings cell, change `VIDEO_FOLDER` to the folder that contains your MKV files. For example:

   ```python
   VIDEO_FOLDER = Path("/content/drive/MyDrive/YourVideoFolder")
   ```

   Replace `YourVideoFolder` with your actual folder name. The repository intentionally uses a placeholder path; do not commit your personal Drive path.
5. Review the extraction options, then run the remaining cells in order.
6. Check the run summary and find the generated `.vtt` files beside the source MKV files in Google Drive.

## Configuration

The settings cell in each notebook contains the main options:

| Setting | Purpose |
|---|---|
| `VIDEO_FOLDER` | Google Drive folder containing the MKV files. Set this to your own folder in Colab. |
| `INCLUDE_SUBFOLDERS` | `True` searches recursively; `False` searches only the selected folder. |
| `VIDEO_FILE_NAMES` | Empty list processes every discovered MKV. Otherwise, provide paths relative to `VIDEO_FOLDER`. |
| `SAVE_SRT_FILES` | `True` keeps extracted `.srt` files as well as `.vtt`; `False` keeps only `.vtt`. |
| `OVERWRITE_EXISTING` | `False` protects existing VTT files; `True` allows them to be replaced. |

### English notebook options

The English-focused notebook also provides:

- `SUBTITLE_MODE = "english"` — recommended default; selects English tracks using language tags and track titles.
- `SUBTITLE_MODE = "all"` — selects all supported text subtitle tracks.
- `SUBTITLE_MODE = "manual"` — selects only stream indexes listed in `MANUAL_STREAM_SELECTION`.
- `MANUAL_STREAM_SELECTION` — maps a video filename (or relative path) to FFprobe stream indexes and output language suffixes.

Example manual selection:

```python
MANUAL_STREAM_SELECTION = {
    "Example.Movie.mkv": {
        4: "en"
    }
}
```

Use the **FFprobe stream index** shown by the notebook, not the track's position in a media player. Manual selection is useful when a subtitle track has missing or inaccurate language metadata.

## Output naming

Generated subtitle files are saved in the same folder as their source MKV. The language suffix is based on the detected or manually supplied language code.

```text
YourVideoFolder/
├── Example.Movie.mkv
├── Example.Movie.en.srt
├── Example.Movie.en.vtt
├── Example.Movie.ml.srt
└── Example.Movie.ml.vtt
```

If `SAVE_SRT_FILES = False`, only the `.vtt` outputs are retained.

## Large video files and performance

The notebooks are intended to avoid copying a large MKV into the Colab runtime. FFmpeg reads the source video from the mounted Google Drive path and extracts subtitle streams; the video is not re-encoded.

A large MKV can still take time to process. FFmpeg may need to read a substantial portion of the container to locate subtitle packets, and performance depends on Google Drive I/O and the available Colab runtime. Colab sessions can disconnect or time out, and runtime resources are not guaranteed.

For very large files:

- Keep `VIDEO_FOLDER` pointed at the mounted Drive location.
- Avoid `files.upload()` for large MKV files.
- Ensure the source file remains available throughout processing.
- If mounted Drive I/O fails, retry later or consider running the notebook with a local runtime and locally stored media.

## Supported subtitles and limitations

The notebooks convert supported **text-based** subtitle formats to SRT and then WebVTT. Bitmap/image subtitle formats such as PGS, VobSub/DVD subtitles, and similar image-based tracks cannot be converted directly into text VTT by this workflow. They are skipped and reported; OCR would be required to turn image subtitles into text.

The notebooks rely on FFmpeg/ffprobe's ability to read the source container and subtitle codec. Some unusual subtitle formats or malformed files may fail or produce output that needs checking in a media player.

## Troubleshooting

- **No MKV files found:** Check `VIDEO_FOLDER`, spelling, Drive mount status, and whether the files have the `.mkv` extension.
- **A file is missing from the selected list:** If `VIDEO_FILE_NAMES` is non-empty, confirm every entry is a path relative to `VIDEO_FOLDER`.
- **English track not selected:** Check the printed stream metadata. If the language tag/title is missing or incorrect, use `SUBTITLE_MODE = "manual"` and add its FFprobe stream index to `MANUAL_STREAM_SELECTION`.
- **Existing VTT is skipped:** This is expected when `OVERWRITE_EXISTING = False`. Set it to `True` only if you intend to replace existing outputs.
- **Bitmap subtitles are skipped:** This is expected; image-based subtitle streams need OCR.
- **Google Drive I/O or Colab timeout:** Retry, use a more stable runtime, or consider a local runtime. See the [Google Colab FAQ](https://research.google.com/colaboratory/faq.html).

## Privacy and safe publishing

Before publishing your own changes, keep personal information and media-specific data out of the repository:

- Do not commit personal Google Drive paths, account names, access tokens, credentials, or private file names.
- Keep `VIDEO_FOLDER` as a placeholder in committed notebooks; set your real path only in your local/Colab working copy.
- Do not commit extracted subtitles or copyrighted media unless you have the rights and permission to distribute them.
- The notebooks in this repository have had execution outputs cleared and the Drive folder path replaced with a placeholder. Review future edits before pushing.

## Legal note

Use this project only with media and subtitle content that you own or are authorized to process. You are responsible for complying with applicable copyright, licensing, and platform terms.

## License

No license has been specified. Until you add a `LICENSE` file, others do not automatically receive permission to reuse, modify, or redistribute this repository's code. Choose a license before making the project public if you want to grant reuse rights.
