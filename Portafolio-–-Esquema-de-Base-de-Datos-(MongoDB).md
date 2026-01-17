# Portafolio – Esquema de Base de Datos (MongoDB)

## Visión general

Este documento describe el **esquema final de base de datos** para un portafolio profesional orientado a **Desarrollo de Software** e **Ingeniería / Automatización**, implementado en **MongoDB**.

Principios de diseño:

* Los **enums existen solo en el código** (TypeScript, backend, etc.)
* Los **datos reutilizables de dominio** se almacenan en colecciones
* El **contenido narrativo** soporta multilengua (`es`, `en`)
* Las relaciones se manejan mediante referencias `ObjectId`

<img width="1024" height="1536" alt="image" src="https://github.com/user-attachments/assets/ee6b046d-6565-4f57-9627-55c7bb856b69" />

---

## Colecciones

### 1. `projects`

Colección principal. Representa un proyecto completo del portafolio.

```json
{
  "_id": "ObjectId",
  "slug": "hotel-alura",
  "content": {
    "es": {
      "title": "Hotel Alura",
      "description": "Sistema de reservas",
      "problem": "Gestión manual de reservas",
      "solution": "Sistema centralizado con validaciones"
    },
    "en": {
      "title": "Hotel Alura",
      "description": "Booking system",
      "problem": "Manual booking management",
      "solution": "Centralized system with validations"
    }
  },
  "teamInfo": {
    "role": "FULL_STACK",
    "teamSize": 1,
    "duration": "2 months",
    "projectType": "PERSONAL"
  },
  "architecture": {
    "type": "MONOLITH",
    "style": "MVC",
    "communication": ["REST"],
    "databaseModel": "RELATIONAL"
  },
  "platform": "WEB",
  "technologyIds": ["ObjectId"],
  "featureIds": ["ObjectId"],
  "categoryIds": ["ObjectId"],
  "technicalChallenges": ["Autenticación", "Cálculo de fechas"],
  "impact": {
    "metrics": ["Reducción de errores manuales"],
    "users": "Personal interno"
  },
  "learnings": ["Modelado relacional", "Reglas de negocio"],
  "urls": {
    "repository": "https://github.com/...",
    "live": null,
    "documentation": null
  },
  "assets": {
    "main": "image.jpg",
    "blur": "image-blur.jpg"
  },
  "importanceScore": 2,
  "status": "PUBLISHED",
  "createdAt": "Date",
  "updatedAt": "Date"
}
```

---

### 2. `technologies`

Tecnologías reutilizables utilizadas en uno o varios proyectos.

```json
{
  "_id": "ObjectId",
  "name": "Spring Boot",
  "slug": "spring-boot",
  "categoryIds": ["ObjectId"],
  "iconUrl": "https://.../spring.svg",
  "websiteUrl": "https://spring.io",
  "description": "Framework Java para aplicaciones backend",
  "experienceLevel": "advanced"
}
```

---

### 3. `features`

Funcionalidades o capacidades técnicas/funcionales.

```json
{
  "_id": "ObjectId",
  "name": "Autenticación",
  "slug": "authentication",
  "description": "Inicio de sesión y control de acceso de usuarios",
  "domain": "technical"
}
```

---

### 4. `categories`

Clasificación de alto nivel para proyectos y tecnologías (multilengua).

```json
{
  "_id": "ObjectId",
  "slug": "backend",
  "content": {
    "es": {
      "title": "Backend",
      "description": "Lógica del lado del servidor"
    },
    "en": {
      "title": "Backend",
      "description": "Server-side logic"
    }
  }
}
```

---

## Enums (solo en código)

* `ProjectStatus`: DRAFT | PUBLISHED | ARCHIVED
* `ProjectType`: PERSONAL | WORK | FREELANCE
* `Platform`: WEB | MOBILE | IOT | INDUSTRIAL
* `Role`: FULL_STACK | BACKEND | FRONTEND | AUTOMATION | IOT
* `ArchitectureType`: MONOLITH | MICROSERVICES | EDGE
* `Communication`: REST | MQTT | WEBSOCKET | OPCUA
* `DatabaseModel`: RELATIONAL | NOSQL | TIMESERIES

---

## Relaciones

* `projects.technologyIds` → `technologies._id` (N:M)
* `projects.featureIds` → `features._id` (N:M)
* `projects.categoryIds` → `categories._id` (N:M)
* `technologies.categoryIds` → `categories._id` (N:M)

Los enums se almacenan como strings y se validan a nivel de aplicación.

---

## Notas finales

Este modelo es:

* Nativo para MongoDB
* Escalable
* Defendible en entrevistas técnicas
* Adecuado para un portafolio de desarrollo e ingeniería
