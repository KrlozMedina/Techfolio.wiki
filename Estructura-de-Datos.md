# 🧱 Estructura de Datos – TechFolio

La organización y diseño de la estructura de datos en **TechFolio** han sido cuidadosamente definidos para soportar funcionalidades clave como el bilingüismo, la escalabilidad y el rendimiento en consultas. A continuación, se detallan los modelos principales utilizados en la base de datos y sus características.

---

## 🧑 Perfil Personal

```json
{
  "_id": ObjectId,
  "name": "Carlos Medina",
  "summary": {
    "es": "Desarrollador web apasionado por la tecnología.",
    "en": "Web developer passionate about technology."
  },
  "contact": {
    "email": "kamedinal16@outlook.com",
    "linkedin": "https://linkedin.com/in/krlozmedina",
    "portfolio": "https://krlozmedina.dev"
  }
}
```

## 💼 Proyectos

```json
{
  "_id": ObjectId,
  "title": {
    "es": "Gestor de Puntuaciones",
    "en": "Score Manager"
  },
  "description": {
    "es": "Aplicación para gestionar puntuaciones de videojuegos.",
    "en": "App to manage video game scores."
  },
  "tags": ["NestJS", "MongoDB", "Next.js"],
  "repository": "https://github.com/KrlozMedina/GameScoreManager",
  "demoUrl": "https://gamescore.krlozmedina.dev",
  "createdAt": ISODate,
  "updatedAt": ISODate
}
```

## 📚 Blog

```json
{
  "_id": ObjectId,
  "title": {
    "es": "Optimizando consultas MongoDB",
    "en": "Optimizing MongoDB Queries"
  },
  "content": {
    "es": "...contenido en español...",
    "en": "...content in English..."
  },
  "published": true,
  "createdAt": ISODate,
  "tags": ["MongoDB", "Backend", "Optimización"]
}
```

## 🎓 Educación

```json
{
  "_id": ObjectId,
  "institution": "Universidad de Ejemplo",
  "degree": {
    "es": "Ingeniería de Sistemas",
    "en": "Systems Engineering"
  },
  "startYear": 2020,
  "endYear": 2024
}
```

## 🧠 Consideraciones de Diseño

- ✅ **Estructura multilingüe**: campos clave como `title`, `description` y `content` se estructuran por idioma usando códigos ISO (`es`, `en`).
- ✅ **Tiempos normalizados**: fechas en formato ISO para facilitar ordenamientos y filtrados.
- ✅ **Escalabilidad**: cada colección puede crecer independientemente y es fácil extender los modelos.
- ✅ **Consistencia**: todas las colecciones utilizan `createdAt` y `updatedAt` cuando aplica.

## 📌 Buenas Prácticas

- Utiliza referencias cruzadas solo si es necesario; de lo contrario, opta por documentos embebidos.
- Aplica validaciones de esquema para evitar inconsistencias.
- Asegúrate de que los datos bilingües estén sincronizados entre idiomas.
- Define índices en campos utilizados frecuentemente en filtros o búsquedas (ej. `tags`, `createdAt`).

## 🔗 Relacionado

- [Diseño de Modelos Multilingües](Diseño-de-Modelos-Multilingües)
- [Uso de Índices en MongoDB](Uso-de-Índices-en-MongoDB)
- [Consultas Eficientes desde el Backend](Consultas-Eficientes-desde-el-Backend)