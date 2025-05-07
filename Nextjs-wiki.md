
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
