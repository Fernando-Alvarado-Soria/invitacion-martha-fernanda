# Instrucciones del repositorio

- Es un sitio estático sin framework, package manager, build, lint ni pruebas automatizadas. La página y sus únicos puntos de entrada son `index.html`, `styles.css` y `script.js`; edítalos directamente.
- Para verificar cambios localmente, ejecuta `python3 -m http.server 8000` desde la raíz y abre `http://localhost:8000`; no hay otro comando de test configurado.
- El flujo de `script.js` depende de un clic en el sello del sobre: ese clic inicia la música y, tras la animación, muestra la invitación. No conviertas la reproducción en autoplay al cargar.
- La música se carga desde `music/La%20Valse%20de%20LAmour.mp3`; conserva la codificación de espacios si cambias la referencia.
- Los placeholders del evento siguen pendientes: `eventDate`, `WHATSAPP_NUMBER` y `APPS_SCRIPT_URL` en `script.js`, además de nombres, fecha/datos visibles y vestimenta en `index.html` y las imágenes de `imagenesMartha/`. No inventes valores de producción.
- Las referencias de recursos usan `?v=YYYYMMDD` para invalidar caché. Al cambiar HTML, CSS, JS o una imagen, actualiza la versión en todas sus referencias y también el `preload` correspondiente en `index.html`.
- `vercel.json` despliega el sitio estático y aplica headers de no caché con `source: "/(.*)"`; conserva ese patrón, porque Vercel rechaza patrones con extensiones escapadas tipo regex.
- `CONTEXT.md` contiene la historia, el despliegue y el changelog; úsalo para contexto y mantén su tabla de pendientes/changelog cuando corresponda a un cambio confirmado y comprometido.
