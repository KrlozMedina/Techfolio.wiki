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

| Situación                             | Código HTTP | Reacción esperada del avatar                                | Descripción visual                                                 |
|--------------------------------------|-------------|--------------------------------------------------------------|--------------------------------------------------------------------|
| **Error general del sistema**        | —           | Confundido, tropezando                                       | Chispas volando, expresión de susto                               |
| **Error del servidor**              | `500`       | Frustrado, con un cable suelto en la mano                    | Electricidad, cejas fruncidas                                      |
| **Página no encontrada**            | `404`       | Buscando con una lupa                                        | Cara de duda, inclinación hacia adelante                           |
| **Sin conexión a Internet**         | —           | Tocando una antena rota, desesperado                         | Fondo de estática, buscando señal con una mano al aire             |
| **Filtros sin resultados**          | —           | Mostrando una bandeja vacía y encogido de hombros            | Expresión de resignación                                           |
| **Guardado exitoso de datos**       | `200`       | Sonriente, con el pulgar arriba                              | Fondo luminoso, chispa de alegría                                 |
| **Cargando datos**                  | —           | Gira con engranajes detrás suyo                              | Movimiento circular simulado, con mirada enfocada                  |
| **Acceso denegado**                 | `403`       | Brazos cruzados, cara seria                                  | Fondo oscuro sutil, cejas firmes                                   |
| **Sesión expirada**                 | —           | Cabeza agachada y cronómetro roto en mano                    | Apariencia triste, hombros caídos                                 |
| **Confirmación de eliminación**     | —           | Serio, a punto de presionar un botón rojo                    | Expresión de decisión                                              |
| - | - | - | - |
| Formulario incompleto | — | formInvalid | Avatar confundido revisando un papel |
Error de validación (422) | 422 | validationError | Avatar con lupa mirando un formulario
Demasiadas peticiones (429) | 429 | tooManyRequests | Mareado con papeles volando
Usuario no autenticado (401) | 401 | unauthorized | Avatar tocando una puerta cerrada
Carga exitosa parcial | — | partialSuccess | Media sonrisa, caja abierta con cosas dentro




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
| Error del servidor | <img src="https://github.com/user-attachments/assets/2bd236d9-9dab-41d5-8304-14c28813ddc7" alt="Avatar base" width="300"/> |
| Error general del sistema | <img src="https://github.com/user-attachments/assets/736454c7-2396-45ed-8328-493076ff3c60" alt="Avatar base" width="300"/> |
| Página no encontrada | <img src="https://github.com/user-attachments/assets/7df69d26-9549-492e-9a6e-61cad96d3f6c" alt="Avatar base" width="300"/> |

