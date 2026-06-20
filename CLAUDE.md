# Photo Review System

Multi-agent photo analysis system for Claude Code.

## Commands
- `/photo-review <image>` — Full review: EXIF + parallel multi-agent analysis + scores + improvement suggestions
- `/photo-caption <image>` — Title (≤30 chars) + caption (~200 chars) + SNS copy
- `/exhibition-review <json>` — Exhibition layout analysis: individual photos + composition + spatial design (requires exhibitionDisplaySimulator JSON format)

## Configuration
Edit `config.yaml` to set language (`ja`/`en`), scoring scale, and output directories.

## Output
- Reviews → `reviews/`
- Captions → `captions/`
- Exhibitions → `exhibitions/`

## Agent Prompts
Specialist agent prompts live in `agents/`. Edit them to change evaluation criteria or tone.

## EXIF Extraction
Tries in order: `exiftool` → Python/Pillow → Claude Vision estimate. No installation required.

## Supported Formats
JPEG, PNG, HEIC, WEBP, TIFF, RAW (ARW, CR2, NEF, DNG, ORF, RW2)
