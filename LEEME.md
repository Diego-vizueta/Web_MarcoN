# Najera Construction Services Inc · sitio web

Sitio informativo bilingüe (EN/ES) en un solo `index.html`, sin compilación.

## Cómo verlo
- Rápido: doble clic en `index.html` (los videos pueden no cargar desde archivo; usa el servidor).
- Con servidor local (recomendado):
  ```
  node _herramientas/servidor.js
  ```
  y abre http://127.0.0.1:8090

## Carpetas
| Carpeta | Contenido |
|---|---|
| `index.html` | Toda la página: estructura, estilos, textos EN/ES y lógica |
| `assets/img/` | Fotos corregidas (color, tamaño, placas de autos difuminadas) + versiones `-sm` para la galería + portadas de video |
| `assets/video/` | `video_1.mp4` (plataforma elevadora, corte de 30 s; el original completo de 2:38 está en `_originales/VID_1_original.mp4`) y `video_2.mp4` (recorrido de fachada) |
| `assets/svg/` | Logotipo: `logo.svg`, `logo-blanco.svg` (fondos oscuros), `logo-mark.svg` (icono / favicon) |
| `assets/vendor/` | GSAP, ScrollTrigger, SplitText, DrawSVG y Lenis (las mismas librerías de DV web), locales |
| `_originales/` | Fotos originales sin tocar. **No subir al hosting.** |
| `_privado/` | Documentos privados del cliente. **Nunca subir ni publicar.** |
| `_herramientas/` | Servidor local de prueba |

## Colores (Verde Bosque + Terracota)
Están en `:root` al inicio del CSS de `index.html` (los nombres de variable `--navy` / `--amber-*` se conservaron, pero los valores son los nuevos):
- `--navy` `#1B3B2B` verde bosque: cabecera, pie, títulos y bloques oscuros.
- `--amber-2` `#C25934` terracota: botones (WhatsApp, presupuesto), etiquetas, detalles. Texto blanco encima.
- `--amber-ink` `#9E4425`: hover de botones y texto de acento pequeño sobre fondo claro.
- `--accent-lt` `#E39A78` cobre claro: texto de acento sobre verde oscuro o fotos (el terracota puro no se lee bien ahí).
- `--bg` `#F4F5F3`, `--white` `#FFFFFF`, `--alt` `#EAECE8`, `--line` `#DDE2DC`, `--text` `#18201C`, `--muted` `#4B5851`.
- Los logos de `assets/svg/` también usan esta paleta.

## Datos que se cambian en un solo lugar
En `index.html`, buscar `CONFIG`:
- `email`: hoy es un ejemplo (`contacto@najeraconstruction.com`) y **no se muestra en la web**. Cuando Marco tenga un correo real, ponerlo aquí, volver a añadir la tarjeta de correo en Contacto y la fila "Email" en Empresa, y añadirlo a los datos estructurados (`application/ld+json`) del `<head>`.
- **Información mínima a propósito:** la web no publica la dirección de la calle (solo "Massachusetts y New Hampshire"), ni el tipo de entidad, ni el correo provisional. El formulario pide solo nombre, teléfono, servicio y detalles. Si Marco tiene número de registro **HIC** de Massachusetts, conviene añadirlo en Empresa y en el pie de página.
- `whatsapp` / `phone`: +1 978-726-2056.

## Idioma
1. Si el visitante eligió EN/ES antes, se respeta.
2. Si no, se consulta el país por IP (ipwho.is y, si falla, ipapi.co; máx. 2,5 s).
   País hispanohablante o navegador en español → Español. EE. UU. y resto → Inglés.
3. Sin red: idioma del navegador y zona horaria.

## Al publicar (GitHub Pages)
Subir solo: `index.html`, `assets/`, `.nojekyll` y `.gitignore`. No subir `_originales/`, `_privado/`, `_herramientas/`.
- El `.gitignore` ya excluye esas carpetas si se sube con `git`. **Si se sube arrastrando archivos en la web de GitHub, no arrastrar esas carpetas** (ahí el `.gitignore` no actúa).
- `.nojekyll` (archivo vacío) hace que GitHub sirva la web tal cual, sin procesarla.
- Todas las rutas son relativas: funciona en `usuario.github.io/repositorio/` y en un dominio propio.
- Activar: repositorio → Settings → Pages → Source: *Deploy from a branch* → rama `main`, carpeta `/ (root)`.
- Cuando se sepa la dirección final, poner la URL completa en `og:image` (y agregar `og:url` y `canonical`) para que la vista previa con foto salga al compartir el enlace por WhatsApp o Facebook.

## Textos por confirmar con Marco
Se agregaron para explicar mejor los servicios y posicionar la web. Si alguno no aplica, se borra en `index.html` (diccionario `T`, en inglés y español):
- Pintura exterior: lavado a presión, garajes, cobertizos y cercas.
- Pintura interior: resane de drywall, cocinas, baños y escaleras.
- Techos: tejas nuevas (shingles) y reparaciones de techo.
- Remoción de nieve: estacionamientos y propiedades pequeñas.
- Zona de servicio: **Massachusetts y New Hampshire** (sin ciudad ni pueblos concretos). Está en los textos
  (diccionario `T`), en la sección "Zona de servicio" y en los datos para Google del `<head>` (`areaServed`).

## SEO
- Título y descripción con palabras clave (pintor, techos, nieve, Massachusetts, New Hampshire), en EN y ES.
- Los textos en inglés están escritos directamente en el HTML, así Google los lee aunque no ejecute JavaScript.
- Datos estructurados: HousePainter + RoofingContractor con servicios y ciudades, y FAQPage con las preguntas frecuentes.
- Texto alternativo en todas las fotos.
- Falta cuando haya dominio: `<link rel="canonical">`, `sitemap.xml`, `robots.txt` y dar de alta la ficha en Google Business Profile.
