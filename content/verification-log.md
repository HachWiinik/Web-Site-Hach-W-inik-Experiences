# Registro de verificación de cierre

Fecha de revisión: 2026-11-17.

## Enlaces editoriales

- Calendarios Ancestrales: `https://predeploy-9bd720da-hachcalendars-ipthjggi-xtmjgjtjuvfb9kod.manus.space/` — HTTP 200.
- Año Nuevo Maya: `https://predeploy-ea82f99a-anonewmaya-pwrmrebk-zccjnctmlkbfhcoh.manus.space/` — HTTP 200.
- Blog de Año Nuevo Maya: `https://predeploy-ea82f99a-anonewmaya-pwrmrebk-zccjnctmlkbfhcoh.manus.space/#blog` — HTTP 200; el hash se interpreta en el cliente.
- Mapa territorial: `https://mapayucatan-bygqgt3t.manus.space/` — HTTP 404; se mantiene como “En revisión” y no se enlaza activamente.

## Cierre técnico

- `npm run build` — correcto.
- `git diff --check` — correcto.
- El manifiesto público conserva solo la ruta `/`.
- Las imágenes del catálogo se normalizaron a dos activos Cloudinary comprobados con HTTP 200; no quedan las seis URLs que devolvían 404.
- Se añadió un enlace para saltar al contenido y un foco visible para teclado.
- No se verificaron precios, horarios, permisos, disponibilidad o requisitos como datos fijos; se mantienen sujetos a confirmación.

## InfinityFree

- Cuenta autenticada: `IF0_43460377`.
- Archivos de producción cargados en `/htdocs` mediante File Manager.
- Dominio SSL activo y verificable: `https://hachwiinik.freehosting.dev/`.
- Portada pública con estilos corregidos: HTTP 200; CSS, JavaScript y `manus-routes.json` responden HTTP 200.
- Dominio principal mostrado por el panel: `nlzlkdo6.infinityfree.com`; al cierre de esta revisión no resuelve por DNS desde el entorno de verificación.
- Se añadió `.htaccess` para conservar la navegación SPA en rutas internas.
