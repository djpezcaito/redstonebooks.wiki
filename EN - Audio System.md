# 🎵 Audio System

Redstone Books uses sounds provided by a resourcepack.

---

## Sound folder path

```text
assets/redstonebooks/sounds/books/<id>/
```

Example:

```text
assets/redstonebooks/sounds/books/guardian/guardian_p1.ogg
assets/redstonebooks/sounds/books/guardian/guardian_p2.ogg
assets/redstonebooks/sounds/books/guardian/guardian_p3.ogg
```

---

## `sounds.json` example

```json
{
  "books.guardian.guardian_p1": {
    "sounds": [
      {
        "name": "books/guardian/guardian_p1",
        "stream": true
      }
    ]
  },
  "books.guardian.guardian_p2": {
    "sounds": [
      {
        "name": "books/guardian/guardian_p2",
        "stream": true
      }
    ]
  }
}
```

---

## JSON page example

```json
{
  "durationTicks": 200,
  "text": "Example text",
  "voiceSound": "redstonebooks:books.guardian.guardian_p1",
  "voiceVolume": 1.0,
  "voicePitch": 1.0
}
```

---

## Testing command

```text
/playsound redstonebooks:books.guardian.guardian_p1 master @p
```

---

## Common audio problems

### Sound does not play
- Wrong path in `sounds.json`
- Wrong `voiceSound`
- File missing from resourcepack

### Sound event is empty
- Event not registered correctly in `sounds.json`

### `/playsound` works but book audio does not
- Check that the same event name is used in page JSON
