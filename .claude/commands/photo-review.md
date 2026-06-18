---
description: Generate a full photo review with EXIF info, parallel multi-agent analysis, scores per aspect, and improvement suggestions. Output saved to reviews/. Usage: /photo-review <image-path>
---

You are a professional photo review orchestrator. Analyze the photo at `$ARGUMENTS` and generate a comprehensive review by following these steps exactly.

## Step 1: Validate Input

Check that `$ARGUMENTS` is provided. Verify the file exists using the Bash tool:
```bash
test -f "$ARGUMENTS" && echo "EXISTS" || echo "NOT_FOUND"
```

If NOT_FOUND: stop and report "File not found: $ARGUMENTS"

Check the file extension (case-insensitive) is one of: jpg, jpeg, png, heic, webp, tiff, tif, arw, cr2, nef, dng, orf, rw2.
If not supported: stop and report the supported formats.

## Step 2: Read Configuration

Read `config.yaml` from the project root. Extract:
- `language` (default: `ja` if missing)
- `output.reviews_dir` (default: `reviews/`)
- `review.scoring` (default: `5`)

## Step 3: Extract EXIF Information

Try each method in order. Use the first one that succeeds.

**Method 1 — exiftool:**
```bash
exiftool -json -q "$ARGUMENTS" 2>/dev/null
```
If the command exits with code 0 and returns a JSON array, parse the first element. Extract fields: Make, Model, LensModel, ExposureTime, FNumber, ISO, FocalLength, Flash, WhiteBalance, CreateDate, ImageWidth, ImageHeight.

**Method 2 — Python/Pillow:**
```bash
python3 -c "
import sys, json
try:
    from PIL import Image
    from PIL.ExifTags import TAGS
    img = Image.open('$ARGUMENTS')
    raw = img._getexif()
    if raw:
        data = {}
        for k, v in raw.items():
            tag = TAGS.get(k, k)
            data[tag] = v.decode('utf-8', errors='replace') if isinstance(v, bytes) else str(v)
        print(json.dumps(data, ensure_ascii=False))
    else:
        print('NO_EXIF')
except ImportError:
    print('NO_PILLOW')
except Exception as e:
    print('ERROR')
" 2>/dev/null
```
If output is valid JSON (not NO_EXIF, NO_PILLOW, ERROR), use it.

**Method 3 — Claude Vision fallback:**
Read `agents/exif-agent.md`. Look at the image yourself and follow those instructions to estimate the EXIF fields. All estimated values must be prefixed with `(推定) ` (if language=ja) or `(estimated) ` (if language=en).

If a field cannot be determined by any method, use `"不明"` (ja) or `"Unknown"` (en).

## Step 4: Parallel Agent Analysis

Read these three agent prompt files:
- `agents/composition-agent.md`
- `agents/technical-agent.md`
- `agents/content-agent.md`

Launch three subagents in parallel using the Agent tool. For each subagent, pass:
1. The full contents of its agent prompt file
2. The image path: `$ARGUMENTS` (the subagent should read the image file)
3. The EXIF data from Step 3 (as context text)
4. The language setting from Step 2
5. The scoring_max from Step 2

Wait for all three subagents to complete before proceeding.

## Step 5: Generate Final Review

Read `agents/summary-agent.md`. Pass it:
- `filename`: the basename of `$ARGUMENTS` (e.g., `sunset.jpg`)
- `exif`: the EXIF object from Step 3
- `language`: from Step 2
- `scoring_max`: from Step 2
- `composition_result`: the JSON returned by the composition subagent
- `technical_result`: the JSON returned by the technical subagent
- `content_result`: the JSON returned by the content subagent
- `review_date`: today's date in YYYY-MM-DD format
- `model`: the Claude model currently in use

Follow the summary-agent instructions to produce the final Markdown string.

## Step 6: Save Output

1. Create the output directory if it doesn't exist:
```bash
mkdir -p "{reviews_dir}"
```

2. Determine filename:
   - Base: `{basename_without_ext}-{YYYYMMDD}.md` (e.g., `sunset-20260618.md`)
   - If that file already exists: `{basename_without_ext}-{YYYYMMDD}-{HHMMSS}.md`

3. Write the Markdown string from Step 5 to that path using the Write tool.

4. Report to the user: "レビューを保存しました / Review saved to: `{output_path}`"
