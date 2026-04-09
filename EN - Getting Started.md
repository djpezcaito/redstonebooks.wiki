# 🚀 Getting Started

This guide helps you create your first cinematic book.

---

## 1. Create the JSON file

Create a file here:

```text
config/redstonebooks/books/mybook.json
```

---

## 2. Add textures

Create this folder in your resourcepack:

```text
assets/redstonebooks/textures/books/mybook/
```

Required files:

```text
book_cover.png
book_reading.png
```

Optional animation frames:

```text
assets/redstonebooks/textures/books/mybook/anim/frame_001.png
assets/redstonebooks/textures/books/mybook/anim/frame_002.png
...
```

---

## 3. Add sounds (optional)

Create this folder:

```text
assets/redstonebooks/sounds/books/mybook/
```

Then register them in `sounds.json`.

---

## 4. Open the book in-game

```text
/redstonebook open mybook
```

---

## ✅ Done

Your cinematic book should now appear in-game.

---

## ⚠️ Common mistakes

- Wrong folder paths
- Missing textures
- Incorrect `sounds.json`
- Wrong `<id>` in command or file name
