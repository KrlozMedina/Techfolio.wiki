# Role-Based Access Control (RBAC)

## 1. ¿Qué es RBAC?
RBAC (Role-Based Access Control) es un modelo de control de acceso donde **los permisos se asignan a roles**, y **los usuarios heredan permisos según su rol**.

👉 No se validan usuarios contra acciones, sino **roles contra permisos**.

---

## 2. Objetivos
- Evitar acceso no autorizado a APIs
- Centralizar reglas de autorización
- Escalar permisos sin reescribir lógica
- Tipado fuerte (TypeScript)

---

## 3. Conceptos clave

### Role
Entidad lógica que agrupa permisos.
Ej: `admin`, `editor`, `viewer`

### Permission
Acción atómica del sistema.
Ej: `project:create`, `project:read`

### Policy
Mapa que define qué permisos tiene cada rol.

---

## 4. Roles estándar

| Rol | Descripción |
|---|---|
| admin | Control total del sistema |
| editor | Crear y editar contenido |
| viewer | Solo lectura |

---

## 5. Permisos definidos

```ts
export const PERMISSIONS = {
  PROJECT_READ: "project:read",
  PROJECT_CREATE: "project:create",
  PROJECT_UPDATE: "project:update",
  PROJECT_DELETE: "project:delete",
} as const;
```

## 6. Matriz RBAC

Permiso | admin | editor | viewer
-- | -- | -- | --
project:read | ✅ | ✅ | ✅
project:create | ✅ | ✅ | ❌
project:update | ✅ | ✅ | ❌
project:delete | ✅ | ❌ | ❌


## 7. Política RBAC

```ts
export const RBAC_POLICY = {
  admin: [
    "project:read",
    "project:create",
    "project:update",
    "project:delete",
  ],
  editor: [
    "project:read",
    "project:create",
    "project:update",
  ],
  viewer: ["project:read"],
} as const;
```

## 8. Flujo de autorización

1. Usuario hace login

2. Se genera JWT con `role`

3. Middleware decodifica token

4. API valida:
- ¿Hay sesión?
- ¿El rol tiene permiso?

5. Se permite o bloquea

## 9. Buenas prácticas

✅ Permisos tipados

✅ Roles pequeños

❌ No validar solo autenticación

❌ No hardcodear roles en APIs

## 10. Errores comunes

- Usar if `(role === 'admin')`
- No diferenciar 401 vs 403
- Mezclar auth y business logic

## 11. Reutilización en otros proyectos

RBAC es independiente de:

- Framework
- Base de datos
- Tipo de usuario

Solo requiere:

- JWT con `role`
- Policy centralizada
- Helper de autorización