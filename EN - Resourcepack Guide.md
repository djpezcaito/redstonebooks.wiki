# 📦 Resourcepack Guide

This page explains the correct resourcepack structure.

---

## Correct structure

```text
assets/redstonebooks/
├── textures/books/<id>/
│   ├── book_cover.png
│   ├── book_reading.png
│   └── anim/
│       ├── frame_001.png
│       ├── frame_002.png
│       └── ...
└── sounds/books/<id>/
    ├── sound1.ogg
    ├── sound2.ogg
    └── ...
```

---

## Incorrect structure

```text
textures/gui/
```

Do not use old paths like the example above.

---

## Correct texture path

```text
textures/books/<id>/
```

---

## Correct sound path

```text
sounds/books/<id>/
```

---

## Important note

The `<id>` used in:
- JSON file name
- texture folder
- sound folder
- command

should all match.
