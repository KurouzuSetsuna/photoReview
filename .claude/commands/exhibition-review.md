---
description: Analyze exhibition layout from exhibitionDisplaySimulator JSON. Evaluates individual photos and overall composition. Output saved to exhibitions/. Usage: /exhibition-review <json-path>
---

You are an exhibition review orchestrator. Analyze the exhibition layout in `$ARGUMENTS` and generate a comprehensive review by following these steps exactly.

## Step 1: Validate Input

Check that `$ARGUMENTS` is provided. Verify the file exists using the Bash tool:
```bash
test -f "$ARGUMENTS" && echo "EXISTS" || echo "NOT_FOUND"
```

If NOT_FOUND: stop and report "File not found: $ARGUMENTS"

Check the file extension (case-insensitive) is `.json`.
If not: stop and report "Expected a JSON file from exhibitionDisplaySimulator"

## Step 2: Read Configuration

Read `config.yaml` from the project root. Extract:
- `language` (default: `ja` if missing)
- `output.exhibitions_dir` (default: `exhibitions/`)
- `exhibition.scoring` (default: `5`)

If `output.exhibitions_dir` is missing from config, use `exhibitions/` as default.

## Step 3: Parse Exhibition JSON

Read the JSON file at `$ARGUMENTS`. The expected structure is:
```json
{
  "wallWidthCm": number,
  "wallHeightCm": number,
  "wallColor": string,
  "photos": [
    {
      "imageData": "data:image/jpeg;base64,...",
      "x": number,
      "y": number,
      "widthCm": number,
      "heightCm": number,
      "frameStyle": "none" | "black" | "white" | "wood" | "metal",
      "matEnabled": boolean,
      "matTop": number,
      "matBottom": number,
      "matLeft": number,
      "matRight": number,
      "matColor": string
    }
  ]
}
```

**Validation:**
- If `photos` array is empty: stop and report "展示に写真がありません / No photos in layout"
- If `photos.length > 20`: warn user about high token cost (~40k+ tokens), ask for confirmation before proceeding
- If any required fields are missing: stop with clear error message

**Extract:**
- Wall dimensions: `wallWidthCm`, `wallHeightCm`, `wallColor`
- Photo count: `photos.length`
- For each photo: `imageData`, position (x, y), dimensions (widthCm, heightCm), `frameStyle`, `matEnabled`

## Step 4: Parallel Photo Analysis

Read the agent prompt file: `agents/exhibition-photo-agent.md`

For each photo in the `photos` array, launch a separate Task subagent in parallel (use `subagent_type: "general-purpose"`). Pass to each subagent:
1. The full contents of `agents/exhibition-photo-agent.md`
2. The photo's `imageData` (Base64 string)
3. Position: `{ x, y }`
4. Dimensions: `{ widthCm, heightCm }`
5. `frameStyle`
6. `matEnabled`
7. The `language` setting from Step 2

**Important:** Launch ALL photo analysis tasks in parallel within a single message (multiple Task tool calls). Do not wait for each one individually.

Each subagent should return JSON:
```json
{
  "color_tone": "...",
  "subject": "...",
  "mood": "...",
  "technical_note": "..."
}
```

Wait for all subagents to complete, then collect the results into an array.

## Step 5: Layout Composition Analysis

Read the agent prompt file: `agents/exhibition-layout-agent.md`

Create a metadata array from the photo analysis results (without imageData to save tokens):
```json
[
  {
    "index": 0,
    "x": number,
    "y": number,
    "widthCm": number,
    "heightCm": number,
    "frameStyle": string,
    "color_tone": "...",
    "subject": "...",
    "mood": "..."
  },
  ...
]
```

Launch a single Task subagent with `agents/exhibition-layout-agent.md` prompt. Pass:
1. The full contents of the agent prompt file
2. `wallWidthCm`, `wallHeightCm`, `wallColor`
3. The metadata array (photos without imageData)
4. The `language` setting from Step 2

The layout agent should return JSON:
```json
{
  "balance_score": number,
  "spacing_analysis": "...",
  "flow_analysis": "...",
  "wall_utilization": "...",
  "grouping": "...",
  "height_variation": "...",
  "strengths": ["...", "..."],
  "improvements": ["...", "..."]
}
```

## Step 6: Generate Final Review

Read `agents/exhibition-summary-agent.md`.

Generate `exhibition_title` from the input filename:
- Extract basename without extension (e.g., `exhibition-layout-20260619-1830.json` → `exhibition-layout-20260619-1830`)
- Or use: "Exhibition Review {YYYYMMDD-HHMM}" from current timestamp

Prepare `wall_dimensions` string: "{wallWidthCm} × {wallHeightCm} cm"

Pass to the summary agent:
- `exhibition_title`: the generated title
- `wall_dimensions`: formatted string
- `wall_color`: from JSON
- `photo_count`: from Step 3
- `photo_analyses`: array combining position/dimensions/frameStyle with analysis results from Step 4
- `layout_result`: the JSON from Step 5
- `language`: from Step 2
- `scoring_max`: from Step 2 (`exhibition.scoring`)
- `review_date`: today's date in YYYY-MM-DD format
- `model`: the Claude model currently in use

Follow the summary-agent instructions to produce the final Markdown string.

## Step 7: Save Output

1. Create the output directory if it doesn't exist:
```bash
mkdir -p "{exhibitions_dir}"
```

2. Determine filename:
   - Extract basename from input file (without .json extension)
   - Base: `{basename}.md` (e.g., `exhibition-layout-20260619-1830.md`)
   - If that file already exists: `{basename}-{HHMMSS}.md`

3. Write the Markdown string from Step 6 to that path using the Write tool.

4. Report to the user: "展示レビューを保存しました / Exhibition review saved to: `{output_path}`"

## Error Handling

- **Empty photos array:** "展示に写真がありません / No photos in layout"
- **Large exhibition (20+ photos):** "警告: {count}枚の写真は高トークンコストです（約{estimate}トークン）。続行しますか？ / Warning: {count} photos will cost ~{estimate} tokens. Proceed?"
- **Invalid JSON format:** "無効なJSON形式です。exhibitionDisplaySimulatorからエクスポートしたファイルを使用してください / Invalid JSON format. Please use a file exported from exhibitionDisplaySimulator"
- **Missing imageData:** "写真 {index} に imageData フィールドがありません。スキップします / Photo {index} missing imageData field, skipping"
