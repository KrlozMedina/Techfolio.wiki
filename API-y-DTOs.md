# 🛠️ API y DTOs – TechFolio

La API de **TechFolio** ha sido diseñada siguiendo principios RESTful, asegurando claridad, escalabilidad y fácil integración con el frontend. Además, se emplean **DTOs** (Data Transfer Objects) para garantizar una estructura coherente en la entrada y salida de datos, validando la información de manera eficiente.

---

## 🌐 Estructura General de la API

- **Base URL:** `/api`
- **Formatos:** JSON
- **Principios:** Nivel 2 del modelo de madurez de Richardson (recursos + verbos HTTP + URI)
- **Versionamiento:** Se contempla mediante prefijos como `/api/v1`, aunque la primera versión no lo incluye por simplicidad.

---

## 🔄 Endpoints Principales

### 📁 Proyectos

- `GET /api/projects` → Obtener todos los proyectos (puede incluir filtros por idioma o tags)
- `GET /api/projects/:id` → Obtener un proyecto específico
- `POST /api/projects` → Crear un nuevo proyecto
- `PUT /api/projects/:id` → Actualizar un proyecto existente
- `DELETE /api/projects/:id` → Eliminar un proyecto

### 🧑 Perfil

- `GET /api/profile` → Obtener la información del perfil
- `PUT /api/profile` → Actualizar datos personales

### 📝 Blog

- `GET /api/blog` → Listar entradas del blog
- `GET /api/blog/:id` → Obtener detalle de una entrada
- `POST /api/blog` → Crear nueva entrada
- `PUT /api/blog/:id` → Editar entrada existente
- `DELETE /api/blog/:id` → Eliminar entrada

---

## 🧾 Estructura de los DTOs

Los DTOs definen cómo deben verse los datos tanto para **crear** como para **responder** a una solicitud. Esto permite validar la información antes de almacenarla y simplifica el desarrollo del frontend.

### 📌 Ejemplo: ProjectDTO

```ts
export class CreateProjectDto {
  title: {
    es: string;
    en: string;
  };
  description: {
    es: string;
    en: string;
  };
  tags: string[];
  repository?: string;
  demoUrl?: string;
}
```

### 📌 Ejemplo: BlogDTO

```ts
export class CreateBlogDto {
  title: {
    es: string;
    en: string;
  };
  content: {
    es: string;
    en: string;
  };
  tags: string[];
  published: boolean;
}
```

## ✅ Validaciones Comunes

- Uso de decoradores como `@IsString()`, `@IsOptional()`, `@IsArray()` en NestJS.
- Validación de campos multilingües con objetos anidados.
- Control de errores con `class-validator` para mensajes claros.

## 🧠 Consideraciones Técnicas

- Todos los DTOs se almacenan en el backend dentro del módulo correspondiente (`/dto/`).
- Las respuestas de la API están tipadas y documentadas.
- En el frontend, los datos se consumen y estructuran según el idioma activo seleccionado por el usuario.

## 🔗 Relacionado

- [Diseño de Modelos Multilingües](Diseño-de-Modelos-Multilingües)
- [Consultas Eficientes desde el Backend](Consultas-Eficientes-desde-el-Backend)
- [Uso de Índices en MongoDB](Uso-de-Índices-en-MongoDB)
