# Historial de IVLU

Una entrada por sesión con cambios. Solo se añade al final. Máximo 5 líneas por entrada; el detalle va en `planes/` y aquí queda el enlace.

### 2026-11-30 — Paleta de beautification.co y hoja de vida de las doctoras en 4 perfiles y 38 servicios

- Pedido de la clínica: colores y fuentes de beautification.co; hoja de vida de las doctoras como perfil y por partes donde aplica. Se borró el fork `Klerpson/ivlu-1`.
- Bodoni Moda + Barlow, carbón `#1a1a1c` y tinta `#2e2a39`, botón sólido carbón, iconos SVG con `currentColor`; CSS crítico sin comentarios (3,6 KB gzip). Commits `4fd9d47`, `5c1fb46` (WhatsApp por tarjeta de la home).
- Perfiles es/en reescritos con la hoja de vida y `ProfilePage`; ficha "Médica a cargo" en 19 servicios es/en (`_data/medicas.yml`, `_includes/medica-tratante.html`). Se quitaron credenciales falsas del inglés ("US-trained", "board-certified") y testimonios sin fuente. Commit `a5742a5`.
- Correcciones de revisor-geo (`68525f2`) y títulos sin palabras cortadas: sin guionado, H1/H2 más pequeños bajo 24rem (`9368b2e`).
- Queda: 15 datos de la clínica y 6 pendientes nuestros en `ESTADO-DEL-PROYECTO.md`.

### 2026-11-30 — Sombra del H1 del hero sin contorno duplicado en Mac

- La clínica mandó una captura desde Mac: la sombra `0 2px 4px` al 70 % se veía como un segundo contorno bajo los trazos finos de la Bodoni.
- `.banner-content` en `_includes/css/components/hero.css` pasa a un halo difuso (`0 0 1.5rem` al 55 %) más una sombra de 1 px al 30 %. Captura de la clínica: `material/2026-11-30-captura-sombra-h1-mac.jpeg`.

### 2026-11-30 — Gemas al día: public_suffix 7.1.0, build idéntico al anterior

- `bundle update`: solo cambió public_suffix (7.0.5 → 7.1.0); liquid, rouge, json y terminal-table siguen fijados por Jekyll 4.4. El `_site` nuevo es idéntico al anterior (sin contar sitemaps y feeds).

### 2026-11-30 — Títulos en Bodoni legibles: trazos finos más gruesos en H1 y H2

- Los H2 en mayúsculas (p. ej. "Testimonios de pacientes de IVLU") perdían los trazos finos: el eje `opsz` automático de Bodoni Moda daba el corte de máximo contraste a 36-44 px.
- `base.css`: H1 y H2 con `font-variation-settings: "opsz" 18`, H2 a peso 500 (antes 400) y `letter-spacing: 0.02em`. Bajo 24rem la H2 baja a 1.3125rem para que "Contraindicaciones" siga entera a 320 px (medido en las 107 páginas a 320 y 390 px).

### 2026-12-01 — Logo negro en fondos claros; el dorado queda solo en el banner oscuro

- La clínica envió el logo negro (`_plans/logo-negro.png`, 4501 px). Recortado y pasado a AVIF a 2x del tamaño en pantalla: `logo.avif` nav 120 px (1,4 KB), `logo-footer.avif` 320 px (3,0 KB), `logo-section.avif` 600 px (4,9 KB) en las secciones de contacto de servicios y tecnología.
- `banner-doctoras` (foto oscura) conserva el dorado en `logo-dorado.avif` 240 px. Las secciones pasan de `height="304"` a 300; Lummeca es/en apuntaba a un `logo-section.jpg` inexistente: ahora es `<img>` simple.
- `assets/images/logo.png` (512 px, fondo blanco, 8 KB) ya existe: lo pedían `site.logo` y `publisher.logo`. Ahora va como `itemprop="logo"` (y `url`) en el `MedicalBusiness` de `nav.html`. Las 8 páginas legales es/en apuntaban su `og:image` a un `logo-ivlu.avif` inexistente: ahora usan `logo.png`.

