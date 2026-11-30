# Historial de IVLU

Una entrada por sesión con cambios. Solo se añade al final. Máximo 5 líneas por entrada; el detalle va en `planes/` y aquí queda el enlace.

### 2026-11-30 — Paleta de beautification.co y hoja de vida de las doctoras en 4 perfiles y 38 servicios

- Pedido de la clínica: colores y fuentes de beautification.co; hoja de vida de las doctoras como perfil y por partes donde aplica. Se borró el fork `Klerpson/ivlu-1`.
- Bodoni Moda + Barlow, carbón `#1a1a1c` y tinta `#2e2a39`, botón sólido carbón, iconos SVG con `currentColor`; CSS crítico sin comentarios (3,6 KB gzip). Commits `4fd9d47`, `5c1fb46` (WhatsApp por tarjeta de la home).
- Perfiles es/en reescritos con la hoja de vida y `ProfilePage`; ficha "Médica a cargo" en 19 servicios es/en (`_data/medicas.yml`, `_includes/medica-tratante.html`). Se quitaron credenciales falsas del inglés ("US-trained", "board-certified") y testimonios sin fuente. Commit `a5742a5`.
- Correcciones de revisor-geo (`68525f2`) y títulos sin palabras cortadas: sin guionado, H1/H2 más pequeños bajo 24rem (`9368b2e`).
- Queda: 15 datos de la clínica y 6 pendientes nuestros en `ESTADO-DEL-PROYECTO.md`.
