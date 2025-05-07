# 🛡️ Protección de Rutas con Middleware en Next.js

## 📌 ¿Qué es un Middleware?

El `middleware` en Next.js es una función que se ejecuta **antes de que se renderice una página**. Se utiliza principalmente para:

- Redirigir usuarios según su estado de autenticación.
- Aplicar validaciones.
- Reescribir rutas.
- Controlar el acceso a ciertas páginas.

## 🔐 Casos de uso comunes

- **Redirigir a `/login`** si el usuario intenta acceder a una ruta protegida sin iniciar sesión.
- **Evitar acceso a `/login`** si el usuario ya ha iniciado sesión.
- **Gestionar sesiones de forma centralizada**, sin repetir lógica en cada página.

## 🧠 ¿Cómo funciona?

El middleware se define en el archivo `middleware.ts` o `middleware.js` en la carpeta `/src`. Desde ahí, se puede interceptar cualquier ruta y decidir si se permite el acceso o se realiza una redirección.

## 🚀 Implementación (App Router)

1. Crear archivo `middleware.ts` en la raíz:

   ```ts
   import { NextRequest, NextResponse } from 'next/server';

   export function middleware(request: NextRequest) {
   const token = request.cookies.get('token')?.value;
   const pathname = request.nextUrl.pathname;

   const isAuth = !!token;

   const protectedRoutes = ['/dashboard', '/admin'];
   const publicRoutes = ['/login', '/signup'];

   const isProtected = protectedRoutes.some((route) => pathname.startsWith(route));
   const isPublic = publicRoutes.some((route) => pathname.startsWith(route));

   if (isProtected && !isAuth) {
      return NextResponse.redirect(new URL('/login', request.url));
   }

   if (isPublic && isAuth) {
      return NextResponse.redirect(new URL('/dashboard', request.url));
   }

   return NextResponse.next();
   }
   ```

2. Configurar el `matcher` para aplicar el middleware en rutas específicas:

   ```ts
   export const config = {
   matcher: [
      '/dashboard/:path*',
      '/admin/:path*',
      '/login',
      '/signup',
   ],
   };
   ```

> 📌 El `matcher` permite aplicar el middleware solo a las rutas deseadas.

## ⚙️ Diferencias con Pages Router

| Característica |	App Router (v13+) |	Pages Router (hasta v12) |
|-----|-----|-----|
| Middleware |	✅ Totalmente compatible |	✅ Compatible
| Autenticación recomendada |	Middleware y `server components` |	Middleware + `getServerSideProps` |
| Enrutamiento |	Basado en carpetas `app/` |	Basado en carpetas `pages/` |

No hay diferencias técnicas en la **implementación del middleware** entre ambos routers. Sin embargo, en App Router se usa más en conjunto con Server Components y autenticación persistente por cookies o JWT.

## ➕ Cómo proteger rutas adicionales

En el bloque `matcher` puedes agregar más rutas protegidas:

   ```ts
   export const config = {
   matcher: [
      '/dashboard/:path*',
      '/admin/:path*',
      '/profile/:path*',
      '/settings/:path*',
      '/login',
      '/signup',
   ],
   };
   ```

También puedes proteger rutas individuales como:

   ```ts
   export const config = {
   matcher: ['/dashboard', '/profile', '/login'],
   };
   ```

## ✅ Buenas prácticas

- Usa cookies **httpOnly** para tokens y sesiones (más seguro).
- Mantén las rutas protegidas centralizadas en el middleware.
- Evita lógica redundante en componentes (`useEffect` innecesario).
- Asegura que tu backend invalide sesiones expiradas.