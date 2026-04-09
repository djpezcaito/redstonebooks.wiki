# ⚙️ Book Configuration

Each cinematic book is defined using a JSON file.

---

## Basic structure

```json
{
  "id": "mybook",
  "meta": {},
  "theme": {},
  "animation": {},
  "assets": {},
  "options": {},
  "style": {},
  "typewriter": {},
  "layout": {},
  "transition": {},
  "pages": []
}
```

---

## `id`

```json
"id": "mybook"
```

Unique identifier of the book.  
It should match the JSON file name and resourcepack folder.

Example:

```text
config/redstonebooks/books/mybook.json
assets/redstonebooks/textures/books/mybook/
assets/redstonebooks/sounds/books/mybook/
```

---

## `meta`

```json
"meta": {
  "title": "My Book Title"
}
```

Defines general metadata, such as the visible title.

---

## `theme`

```json
"theme": {
  "folder": "mybook"
}
```

Defines the folder used for textures and visual assets.

---

## `animation`

```json
"animation": {
  "enabled": true,
  "folder": "anim",
  "frameCount": 120,
  "frameRate": 1
}
```

- `enabled`: enables or disables the animation
- `folder`: animation folder inside the book texture folder
- `frameCount`: number of frames
- `frameRate`: animation speed

---

## `assets`

```json
"assets": {
  "cover": "book_cover.png",
  "reading": "book_reading.png"
}
```

Defines the base textures used by the book.

---

## `options`

```json
"options": {
  "hideHud": true,
  "lockInput": true,
  "autoAdvance": true,
  "pageTurnTicks": 8,
  "showPageIndicator": true
}
```

Behavior settings:
- hide HUD
- lock player input
- page auto-advance
- page turning delay
- page indicator

---

## `style`

```json
"style": {
  "textScale": 1.0,
  "align": "LEFT",
  "lineSpacing": 1,
  "textColor": "#1E1A16",
  "textShadow": false
}
```

Controls text appearance.

---

## `typewriter`

```json
"typewriter": {
  "enabled": true,
  "charsPerTick": 2,
  "startDelay": 10
}
```

Typing effect configuration.

---

## `layout`

```json
"layout": {
  "mode": "book",
  "openBookWidth": 0.74,
  "openBookHeight": 0.74,
  "textStartX": 0.55,
  "textStartY": 0.14,
  "textWidth": 0.30,
  "textHeight": 0.60
}
```

Defines book mode, text position and available text area.

---

## `transition`

```json
"transition": {
  "useFadeBetweenAnimationAndReading": true,
  "fadeOutTicks": 18,
  "blackHoldTicks": 8,
  "fadeInTicks": 20
}
```

Visual transitions between animation and reading.

---

## `pages`

```json
"pages": [
  {
    "durationTicks": 200,
    "text": "Hello world",
    "voiceSound": "redstonebooks:books.mybook.page1",
    "voiceVolume": 1.0,
    "voicePitch": 1.0
  }
]
```

Defines the actual content of the book.

---

## ⚠️ Common mistakes

- Invalid JSON syntax
- Wrong `id`
- Using obsolete paths
- Missing textures or sounds
