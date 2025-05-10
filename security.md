
# Seguridad en Aplicaciones Full Stack (Next.js + NestJS)

## Índice

1. [Transmisión segura de contraseñas](#1-transmisión-segura-de-contraseñas)  
2. [Tokens de acceso y refresh](#2-tokens-de-acceso-y-refresh)  
3. [Validación de autenticación](#3-validación-de-autenticación)  
4. [Protección contra ataques comunes](#4-protección-contra-ataques-comunes)  
   - [XSS](#xss-cross-site-scripting)  
   - [CSRF](#csrf-cross-site-request-forgery)  
   - [Rate Limiting](#rate-limiting)  
5. [Middleware vs HOC](#5-middleware-vs-hoc)  
6. [Registro de accesos y errores (Logs)](#6-registro-de-accesos-y-errores-logs)  
7. [Recursos útiles](#7-recursos-útiles)

---

## 1. Transmisión segura de contraseñas

**Buenas prácticas:**
- No realizar hashing en el cliente.
- Usar solo HTTPS.
- El hasheo debe hacerse en el backend con `bcrypt`.

**Ejemplo (NestJS):**
```ts
import * as bcrypt from 'bcrypt';

async function hashPassword(password: string) {
  return bcrypt.hash(password, 10);
}

async function validatePassword(input: string, hash: string) {
  return bcrypt.compare(input, hash);
}
```

---

## 2. Tokens de acceso y refresh

**Access Token:**
- Duración corta (ej. 15 minutos).
- Se usa en cada solicitud al servidor.

**Refresh Token:**
- Duración larga (ej. 7 días).
- Sirve para renovar el access token.

**Dónde guardarlos:**
- En cookies `httpOnly` y `secure`.

**Ejemplo (NestJS):**
```ts
const accessToken = this.jwtService.sign(payload, { expiresIn: '15m' });
const refreshToken = this.jwtService.sign(payload, { expiresIn: '7d', secret: process.env.REFRESH_SECRET });
```

**Ejemplo (Next.js API):**
```ts
res.setHeader('Set-Cookie', [
  serialize('accessToken', accessToken, {
    httpOnly: true,
    secure: true,
    sameSite: 'Strict',
    path: '/',
  }),
]);
```

---

## 3. Validación de autenticación

**Backend (NestJS):**
```ts
@UseGuards(JwtAuthGuard)
@Get('profile')
getProfile(@Request() req) {
  return req.user;
}
```

**Frontend (Next.js) - HOC:**
```tsx
export function withAuth(Component) {
  return function Protected(props) {
    const { user } = useUserContext();
    const router = useRouter();

    useEffect(() => {
      if (!user) router.push('/login');
    }, [user]);

    return user ? <Component {...props} /> : null;
  };
}
```

---

## 4. Protección contra ataques comunes

### XSS (Cross-Site Scripting)
- No usar `dangerouslySetInnerHTML` sin sanitizar.
- Aplicar CSP (Content Security Policy).

**Ejemplo de CSP (Next.js middleware):**
```ts
res.headers.set("Content-Security-Policy", "default-src 'self'; script-src 'self'");
```

### CSRF (Cross-Site Request Forgery)
- Usa cookies con:
  - `httpOnly: true`
  - `sameSite: 'Strict'`
  - `secure: true`
- Alternativamente, usa un token CSRF en cabecera personalizada (`x-csrf-token`).

### Rate Limiting

**Ejemplo en NestJS:**
```ts
@Throttle(10, 60) // 10 solicitudes por minuto
```

**Configuración global:**
```ts
ThrottlerModule.forRoot({
  ttl: 60,
  limit: 10,
});
```

---

## 5. Middleware vs HOC

|                  | Middleware (NestJS)                  | HOC (Next.js)                            |
|------------------|--------------------------------------|------------------------------------------|
| Nivel            | Backend                              | Frontend                                 |
| Función          | Valida tokens antes de acceder       | Redirige en el cliente                   |
| Seguridad real   | Sí                                   | No (solo visual, puede saltarse)         |
| Ejemplo          | `@UseGuards(JwtAuthGuard)`           | `withAuth(PageComponent)`                |

---

## 6. Registro de accesos y errores (Logs)

**Qué registrar:**
- IP del usuario
- Fecha/hora
- Endpoint accedido
- Resultado (éxito o error)

**Ejemplo en MongoDB:**
```ts
await this.logsService.create({
  userId,
  action: 'LOGIN_SUCCESS',
  ip: req.ip,
  timestamp: new Date()
});
```

**Modelo sugerido:**
```json
{
  "userId": "abc123",
  "action": "LOGIN_FAILURE",
  "ip": "123.45.67.89",
  "timestamp": "2025-05-10T14:00:00Z"
}
```

---

## 7. Recursos útiles

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [JWT.io](https://jwt.io/)
- [CSRF Explained](https://owasp.org/www-community/attacks/csrf)
- [Throttling en NestJS](https://docs.nestjs.com/security/rate-limiting)
- [DOMPurify (XSS sanitizer)](https://github.com/cure53/DOMPurify)
