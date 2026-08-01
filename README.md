# ObraLista · ASIPSA

Pase de lista diario, horas extra e incidencias para obra. PWA de un solo archivo:
funciona **sin internet**, guarda todo en el dispositivo (IndexedDB) y exporta Excel.

## Archivos

| Archivo | Función |
|---|---|
| `index.html` | La app completa (HTML + CSS + JS) |
| `sw.js` | Service worker — cachea la app y SheetJS para trabajar 100% offline |
| `manifest.json` | Manifest PWA — permite instalarla como app |
| `icon-192.png` / `icon-512.png` | Iconos de instalación |

## Publicar en GitHub Pages

1. Crea un repositorio nuevo (p. ej. `obralista`), público.
2. Sube los 5 archivos a la **raíz** del repo (Add file → Upload files).
3. Ve a **Settings → Pages**.
4. En *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
5. En 1–2 minutos queda en: `https://TU-USUARIO.github.io/obralista/`

## Instalarla en el celular

1. Abre la URL en Chrome/Safari **con internet la primera vez** (para que el SW cachee todo).
2. Menú → **Agregar a pantalla de inicio** / **Instalar app**.
3. Listo: abre y trabaja aunque no haya señal en la obra.

## Actualizar la app

Sube el nuevo `index.html` y cambia en `sw.js` la línea `const CACHE='obralista-v1'`
a `v2`, `v3`, etc. — así los dispositivos descargan la versión nueva.

## Respaldos

En **Datos → Respaldo** exporta un JSON con todo (obras, personal, asistencia).
Guárdalo en Dropbox/Drive de vez en cuando. Se restaura desde el mismo menú.

---
`R0m3r014 · ASIPSA · Los Cabos, BCS`
