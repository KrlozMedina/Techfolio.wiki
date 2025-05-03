# ✅ Mejores Prácticas – TechFolio

Esta sección recopila las mejores prácticas adoptadas en el desarrollo de **TechFolio**, enfocadas en mantener un código limpio, escalable, multilingüe y de alto rendimiento.

---

## 🧱 Estructura del Proyecto

- Separación clara entre **frontend** y **backend** dentro del monorepo (`/packages/`).
- Estructuración modular en NestJS y organización por características en Next.js.
- Uso de **nombres descriptivos** y consistentes en rutas, archivos y carpetas.

---

## 🌍 Soporte Multilingüe

- Todos los textos multilingües se almacenan en formato objeto:

  ```ts
  {
    es: "Título en español",
    en: "Title in English"
  }
  ```

- Las consultas a la base de datos se filtran desde el backend, evitando la carga innecesaria de idiomas no usados.
- El frontend selecciona el idioma en función del estado global.

## 🛠️ Desarrollo Backend

- **DTOs** para validar entradas de usuario y asegurar integridad de datos.
- Uso de **servicios y controladores** bien definidos.
- Manejo de errores centralizado y mensajes de error amigables.
- Endpoints RESTful siguiendo el modelo de madurez nivel 2.

## ⚡ Consultas Eficientes

- Los filtros y búsquedas se ejecutan en el backend usando MongoDB con condiciones `$or`, `$regex` e índices adecuados.
- Evitar `fetch` innecesarios; se usa paginación cuando la cantidad de datos es considerable.
- Uso de proyecciones (`.select()`) para limitar los campos devueltos en consultas GET.

## 🗂️ Uso de Índices

- Índices compuestos e índices de texto para mejorar búsquedas por idioma, título, descripción y tags.
- Revisión periódica de índices con `explain()` y `db.collection.getIndexes()`.

## 🌐 Frontend y UI

- Implementación de Atomic Design para organizar componentes.
- Redux Toolkit + RTK Query para manejo eficiente de estados y peticiones.
- Persistencia del idioma y sesión con `redux-persist`.
- Navegación clara e intuitiva, con buena accesibilidad y tiempos de carga optimizados.

## 🔒 Seguridad

- Validaciones exhaustivas en backend con `class-validator`.
- Escape de contenido en frontend para prevenir XSS.
- CORS configurado correctamente.
- Uso de variables de entorno para configuraciones sensibles.

## 🚀 Despliegue

- Uso de `Docker` para entornos de desarrollo y producción consistentes.
- Bases de datos en contenedores (`MongoDB`, `PostgreSQL`, `Redis`) con volúmenes persistentes.
- Automatización con scripts para levantar el entorno local rápidamente.

## 📚 Buenas Prácticas de Código

- Comentarios claros y concisos cuando es necesario.
- Evitar lógica compleja en controladores; delegar a servicios.
- Separación de responsabilidades clara.
- Nombrado consistente de variables y funciones.

## 🔗 Recursos Relacionados

- [📦 API y DTOs](API-y-DTOs)
- [Diseño de Modelos Multilingües](Diseño-de-Modelos-Multilingües)
- [Consultas Eficientes desde el Backend](Consultas-Eficientes-desde-el-Backend)
