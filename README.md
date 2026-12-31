# FrameCue v0.1.0

Local SRT and WebVTT subtitle validation, conversion and explicit uniform timing offsets. Standalone functional CLI, not an audio analysis, transcription, translation, automatic alignment or subtitle generation system. It does not invent dialogue, lyrics, cue times or missing cue payloads. No network, paid services, GUI, visual branding, executable installer or external Python packages.

## Use

Python 3.10+; open a terminal in the extracted source directory.

```sh
python -m framecue --version
python -m framecue validate dialogue.srt
python -m framecue validate dialogue.vtt --report validation.json
python -m framecue convert dialogue.srt dialogue.vtt
python -m framecue convert dialogue.vtt dialogue.srt
python -m framecue offset dialogue.srt dialogue_shifted.srt --seconds=-1.250
python -m framecue convert dialogue.srt dialogue_shifted.vtt --offset=0.500
```

The file extension selects SRT or VTT (case-insensitive). Inputs are UTF-8 with or without BOM and LF/CRLF/CR newlines. Destination files are UTF-8 with LF, canonical timestamps and one blank separator, and **must not already exist**. Parents must exist. The tool never writes back to the original, overwrites any file, renames, sorts, deletes or clips cues. Validation is read-only; `--report` creates an optional new JSON file. Use the JSON diagnostic output to fix source issues explicitly in another tool.

### Validation

Diagnostics include malformed cue identifiers/timing, invalid minute/second fields, absent timing, non-positive duration, duplicate IDs, cues out of chronological order, empty cues, and overlapping time ranges (adjacent boundaries aren't overlap). For overlap, each later-starting cue that intersects an earlier cue gets an example diagnostic against the earlier cue with the farthest end. It is not a list of every overlapping pair. Cue order remains unchanged. A suspicious second timestamp line in a payload is reported as a possible missing blank separator; conversion refuses rather than silently dropping a cue or interpreting literal text as a new cue. Review the source in that unusual case.

### Conversion

SRT numeric cue IDs are retained in VTT. WebVTT numeric IDs stay numeric; missing IDs receive unused numeric IDs when converting to SRT. Conversion preserves all original valid cue text lines and timing exactly, except for an explicitly requested offset. It preserves VTT header annotations, NOTE/STYLE/REGION blocks, cue IDs and timing-line settings on same-format output. VTT-to-SRT refuses format-specific header metadata, NOTE/STYLE/REGION blocks, cue settings nonnumeric IDs or embedded timestamp markup unless the user explicitly supplies `--allow-format-loss`. The reported losses apply to unsupported format metadata only; cue payloads are never auto-cleansed. Player-specific HTML/CSS/voice markup or karaoke tags may render differently across formats: this release does not convert markup semantics.

It rejects invalid cue timings instead of repairing/dropping cues. The result is re-parsed before writing, and cue times/count/order/payloads are checked against expectations. It preserves overlap/empty-cue warnings without inserting guessed text or timing. Whitespace-only separator lines are canonicalized; original byte layout/line endings are not promised. Input text whitespace within cue payloads is preserved.

### Timing offset

`--seconds` or `--offset` is an explicit signed decimal value, up to three fractional digits (millisecond precision). Positive offsets delay every cue; negative offsets advance every cue. Both in/out timestamps are shifted by the same amount; no duration changes, scaling, clipping or frame/fps interpretation. If any cue would begin before zero, the whole output is refused. Offsets on WebVTT with embedded cue timestamps (karaoke-style tags) or `X-TIMESTAMP-MAP` are refused to prevent partial/inconsistent retiming. Do not expect automatic audio/video synchronization.

### Exit codes

- `0`: validation clean, or converted successfully without warnings or metadata loss.
- `1`: validation found diagnostics; or output created with warnings/explicitly permitted format metadata loss. Check JSON.
- `2`: invalid input, validation errors prevent conversion, unsafe overwrite/offset, conversion refused, or I/O error. No existing file changed. A write failure may leave a new partial output; use a fresh filename.
- `130`: interrupted.

This is a practical block/timestamp validator, not a full WebVTT CSS/region/HTML/formatting specification validator. Standard UTF-8 SRT/VTT supported; nonstandard SRT timing settings, non-UTF-8 files and invalid syntax are refused rather than guessed. Long-runtime timestamps (including >24h) use milliseconds exactly. Files are loaded into memory; not a live subtitle stream processor.

## Test

```sh
python -m unittest discover -s tests -v
```

Tests use only original synthetic subtitle text (no songs, existing films or user material). Windows/Ubuntu Python 3.10/3.12 CI configuration included; hosted CI and platform testing are not claimed from local results.

Copyright © 2027 Kruthik Rathod. No open-source licence has been granted in this package. Public visibility alone does not grant redistribution rights.
