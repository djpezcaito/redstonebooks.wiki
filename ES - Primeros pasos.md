# 🚀 Primeros pasos

Esta guía te ayuda a crear tu primer libro cinematográfico.

---

## 1. Crear el archivo JSON

Crea un archivo aquí:

```text
config/redstonebooks/books/mybook.json
```

---

## 2. Añadir texturas

Crea esta carpeta en tu resourcepack:

```text
assets/redstonebooks/textures/books/mybook/
```

Archivos obligatorios:

```text
book_cover.png
book_reading.png
```

Frames opcionales:

```text
assets/redstonebooks/textures/books/mybook/anim/frame_001.png
assets/redstonebooks/textures/books/mybook/anim/frame_002.png
...
```

---

## 3. Añadir sonidos (opcional)

Crea esta carpeta:

```text
assets/redstonebooks/sounds/books/mybook/
```

Después regístralos en `sounds.json`.

---

## 4. Abrir el libro en el juego

```text
/redstonebook open mybook
```

---

## ✅ Listo

Tu libro debería aparecer en el juego.

---

## ⚠️ Errores comunes

- Rutas incorrectas
- Texturas faltantes
- `sounds.json` mal configurado
- `<id>` incorrecto
