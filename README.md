# ARISMUSE — Astro

Portafolio cinematográfico para diseño, fotografía, edición y eventos.

## Ejecutar

```bash
npm install
npm run dev
```

Rutas disponibles:

- `/` — hero, video y escena 3D con scroll.
- `/proyectos` — archivo visual.
- `/contacto` — correo y redes.

La escena utiliza estos modelos de `public/objects3D/`: Photoshop, Illustrator, After Effects, Filmora, CapCut y CorelDRAW.

## Personalizar

- Cambia el correo y los enlaces sociales en `src/components/SiteFooter.astro` y `src/pages/contacto.astro`.
- Reemplaza imágenes y video dentro de `public/imgs` y `public/videos`.
- Añade o quita modelos en la lista `models` de `src/components/ToolScene.astro`.
