# Vidrios La Cisterna — Landing

Landing page de una sola vista para la vidriería de urgencia **Vidrios La Cisterna** (Santiago, Chile).

## Estructura

| Archivo | Descripción |
|---|---|
| `index.html` | Landing completa (HTML + CSS inline) con SEO, Open Graph, Twitter Card y datos estructurados JSON-LD. |
| `robots.txt` | Indexación abierta + referencia al sitemap. |
| `sitemap.xml` | Mapa del sitio (una URL). |
| `site.webmanifest` | Manifiesto PWA (nombre, colores, íconos). |
| `favicon.svg` | Ícono vectorial de la marca. |

## SEO incluido

- **Meta tags**: `title`, `description`, `keywords`, `robots`, `canonical`, `author`, idioma.
- **SEO local**: meta `geo.*` e `ICBM` + JSON-LD `GlassRepairService` (dirección, teléfono, horario 24/7, área de servicio).
- **Open Graph + Twitter Card** para previsualización al compartir (WhatsApp, Facebook, X).
- **Favicons / PWA** vía `site.webmanifest`.

## ⚠️ Assets de imagen pendientes

Los siguientes archivos se referencian en el HTML pero deben crearse y subirse (son binarios, no se generan como código):

- `og-image.jpg` — imagen para compartir, **1200×630 px** (logo + “Vidriería de urgencia 24/7”).
- `favicon.ico` — favicon clásico (16/32/48 px).
- `apple-touch-icon.png` — **180×180 px** para iOS.

> Sin `og-image.jpg` el enlace al compartir en WhatsApp/redes no mostrará imagen, pero el resto del SEO funciona.

## Antes de publicar

1. Confirmar que el dominio canónico es `https://vidrioslacisterna.cl/` (sin `www`). Si se usa `www`, actualizar las URLs en `index.html`, `robots.txt` y `sitemap.xml`.
2. Subir los assets de imagen pendientes.
3. Validar con [Rich Results Test](https://search.google.com/test/rich-results) y registrar el sitio en [Google Search Console](https://search.google.com/search-console) (enviar `sitemap.xml`).
