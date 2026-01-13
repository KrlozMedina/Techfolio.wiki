# Arquitectura Backend – Modelos, DTOs y Services

## Visión general
Este backend sigue una **arquitectura por capas**, separando responsabilidades para mantener:
- seguridad
- escalabilidad
- testabilidad
- tipado sólido

## 1️⃣ Capas y responsabilidad (la idea clave)

```md
HTTP → Route → Service → Model → MongoDB
                 ↓
               Mapper → DTO → Response
```

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/dff0dbfd-dec9-4fea-9693-3adae2946bbd" />

## 2️⃣ MODELOS (persistencia)

### 🔹 `schema`
Fuente de la verdad

```ts
CategorySchema
```

- Define estructura
- Validaciones
- defaults
- indexes
- hooks (`pre`, `post`)
- vive pegado a Mongo

👉 Aquí va el `pre("save")` del slug.

### 🔹 `document`

```ts
CategoryDocument
```

- Tipado TS del documento vivo
- Métodos de instancia (`this`)
- Solo existe dentro de Mongoose

👉 No debería salir a routes ni services si usas `lean()`.

### 🔹 `interface`

```ts
ICategory
```

- Describe la **forma del dato**
- Independiente de Mongoose
- Útil para:
   - DTOs
   - validaciones
   - servicios
   - tests

👉 Es opcional, pero limpia mucho.

### 🔹 `model`

```ts
Category
```

- Punto de acceso a la colección
- `find`, `create`, `update`
- No tiene lógica
- No conoce DTOs
- No conoce HTTP

👉 Es solo un **repositorio**.

## 3️⃣ DTOs (contrato externo)

**Qué son**

Los DTOs **no son tu modelo**.
Son **lo que permites que salga o entre**.

```ts
CategoryListDTO
CategoryDetailDTO
CreateCategoryDTO
UpdateCategoryDTO
```

Sirven para:

- ocultar campos internos
- controlar idioma
- versionar APIs
- evitar leaks de DB

👉 Cambias DB sin romper clientes.

## 4️⃣ Mappers (adaptadores)

```ts
toCategoryListDTO()
toCategoryDetailDto()
```

Responsabilidad:

- transformar datos DB → DTO
- aplicar idioma
- normalizar ids
- nunca tocar DB

👉 Sin lógica de negocio.

## 5️⃣ SERVICES (negocio)

```ts
category.service.ts
```

Responsabilidades:

- orquestar operaciones
- reglas de negocio
- llamadas a models
- decidir qué pasa

NO deben:

- conocer HTTP
- retornar `NextResponse`
- saber de headers

👉 Devuelven **datos**, no respuestas.

## 6️⃣ ROUTES (HTTP)

```ts
route.ts
```

Responsabilidad:

- auth
- validación request
- status codes
- serialización response

NO deben:

- tener lógica de negocio
- conocer Mongoose
- repetir reglas

👉 Son controladores delgados.

## 7️⃣ Flujo real (ejemplo CREATE)

```md
POST /categories
 ↓
route.ts
  - auth
  - parse body
 ↓
service
  - reglas
  - Category.create()
 ↓
model/schema
  - pre("save") → slug
 ↓
Mongo
 ↑
mapper → DTO
 ↑
NextResponse.json()
```

## 8️⃣ Errores comunes

❌ Usar `Document` fuera del schema

❌ Usar `lean()` y tipar como Document

❌ Poner lógica en routes

❌ DTO = modelo

❌ Service dentro de models

## 9️⃣ Regla final (memorízala)

- **Schema**: cómo se guarda
- **Model**: cómo se accede
- **Service**: qué se hace
- **Mapper**: cómo se expone
- **DTO**: qué se permite
- **Route**: cómo se responde