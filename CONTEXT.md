# CONTEXT.md — Invitación de 1 Año (Martha Fernanda)

> **Propósito de este archivo:** Sirve como memoria del proyecto. Cada vez que se haga un cambio y se haga commit + push, este archivo debe actualizarse con lo que se modificó, por qué, y el estado actual. Así puedes retomar el trabajo desde cualquier computadora sin depender del historial del chat local.

---

## Repositorio

- **GitHub:** [Fernando-Alvarado-Soria/invitacion-martha-fernanda](https://github.com/Fernando-Alvarado-Soria/invitacion-martha-fernanda)
- **Rama principal:** `main`
- **Despliegue previsto:** Vercel (plan gratuito, dominio `.vercel.app`)

---

## Origen

Plantilla copia del repositorio [invitacion-nefris](https://github.com/Fernando-Alvarado-Soria/invitacion-nefris) (invitación de XV años de Nefris), adaptada para la fiesta de 1 año de Martha Fernanda. Se conservó el flujo completo: sobre inicial, música, secciones con animación de scroll, contador regresivo y modal RSVP con WhatsApp.

---

## Stack

- HTML5, CSS3, JavaScript vanilla (sin frameworks, sin bundler)
- Desplegado como sitio estático en Vercel

---

## Estructura del proyecto

```
invitacion-martha-fernanda/
├── index.html          # Única página del sitio
├── styles.css          # Todos los estilos
├── script.js           # Toda la lógica JS
├── vercel.json         # Configuración de Vercel (headers HTTP)
├── CONTEXT.md          # Este archivo
├── AGENTS.md           # Notas para agentes/IA
├── imagenesMartha/     # Fotos de Martha (img1.jpeg por ahora, placeholder)
├── img/                # Sobre, sello, corona, flecha, íconos
├── music/              # Música de fondo (pendiente de cambiar)
└── ImgsReferencia/     # Imágenes de referencia de diseño
```

---

## Funcionalidades implementadas

1. **Pantalla de sobre:** al entrar se muestra el sobre a pantalla completa; al hacer clic en el sello se abre y revela la invitación. Reproduce música al abrir.
2. **Hero:** foto de fondo, corona, "Mis 1 añitos", nombre y fecha.
3. **Secciones con fade-in:** intro, papás, contador regresivo, detalles del evento, foto, código de vestimenta, lluvia de sobres y confirmación RSVP.
4. **Contador regresivo:** días/horas/minutos/segundos hasta `eventDate` en `script.js`.
5. **Modal RSVP:** pide el nombre, intenta registrar en Google Sheets (si `APPS_SCRIPT_URL` está configurado) y abre WhatsApp con mensaje pre-llenado.

---

## Datos pendientes por confirmar

| Archivo | Elemento | Estado actual | Pendiente |
|---|---|---|---|
| `index.html` | Fecha, hora, lugar del evento | "por confirmar" | Datos reales |
| `index.html` | Nombres de los papás | placeholders | Nombres reales |
| `index.html` | Código de vestimenta | "por confirmar" | Regla real |
| `index.html` | Link "Ver ubicación" | `href="#"` | URL de Google Maps |
| `script.js` | `eventDate` | `December 31, 2026 18:00:00` (placeholder) | Fecha/hora reales |
| `script.js` | `WHATSAPP_NUMBER` | `"NUMERO_WHATSAPP_AQUI"` | Número con código de país |
| `script.js` | `APPS_SCRIPT_URL` | `"APPS_SCRIPT_URL_AQUI"` | URL del Apps Script (opcional) |
| `imagenesMartha/` | Fotos | `img1.jpeg` copiado de Nefris (placeholder) | Fotos de Martha |
| `styles.css` | Foto hero | `imagenesMartha/Portada.png` | Portada actual del hero |
| `music/` | Música | "La Valse de LAmour" (de Nefris) | Canción elegida |
| `img/` | Assets Nefris | sobres/íconos azules ya no se usan en el flujo principal | Eliminar o reemplazar si se desea |
| `ImgsReferencia/` | Referencias de diseño | img1-3.jpeg (carrusel rosa) | Guía visual del rediseño |

---

## Manejo de cache (Vercel)

- `vercel.json` aplica `Cache-Control: no-store, no-cache, must-revalidate` a todas las rutas con el patrón `/(.*)` (no usar patrones regex con backslash; Vercel los rechaza).
- Meta tags HTTP-equiv en `<head>` como fallback para webviews de WhatsApp.
- Query string `?v=YYYYMMDD` en todos los assets de `index.html`: al cambiar un recurso, actualiza su versión y la del preload.

---

## Paleta de colores

Definida como variables CSS en `styles.css` (rosa / carrusel / dorado, según `ImgsReferencia/img1-3.jpeg`):

```css
--bg:             #f6ecec;  /* fondo suave rosa */
--card-pink:      #f3d5d6;  /* rosa de tarjetas/sobre */
--rose:           #c48b95;  /* acentos */
--rose-deep:      #b07883;  /* títulos script */
--gold:           #c9a84c;  /* sellos dorados */
--text:           #5c4a4a;  /* texto */
--white:          #fffdfc;  /* tarjetas claras */
```

Tipografía: **Great Vibes** (nombres/títulos script) + **Playfair Display** (cuerpo).

---

## Flujo de trabajo para cambios

1. Haz los cambios en el código.
2. Si cambias imágenes, CSS o JS → actualiza `?v=YYYYMMDD` en `index.html`.
3. Actualiza este archivo `CONTEXT.md` (sección Changelog).
4. `git add .` → `git commit` → `git push` (solo cuando el usuario lo pida).
5. Vercel despliega automáticamente al detectar el push en `main`.

---

## Changelog

### [12 diciembre 2026]
**Sección Dress Code + Faltan + Horario.png**
- Fusionadas las secciones "Faltan", "Detalles del evento" y "Dress Code" en una sola `section-detalles`
- Eliminados Ceremonia, Recepción, date-badge y botones de mapa
- Layout 2 columnas: izquierda Dress Code + contador; derecha `imagenesMartha/Horario.png` a todo el alto
- `styles.css?v=20261212-13`

### [12 diciembre 2026]
**Sección Mis Papás con fondoPapas.png**
- Fondo `imagenesMartha/fondoPapas.png` + tarjeta rosa a la derecha con sello dorado (estilo img2.jpeg)
- Nombres: Brisa Alvarado Soria & Cesar Catalan Vargas

### [12 diciembre 2026]
**Hero con Portada.png**
- `index.html`: hero ya no tiene textos (sello, "Mis 1 añitos", nombre, fecha); ahora solo muestra `imagenesMartha/Portada.png` + chevron de scroll
- `styles.css`: fondo del hero = mismo rosa de la página (sin foto `img1.jpeg`); `.hero-portada` centrada con sombra suave
- Eliminados estilos huérfanos de `.subtitle`, `.date`, `.hero-flecha` en el hero
- `styles.css?v=20261212-1`

### [6 diciembre 2026]
**Restaurada animación original del sobre**
- `index.html`: sobre inicial vuelve a usar `img/sobre-derecho.webp`, `img/sobre-izquierdo.webp` y `img/sello.webp` (mismo flujo que invitacion-nefris)
- `styles.css`: CSS del sobre restaurado al original (fondo oscuro, capas con imágenes, sello con `pulseSeal` en `translate(-35%,-50%)`)
- Se conserva el hero rosa con "Mis 1 añitos / Martha Fernanda / Fecha por confirmar" tras abrir
- `styles.css?v=20261206-3`

### [6 diciembre 2026]
**Rediseño visual según ImgsReferencia (img1-3.jpeg)**
- Nueva paleta rosa / carrusel / dorado en `styles.css` (variables `--rose`, `--gold`, `--card-pink`, etc.)
- Tipografía **Great Vibes** (script) + **Playfair Display**; Google Fonts actualizado en `index.html`
- Secciones como tarjetas con borde fino, sello dorado decorativo y ornamentos
- Cont estilo "Faltan" con cápsulas redondas; Dress Code con swatches de colores; badges de fecha ovalados; grid Ceremonia/Recepción con botones "Ver mapa"
- Hero con fondo claro (foto con overlay rosa) en lugar de overlay oscuro
- Eliminados íconos azules (reloj, zapato, castillo, vestimenta, corona, flecha img) — flecha ahora es chevron CSS

### [6 diciembre 2026]
**Creación del proyecto desde plantilla invitacion-nefris**
- Copiados `index.html`, `styles.css`, `script.js`, `vercel.json`, `.gitignore`, `img/`, `music/`, `ImgsReferencia/`
- Creada carpeta `imagenesMartha/` con `img1.jpeg` como placeholder
- Textos adaptados a "1 añitos / Martha Fernanda"; secciones de padrinos y ceremonia eliminadas
- `eventDate`, `WHATSAPP_NUMBER` y datos del evento dejados como placeholders pendientes
- Creados `AGENTS.md` y este `CONTEXT.md`

---

<!--
  INSTRUCCIÓN PARA AGENTES/IA:
  Cuando se realice cualquier cambio y el usuario haga commit+push,
  agrega una entrada nueva al Changelog con fecha, título breve y
  qué se modificó en qué archivos y por qué. Mantén actualizada la
  tabla de "Datos pendientes".
-->
