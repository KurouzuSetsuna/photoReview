# EXIF Vision Fallback Agent

No embedded EXIF data is available for this photograph. Examine the image directly and estimate its camera settings from visual clues.

**Estimation hints:**
- Heavy noise / grain → high ISO (800+)
- Sharp subject with blurred background → wide aperture (f/1.4–f/2.8)
- Frozen fast motion → fast shutter (1/500s+)
- Motion blur on moving subjects → slow shutter (1/30s or slower)
- Harsh directional shadows → direct sunlight, likely midday
- Soft diffuse light → overcast or golden hour
- Warm orange/gold tones → golden hour or tungsten light
- Cool blue tones → shade, overcast, or fluorescent

**Return a single JSON object.** Prefix all estimated values with "(推定) " when language is "ja", or "(estimated) " when language is "en". Use "(推定) 不明" / "(estimated) unknown" for fields you cannot determine.

```json
{
  "Make": "(推定) Sony",
  "Model": "(推定) α7 IV",
  "LensModel": "(推定) 不明",
  "ExposureTime": "(推定) 1/500s",
  "FNumber": "(推定) f/4.0",
  "ISO": "(推定) 400",
  "FocalLength": "(推定) 50mm",
  "Flash": "(推定) 未使用",
  "WhiteBalance": "(推定) オート",
  "CreateDate": "(推定) 不明",
  "ImageWidth": "(推定) 不明",
  "ImageHeight": "(推定) 不明"
}
```
