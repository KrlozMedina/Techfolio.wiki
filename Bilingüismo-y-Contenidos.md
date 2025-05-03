# 🌐 Bilingüismo y Contenidos – TechFolio

**TechFolio** es un proyecto diseñado con soporte multilingüe para brindar una experiencia personalizada a los visitantes en su idioma preferido. Este enfoque es clave para lograr mayor accesibilidad, mejorar el SEO y facilitar la navegación de usuarios internacionales.

---

## 🧩 Estructura Multilingüe de Contenidos

El contenido de TechFolio se almacena de forma estructurada en múltiples idiomas. Cada campo susceptible de traducción se modela como un objeto con claves correspondientes a los códigos de idioma, como `es` (español) y `en` (inglés):

```json
{
  "title": {
    "es": "Desarrollador Full Stack",
    "en": "Full Stack Developer"
  },
  "description": {
    "es": "Portafolio profesional con proyectos destacados.",
    "en": "Professional portfolio with highlighted projects."
  }
}
```

## 🗂️ Aplicación en Modelos de Datos

Este enfoque se aplica en colecciones como:
- Proyectos
- Entradas de Blog
- Experiencia Académica
- Perfil Personal

Cada modelo en MongoDB contiene los campos multilingües encapsulados en objetos por idioma.

## 📄 Renderizado de Contenidos

El frontend detecta el idioma del usuario (por configuración del navegador o selección manual) y renderiza dinámicamente los textos adecuados:

```tsx
<h1>{project.title[locale]}</h1>
<p>{project.description[locale]}</p>
```

Donde `locale` puede ser `"es"` o `"en"`.

## 📦 Ventajas del Modelo

- ✅ **Escalable**: fácil de agregar más idiomas (ej. `fr`, `de`) sin cambiar la estructura.
- ✅ **Flexible**: permite mostrar solo los campos traducidos disponibles.
- ✅ **Compatible con filtros de búsqueda multilingües**.

## 🔍 Búsqueda en Múltiples Idiomas

Los filtros de búsqueda también respetan los idiomas, por ejemplo:

```ts
filter["$or"] = [
  { "title.es": { $regex: searchTerm, $options: "i" } },
  { "title.en": { $regex: searchTerm, $options: "i" } }
];
```

## 📌 Buenas Prácticas

- Asegúrate de que todos los campos importantes estén disponibles en los idiomas soportados.
- Usa claves ISO estándar (`es`, `en`, `fr`) para mantener coherencia.
- Utiliza componentes reutilizables para contenido multilingüe.
- Agrega mensajes por defecto cuando falte una traducción.

## 🛠️ Herramientas Útiles

- [i18next](https://www.i18next.com/) para la gestión de textos estáticos.
- Detección automática de idioma con Next.js `accept-language` header.
- Uso de `context` o `Redux` para mantener el estado de idioma activo.

## 📚 Relacionado

- [Diseño de Modelos Multilingües](Diseño-de-Modelos-Multilingües)
- [Consultas Eficientes desde el Backend](Consultas-Eficientes-desde-el-Backend)
- [Uso de Índices en MongoDB](Uso-de-Índices-en-MongoDB)