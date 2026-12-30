# Crescia Ads: landing

Página estática, sin instalación ni compilación: se publica subiendo `index.html` y la carpeta `assets/` a cualquier hosting.

## Datos pendientes

Se completan al principio de `index.html`, en el bloque `window.CRESCIA`:

| Campo | Qué va |
| --- | --- |
| `whatsapp` | Número con 549, solo dígitos |
| `mail` | Casilla de contacto |
| `instagram` | Usuario, sin @ |
| `metaPixel` | ID del píxel de Meta |
| `googleTag` | `G-…` (Analytics) o `AW-…` (Google Ads) |
| `adsConversion` | Opcional: `AW-…/ETIQUETA` de la conversión de Google Ads |

Cuando haya dominio, reemplazar `TU-DOMINIO` y activar el bloque comentado del `<head>` (dirección canónica e imagen al compartir).

## Medición de clics a WhatsApp

Cada clic envía `Contact` a Meta y `clic_whatsapp` a Google, con el parámetro `ubicacion`: `encabezado`, `portada`, `agencias`, `contacto`, `datos` o `flotante`. Sin los ID cargados no se envía nada.
