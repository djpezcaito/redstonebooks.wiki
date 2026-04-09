# 🎨 Layout & Styling

This page explains how to position and style text in the book.

---

## Layout modes

Supported modes:

```text
book
paper
note
```

Example:

```json
"layout": {
  "mode": "book"
}
```

---

## Positioning

```json
"layout": {
  "textStartX": 0.55,
  "textStartY": 0.14,
  "textWidth": 0.30,
  "textHeight": 0.60
}
```

These values define where the text begins and how much space it can use.

---

## Text styling

```json
"style": {
  "textScale": 1.0,
  "align": "LEFT",
  "lineSpacing": 1,
  "textColor": "#1E1A16",
  "textShadow": false
}
```

- `textScale`: text size
- `align`: `LEFT`, `CENTER`, `RIGHT`
- `lineSpacing`: distance between lines
- `textColor`: text color
- `textShadow`: shadow effect

---

## Tips

- Keep text area large enough for long paragraphs
- Test different scales for readability
- Avoid very small text on dark backgrounds
