# 🎬 Animation System

Redstone Books supports frame-based animations.

---

## Folder structure

Place animation frames here:

```text
assets/redstonebooks/textures/books/<id>/anim/
```

Example:

```text
assets/redstonebooks/textures/books/guardian/anim/frame_001.png
assets/redstonebooks/textures/books/guardian/anim/frame_002.png
assets/redstonebooks/textures/books/guardian/anim/frame_003.png
```

---

## File naming

Use sequential names:

```text
frame_001.png
frame_002.png
frame_003.png
...
```

---

## JSON configuration

```json
"animation": {
  "enabled": true,
  "folder": "anim",
  "frameCount": 143,
  "frameRate": 1
}
```

---

## Tips

- Use the same resolution for all frames
- Do not skip numbers
- `frameCount` must match the real number of frames
- Keep frame size consistent with your book layout