### 2026-12-11 — WhatsApp sin cuadro «¿App o WhatsApp Web?»
- Se quita el cuadro propio; cada botón es `https://wa.me/NUM?text=…` con `target="_blank"` y la medición es un solo push al dataLayer en el clic. Commit a0c4a6c (local, sin push). Plan: `~/dev/claude-personal/planes/2026-12-11-whatsapp-sin-cuadro.md`.
- Cambios de GTM/GA4 pendientes del sí de Julián: `~/dev/claude-personal/planes/2026-12-11-whatsapp-gtm-ga4-cambios.md`.

### 2026-12-19 — Fotos de la nueva sede (sin commit, en revisión de la clínica)

- La clínica mandó 10 fotos de la sede nueva (`material/sede-2026-12/`). Regla: las fotos donde salen las doctoras se quedan; solo se cambian las demás.
- Nuevas AVIF (13-38 KB): galería «Así es nuestra sede» / «Inside our clinic» en sobre-nosotros/about con 6 fotos (`.galeria-sede` en `pages.css`); recepción en contacto/contact.
- Mediforma es/en: el hero pasa de la foto de stock `ft-loss.avif` (402 KB) al letrero real (15 KB); se arreglan `og:image` y la imagen del sitemap, que apuntaban a `mediforma-generica` (no existía).
- og:image de contacto y gracias (es/en) apuntaba a `clinica-ivlu-fachada.avif` (no existía): ahora es `recepcion-ivlu-usaquen-bogota.jpg` 1200×630.
- Misma fecha: Sofi envió las 8 fotos editadas (`material/editadas-2026-12-19/`). Pasadas a AVIF calidad 72 con los mismos nombres (10-24 KB); `alt` con «clínica estética en Bogotá» / «medicina estética en Bogotá» (170 búsquedas/mes cada una, Ubersuggest Colombia) y `title` propio en las 8, es/en. Mediforma toma el title de `img_title` en el front matter.

### 2026-12-23 — Fallas de código de la revisión con el modelo de juli
- 13 enlaces rotos a `/en/services/…` corregidos (slugs escritos a mano en `en/aesthetic-services.html`, `en/thanks.html`, `en/blog/index.html` y 3 posts). Imágenes con 404 apuntan al `.avif` real; se quitaron las que no existen (hero de dermatología es/en, fondo `bogota-skyline`, portada del feed).
- H1 doble en 19 páginas: `_includes/casos-exito.html` emite H2 con clase `.titulo-h1` dentro de un servicio. `aria-controls` del menú móvil apunta a `nav-links`, que ahora tiene id.
- Carrusel de testimonios de implante capilar (es/en): fallaba por selectores; ahora avanza. Botón de Hydrash quitado en `/en/technologies/` (página sin publicar).
- Medido: 108 páginas a 390 y 320 px sin desborde, sin errores de JavaScript ni 404 locales. Commit `4f1e3cb`. Informe: `~/dev/claude-personal/planes/revisiones/2026-12-23-codigo/ivlu.md`.
- Abierto: dermatología quedó sin imagen propia para compartir; `robots.txt` bloquea `/*.xml$` a los bots que no son Google ni Bing.

### 2026-12-23 — robots.txt, Hydrash y contraste del testimonio
- `robots.txt`: se quita `Disallow: /*.xml$`, que cerraba sitemaps y feeds a los bots que no son Google ni Bing (entre ellos los de IA).
- `en/technologies.html`: sale la tarjeta de Hydrash (página con `published: no` en es y en).
- `_includes/css/layout-specific/testimonials.css`: autor del testimonio en blanco sobre el carrusel oscuro (medido: de rgb(46,42,57) a blanco sobre rgb(26,26,26)).
- Medido a 1280, 390 y 320 px sin desborde. Commit `1245fdd`. Falta de la clínica: foto para la página de dermatología.
