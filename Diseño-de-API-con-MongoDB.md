<html><head></head><body><h1>📘 Wiki – Diseño de API con MongoDB y Next.js (App Router)</h1><h2>1. Arquitectura recomendada</h2><pre><code>src/
├── app/
│   └── api/
│       └── v1/
│           └── projects/
│               └── route.ts
├── lib/
│   ├── db/
│   │   └── connectDB.ts
│   ├── dtos/
│   ├── auth/
│   └── validators/
├── models/
│   ├── project/
│   │   ├── Project.schema.ts
│   │   ├── Project.interface.ts
│   │   └── Project.model.ts
│   └── technology/
└── shared/
    └── constants/
</code></pre><hr><h2>2. Interfaces (TypeScript)</h2><p>Las <strong>interfaces definen el contrato de datos</strong>, no validan.</p><pre><code class="language-ts">export interface ITechnology {
  _id: string;
  name: string;
  slug: string;
}
</code></pre><p>✔️ Se usan en:</p><ul><li><p>Tipado de modelos</p></li><li><p>Tipado de respuestas</p></li><li><p>Lógica de negocio</p></li></ul><hr><h2>3. Schemas (Mongoose)</h2><p>Los <strong>schemas definen persistencia y validación</strong>.</p><pre><code class="language-ts">const TechnologySchema = new Schema(
  {
    name: { type: String, required: true, unique: true },
    slug: { type: String, required: true, unique: true }
  },
  { timestamps: true }
);
</code></pre><p>✔️ Aquí viven:</p><ul><li><p>índices</p></li><li><p>referencias</p></li><li><p>defaults</p></li><li><p>reglas reales de DB</p></li></ul><hr><h2>4. Referencias (<code inline="">ObjectId</code>)</h2><pre><code class="language-ts">technologyIds: [
  { type: Schema.Types.ObjectId, ref: "Technology" }
]
</code></pre><p>Buenas prácticas:</p><ul><li><p>plural → array</p></li><li><p>siempre usar <code inline="">ref</code></p></li><li><p>validar existencia manualmente</p></li></ul><hr><h2>5. DTOs (Zod)</h2><p>Los DTOs <strong>protegen la API</strong>, no la base de datos.</p><pre><code class="language-ts">technologyIds: z.array(z.string()).nonempty()
</code></pre><p>Nunca:</p><ul><li><p>pongas lógica de DB en DTO</p></li><li><p>permitas campos no controlados (<code inline="">slug</code>, <code inline="">_id</code>)</p></li></ul><hr><h2>6. Populate controlado</h2><p>❌ Mal:</p><pre><code class="language-ts">.populate("technologyIds")
</code></pre><p>✅ Bien:</p><pre><code class="language-ts">.populate({
  path: "tags.technologyIds",
  select: "name"
})
</code></pre><p>Motivo:</p><ul><li><p>seguridad</p></li><li><p>performance</p></li><li><p>control de payload</p></li></ul><hr><h2>7. Flujo correcto de creación</h2><ol><li><p>DTO valida estructura</p></li><li><p>API valida referencias</p></li><li><p>DB persiste</p></li><li><p>Populate solo en lectura</p></li></ol><hr><h2>8. Errores comunes</h2>
Error | Consecuencia
-- | --
No validar ObjectIds | Datos corruptos
Populate sin select | Payload gigante
Mezclar DTO y Schema | Código frágil
Confiar en Mongo para relaciones | Bugs silenciosos

<hr><h2>9. Regla de oro</h2><blockquote><p><strong>Interfaces definen forma, DTOs protegen la API, Schemas protegen la base de datos.</strong></p></blockquote><p>Nunca mezcles responsabilidades.</p></body></html>