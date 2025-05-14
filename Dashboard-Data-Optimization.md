# Dashboard Data Optimization

Esta wiki explica distintas estrategias para obtener datos para un Dashboard que muestra información resumida y registros recientes de varias bases de datos, utilizando Next.js y Mongoose.

## Objetivo

Construir un Dashboard eficiente que consulte múltiples fuentes de datos sin afectar la experiencia del usuario ni sobrecargar el servidor.

---

## Opciones consideradas

### Opción 1: API centralizada que agrupa múltiples consultas

**Descripción**:
Crear una única ruta API que consulte todas las bases de datos necesarias (MongoDB, PostgreSQL, Redis, etc.) y devuelva un objeto con el resumen y los últimos registros.

**Ventajas**:

* Reduce la cantidad de llamadas del cliente.
* Centraliza la lógica del backend.
* Facilita control de errores y logging.

**Desventajas**:

* Puede ser más lenta si hay muchas consultas.
* Requiere manejar errores parciales dentro del servidor.

**Ejemplo**:

```ts
// /api/dashboard/summary.ts
import { getMongoSummary } from '@/lib/summary/mongo';
import { getPostgresSummary } from '@/lib/summary/postgres';
import { getRedisSummary } from '@/lib/summary/redis';

export async function GET() {
  try {
    const [mongo, postgres, redis] = await Promise.all([
      getMongoSummary(),
      getPostgresSummary(),
      getRedisSummary()
    ]);

    return Response.json({ mongo, postgres, redis });
  } catch (err) {
    return Response.json({ error: 'Error fetching dashboard data' }, { status: 500 });
  }
}
```

---

### Opción 2: Consultas paralelas desde el cliente

**Descripción**:
El cliente llama a varias rutas `/api/` al mismo tiempo usando `Promise.all`.

**Ventajas**:

* Cada ruta es más simple y especializada.
* Se pueden cargar secciones del Dashboard de forma independiente.

**Desventajas**:

* Mayor número de peticiones.
* Complejidad en el manejo de loading/errors por parte del frontend.

**Código cliente (React)**:

```ts
useEffect(() => {
  Promise.all([
    fetch('/api/mongo-summary').then(r => r.json()),
    fetch('/api/postgres-summary').then(r => r.json())
  ]).then(([mongo, postgres]) => {
    setData({ mongo, postgres });
  });
}, []);
```

---

### Opción 3: Consultas paralelas en el servidor (SSR o ISR)

**Descripción**:
Hacer consultas a las APIs o bases de datos dentro de `getServerSideProps` o `getStaticProps`.

**Ventajas**:

* Menor trabajo del cliente.
* Permite usar cache con ISR (Incremental Static Regeneration).

**Desventajas**:

* Tiempo de respuesta inicial más alto.
* Puede dificultar revalidación individual.

**Ejemplo SSR (Next.js)**:

```ts
export async function getServerSideProps() {
  const [mongo, postgres] = await Promise.all([
    fetchMongoSummary(),
    fetchPostgresSummary()
  ]);

  return { props: { mongo, postgres } };
}
```

---

### Opción 4: Usar un log/resumen unificado actualizado automáticamente

**Descripción**:
Cada vez que se actualiza algún recurso (proyecto, usuario, etc.), también se actualiza un documento resumen/log de Dashboard (ej. colección `dashboard_logs`).

**Ventajas**:

* La lectura del Dashboard es instantánea (una sola consulta).
* Desacopla el cálculo del resumen de su lectura.

**Desventajas**:

* Mayor complejidad en el momento de mantener actualizados los logs.
* Puede volverse inconsistente si no se actualiza bien.

**Ejemplo con Mongoose**:

```ts
// Al guardar un nuevo proyecto
await Project.create(data);
await DashboardLog.findOneAndUpdate(
  {},
  { $inc: { totalProjects: 1 }, $set: { lastProject: data } },
  { upsert: true }
);
```

---

## Recomendaciones finales

* Si los datos del Dashboard cambian poco y no son críticos en tiempo real, usar **Opción 3 + cache** (ISR o SWR en el cliente).
* Para aplicaciones de admin o con múltiples fuentes: **Opción 1** es la más escalable y mantenible.
* Para rendimiento máximo o dashboards en producción con mucho tráfico: usar **Opción 4**, generando y cacheando resúmenes automáticamente.

---

## Extras

### Consideraciones con Mongoose y Next.js

* Puedes usar `.lean()` en las consultas para obtener objetos planos sin métodos de Mongoose:

```ts
const data = await Model.find().lean();
```

* Usa `select()` para limitar campos y reducir peso:

```ts
const data = await Model.find().select('name createdAt').lean();
```

* Limita resultados para mostrar solo lo último:

```ts
const recent = await Model.find().sort({ createdAt: -1 }).limit(5);
```

---

¿Te gustaría que esta wiki también se exporte a Markdown o PDF, o agregar visualizaciones del flujo?
