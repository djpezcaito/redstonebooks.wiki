# 🎵 Sistema de audio

Redstone Books usa sonidos definidos en un resourcepack.

---

## Ruta de sonidos

```text
assets/redstonebooks/sounds/books/<id>/
```

Ejemplo:

```text
assets/redstonebooks/sounds/books/guardian/guardian_p1.ogg
assets/redstonebooks/sounds/books/guardian/guardian_p2.ogg
assets/redstonebooks/sounds/books/guardian/guardian_p3.ogg
```

---

## Ejemplo de `sounds.json`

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

## Ejemplo de página JSON

```json
{
  "durationTicks": 200,
  "text": "Texto de ejemplo",
  "voiceSound": "redstonebooks:books.guardian.guardian_p1",
  "voiceVolume": 1.0,
  "voicePitch": 1.0
}
```

---

## Comando de prueba

```text
/playsound redstonebooks:books.guardian.guardian_p1 master @p
```

---

## Problemas comunes de audio

### No se oye nada
- Ruta incorrecta
- Evento mal escrito
- `.ogg` faltante

### El sonido está vacío
- `sounds.json` mal registrado

### `/playsound` funciona pero el libro no
- Revisa que `voiceSound` sea exactamente igual
