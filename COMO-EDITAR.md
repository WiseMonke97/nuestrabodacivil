# Guía rápida para editar y compartir la invitación

Los archivos de tu invitación están en esta carpeta:
- `index.html` — Invitación web interactiva en formato **libro 3D** con sobre texturizado, animales camuflados clickeables, música de fondo y QR integrado.
- `marco-talavera-bosque.jpg` — Marco ilustrado estilo talavera y bosque místico con la **petirroja** y el **zorro americano** camuflados en verde y lila.
- `qr-fotos.png` — El código QR de tu aplicación de fotografías compartidas.

## 1. Cómo agregar la canción de fondo
Sí es completamente factible: la música arranca automáticamente en el momento en que el invitado toca el **sello de lacre** para abrir el sobre (y aparece un botón flotante arriba a la derecha para pausar o reanudar).
1. Consigue el archivo de tu canción en formato `.mp3`.
2. Guárdalo en esta misma carpeta con el nombre exacto **`cancion.mp3`** (o cambia `cancionUrl` en `CONFIG` si le pones otro nombre).

## 2. Qué más puedes editar en `index.html`
Abre `index.html` con cualquier editor de texto y busca el bloque `const CONFIG = { ... }`:
1. **Hora del evento (`horaTexto` y `fechaInicioISO`):**
   - Cambia `"17:00 hrs"` por la hora real y ajusta `2027-03-27T17:00:00-06:00`.
2. **Teléfono para RSVP por WhatsApp (`whatsappNumero`):**
   - Cambia `"5214610000000"` por tu número con código de país (`521` + 10 dígitos en México, sin `+` ni espacios).
3. **Ubicación exacta de Google Maps (`mapsUrl`):**
   - Pega el enlace de "Compartir" de Google Maps de *Terraza Arcángeles* si quieres el pin exacto.
4. **Enlace directo al álbum (`albumFotosUrl`):**
   - Ya está conectado `qr-fotos.png`. Si además quieres que aparezca un botón de "Ir al Álbum de Fotos" debajo del QR (útil para quienes abren la invitación desde el mismo celular), pega la URL de tu álbum en `albumFotosUrl`.

## 3. Cómo compartirla por WhatsApp
1. Sube esta carpeta completa (`index.html`, `marco-talavera-bosque.jpg`, `qr-fotos.png` y tu `cancion.mp3`) a **Netlify Drop** (`app.netlify.com/drop`), **GitHub Pages** o **Vercel**.
2. Comparte el enlace generado por WhatsApp.
