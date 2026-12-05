# Los Primos Barbacoas — Sitio web

Sitio estático de un solo archivo, listo para publicarse en **GitHub Pages**. Sube solo index.html — todas las fotos y el video del toro están incrustados en el archivo.

## Archivos de despliegue

| Archivo | Uso |
| --- | --- |
| `index.html` | Página principal (todo el contenido, estilos y scripts) |
| `assets/` | Fotos, video del toro animado y póster |
| `404.html` | Página de error personalizada (GitHub Pages la sirve automáticamente) |
| `robots.txt` | Instrucciones para buscadores + referencia al sitemap |
| `sitemap.xml` | Mapa del sitio para buscadores |
| `CNAME` | Dominio personalizado: `www.primosbarbacoa.com` |
| `.nojekyll` | Evita el procesamiento Jekyll en GitHub Pages |

## Cómo publicar en GitHub Pages

1. Sube todos los archivos de esta carpeta a la raíz del repositorio (rama `main`).

   > **Importante:** la carpeta `assets/` debe subirse completa, junto a `index.html` y en la raíz del repositorio — no dentro de otra carpeta. Sin ella no se ven las fotos de la galería ni el video del toro animado: la página quedaría con recuadros en blanco. El editor web de GitHub no siempre acepta carpetas; si falla, usa GitHub Desktop o `git` desde tu computadora y arrastra la carpeta completa descomprimida.
2. En el repositorio: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, rama `main`, carpeta `/ (root)`.
3. En **Settings → Pages → Custom domain** confirma `www.primosbarbacoa.com` y activa **Enforce HTTPS**.
4. En el DNS del dominio, apunta el registro `CNAME` de `www` a `<usuario>.github.io` (y los registros `A`/`ALIAS` del dominio raíz según la documentación de GitHub Pages).

## Notas de producción

- El sitio no usa servidor ni base de datos: es HTML/CSS/JS estático.
- El formulario de contacto valida los datos en el navegador y prepara el mensaje para confirmarlo por teléfono al (656) 617-4499. Para recibir mensajes por correo sin servidor, conecta el formulario a un servicio de formularios (p. ej. Formspree) cambiando el `action` del formulario en `index.html`.
- Los precios no se muestran porque el restaurante aún no los ha publicado; para agregarlos, edita las tarjetas del menú en el arreglo `MENU` de `index.html`.
