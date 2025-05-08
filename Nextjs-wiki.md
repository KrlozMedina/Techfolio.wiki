
# 📘 Wiki Completa: Archivos Predeterminados y Rutas en Next.js (App Router)

## 1. 🗂 Archivos Especiales en Next.js (App Router)

| Archivo                  | Ubicación                        | Función                                                                 |
|--------------------------|----------------------------------|-------------------------------------------------------------------------|
| `layout.tsx`             | `app/` o subrutas                | Define la estructura persistente (navbar, footer, etc.).               |
| `page.tsx`               | `app/` o subrutas                | Componente principal de una ruta.                                     |
| `loading.tsx`            | `app/` o subrutas                | Muestra loader durante carga asíncrona.                               |
| `error.tsx`              | `app/` o subrutas                | Renderiza un error si falla algo.                                     |
| `not-found.tsx`          | `app/` o subrutas o raíz         | Página personalizada 404.                                             |
| `template.tsx`           | `app/` o subrutas                | Similar a `layout`, pero no conserva estado entre rutas.              |
| `route.ts` (API route)   | `app/api/[ruta]/route.ts`        | Define endpoints API RESTful.                                         |
| `middleware.ts`          | Raíz del proyecto                | Ejecuta lógica antes de resolver la ruta (auth, redirección, etc).    |

## 2. 🛣 Rutas Estáticas y Dinámicas

### 📄 Estáticas

```tsx
// app/about/page.tsx
export default function AboutPage() {
  return <h1>Acerca de mí</h1>;
}
```

### 🔧 Dinámicas

```tsx
// app/blog/[slug]/page.tsx
export default function BlogPost({ params }: { params: { slug: string } }) {
  return <h1>Post: {params.slug}</h1>;
}
```

## 3. 🎯 Archivos de Estilo

| Archivo              | Tipo           | Uso                                                             |
|----------------------|----------------|------------------------------------------------------------------|
| `globals.css`        | Global         | Estilos generales importados en `layout.tsx`.                    |
| `page.module.css`    | CSS Module     | Estilos específicos de cada página o componente.                |

```tsx
// app/layout.tsx
import './globals.css';
```

```tsx
// app/about/page.module.css
.title { color: teal; font-size: 2rem; }

// app/about/page.tsx
import styles from './page.module.css';
<h1 className={styles.title}>Sobre mí</h1>;
```

## 4. 🧩 Uso de Archivos Especiales

### `loading.tsx`

```tsx
export default function Loading() {
  return <p>Cargando...</p>;
}
```

### `error.tsx`

```tsx
'use client';
export default function Error({ error, reset }: { error: Error; reset: () => void }) {
  return (
    <div>
      <p>¡Error!: {error.message}</p>
      <button onClick={reset}>Reintentar</button>
    </div>
  );
}
```

### `not-found.tsx`

```tsx
export default function NotFound() {
  return <h1>404 - Página no encontrada</h1>;
}
```

Forzar un 404 desde código:

```tsx
import { notFound } from 'next/navigation';

if (!data) notFound();
```

### `template.tsx`

```tsx
export default function Template({ children }: { children: React.ReactNode }) {
  return (
    <div className="template-wrapper">
      {children}
    </div>
  );
}
```

## 5. 🧠 Middleware: Protección de Rutas

```ts
// middleware.ts (en raíz)
import { NextRequest, NextResponse } from 'next/server';

export function middleware(request: NextRequest) {
  const token = request.cookies.get('token')?.value;

  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/dashboard/:path*', '/profile', '/settings'],
};
```

## 6. 📄 Otros Archivos Automáticos de Next.js

| Archivo              | Ubicación           | Función                                                                 |
|----------------------|---------------------|--------------------------------------------------------------------------|
| `favicon.ico`        | `public/`           | Icono de la pestaña del navegador.                                      |
| `robots.txt`         | `public/`           | Define reglas para motores de búsqueda.                                 |
| `sitemap.xml`        | `public/`           | Mejora el SEO indicando la estructura de rutas.                         |
| `manifest.json`      | `public/`           | Para configurar Progressive Web Apps (PWA).                             |
| `app/template.tsx`   | `app/`              | Layout alternativo sin mantener estado entre rutas.                     |

### 📱 Ejemplo de `manifest.json`

El archivo `manifest.json` permite que tu aplicación web pueda instalarse como una app móvil. Se coloca en la carpeta `public/`.

