# 🌀 Implementación de Scroll Infinito en Next.js

## 📌 ¿Qué es el Scroll Infinito?

El **scroll infinito** es una técnica que permite cargar contenido de manera incremental a medida que el usuario hace scroll hacia abajo, evitando la necesidad de paginación clásica.  

**Ventajas:**

- Mejor experiencia de usuario.
- Reduce la carga inicial.
- Permite mostrar grandes volúmenes de contenido de manera eficiente.

---

## ⚙️ Estructura básica

Para implementar scroll infinito necesitamos:

1. **Estado de artículos**: para almacenar los elementos que se van cargando.
2. **Paginación o límite**: para controlar cuántos elementos se cargan por petición.
3. **Observer o detector de scroll**: para detectar cuando el usuario llega al final de la lista.
4. **Indicador de carga**: Spinner o mensaje que indique que se están cargando más datos.
5. **Manejo de errores**: para mostrar mensajes si falla la carga de datos.

---

## 📌 Ejemplo de implementación en React/Next.js

```tsx
import React, { useEffect, useState, useRef, useCallback } from 'react';

interface Article {
  id: string;
  title: string;
  description: string;
  date: string;
}

const LIMIT = 10;

const BlogPage = () => {
  const [articles, setArticles] = useState<Article[]>([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const observerRef = useRef<HTMLDivElement>(null);

  const fetchArticles = useCallback(async () => {
    if (!hasMore) return;
    setLoading(true);
    setError(null);
    try {
      const res = await fetch(`/api/v2/blog?limit=${LIMIT}&page=${page}`);
      if (!res.ok) throw new Error('Error fetching articles');
      const data = await res.json();
      setArticles(prev => [...prev, ...data.data]);
      setHasMore(data.data.length === LIMIT);
      setPage(prev => prev + 1);
    } catch (err) {
      setError((err as Error).message);
    } finally {
      setLoading(false);
    }
  }, [page, hasMore]);

  useEffect(() => {
    fetchArticles();
  }, [fetchArticles]);

  useEffect(() => {
    if (!observerRef.current) return;
    const observer = new IntersectionObserver(entries => {
      if (entries[0].isIntersecting && !loading) {
        fetchArticles();
      }
    });
    observer.observe(observerRef.current);
    return () => observer.disconnect();
  }, [fetchArticles, loading]);

  return (
    <div>
      {articles.map(article => (
        <div key={article.id}>{article.title}</div>
      ))}

      {loading && <p>Cargando...</p>}
      {error && <p>Error: {error}</p>}

      <div ref={observerRef}></div>
    </div>
  );
};
```

## 🔹 Puntos clave

1. **`IntersectionObserver`**: Detecta cuándo el elemento "sentinel" (div al final) entra en el viewport para disparar la siguiente carga.
2. **Paginación**: Se controla mediante `page` y `LIMIT`. La API debe soportar estos parámetros para devolver solo un número limitado de artículos por solicitud.
3. **Estado `hasMore`**: Indica si hay más datos disponibles. Evita peticiones innecesarias cuando se alcanza el final.
4. **Manejo de carga (`loading`) y errores (`error`)**: Siempre mostrar un indicador de carga o mensaje de error para mejorar UX.
5. **Reset al cambiar idioma o filtros**: Si se cambia el idioma o algún filtro, se deben resetear los estados:

```ts
setArticles([]);
setPage(1);
setHasMore(true);
```

## 🌀 Mejoras opcionales

- Integrar **Spinner** o componente de carga personalizado.
- Optimizar con **React.memo** o **virtualización** si la lista es muy larga.
- Guardar **scroll position** si se navega hacia atrás.