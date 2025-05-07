# 🗺️ Next.js Routing Overview: App Router vs Pages Router

> 📄 **Resumen**: Esta wiki describe las diferencias entre los dos sistemas de enrutamiento de Next.js (`pages/` y `app/`), cómo elegir entre ellos y cómo configurarlos correctamente en tu proyecto.

## 🧩 ¿Qué es el sistema de rutas en Next.js?

Next.js ofrece dos sistemas de enrutamiento:

- `Pages Router` (basado en la carpeta `pages/`)
- `App Router` (basado la carpeta `app/`, introducido en Next.js 13)

Ambos son sistemas **basados en archivos**, pero ofrecen distintos niveles de flexibilidad, organización y características modernas.

## ⚙️ Configuración del Proyecto

### ✅ Usar Pages Router

1. Crea un proyecto normalmente con:

   ```bash
   npx create-next-app my-app
   ```

2. Elige "**No**" cuando te pregunte si deseas usar el App Router.

3. Asegúrate de tener una estructura como esta:

   ```pgsql
   /pages
   ├─ index.tsx     → /
   ├─ login.tsx     → /login
   └─ dashboard.tsx → /dashboard
   ```

### ✅ Usar App Router

1. Crea el proyecto y elige "**Sí**" cuando te pregunte si deseas usar el App Router (Next.js 13+).

2. Asegúrate de tener una estructura así:

   ```pgsql
   /app
   ├─ layout.tsx            → diseño global
   ├─ page.tsx              → /
   └─ login/
         └─ page.tsx          → /login
   ```

3. Tu `next.config.js` debe tener:

   ```js
   experimental: {
   appDir: true
   }
   ```

## 📁 Pages Router

### 📌 Descripción:

Sistema tradicional, estable y ampliamente usado en versiones anteriores de Next.js.

### ✅ Características:

- Basado en `pages/`
- Menor complejidad
- Compatible con `getServerSideProps`, `getStaticProps`

## 🧱 App Router

### 📌 Descripción:

Nuevo sistema basado en `app/` que permite layouts anidados, React Server Components y mejor organización.

### ✅ Características:

- Soporte para `layout.tsx`, `error.tsx`, `loading.tsx`, etc.
- Rutas más dinámicas y estructuradas
- React Server Components

## ⚖️ Comparativa rápida

| Característica |	`pages/` Router |	`app/` Router |
|----------------|-------------------|---------------|
| Estabilidad |	Muy estable |	Recomendado desde Next.js 13.4+ |
| Curva de aprendizaje |	Más simple |	Más avanzada y flexible |
| Server Components |	❌ No soporta |	✅ Soporta por defecto |
| Middleware |	Parcial |	Completo |
| Layouts persistentes |	Limitado |	Avanzado (por carpeta) |

## 🎯 Recomendación

- Proyectos nuevos: usar `app/` Router.
- Proyectos existentes: mantener `pages/` Router si ya está configurado.
- No mezcles ambos en producción.