# 📦 Guía de resourcepack

Esta página explica la estructura correcta del resourcepack.

---

## Estructura correcta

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

## Estructura incorrecta

```text
textures/gui/
```

No uses rutas antiguas como esa.

---

## Ruta correcta de texturas

```text
textures/books/<id>/
```

---

## Ruta correcta de sonidos

```text
sounds/books/<id>/
```

---

## Nota importante

El `<id>` usado en:
- el nombre del JSON
- la carpeta de texturas
- la carpeta de sonidos
- el comando

debe coincidir siempre.
