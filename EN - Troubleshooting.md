# 🛠️ Troubleshooting

This page covers common issues.

---

## Pink / black textures

Cause:
- Wrong texture path
- Missing files
- Old `textures/gui/...` path

Fix:
- Use:

```text
assets/redstonebooks/textures/books/<id>/
```

---

## No animation

Cause:
- Wrong folder
- Missing frames
- Wrong `frameCount`

Fix:
- Check:

```text
assets/redstonebooks/textures/books/<id>/anim/
```

---

## No sound

Cause:
- Wrong sound path
- Incorrect `sounds.json`
- Missing `.ogg`

Fix:
- Check:
```text
assets/redstonebooks/sounds/books/<id>/
```

---

## Book does not open

Cause:
- Missing JSON file
- Wrong book id

Fix:
- Verify file exists:
```text
config/redstonebooks/books/<id>.json
```
