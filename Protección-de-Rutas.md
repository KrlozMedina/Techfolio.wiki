# 🛡️ Protección de Rutas con Middleware en Next.js

![Protección de Rutas con Middleware](./An_guide_in_Spanish_titled_"🛡️_Protección_de_Rutas.png")

## 📌 ¿Qué es un Middleware?

El `middleware` en Next.js es una función que se ejecuta **antes de que se renderice una página**. Se utiliza principalmente para:

- Redirigir usuarios según su estado de autenticación.
- Validar tokens de sesión.
- Reescribir rutas.
- Controlar el acceso a ciertas páginas y APIs.

## 🔐 Casos de uso comunes

- **Redirigir a `/login`** si el usuario intenta acceder a una ruta protegida sin iniciar sesión.
- **Evitar acceso a `/login`** si el usuario ya ha iniciado sesión.
- **Proteger rutas API** (`/api/v2/...`) permitiendo solo llamadas con sesión válida.
- **Gestionar sesiones de forma centralizada**, sin repetir lógica en cada página.

## 🧠 Cómo funciona

1. **Token JWT** guardado en cookie `authToken` segura.
2. **getSession()** lee y valida el token.
3. **Middleware** revisa la sesión y decide si permite acceso, redirige o retorna error.
4. **Backend** valida JWT en rutas protegidas.

## 🚀 Implementación (App Router)

1. Crear archivo `middleware.ts` en la raíz:

```ts
import { NextRequest, NextResponse } from 'next/server';
import { getSession } from '@/lib/auth/session';
import { REDIRECT_ROUTES, PROTECTED_ROUTES, PUBLIC_ROUTES } from '@/lib/config';

export async function middleware(request: NextRequest) {
  const { pathname, origin } = request.nextUrl;
  const session = await getSession();

  const isAuthenticated = Boolean(session);
  const isProtectedRoute = PROTECTED_ROUTES.some((route) => pathname.startsWith(route));
  const isPublicRoute = PUBLIC_ROUTES.some((route) => pathname.startsWith(route));

  if (isProtectedRoute && !isAuthenticated) {
    return NextResponse.redirect(`${origin}${REDIRECT_ROUTES.toLogin}`);
  }

  if (isPublicRoute && isAuthenticated) {
    return NextResponse.redirect(`${origin}${REDIRECT_ROUTES.toDashboard}`);
  }

  if (pathname.startsWith('/api/v2/') && !pathname.startsWith('/api/v2/auth') && request.method !== 'GET') {
    if (!isAuthenticated) {
      return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
    }
  }

  return NextResponse.next();
}
```

2. Configurar el `matcher` para aplicar el middleware en rutas específicas:

```ts
export const config = {
  matcher: [
    '/blog/:path*',
    '/clients/:path*',
    '/contact/:path*',
    '/dashboard/:path*',
    '/gallery/:path*',
    '/login',
    '/profile/:path*',
    '/projects/:path*',
    '/resources/:path*',
    '/resume/:path*',
    '/unauthorized',
    '/api/v2/:path*',
  ],
};
```

> 📌 El `matcher` permite aplicar el middleware solo a las rutas deseadas.

## 🗂️ Gestión de sesiones con JWT

- `getSession(request: NextRequest)`: obtiene la sesión decodificando el JWT de la cookie `authToken`.
- `createToken(username: string, isDummy: boolean)`: genera el JWT con `username` e información adicional.
- `verifyToken(token: string)`: valida el JWT y retorna los datos de sesión.

### Ejemplo `session.ts`

```ts
import { cookies } from 'next/headers';
import { verifyToken, SessionPayload } from './token';


export async function getSession(): Promise<SessionPayload | null> {
const store = await cookies();
const token = store.get('authToken')?.value;
if (!token) return null;
try {
return verifyToken(token);
} catch {
return null;
}
}
```

Ejemplo `token.ts`

```ts
import jwt from 'jsonwebtoken';
import { AUTH_CONFIG, JWT_SECRET } from './config';


export interface SessionPayload {
username: string;
isDummy: boolean;
}


export function createToken(username: string, isDummy = false): string {
return jwt.sign({ username, isDummy }, JWT_SECRET, { expiresIn: AUTH_CONFIG.TOKEN_EXPIRATION });
}


export function verifyToken(token: string): SessionPayload {
try {
return jwt.verify(token, JWT_SECRET) as SessionPayload;
} catch (e) {
throw new Error('Invalid or expired token');
}
}
```

## 🖼️ Diagrama de flujo

<img width="812" height="294" alt="image" src="https://github.com/user-attachments/assets/ee5ad3b1-157f-4f13-85ee-e046121ce7de" />

> El diagrama de flujo en la imagen muestra claramente cómo un usuario inicia sesión, se genera el JWT en la cookie authToken, el middleware valida la sesión y decide si permitir acceso, redirigir o retornar un error 401.

## ✅ Buenas prácticas

- Usa cookies **httpOnly** para tokens y sesiones (más seguro).
- Mantén las rutas protegidas centralizadas en el middleware.
- Evita lógica redundante en componentes (`useEffect` innecesario).
- Asegura que tu backend invalide sesiones expiradas.
- En entornos Edge, usa JWT sin módulos Node.js no soportados como `crypto` nativo.