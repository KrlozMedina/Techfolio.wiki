# ⚡ Consultas Eficientes desde el Backend

## 🧭 Objetivo

Este documento presenta buenas prácticas y estrategias para realizar consultas eficientes desde el backend hacia una base de datos MongoDB, con énfasis en el manejo de datos multilingües. El objetivo es optimizar el rendimiento de la aplicación, reducir la carga del cliente y mejorar la experiencia del usuario final.

---

## 📌 Problemas Comunes

- ❌ Cargar todos los documentos y filtrar en el frontend.
- ❌ No usar filtros adecuados ni paginación.
- ❌ Consultas innecesarias a campos no requeridos.
- ❌ Falta de uso de índices que optimicen las búsquedas.

---

## ✅ Buenas Prácticas

1. **📥 Filtrar desde el Backend**

   **Siempre aplica filtros directamente en la consulta al backend**, evitando traer toda la información a la app y filtrarla desde allí.

   ```ts
   // Ejemplo en NestJS usando Mongoose
   this.productModel.find({ "name.en": /portfolio/i });
   ```

2. **🎯 Usar Proyecciones**

   Carga solo los campos necesarios para la vista o componente actual.

   ```ts
   this.productModel.find({}, { "name.es": 1, "description.es": 1 });
   ```

   Esto reduce el tamaño de los datos y mejora la velocidad de respuesta.

3. **📄 Implementar Paginación**

   Para evitar saturar la app y la red, usa `skip()` y `limit()` en consultas grandes.

   ```ts
   this.projectModel.find().skip(20).limit(10);
   ```

   También puedes usar `cursor-based pagination` o `offset-pagination` según tus necesidades.

4. **🌐 Idioma como Filtro Dinámico**

   Haz que el idioma del cliente controle qué datos se consultan, sin traer todos los idiomas al frontend.

   ```ts
   this.projectModel.find({}, { [`name.${lang}`]: 1, [`description.${lang}`]: 1 });
   ```

   Donde `lang` es dinámico según la preferencia del usuario.

5. **🚀 Usar Índices**

   Asegúrate de tener índices en los campos que se usan para búsquedas frecuentes.

   ```js
   db.projects.createIndex({ "name.es": "text" });
   ```

   También se pueden crear índices compuestos para consultas por idioma y estado:

   ```js
   db.projects.createIndex({ "name.en": "text", "status": 1 });
   ```

## 🛡️ Seguridad y Validaciones

- Valida y sanitiza los filtros enviados desde el frontend.
- Usa DTOs (Data Transfer Objects) para controlar los parámetros permitidos.
- Limita la profundidad de población (`populate`) para evitar sobrecarga de datos.

## 🧪 Ejemplo de DTO en NestJS

```ts
export class QueryProjectsDto {
  @IsOptional()
  @IsString()
  readonly lang?: string;

  @IsOptional()
  @IsInt()
  readonly limit?: number;

  @IsOptional()
  @IsInt()
  readonly skip?: number;

  @IsOptional()
  @IsString()
  readonly status?: string;
}
```

## 🧱 Casos de Uso en Proyectos Multilingües

- Mostrar títulos y descripciones en el idioma seleccionado.
- Buscar proyectos por nombre en un idioma específico.
- Filtrar por estado (publicado, en revisión, archivado) combinando con idioma.

## 📌 Recomendaciones Finales

- Prioriza siempre que **la lógica de filtrado y selección de idioma esté en el backend**.
- Evita duplicar trabajo entre backend y frontend.
- Apóyate en los **índices de texto** para búsquedas por contenido en varios idiomas.
- Usa proyecciones para evitar traer información innecesaria.
- Documenta y reutiliza tus DTOs para mantener consultas consistentes.