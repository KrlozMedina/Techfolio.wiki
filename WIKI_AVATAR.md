# 🤖 Wiki de Reacciones del Avatar

Esta wiki documenta las distintas expresiones del avatar utilizado en la interfaz del proyecto web. El objetivo es proporcionar un toque visual amigable y dinámico durante la interacción del usuario con el sistema.

## 🎨 Avatar Base

- **Forma**: Gato robótico antropomórfico
- **Colores**: Cuerpo oscuro, ojos azules, cabello metálico plateado
- **Símbolos**: Detalles verdes (rayos, líneas) en brazos, torso y piernas
- **Postura**: Dinámica, con expresiones faciales claras
- **Formato**: PNG con fondo transparente, resolución adaptable (usada en `<Image />` de Next.js)

<img src="https://github.com/user-attachments/assets/40d6750e-e5ab-48c7-8023-48b15abb68eb" alt="Avatar base" width="300"/>

> *Avatar principal en estado neutro. Este personaje se utilizará como base para las distintas reacciones contextuales.*

---

## 🧾 Tabla de Reacciones del Avatar

Situación | Código HTTP | Reacción esperada del avatar | Descripción visual | Creado |
-- | -- | -- | -- | -- |
Error general del sistema | — | Confundido, tropezando | Chispas volando, expresión de susto | x |
Error del servidor | 500 | Frustrado, con un cable suelto en la mano | Electricidad, cejas fruncidas | x |
Página no encontrada | 404 | Buscando con una lupa | Cara de duda, inclinado hacia adelante | x |
Sin conexión a Internet | — | Tocando una antena rota, desesperado | Fondo de estática, buscando señal con una mano al aire | |
Filtros sin resultados | — | Mostrando una bandeja vacía y encogiéndose de hombros | Expresión de resignación | x |
Guardado exitoso de datos | 200 | Sonriente, con el pulgar arriba | Fondo luminoso, chispa de alegría | x |
Cargando datos | — | Girando con engranajes detrás suyo | Movimiento circular simulado, mirada enfocada | x |
Acceso denegado | 403 | Brazos cruzados, cara seria | Fondo oscuro sutil, cejas firmes | x |
Sesión expirada | — | Cabeza agachada, cronómetro roto en mano | Apariencia triste, hombros caídos | |
Confirmación de eliminación | — | Serio, a punto de presionar un botón rojo | Expresión de decisión | x |
Formulario incompleto | — | Confundido, revisando un papel | Documento con tachaduras, cejas levantadas | |
Error de validación | 422 | Revisando con lupa un formulario | Lupa sobre un formulario, cara crítica | |
Demasiadas peticiones | 429 | Mareado con papeles volando | Papeles desordenados a su alrededor, ojos girando | |
Usuario no autenticado | 401 | Tocando una puerta cerrada | Fondo con una puerta cerrada, cara confundida | x |
Carga exitosa parcial | — | Media sonrisa, caja medio llena | Caja abierta con objetos dentro, expresión mixta | |

---

## 🛠️ Cómo agregar nuevas reacciones

1. Usar la plantilla base de prompt para IA:

   ```plaintext
   Un avatar estilo cartoon de un gato robótico antropomórfico [...] [descripción de la acción].
   ```

2. Mantener fondo transparente (PNG).

3. Usar resolución adaptable: `width="auto"` y `height="auto"` con `layout="intrinsic"` o `fill` en Next.js.



## 🛠️ Recomendaciones Técnicas

- **Formato de imagen**: PNG transparente
- **Resolución**: 512x768 mínimo (adaptable en Next.js o React)
- **Uso recomendado**: `<Image src="/avatars/avatar_error_500.png" alt="Error 500" />`
- **Ubicación de imágenes**: `public/assets/avatars/`

---

## 📁 Organización sugerida

```plaintext
📦public
└── 📁assets
└── 📁avatars
   ├── avatar_base.png
   ├── avatar_error.png
   ├── avatar_404.png
   ├── avatar_500.png
   ├── avatar_no_data.png
   ├── avatar_success.png
   └── ...
```

## Resultado

| Nombre de la imagen | Imagen |
|---------------------|--------|
| Error del servidor | <img src="https://github.com/user-attachments/assets/2bd236d9-9dab-41d5-8304-14c28813ddc7" alt="Avatar - Error del servidor" width="300"/> |
| Error general del sistema | <img src="https://github.com/user-attachments/assets/736454c7-2396-45ed-8328-493076ff3c60" alt="Avatar - Error general del sistema" width="300"/> |
| Página no encontrada | <img src="https://github.com/user-attachments/assets/7df69d26-9549-492e-9a6e-61cad96d3f6c" alt="Avatar - Pagina no encontrada" width="300"/> |
| Cargando datos | <img src="https://github.com/user-attachments/assets/d4386b07-af53-4b6d-a5b7-310cd582fa7b" alt="Avatar - Cargando datos" width="300"/> |
| Filtros sin resultados | <img src="https://github.com/user-attachments/assets/0bf3869d-8955-4ab0-8d47-b6770d58d250" alt="Avatar - Filtros sin resultados" width="300"/> |
| Usuario no autenticado | <img src="https://github.com/user-attachments/assets/20511396-3c47-405a-b7ff-ab13bc7e2e3e" alt="Avatar - Usuario no autenticado" width="300"/> |
| Acceso denegado | <img src="https://github.com/user-attachments/assets/eadf3c86-fb10-4db2-a3c9-5b3c8868bb7f" alt="Avatar - Acceso denegado" width="300"/> |
| Guardado exitoso de datos | <img src="https://github.com/user-attachments/assets/2fe83689-e8a0-4cac-951f-dba917d8db7f" alt="Avatar - Guardado exitoso de datos" width="300"/> |
| Confirmación de eliminación | <img src="https://github.com/user-attachments/assets/69f28400-0a9f-4327-a626-d5943faa0e85" alt="Confirmación de eliminación" width="300"/> |




