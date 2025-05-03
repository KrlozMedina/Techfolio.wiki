# ❓ Preguntas Frecuentes (FAQ)

Esta sección responde a las dudas más comunes relacionadas con el desarrollo, despliegue y funcionamiento del proyecto **TechFolio**.

---

## 🧱 Estructura del Proyecto

### 🔹 ¿Cómo está organizado TechFolio?

TechFolio está dividido en dos grandes bloques:

- **Frontend**: Construido con Next.js, utilizando Atomic Design para organizar componentes y Redux Toolkit para el manejo de estado.
- **Backend**: Desarrollado con NestJS, con una API RESTful que se comunica con dos bases de datos: MongoDB (para contenidos dinámicos) y PostgreSQL (para autenticación de usuarios).

---

## 🌐 Multilingüismo

### 🔹 ¿Cómo maneja TechFolio varios idiomas?

Los contenidos están organizados en subcampos por idioma, por ejemplo:

```json
{
  "title": {
    "es": "Mi Proyecto",
    "en": "My Project"
  }
}
```

El idioma se determina desde el frontend y se consulta de forma eficiente desde el backend, usando filtros dinámicos y proyecciones.

## 📊 Rendimiento y Consultas

**🔹 ¿Por qué no se deben cargar todos los datos al frontend?**

Cargar todos los datos al cliente consume memoria y ancho de banda innecesariamente. Por eso, TechFolio aplica filtros, paginación y proyecciones desde el backend usando MongoDB, para que el frontend solo reciba lo que necesita.

**🔹 ¿Qué son las proyecciones y cómo se usan?**

Las proyecciones permiten seleccionar solo los campos que quieres retornar. Por ejemplo:

```ts
this.projectModel.find({}, { "title.en": 1, "description.en": 1 });
```

## 🔍 Índices y Búsquedas**

**🔹 ¿Qué tipos de índices se usan en MongoDB?**

- **Índices simples**: para campos como `status` o `slug`.
- **Índices compuestos**: combinan varios campos.
- **Índices de texto**: para permitir búsquedas en múltiples campos, por ejemplo:

```js
db.projects.createIndex({ "title.es": "text", "description.es": "text" });
```

## 🧪 Desarrollo y Testing

**🔹 ¿Cómo ejecutar el proyecto en local?**

1. Clona el repositorio.
2. Ejecuta `pnpm i` para instalar las dependencias.
3. Corre los servicios con `pnpm dev`.

> Revisa los archivos `README.md` para instrucciones detalladas.

## 📩 Contacto y Soporte

**🔹 ¿Cómo me puedo comunicar con el desarrollador?**

- ✉️ **Correo**: [kamedinal16@outlook.com](mailto:kamedinal16@outlook.com)
- 💼 **LinkedIn**: [linkedin.com/in/krlozmedina](https://linkedin.com/in/krlozmedina)
- 🌐 **Portafolio**: [krlozmedina.dev](https://krlozmedina.dev)
- 🐙 **GitHub**: [github.com/KrlozMedina](https://github.com/KrlozMedina)
- 📱 **WhatsApp**: [3504312615](https://wa.me/3504312615)
- 📅 **Agenda una reunión**: [calendly.com/krlozmedina](https://calendly.com/krlozmedina)