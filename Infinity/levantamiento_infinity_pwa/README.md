# Levantamiento Infinity (PWA)

App de levantamiento en campo y lista de materiales para tubería de aluminio Aignep Infinity.

## Archivos
- `index.html` — la app completa (HTML, CSS y JS en un solo archivo)
- `manifest.webmanifest` — nombre, colores e íconos de la app
- `sw.js` — service worker (uso sin internet)
- `icons/` — íconos (reemplazar por los logos propios, ver abajo)

## Tus logos
Reemplaza estos tres archivos conservando nombre y tamaño exactos:
- `icons/icon-192.png` — 192 × 192 px
- `icons/icon-512.png` — 512 × 512 px
- `icons/icon-maskable-512.png` — 512 × 512 px, con el logo dentro del 60 % central (Android recorta los bordes)

## Publicar en GitHub Pages
1. Crea un repositorio nuevo (puede ser privado solo con plan de pago; para Pages gratis, público).
2. Sube todos los archivos a la raíz del repositorio.
3. Settings → Pages → Source: «Deploy from a branch» → Branch: `main` / carpeta `/ (root)` → Save.
4. En 1 o 2 minutos queda en `https://TU-USUARIO.github.io/NOMBRE-REPO/`.

## Instalar en el celular
- Android (Chrome): abrir la dirección → menú ⋮ → «Instalar aplicación».
- iPhone (Safari): abrir la dirección → Compartir → «Agregar a pantalla de inicio».
Abre la app una vez con internet para que quede guardada; después funciona sin conexión.

## Actualizar
Al cambiar `index.html`, sube también `sw.js` con el número de versión incrementado
(`infinity-v1` → `infinity-v2`). La app se actualiza sola la siguiente vez que se abra con internet.

## Datos
Todo se guarda en el celular (proyecto y catálogo). Usa «Exportar JSON» en la pestaña Proyecto para respaldar.
La primera vez, carga el catálogo JSON en la pestaña Proyecto.
