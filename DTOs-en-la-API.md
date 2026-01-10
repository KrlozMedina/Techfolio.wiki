# 📘 Wiki – DTOs en la API (Portfolio Backend)

Esta wiki documenta **qué DTOs existen**, **para qué sirven**, **cuándo usarlos** y **qué endpoint los consume o devuelve**.
Aplica para APIs con **MongoDB + Mongoose + Next.js API Routes**.

---

## 🧠 ¿Qué es un DTO?

Un **DTO (Data Transfer Object)** define **exactamente qué datos entran o salen** de la API.

**NO es:**

* El schema de Mongoose
* La interfaz interna del modelo
* La entidad completa de la base de datos

**SÍ es:**

* Un contrato entre backend y cliente
* Una capa de seguridad
* Una forma de versionar sin romper clientes

---

## 🧱 Clasificación general de DTOs

```
INPUT DTOs   → datos que ENTRAN
OUTPUT DTOs  → datos que SALEN
```

---

# 🔹 INPUT DTOs (Request)

## 1️⃣ Create DTO

### 📌 Uso

Crear un recurso nuevo.

### 📌 Endpoint

```
POST /api/v2/projects
```

### 📌 Ejemplo

```json
{
  "projectInfo": {
    "es": { "title": "Hotel Alura", "description": "..." },
    "en": { "title": "Hotel Alura", "description": "..." }
  },
  "tags": {
    "technologyIds": ["64f1...", "64f2..."],
    "platformId": "Web"
  },
  "urls": {
    "repository": "https://github.com/...",
    "live": "https://..."
  },
  "assets": {
    "main": "https://img.jpg",
    "blur": "https://blur.jpg"
  },
  "importanceScore": 2,
  "status": "finished"
}
```

📌 **Reglas**

* Validación estricta (Zod)
* No incluye `_id`, `createdAt`
* Puede generar campos automáticamente (`slug`)

---

## 2️⃣ Update DTO

### 📌 Uso

Actualizar parcialmente un recurso.

### 📌 Endpoint

```
PUT /api/v2/projects/:id
```

### 📌 Ejemplo

```json
{
  "projectInfo": {
    "es": {
      "title": "Hotel Alura actualizado"
    }
  },
  "status": "finished"
}
```

📌 **Reglas**

* Todos los campos opcionales
* **NO** permite editar `slug`, `_id`
* Rechaza campos prohibidos

---

## 3️⃣ Search / Filter DTO

### 📌 Uso

Filtrar, buscar y paginar.

### 📌 Endpoint

```
GET /api/v2/projects?status=finished&page=1&limit=6
```

### 📌 Ejemplo

```json
{
  "query": "next",
  "total": 2,
  "results": [
    {
      "type": "project",
      "slug": "portfolio-nextjs",
      "title": "Portafolio en Next.js",
      "shortDescription": "Portafolio personal construido con Next.js y TypeScript",
      "url": "/projects/portfolio-nextjs"
    },
    {
      "type": "technology",
      "slug": "nextjs",
      "name": "Next.js",
      "url": "/technologies/nextjs"
    }
  ]
}
```

📌 **Reglas**

* TODO es opcional
* Viene desde `req.query`
* Se valida antes de tocar la DB

---

# 🔹 OUTPUT DTOs (Response)

## 4️⃣ Public List DTO

### 📌 Uso

Listados públicos (cards, grids).

### 📌 Endpoint

```
GET /api/v2/projects
```

### 📌 Ejemplo de respuesta

```json
{
  "slug": "hotel-alura",
  "title": "Hotel Alura",
  "description": "Booking platform",
  "technologies": ["Next.js", "MongoDB"],
  "image": "https://img.jpg"
}
```

📌 **Características**

* Campos mínimos
* Optimizado para performance
* Ideal para landing pages

---

## 5️⃣ Public Detail DTO

### 📌 Uso

Vista de detalle pública.

### 📌 Endpoint

```
GET /api/v2/projects/:slug
```

### 📌 Ejemplo

```json
{
  "slug": "hotel-alura",
  "title": "Hotel Alura",
  "description": "...",
  "technologies": ["Next.js", "MongoDB"],
  "repositoryUrl": "...",
  "liveUrl": "...",
  "assets": {
    "main": "...",
    "blur": "..."
  }
}
```

📌 **NO incluye**

* Status interno
* IDs
* Auditoría

---

## 6️⃣ Admin DTO

### 📌 Uso

Panel administrativo.

### 📌 Endpoint

```
GET /api/admin/projects
```

### 📌 Ejemplo

```json
{
  "id": "64f...",
  "slug": "hotel-alura",
  "status": "draft",
  "importanceScore": 3,
  "createdAt": "2025-01-01"
}
```

📌 **Incluye**

* Estados
* Flags
* Fechas
* IDs

📌 **Protegido por RBAC**

---

## 7️⃣ Analytics DTO

### 📌 Uso

Métricas y reporting.

### 📌 Endpoint

```
GET /api/analytics/projects
```

### 📌 Ejemplo

```json
{
  "projectId": "64f...",
  "views": 1240,
  "clicks": 210,
  "technologies": ["Next.js", "MongoDB"]
}
```

📌 **No representa una entidad**
📌 Datos agregados

---

# 🔄 DTOs Privados vs Públicos

## DTO Privado (Internal)

* Uso interno del backend
* Puede cambiar sin romper clientes
* Incluye IDs, refs, flags

## DTO Público

* Contrato estable
* Pensado para frontend
* Seguro

👉 **Nunca expongas DTOs internos directamente**

---

# 🧠 Mapper (por qué existe)

Un **mapper** convierte:

```
Mongoose Document → DTO Público
```

Ejemplo:

```ts
toProjectPublicListDTO(project)
```

📌 Ventajas:

* No dependes del schema
* Cambias DTO sin tocar DB
* Control total de salida

---

# 📁 Estructura recomendada

```
src/
 ├─ dto/
 │   ├─ project/
 │   │   ├─ project.create.dto.ts
 │   │   ├─ project.update.dto.ts
 │   │   ├─ project.public.list.dto.ts
 │   │   ├─ project.public.detail.dto.ts
 │   │   ├─ project.admin.dto.ts
 │   │   └─ project.analytics.dto.ts
 │   └─ technology/
 ├─ mappers/
 │   ├─ project.mapper.ts
 │   └─ technology.mapper.ts
```

---

# 🧩 Regla final (no negociable)

> **Un endpoint = un DTO de salida claro**

Si dudas qué DTO usar → el endpoint está mal definido.
