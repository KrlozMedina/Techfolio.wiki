# 🧠 Wiki – Arquitectura API
## Stack: Next.js + TypeScript + MongoDB

---

# 1️⃣ Conceptos Fundamentales

## 🔹 Schema
Define la estructura de los datos en la base de datos.

- Tipos de campos
- Required
- Defaults
- Índices
- Validaciones básicas

Responsabilidad: Persistencia.

---

## 🔹 Document
Instancia real guardada en la base de datos.

Incluye:
- `_id`
- timestamps
- métodos del ORM/ODM

Es el objeto que devuelve MongoDB.

---

## 🔹 Model
Clase que permite interactuar con la colección.

Permite:
- create()
- find()
- update()
- delete()

Es la puerta de acceso a la base de datos.

---

## 🔹 Interface (TypeScript)
Contrato de tipos.

- Solo existe en compilación
- No valida en runtime
- Mejora autocompletado y seguridad de tipos

Responsabilidad: Tipado estático.

---

## 🔹 DTO (Data Transfer Object)

Define qué datos entran o salen de la API.

Sirve para:
- Validar inputs
- No exponer campos sensibles
- Separar estructura externa de interna

Puede validarse con librerías como Zod.

---

## 🔹 Service

Contiene la lógica de negocio.

Ejemplos:
- Verificar que usuario no exista
- Hashear contraseña
- Aplicar reglas
- Transformar datos

Responsabilidad: Cerebro de la aplicación.

---

# 2️⃣ Separación de Responsabilidades

| Capa      | Qué hace | Qué NO debe hacer |
|------------|----------|-------------------|
| Route      | Recibir request / devolver response | Lógica compleja |
| Service    | Reglas de negocio | Manejo HTTP |
| Model      | Acceso DB | Lógica de negocio |
| DTO        | Validación / exposición | Persistencia |
| Interface  | Tipado | Validación runtime |

---

# 3️⃣ Estructura Recomendada (Escalable)

```pgsql
src/
│
├── app/
│   └── api/
│
├── lib/
│   └── db.ts
│
├── models/
│
├── services/
│
├── dtos/
│
├── schemas/
│
├── types/
│
└── config/
```
---

# 4️⃣ Versión Mínima Profesional (MVP)

Para proyecto pequeño:

```bash
src/
├── app/api/
├── lib/db.ts
├── models/
├── services/
└── types/
```


- Sin DTO si no es necesario
- Validación simple en service

---

# 5️⃣ Cuándo Simplificar

Puedes simplificar si:

- Es CRUD simple
- No hay reglas complejas
- Es proyecto personal
- No hay múltiples roles

---

# 6️⃣ Cuándo NO Simplificar

No simplifiques si:

- Hay lógica financiera
- Hay permisos/roles
- Es proyecto en equipo
- Necesitas tests
- Va a escalar

---

# 7️⃣ Flujo Correcto de una Request

1. `route.ts` recibe request  
2. Llama al Service  
3. Service valida datos  
4. Service usa Model  
5. DB responde  
6. Service transforma respuesta  
7. Route devuelve JSON  

---

# 8️⃣ Regla Profesional

Empieza simple.  
Escala cuando la complejidad aparezca.  
No diseñes para una arquitectura enterprise si estás validando un MVP.