```json
{
  "name": "Krloz Medina Portfolio",
  "short_name": "Portafolio",
  "description": "Portafolio profesional de Krloz Medina - Fullstack Developer & Electrónica",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#1a202c",
  "orientation": "portrait",
  "icons": [
    {
      "src": "/favicon.ico",
      "sizes": "64x64 32x32 24x24 16x16",
      "type": "image/x-icon"
    },
    {
      "src": "/icon-192.png",
      "type": "image/png",
      "sizes": "192x192"
    },
    {
      "src": "/icon-512.png",
      "type": "image/png",
      "sizes": "512x512"
    }
  ]
}
```

👉 **Consejo**: Puedes generar los íconos automáticamente usando herramientas como [RealFaviconGenerator](https://realfavicongenerator.net/). Luego, simplemente colócalos en `public/`.

### 🤖 Ejemplo de `robots.txt`

Ubicación: `/public/robots.txt`

```txt
User-agent: *
Allow: /
Sitemap: https://tudominio.com/sitemap.xml
```

**Descripción**:

- `User-agent: *` → Aplica a todos los bots.
- `Allow: /` → Permite el rastreo de todo el sitio.
- `Sitemap:` → URL absoluta del sitemap, mejora el SEO al indicar la estructura de tu sitio.

👉 **Tip**: Puedes bloquear rutas específicas usando `Disallow: /ruta/privada/` si lo necesitas.

### 🗺️ Ejemplo de sitemap.xml

Ubicación: `/public/sitemap.xml` (también puedes generarlo dinámicamente desde API si lo prefieres).

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://tudominio.com/</loc>
    <lastmod>2025-01-01</lastmod>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://tudominio.com/about</loc>
    <lastmod>2025-01-01</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
</urlset>
```

**Campos comunes**:

- `<loc>`: URL de la página.
- `<lastmod>`: Fecha de última modificación.
- `<changefreq>`: Frecuencia esperada de cambio (daily, weekly, monthly, etc.).
- `<priority>`: Prioridad relativa de la página (0.0 a 1.0).

## 7. 🧪 Estructura Sugerida del Proyecto

```
/app
  ├── layout.tsx
  ├── page.tsx
  ├── globals.css
  ├── loading.tsx
  ├── not-found.tsx
  ├── error.tsx
  ├── template.tsx
  ├── about/
  │   ├── page.tsx
  │   └── page.module.css
  ├── blog/
  │   └── [slug]/
  │       ├── page.tsx
  │       └── not-found.tsx
/public
  ├── favicon.ico
  ├── robots.txt
  ├── sitemap.xml
  ├── manifest.json
/middleware.ts
/next.config.js
```

## 🗺️ 8. Sitemap Dinámico y `robots.txt` en Next.js

### 📌 ¿Qué es un sitemap dinámico?

Un sitemap dinámico permite generar automáticamente un archivo XML con todas las rutas del sitio, incluyendo rutas dinámicas, y mantenerlo siempre actualizado. Esto es ideal cuando el contenido de tu sitio cambia con frecuencia (blogs, productos, perfiles, etc.).

### ✅ Ventajas:

- **SEO mejorado**: Google puede rastrear mejor tus páginas.
- **Automatización**: No necesitas actualizar el sitemap manualmente.
- **Escalabilidad**: Perfecto para sitios con muchas rutas dinámicas.

### 🛠️ Implementación en Next.js (App Router)

📁 Crear el archivo `app/api/sitemap/route.ts`:

```ts
// app/api/sitemap/route.ts

import { NextResponse } from 'next/server';

export async function GET() {
  const baseUrl = 'https://tudominio.com';

  // Simula rutas dinámicas (puedes traerlas de una base de datos)
  const posts = [
    { slug: 'primer-post', lastmod: '2025-05-01' },
    { slug: 'segundo-post', lastmod: '2025-05-06' },
  ];

  const urls = posts.map(post => `
    <url>
      <loc>${baseUrl}/blog/${post.slug}</loc>
      <lastmod>${post.lastmod}</lastmod>
      <changefreq>monthly</changefreq>
      <priority>0.8</priority>
    </url>
  `).join('');

  const sitemap = `<?xml version="1.0" encoding="UTF-8"?>
    <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
      <url>
        <loc>${baseUrl}</loc>
        <lastmod>2025-05-01</lastmod>
        <changefreq>monthly</changefreq>
        <priority>1.0</priority>
      </url>
      ${urls}
    </urlset>
  `;

  return new NextResponse(sitemap, {
    headers: {
      'Content-Type': 'application/xml',
    },
  });
}
```

> 🔗 Accesible en `https://tudominio.com/api/sitemap`

### 🐾 Ejemplo de `robots.txt`

Ubica este archivo en la carpeta `public/`:

```txt
# public/robots.txt

User-agent: *
Allow: /

Sitemap: https://tudominio.com/api/sitemap
```
