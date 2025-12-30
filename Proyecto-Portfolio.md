# 📘 Proyecto Portfolio (Next.js App Router)

Esta wiki define el **estándar obligatorio** del proyecto.
Todo lo que no cumpla esto **no se considera terminado**.

---

## 0️⃣ Principios base del proyecto

* App Router (Next.js 13+)
* Server Components por defecto
* `'use client'` **solo si es obligatorio**
* Datos → mocks o API (nunca hardcodeados en páginas)
* UI desacoplada de data
* Idioma vía `LanguageContext`
* Cache con RTK Query
* Rutas claras y predecibles

---

## 1️⃣ Estructura correcta del proyecto

```
app/
 ├─ projects/
 │   ├─ services/
 │   ├─ testimonials/
 │   ├─ case-studies/
 │   │   ├─ [slug]/
 │   │   └─ page.tsx
 │   └─ layout.tsx
 ├─ unauthorized/
 ├─ resume/
 └─ layout.tsx

mocks/
 ├─ services.mock.ts
 ├─ testimonials.mock.ts
 ├─ caseStudies.mock.ts

store/
 └─ services/
     └─ caseStudiesApi.ts

components/
 ├─ atoms/
 ├─ molecules/
 ├─ organisms/
 └─ templates/

context/
 └─ LanguageContext.tsx
```

---

## 2️⃣ Reglas OBLIGATORIAS por página

### ✅ Toda página debe tener:

* `metadata`
* Un solo `<h1>`
* HTML semántico
* Estilos separados (`.module.css / .scss`)
* Data externa (mock o API)
* Manejo de:

  * loading
  * error
  * empty state

### ❌ Prohibido:

* Hardcodear data
* Lógica compleja en JSX
* `use client` sin necesidad
* `params.slug` en Client Components
* Promises dentro de Client Components

---

## 3️⃣ SEO – reglas reales (no marketing)

### 📌 Metadata

* **Layout** → SEO global
* **Page** → SEO específico

```ts
export const metadata = {
  title: 'Case Studies | Portfolio',
  description: 'Real success stories and projects',
}
```

### 📌 Contenido

* Texto visible indexable
* Nada crítico solo con JS
* Slugs legibles
* Imágenes optimizadas

---

## 4️⃣ Accesibilidad (AA mínimo)

* `<main>`, `<section>`, `<article>`
* Botones reales
* `alt` descriptivo
* Focus visible
* Navegación por teclado
* Idioma consistente

---

## 5️⃣ i18n (cuando se active formalmente)

### Decisiones ya tomadas

* **NO** next-intl por ahora
* **SÍ** LanguageContext
* Textos centralizados
* Keys semánticas

```ts
texts.caseStudies.title
```

❌ Nunca:

```tsx
isSpanish ? 'Texto' : 'Text'
```

---

## 6️⃣ Mocks – reglas claras

### Todo mock debe:

* Estar tipado
* Ser reutilizable
* Simular API real

Ejemplo:

```ts
export interface CaseStudy {
  slug: string
  es: Content
  en: Content
}
```

❌ No:

* JSON pegado en la página
* Duplicar mocks por página

---

## 7️⃣ API + RTK Query

### Reglas

* RTK Query = cache + control
* Un endpoint = una responsabilidad
* Respuesta tipada
* Error handling real

```ts
useGetCaseStudiesQuery(lang)
```

### Cache

* Por defecto activo
* Re-fetch solo cuando cambia idioma

---

## 8️⃣ Slugs y rutas dinámicas (MUY IMPORTANTE)

### ✔ Correcto

* Slug calculado
* Página **Server Component**
* `notFound()` en server

```tsx
export default function Page({ params }: Props) {}
```

### ❌ Errores que ya vimos

* `'use client'` en `[slug]/page.tsx`
* `params.slug` en Client Component
* Async Client Component

---

## 9️⃣ Skeleton loaders

### Cuándo usar

* Fetch de datos
* Listas
* Cards

### Cómo

* Skeleton separado
* Misma estructura visual
* Nunca `return <p>Loading...`

---

## 🔟 Cards (Services, Testimonials, Case Studies)

### Reglas

* Card reutilizable
* Props claras
* Accesible
* Clickable con `<Link>`

---

## 1️⃣1️⃣ Guards y rutas protegidas

### Estrategia

* Guard en layout o middleware
* Página `/unauthorized` dedicada
* Redirección controlada

❌ No validar en cada página manualmente

---

## 1️⃣2️⃣ Resume / CV

* NO es mock
* PDF estático en `/public`
* Descarga controlada
* Botón accesible
* Estilos separados

---

## 1️⃣3️⃣ Checklist FINAL antes de commit

* [ ] Metadata correcta
* [ ] Sin hardcode
* [ ] Sin `use client` innecesario
* [ ] Rutas limpias
* [ ] Slugs funcionales
* [ ] Accesible
* [ ] Cache funcionando
* [ ] Estilos desacoplados

---

## Conclusión técnica (crítica)

Lo que hicimos **NO fue solo refactor**:

* Definimos arquitectura
* Corregimos errores de App Router
* Establecimos estándar profesional
* Dejamos base escalable

Siguiente pasos lógicos:

1. Middleware auth
2. Tests de rutas
3. i18n formal
4. Performance audit

Si quieres, el siguiente paso puede ser:

* 🔍 Auditoría real página por página
* 🧪 Tests
* 🔐 Auth real

Tú decides.
