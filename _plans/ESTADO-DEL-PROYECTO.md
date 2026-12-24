# Estado del proyecto IVLU

> Actualizado: 2026-12-23 · último commit registrado: 1245fdd

Sitio bilingüe (es/en) de la clínica de las doctoras Luisa Antía e Ivonne Camacho en Bogotá. El 30-nov se publicaron la paleta y las fuentes de beautification.co y los perfiles de las doctoras con su hoja de vida; ahora se espera la confirmación de datos de la clínica.

## ivlumedicinaestetica.com en GitHub Pages (build legacy)

- **Repo y publicación:** `ipsivlu/ivlu`, rama `main`. Push directo publica en GitHub Pages con el build legacy (Jekyll 3.10 en GitHub; el Gemfile local es 4.4). El workflow de Actions se quitó (`c425d82`) hasta que el dueño del repo active Pages por Actions.
- **DNS y redirecciones:** `CNAME` ivlumedicinaestetica.com → IPs de GitHub Pages (185.199.108-111.153).
- **Medición:** GTM `GTM-KTP9DWNR` · GA4 [confirmar] · Search Console: la propiedad no está en la cuenta `seo` (pedir acceso) · Bing [confirmar]
- **Formularios:** Kommo, formularios 1446983 (es) y 1447147 (en) desde `_config.yml`.
- **Indexación:** `sitemap.xml` (main, posts, treatments). Alta en indexar-clientes [confirmar].

## CSS en `_includes/css`, concatenado por layout

El CSS vive en `_includes/css/{components,layout-specific,page-types,utilities}`. Cada `assets/css/<layout>.css` lo concatena con `{% include css/... %}`. El crítico es `_includes/critical-css/base.css`, en línea desde `_includes/head.html`, que también decide qué hoja carga cada página. Sin `@import` ni `style=`. El schema de las médicas sale de `_includes/schema-medica.html`.

Las cinco skills locales de `.claude/skills` se retiraron el 2026-12-22: duplicaban las globales (`metodo-web`, `redaccion-geo`, `seo`) y traían testimonios, plazos y cifras inventados como ejemplo. Quedan en el historial de git.

## En curso: 2 iniciativas publicadas que esperan a la clínica

| Iniciativa | Estado | Siguiente paso | Documento |
|---|---|---|---|
| Paleta y fuentes de beautification.co (Bodoni Moda + Barlow, carbón y tinta) | publicado 30-nov | Logo negro aplicado el 1-dic (sin commit); color del botón en el panel de Kommo | `HISTORIAL.md` 2026-11-30 |
| Perfiles de las doctoras y ficha "Médica a cargo" en 19 servicios es/en | publicado 30-nov, revisado con revisor-geo | Completar con los datos de la clínica (lista abajo) | `HISTORIAL.md` 2026-11-30 |

## Pendientes nuestros: 8

1. Versionar CSS y JS con `?v=` del build: sin eso, quien ya visitó el sitio puede ver el CSS viejo tras el cambio de paleta. Es además el requisito del service worker (`planes/2026-11-02-service-worker.md`).
2. Crear `registro-cambios-seo.md` y anotar los cambios del 30-nov (ventana contaminada: core update de diciembre abierto desde el 24-nov).
3. Números "01, 02…" de `.highlight-list` cortados 22 px a la izquierda en móvil (`left: -1.2em` en `_includes/css/components/highlight.css`).
4. El correo dentro de 4 H2 de páginas legales se parte a 320 px.
5. Propuesta: WhatsApp en inglés sin mensaje prellenado (`_includes/button.html` solo lo pone en español).
6. Propuestas sin ejecutar: testimonios en inglés y preguntas de pacientes extranjeros en `/en/`; página de manejo médico de la obesidad si la clínica lo ofrece.
7. Cambio de WhatsApp sin cuadro subido a `main` el 2026-12-11. Medir la tasa de clics de WhatsApp por sesión y dispositivo, 4 semanas antes y 4 después (paso 6 del plan `~/dev/claude-personal/planes/2026-12-11-whatsapp-sin-cuadro.md`).
8. GTM sin activador; sin acceso a GA4 con la cuenta seo (`~/dev/claude-personal/planes/2026-12-11-whatsapp-gtm-ga4-cambios.md`).

## Pendientes de la clínica: 15 datos por confirmar (pedidos el 2026-11-30)

1. Asignación médica-servicio: Dra. Luisa = inyectables faciales (labios, toxina, bruxismo, hiperhidrosis, pómulos, ojeras, surcos, mentón, Sculptra, Radiesse, Profhilo); Dra. Ivonne = capilar e hidrolipoclasia.
2. "Más de 5 años de experiencia" de la Dra. Luisa: estaba en el sitio y no está en su hoja de vida; ¿se recupera?
3. Registro médico (RETHUS) de cada doctora.
4. Años de ejercicio y número de casos (opcional).
5. Técnica de implante capilar de la Dra. Ivonne (¿FUE HD?).
6. Tarjetas del perfil de la Dra. Ivonne: ¿se puede decir "permanente" del implante?; texto de exosomas e implante de barba.
7. Idioma de la consulta para pacientes de `/en/`.
8. Aprobación de las citas de filosofía de cada doctora entre comillas.
9. Nombre legal: "Centro Médico IVLU" o "IVLU".
10. Perfiles externos para enlazar (SIRF, LinkedIn, Doctoralia).
11. ¿Ofrecen manejo médico de la obesidad como servicio?
12. Precios en dólares y traslados para pacientes de EE. UU. que se quitaron del inglés: ¿eran reales y con qué fuente?
13. ~~Logo en negro.~~ Recibido y aplicado el 2026-12-01.
14. Acceso a Search Console (y GA4, Bing) de ivlumedicinaestetica.com.
15. Revisar la ficha de Google: un revisor vio "consultorio 513"; el sitio dice 306.

## Mediciones con fecha

| Fecha | Qué se mide | Dónde queda |
|---|---|---|
| [cierre del core update de diciembre + 28 días] | Perfiles de las doctoras y servicios con ficha médica (requiere Search Console) | `registro-cambios-seo.md` |

## Mapa de `_plans`

| Ruta | Para qué sirve |
|---|---|
| `HISTORIAL.md` | Una entrada por sesión, lo nuevo al final |
| `planes/` | Planes y estudios vigentes (service worker) |
| `material/` | Lo que envió la clínica; fuera de git, copia en Drive |
