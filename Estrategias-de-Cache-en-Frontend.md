# 📦 Wiki – Estrategias de Cache en Frontend

## 📌 ¿Qué es cache?
El **cache** es una técnica para almacenar datos obtenidos (normalmente desde una API) con el fin de:
- Reducir llamadas innecesarias al servidor
- Mejorar el rendimiento
- Mejorar la experiencia del usuario
- Disminuir tiempos de carga

---

## 🔹 SWR (Stale-While-Revalidate)

### ¿Qué es?
**SWR** es una librería de React creada por Vercel basada en la estrategia  
**Stale-While-Revalidate**:
1. Muestra datos del cache
2. Hace fetch en segundo plano
3. Actualiza la UI si hay cambios

---

### Instalación
```bash
npm install swr
```

### Ejemplo básico

```ts
import useSWR from 'swr';

const fetcher = (url: string) => fetch(url).then(res => res.json());

const { data, isLoading, error } = useSWR('/api/v2/gallery', fetcher);
```

### Infinite Scroll

```ts
import { useSWRInfinite } from 'swr/infinite';

const getKey = (pageIndex: number) => `/api/v2/gallery?page=${pageIndex}`;

const { data, size, setSize } = useSWRInfinite(getKey, fetcher);
```

### ✅ Pros

- Muy fácil de implementar
- Cache automático por URL
- Revalidación en segundo plano
- Ideal para infinite scroll
- Perfecto para páginas públicas

### ❌ Contras

- No ideal para flujos complejos
- No gestiona bien mutaciones críticas
- No centraliza estado global

### 📌 Cuándo usar

- Blogs
- Gallery
- Landing pages
- Dashboards de solo lectura

## 🔹 RTK Query (Redux Toolkit Query)

### ¿Qué es?

RTK Query es una solución de **fetch + cache + estado global**, integrada con Redux Toolkit.

### Ejemplo

```ts
const { data, isLoading } = useGetProjectsQuery();
```

### Mutación

```ts
const [createProject] = useCreateProjectMutation();

```

### ✅ Pros

- Cache inteligente por endpoint
- Manejo avanzado de mutaciones
- Ideal para CRUD
- Integración con auth y roles
- Control centralizado

### ❌ Contras

- Más boilerplate
- Requiere Redux
- Overkill para páginas simples

### 📌 Cuándo usar

- Dashboards privados
- Admin panels
- CRUD complejos
- Aplicaciones con roles

## 🔹 Cache Manual (useState + useEffect)

### ¿Qué es?

Implementación básica sin librerías externas.

### Ejemplo

```ts
useEffect(() => {
  fetch('/api/data')
    .then(res => res.json())
    .then(setData);
}, []);
```

### ✅ Pros

- Control total
- Sin dependencias externas

### ❌ Contras

- No hay cache real
- Repetición de lógica
- Difícil de escalar

### 📌 Cuándo usar

- Prototipos
- Casos muy simples

## 🔹 Cache a Nivel Servidor (Next.js)

### ¿Qué es?

Cache controlado desde el servidor usando ISR o RSC.

### Ejemplo

```ts
fetch('/api/data', {
  next: { revalidate: 60 }
});
```

### ✅ Pros

- Muy rápido
- Ideal para SEO
- Reduce JS en cliente

### ❌ Contras

- No interactivo
- No ideal para filtros dinámicos

### 📌 Cuándo usar

- Home
- Landing pages
- Contenido estático

## 🧠 Comparación General

| Estrategia | Tipo de cache | Dónde vive el estado | Complejidad | Ideal para | Pros | Contras |
|----------|---------------|---------------------|-------------|-----------|------|---------|
| **SWR** | Cliente (stale-while-revalidate) | Memoria del navegador | Baja | Gallery, Blog, páginas públicas, infinite scroll | Fácil de usar, cache automático por URL, revalidación en background, muy performante | No ideal para flujos complejos, mutaciones limitadas |
| **SWR Infinite** | Cliente paginado | Memoria del navegador | Media | Infinite scroll, listas largas | Control de paginación, excelente UX | Requiere control manual del scroll |
| **RTK Query** | Cliente + estado global | Redux Store | Alta | Dashboards, CRUD, admin panels | Cache inteligente, manejo de mutaciones, invalidación automática | Boilerplate, depende de Redux |
| **Next.js Server Cache (ISR / RSC)** | Servidor | Edge / Server | Media | SEO, landing pages, contenido estático | Muy rápido, excelente SEO, menos JS | Poco dinámico, no ideal para filtros |
| **Cache Manual (useEffect)** | Cliente | Estado local | Baja | Prototipos, pruebas | Control total, sin librerías | Sin cache real, no escala |
| **HTTP Cache (Headers)** | Navegador / CDN | Browser / CDN | Media | Assets, imágenes, APIs públicas | Reduce carga del servidor | Poco control desde React |

## 🏁 Conclusión

No existe una única estrategia de cache correcta.

- **SWR** → simplicidad y rendimiento para contenido público
- **RTK Query** → control total para aplicaciones complejas
- **Server Cache** → SEO y velocidad
- **Cache manual*( → solo para casos muy pequeños

👉 Elegir la estrategia correcta depende del **tipo de página**,

👉 del **nivel de interacción**,

👉 y de la **criticidad de los datos**.