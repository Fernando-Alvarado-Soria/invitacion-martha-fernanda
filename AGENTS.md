# Agent notes

- Es una invitación web estática de 1 año (Martha Fernanda), hecha en una sola página: `index.html`, `styles.css` y `script.js`; no hay framework, manifiesto de paquetes, compilación ni pruebas automatizadas. Modifica esos archivos directamente.
- Plantilla basada en el repositorio `invitacion-nefris` (invitación de XV años). El flujo (sobre, música, contador, RSVP) se conservó; los datos del evento están pendientes de confirmar.
- Los recursos referenciados desde `index.html` llevan versiones `?v=YYYYMMDD` para evitar caché. Si cambias un recurso, actualiza su versión y la del preload correspondiente, si existe. `vercel.json` aplica encabezados a todas las rutas; conserva el patrón `/(.*)`, ya que Vercel no acepta aquí patrones con extensiones escapadas tipo regex.
- Los datos del evento están hardcodeados y son **pendientes**: fecha/hora del contador en `script.js` (`eventDate`), textos visibles en `index.html` (fecha, hora, lugar, padres, vestimenta) y `WHATSAPP_NUMBER` en `script.js`. Coordina esos valores cuando el usuario los confirme.
- `CONTEXT.md` registra historia y detalles de despliegue; consúltalo para esos temas y confirma los datos contra el código/configuración actual.
