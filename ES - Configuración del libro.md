# ⚙️ Configuración del libro

Cada libro cinematográfico se define mediante un archivo JSON.

---

## Estructura básica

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

Identificador único del libro.  
Debe coincidir con el nombre del JSON y las carpetas del resourcepack.

Ejemplo:

```text
config/redstonebooks/books/mybook.json
assets/redstonebooks/textures/books/mybook/
assets/redstonebooks/sounds/books/mybook/
```

---

## `meta`

```json
"meta": {
  "title": "Título del libro"
}
```

Define metadatos generales, como el título visible.

---

## `theme`

```json
"theme": {
  "folder": "mybook"
}
```

Define la carpeta usada para las texturas y recursos visuales.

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

- `enabled`: activa o desactiva la animación
- `folder`: carpeta de la animación
- `frameCount`: número de frames
- `frameRate`: velocidad

---

## `assets`

```json
"assets": {
  "cover": "book_cover.png",
  "reading": "book_reading.png"
}
```

Define las texturas base del libro.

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

Ajustes de comportamiento:
- ocultar HUD
- bloquear controles
- autoavance
- retraso entre páginas
- indicador de página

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

Controla la apariencia del texto.

---

## `typewriter`

```json
"typewriter": {
  "enabled": true,
  "charsPerTick": 2,
  "startDelay": 10
}
```

Configuración del efecto máquina de escribir.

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

Define el modo del libro, la posición del texto y el área útil.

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

Efectos de transición visual.

---

## `pages`

```json
"pages": [
  {
    "durationTicks": 200,
    "text": "Hola mundo",
    "voiceSound": "redstonebooks:books.mybook.page1",
    "voiceVolume": 1.0,
    "voicePitch": 1.0
  }
]
```

Define el contenido real del libro.

---

## ⚠️ Errores comunes

- JSON inválido
- `id` incorrecto
- Rutas obsoletas
- Texturas o sonidos faltantes
