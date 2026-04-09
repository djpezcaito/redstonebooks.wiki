# 🎬 Sistema de animación

Redstone Books admite animaciones por frames.

---

## Estructura de carpetas

Coloca los frames aquí:

```text
assets/redstonebooks/textures/books/<id>/anim/
```

Ejemplo:

```text
assets/redstonebooks/textures/books/guardian/anim/frame_001.png
assets/redstonebooks/textures/books/guardian/anim/frame_002.png
assets/redstonebooks/textures/books/guardian/anim/frame_003.png
```

---

## Nombre de archivos

Usa nombres secuenciales:

```text
frame_001.png
frame_002.png
frame_003.png
...
```

---

## Configuración JSON

```json
"animation": {
  "enabled": true,
  "folder": "anim",
  "frameCount": 143,
  "frameRate": 1
}
```

---

## Consejos

- Usa la misma resolución para todos los frames
- No saltes números
- `frameCount` debe coincidir con el número real de imágenes
