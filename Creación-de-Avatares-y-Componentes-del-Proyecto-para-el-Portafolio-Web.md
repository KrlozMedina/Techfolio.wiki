# Guía Completa: Creación de Avatares y Componentes del Proyecto para el Portafolio Web

Bienvenido a la guía completa sobre la creación de avatares y los componentes de tu portafolio web. En esta página, abordamos cómo estructurar los avatares según las páginas y mensajes comunes del sistema, las características esenciales de los avatares y, por supuesto, cómo organizar los componentes del proyecto siguiendo la metodología **Atomic Design**.

## Índice

1. 📜 [Introducción](#introducción)
2. 🌐 [Páginas del Portafolio Web](#páginas-del-portafolio-web)
3. 🛠️ [Componentes del Proyecto (Siguiendo Atomic Design)](#componentes-del-proyecto-siguiendo-atomic-design)
4. 🎨 [Características Comunes del Avatar](#características-del-avatar)
5. 📝 [Modelo de Prompt para Generar el Avatar](#modelo-de-prompt-para-generar-el-avatar)
6. 🖼️ [Tabla 1: Avatares a Crear para las Páginas](#tabla-1-avatares-a-crear-para-las-páginas)
7. 💬 [Tabla 2: Avatares a Crear para Mensajes Comunes del Aplicativo](#tabla-2-avatares-a-crear-para-mensajes-comunes-del-aplicativo)
8. 🖼️ [Tabla 3: Avatares para Eventos Especiales](#tabla-3-avatares-para-eventos-especiales)
9. 📚 [Conclusión](#conclusión)

## Introducción

La creación de avatares para tu portafolio web no solo es un elemento visual, sino también una forma de personalizar la experiencia del usuario. Los componentes del proyecto, por su parte, están organizados siguiendo los principios de **Atomic Design** para asegurar una estructura modular, reutilizable y escalable.

En esta entrada del blog, aprenderás cómo organizar estos elementos, qué características deben tener y cómo aplicarlos eficazmente a las diferentes secciones de tu portafolio.

## Páginas del Portafolio Web

A continuación se detallan las páginas actuales y recomendadas para tu portafolio:

1. **Página de Inicio (Home)**  
   Página principal que da la bienvenida a los visitantes.
2. **Sobre mí (About Me)**  
   Información personal y profesional, tu biografía.
3. **Proyectos (Projects)**  
   Muestra tus proyectos destacados.
4. **Blog (Blog)**  
   Página para compartir artículos y reflexiones.
5. **Clientes (Clients)**  
   Información sobre los clientes con los que has trabajado.
6. **Contacto (Contact)**  
   Página de contacto tradicional.
7. **Contacto Directo (Contact Me)**  
   Variante más informal o directa de la página de contacto.
8. **Dashboard**  
   Página de administración o panel de control de proyectos.
9. **Galería (Gallery)**  
   Muestra imágenes o arte visual de tus proyectos.
10. **Login (Login)**  
    Página de inicio de sesión.
11. **Perfil (Profile)**  
    Página con subsecciones sobre tu vida profesional, educativa y personal:
    - **Sobre mí (About Me)**
    - **Logros (Achievements)**
    - **Certificaciones (Certifications)**
    - **Educación (Education)**
    - **Experiencia (Experience)**
    - **Habilidades (Skills)**
12. **Casos de Estudio (Case Studies)**  
    Detalles sobre los proyectos más importantes.
13. **Servicios (Services)**  
    Descripción de los servicios que ofreces.
14. **Testimonios (Testimonials)**  
    Recomendaciones de clientes o compañeros.
15. **Recursos (Resources)**  
    Herramientas, guías y artículos útiles.
16. **Currículum (Resume)**  
    Página para mostrar o descargar tu CV.
17. **Página No Autorizada (Unauthorized)**  
    Página que muestra cuando se intenta acceder a contenido no permitido.
18. **Video Testimonios (Testimonials/Video)**  
    Clips de video de clientes o usuarios que recomiendan tu trabajo.
19. **Playground (Espacio Interactivo)**  
    Espacio para probar tus componentes, APIs o demos.
20. **Estadísticas Personales (Stats)**  
    Página con estadísticas sobre tus proyectos y tecnologías.
21. **Preguntas Frecuentes (FAQ)**  
    Respuestas a preguntas comunes sobre tus servicios y experiencia.
22. **Tienda (Store/Shop)**  
    Si ofreces plantillas, cursos o recursos en venta.
23. **Laboratorios (Labs)**  
    Proyectos experimentales y en progreso.

## Componentes del Proyecto (Siguiendo Atomic Design)

Aquí se describen los componentes clave del proyecto según la metodología **Atomic Design**, sus funcionalidades y cómo se agrupan:

### ⚛️ Átomos (Atoms)

1. **Buttons**: Componentes básicos como botones de acción y el botón de logout.
2. **Feedback**: Elementos de retroalimentación visual como el **Spinner**.
3. **Media**: Componentes visuales básicos como el **Avatar** y el **Logo**.

### 🧬 Moléculas (Molecules)

1. **Blocks**: Componentes más complejos como **QuoteBlock**.
2. **Cards**: Elementos combinados como **CardViews** y **CTA**.
3. **FeedbackStates**: Diferentes estados de retroalimentación visual.
4. **Footer**: Pie de página que incluye enlaces y texto.
5. **LanguageToggle**: Selector de idioma.
6. **Navbar**: Barra de navegación completa.
7. **SocialLinks**: Enlaces a redes sociales.
8. **ThemeToggle**: Interruptor de tema.

### 🧑‍🔧 Organismos (Organisms)

1. **Filter**: Componente para filtrar contenido.
2. **Headers**: Encabezados completos con logo y navegación.
3. **Modal**: Componentes modales de interacción.
4. **Notice**: Notificaciones o alertas.
5. **SettingPanel**: Panel de configuración.
6. **Slider**: Componente deslizante para imágenes o contenido.

### 🖥️ Plantillas (Templates)

1. **AuthLayout**: Plantilla para páginas de autenticación.
2. **ErrorTemplate**: Plantilla para mostrar páginas de error.
3. **IntroTemplate**: Plantilla de introducción.
4. **MainLayout**: Layout principal de la página.

## Características del Avatar

### 🛠️ Estilo General:

- **Formato**: Personaje en 2D digital, estilo semi-realista.
- **Diseño**: Antropomórfico, robótico, sin ropa, con detalles metálicos y expresivos.
- **Color**: Detalles con luces verdes brillantes, ojos verdes intensos (puedes cambiarlo a azules si lo deseas), cabello o cresta metálica plateada.
- **Fondo**: Transparente (sin fondo).
- **Sin texto**: Ninguna imagen debe contener texto visible.

### 🦸 Detalles Visuales Comunes:

- **Antropomórfico**: El avatar tiene cuerpo humanoide con características caninas (orejas, hocico y cola de lobo).
- **Robótico**: Cuerpo compuesto por piezas mecánicas articuladas, con acabados metálicos brillantes.
- **Sin Ropa**: Sin ropa, pero con estructura externa tipo armadura o chasis.
- **Luces Verdes**: Elementos luminosos verdes distribuidos en el pecho, hombros y piernas.
- **Cabello Plateado**: Cresta plateada que aporta dinamismo y estilo futurista.
- **Ojos Azules Brillantes**: Ojos con iluminación verde intensa, estilo LED.
- **Símbolos en el Cuerpo**: Símbolos como signos de interrogación iluminados, integrados al cuerpo, como indicios de energía o conocimiento.
- **Poses Activas**: Posturas dinámicas o decididas, con actitud de acción, enfoque o reacción.

### ⚡ Accesorios y Herramientas:

- **Herramientas Tecnológicas**: El avatar sostiene un cautín con chispa eléctrica al final, así como un smartphone u otros dispositivos tecnológicos en diferentes variaciones.
- **Electricidad**: El cable del cautín muestra un cortocircuito con chispas eléctricas, lo cual sugiere manipulación energética o mal funcionamiento controlado.

### 🌑 Colores y Sombras:

- **Colores Oscuros**: Cuerpo robótico en tonos oscuros como negro, gris metálico y acero.
- **Luces y Rayos**: Las luces verdes y efectos de chispas destacan sobre el fondo oscuro del avatar, dándole un aspecto futurista energético.

### 🏗️ Fondo:

- **Transparente**: Fondo completamente transparente para permitir el uso del avatar sobre cualquier interfaz sin distracciones visuales.

### 🖼️ Imagen del Avatar Base:

<img width="360" alt="image" src="https://github.com/user-attachments/assets/1ba0903a-8609-42d3-920c-d900ca360084" />

> Este avatar sirve como punto de partida para la creación de otros avatares y elementos visuales dentro del portafolio. Puede ser modificado según sea necesario para diferentes páginas o mensajes dentro del sistema.

## Modelo de Prompt para Generar el Avatar

### 🖌️ Crear la imagen del avatar

Aquí tienes un modelo de prompt para generar el avatar basado en las características descritas:

```pgsql
A high-quality 2D digital illustration of a semi-realistic, anthropomorphic robotic wolf character. The character has a dark metallic body with mechanical joints and glowing green lights on the chest, limbs, and head. It has spiky silver metallic hair and bright green glowing eyes. The character is expression-rich and always active or alert. Some versions show glowing question marks on its body. It holds a damaged soldering iron with sparks and electric short circuit effects in one hand, and a smartphone or tech device in the other. Show the avatar in different dynamic poses and reactions (e.g. surprised, angry, smiling, confused, focused, sitting, jumping, pointing, explaining, interacting with tech). The image has a clean, glossy sci-fi cartoon style and a transparent background. No clothing, no text, vivid lighting and dramatic glow effects.
```

Este prompt captura las características clave de tu avatar y puede ser usado en un generador de imágenes o para cualquier solicitud creativa que tengas en mente.

### 🎬 Crear animación del avatar

Si deseas crear animaciones del avatar en un estilo similar al que has generado, puedes usar el siguiente prompt. Este ejemplo está diseñado para generar animaciones que mantengan la coherencia con las características de tu avatar base, al mismo tiempo que le añaden movimientos dinámicos.

```pgsql
Create a 2D digital animation of a robotic wolf character in a semi-realistic, cartoon style. The character should have anthropomorphic features with a mechanical, segmented body, and a fierce, determined look. 

The animation should show the character performing actions such as:
- Waving or moving a glowing screwdriver in the air, with sparks of electricity emanating from it.
- A dynamic, confident stance with the character slightly shifting its weight from one foot to another, showing subtle movements in its mechanical joints.
- The character’s eyes should show intensity and focus, with the glowing blue eyes pulsing slightly with every movement.
- The character should have a tail that swishes or moves as it reacts to the animation’s action.
- Green glowing symbols on the body should flicker or pulse in time with the movements.

The character should be fully rendered in 2D, with a transparent background. The animation should emphasize the robotic nature of the avatar, with a clean, dynamic motion that conveys a sense of power, energy, and technological advancement.

Ensure the animation reflects fluidity in the character’s movement, while keeping the style consistent with the digital, futuristic aesthetic of the original design.
```

#### 🎥 Instrucciones para Crear la Animación en Sora:

1. **Importar el Avatar Base**: Asegúrate de tener el avatar base creado previamente (como el que has generado).

2. **Definir la Acción**: Elige qué acción específica deseas que realice el avatar (por ejemplo, un saludo, mover el destornillador, o cualquier interacción que desees mostrar).

3. **Ajustes de Movimiento**: La animación debe incluir movimientos de las extremidades y el rostro, como el parpadeo de los ojos o la activación de las luces verdes.

4. **Animación Suave y Fluida**: Configura la velocidad y la fluidez de la animación, asegurándote de que los movimientos no se vean rígidos debido a su naturaleza robótica.

#### 📋 Recomendaciones Adicionales:

- **Interactividad**: Si deseas que la animación sea interactiva (por ejemplo, que el avatar reaccione a clics o desplazamientos del ratón), puedes integrar eventos dentro de la animación.

- **Tiempos de Ciclo**: Define un ciclo de animación que repita de manera continua o que se detenga después de cierto número de repeticiones.

## Tabla 1: Avatares a Crear para las Páginas

| Página | Rol / Función | Características Detalladas | Imagen |
|--------|---------------|----------------------------|--------|
| /blog | Escritor reflexivo | Avatar de pie Expresión pensativa Mano izquierda sostiene un libro digital flotante. Mano derecha sostiene una pluma física con diseño futurista clásico en negro y morado. 9 tatuajes brillantes en brazos, piernas y pecho. Íconos: pluma (brazo izquierdo), libro (pierna derecha), burbuja de pensamiento (pecho), reloj (pierna izquierda), bolígrafo (brazo derecho), linterna (muslo izquierdo), bombilla (hombro derecho), estrella (pantorrilla izquierda), comillas (bíceps derecho). Fondo transparente. | <img width="360" alt="image" src="https://github.com/user-attachments/assets/ba8dd482-1c16-4da9-990e-084abe4da5d9" /> |
| /clients | Consultor de relaciones | Avatar de pie. Expresión profesional. Mano izquierda sostiene un holograma de múltiples perfiles de usuario. 9 tatuajes brillantes. Iconos: manos entrelazadas (pecho), usuario (brazo izquierdo), red (pierna derecha), saludo (muslo izquierdo), tarjeta de presentación (brazo derecho), contacto (pierna izquierda), grupo (hombro derecho), conexión (pantorrilla izquierda), conversación (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/ca7cab25-1bc7-448d-8bdb-fb0d1988342e) |
| /contact | Agente de comunicación | Avatar de pie. Expresión amigable. Mano izquierda sostiene un teléfono físico con diseño futurista clásico en negro y morado con una burbuja de chat holográfica. 9 tatuajes brillantes en brazos, piernas y pecho. Íconos: teléfono (brazo derecho), burbuja de chat (brazo izquierdo), antena (pecho), auriculares (pierna derecha), sobre (pierna izquierda), ondas de sonido (muslo izquierdo), teclado (pantorrilla derecha), ícono de mensaje (hombro izquierdo), antena parabólica (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/97ef1ecd-875d-4a15-b70e-bc93df919352) |
| /dashboard | Administrador de datos | Avatar de pie. Expresión concentrada. Mano izquierda sostiene una interfaz de panel holográfica flotante. Mano derecha señalando el panel. 9 tatuajes brillantes en brazos, piernas y pecho. Iconos: lista de verificación (pecho), tareas (brazo izquierdo), gráfico (pierna derecha), gráfico circular (muslo izquierdo), calendario (brazo derecho), engranaje (pierna izquierda), diagrama de flujo (hombro derecho), ícono de archivo (pantorrilla izquierda), cronómetro (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/9f076c34-b698-4fe3-9c29-0cee8c5d1366) |
| /dashboard/projects | Coordinador de proyectos | Avatar de pie. Expresión enfocada. Mano izquierda sostiene modulo rompecabezas holográfico de proyectos. Mano derecha manipula el mapa con un laser futurista de color morado con negro. 9 tatuajes brillantes. Iconos: plano (pecho), brújula (brazo izquierdo), camino (pierna derecha), calendario (muslo izquierdo), objetivo (brazo derecho), engranaje (pierna izquierda), tareas múltiples (hombro derecho), gráfico de flujo (pantorrilla izquierda), ruta (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/e161a473-28a8-4730-9760-ce3282bf614d) |
| /gallery | Curador visual | Avatar de pie. Expresión analítica. Mano izquierda sostiene una imagen flotante holográfica. Mano derecha sostiene una camara futurista-clasico (negro y morado). 9 tatuajes brillantes. Íconos: cámara (pecho), paleta de colores (brazo izquierdo), lente (pierna derecha), galería (muslo izquierdo), ilustración (brazo derecho), cuadro (pierna izquierda), pincel (hombro derecho), exhibición (pantorrilla izquierda), diseño (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/eb65eddc-a134-443f-a970-39defe673bfa) |
| /login | Vigilante de acceso | Avatar de pie. Expresión neutral. Mano izquierda sostiene un holograma de un candado antiguo color azul. Mano derecha sostiene una llave física clásica-futurista (negro y morado). 9 tatuajes brillantes. Íconos: candado (pecho), contraseña (brazo izquierdo), escudo (pierna derecha), campo de texto (muslo izquierdo), identificación (brazo derecho), usuario (pierna izquierda), entrada (hombro derecho), ojo (pantorrilla izquierda), sistema de seguridad (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/aee2a2aa-3bb7-43fe-bdbb-b3230ab7d2d6) |
| app/settings | Personalizador del sistema | Avatar de pie. Expresión decidida. Mano izquierda sostiene una rueda de configuración holográfica. Mano derecha sostiene un destornillador físico negro y morado. 9 tatuajes brillantes. Íconos: engranaje (pecho), llave inglesa (brazo izquierdo), chip (pierna derecha), circuito (muslo izquierdo), perilla (brazo derecho), ajustes (pierna izquierda), herramienta (hombro derecho), calibrador (pantorrilla izquierda), terminal (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/75a9b4d8-e76e-40a6-bfa3-73a7e47cc66c) |
| app/statistics | Analista de datos | Avatar de pie. Expresión calculadora. Mano izquierda sostiene un gráfico de barras holográfico. Mano derecha sostiene una abaco futurista física negra y morada. 9 tatuajes brillantes. Íconos: gráfico de barras (pecho), lupa de análisis (brazo izquierdo), tabla (pierna derecha), cifra (muslo izquierdo), ecuación (brazo derecho), balance (pierna izquierda), métrica (hombro derecho), fórmula (pantorrilla izquierda), estadística (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/137062c5-6a87-4bb8-83a5-7c72110ae0de) |
| /profile | Identidad del usuario | Avatar de pie. Expresión segura. Mano izquierda sostiene un holograma de tarjeta de perfil (objeto principal). Mano derecha sostiene un espejo físico negro y morado. 9 tatuajes brillantes. Íconos: avatar (pecho), huella digital (brazo izquierdo), ID (pierna derecha), configuración (muslo izquierdo), contraseña (brazo derecho), privacidad (pierna izquierda), autenticación (hombro derecho), biometría (pantorrilla izquierda), escáner (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/98bd762c-fb97-49de-b105-1cd91f1ba9b1) |
| /profile/about-me | Narrador personal | Avatar de pie. Expresión serena leyendo. Mano izquierda sostiene un holograma de diario personal abierto. 9 tatuajes brillantes. Íconos: corazón (pecho), usuario (brazo izquierdo), historia (pierna derecha), libro (muslo izquierdo), notas (brazo derecho), lápiz (pierna izquierda), retrato (hombro derecho), nube de pensamiento (pantorrilla izquierda), identidad (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/22bf84b8-f00e-4d08-b7a0-212a91af7302) |
| /profile/achievements | Portador de logros | Avatar de pie. Expresión orgullosa. Mano izquierda sostiene un holograma con medallas flotantes. Mano derecha sostiene un trofeo físico con diseño clásico-futurista. 9 tatuajes brillantes. Íconos: trofeo (pecho), medalla (brazo izquierdo), estrella (pierna derecha), escalera (muslo izquierdo), escudo (brazo derecho), insignia (pierna izquierda), logro (hombro derecho), cinta (pantorrilla izquierda), trofeo miniatura (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/1bbf7142-0cad-4415-860f-adb4f2e18897) |
| /profile/certifications | Certificador de logros | Avatar de pie. Expresión orgullosa. Mano izquierda sostiene un certificado holográfico. Mano derecha sostiene un portadocumentos físico negro y morado. 9 tatuajes brillantes. Íconos: medalla (pecho), diploma (brazo izquierdo), trofeo (pierna derecha), estrella (muslo izquierdo), sello (brazo derecho), insignia (pierna izquierda), cintillo (hombro derecho), escudo (pantorrilla izquierda), rúbrica (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/153dafdb-e260-4024-891d-75001220f35b) |
| /profile/education | Formador de conocimientos | Avatar de pie. Expresión sabia. Mano izquierda sostiene un libro abierto holográfico con símbolos flotantes. Mano derecha sostiene un birrete físico con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: libro (pecho), lámpara de conocimiento (brazo izquierdo), átomo (pierna derecha), regla y compás (muslo izquierdo), certificado (brazo derecho), pizarra (pierna izquierda), aula (hombro derecho), cerebro (pantorrilla izquierda), pluma (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/0a76cd28-a955-4985-b396-6a907f550435) |
| /profile/experience | Veterano práctico | Avatar de pie. Expresión determinada. Mano izquierda sostiene una línea de tiempo holográfica con íconos flotantes de trabajos. Mano derecha sostiene una caja de herramientas física con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: engranaje con reloj (pecho), maletín (brazo izquierdo), calendario con marcas (pierna derecha), cronómetro (muslo izquierdo), portafolio (brazo derecho), documento con clip (pierna izquierda), insignia de empleado (hombro derecho), escalera (pantorrilla izquierda), huella (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/4129742d-748d-4d61-a713-f1a0b0875745) |
| /profile/skills | Especialista técnico | Avatar de pie. Expresión confiada. Mano izquierda sostiene una interfaz holográfica de habilidades en progreso. Mano derecha sostiene una caja de chips y herramientas físicas con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: engranaje con destellos (pecho), circuito integrado (brazo izquierdo), gráfico de habilidad (pierna derecha), chip (muslo izquierdo), llave inglesa (brazo derecho), teclado (pierna izquierda), cursor apuntando (hombro derecho), rueda dentada (pantorrilla izquierda), interfaz de usuario (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/ee7c4f2e-a5df-4757-8dcf-e3ee65e88cc4) |
| /projects | Coordinador de iniciativas | Avatar de pie. Expresión determinada. Mano izquierda sostiene un holograma que muestra una red interconectada de proyectos en ejecución. Mano derecha sostiene un cautin con la punta caliente físico con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: carpeta de proyectos (pecho), conexión de nodos (brazo izquierdo), ruta crítica (pierna derecha), cronograma (muslo izquierdo), metas (brazo derecho), checklists (pierna izquierda), objetivos interconectados (hombro derecho), ícono de tareas (pantorrilla izquierda), señal de progreso (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/d177220a-808f-4d15-8490-2fa7475d1caf) |
| /projects/case-studies | Analista de proyectos | Avatar de pie. Expresión analítica y atenta. Mano izquierda sostiene un holograma con visualización de estudio de caso (gráfico + texto resumido). Mano derecha sostiene una carpeta técnica física con borde negro y morado. 9 tatuajes brillantes. Íconos: lupa sobre documento (pecho), diagrama de flujo (brazo izquierdo), informe (pierna derecha), carpeta (muslo izquierdo), lupa (brazo derecho), gráfico de líneas (pierna izquierda), informe técnico (hombro derecho), ícono de análisis (pantorrilla izquierda), checklists (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/17c0c65e-d20f-4558-a997-cd082c5fbcdc) |
| /projects/services | Proveedor de soluciones | Avatar de pie. Expresión confiada y orientada al cliente. Mano izquierda sostiene un holograma con un catalogo de servicios. Mano derecha sostiene un maletín físico de herramientas futuristas negro con detalles morados. 9 tatuajes brillantes. Íconos: engranaje de servicio (pecho), herramienta multifunción (brazo izquierdo), cliente feliz (pierna derecha), lista de servicios (muslo izquierdo), llave de ajuste (brazo derecho), mano extendida (pierna izquierda), caja de soluciones (hombro derecho), ícono de soporte (pantorrilla izquierda), propuesta (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/107d41b4-4ac1-4dca-81da-a3a752e50674) |
| /projects/testimonials | Recolector de testimonios | Avatar de pie. Expresión cordial y receptiva. Mano izquierda sostiene un holograma de comentarios y calificaciones de usuarios. Mano derecha sostiene una grabadora de audio/video física con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: bocadillo de diálogo (pecho), estrella (brazo izquierdo), cita (pierna derecha), altavoz (muslo izquierdo), ícono de entrevista (brazo derecho), retroalimentación (pierna izquierda), cámara (hombro derecho), micrófono (pantorrilla izquierda), video (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/0911e63e-e75d-4346-956d-efa047e7a53b) |
| projects/testimonials/video | Narrador audiovisual | Avatar de pie. Expresión sonriente y confiada. Mano izquierda sostiene un holograma con miniaturas de testimonios en video. Mano derecha sostiene una cámara de video física con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: ícono de play (pecho), cámara de video (brazo izquierdo), bocina (pierna derecha), cita textual (muslo izquierdo), persona hablando (brazo derecho), grabadora (pierna izquierda), cinta de video (hombro derecho), onda de sonido (pantorrilla izquierda), testimonio (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/7285c812-aff3-421a-b722-5269dee45c9b) |
| /resources | Proveedor de recursos | Avatar de pie. Expresión atenta y enfocada. Mano izquierda sostiene un holograma con una biblioteca de archivos y herramientas digitales. Mano derecha sostiene una contenedor  con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: caja de recursos (pecho), libro abierto (brazo izquierdo), ícono de herramientas (pierna derecha), nube (muslo izquierdo), archivo (brazo derecho), carpeta (pierna izquierda), engranaje (hombro derecho), disco duro (pantorrilla izquierda), base de datos (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/ca9cda55-61aa-4d1b-9757-8c4e0423b243) |
| /resume | Representante de trayectoria | Avatar de pie. Expresión confiada y profesional. Mano izquierda sostiene un holograma con una hoja de vida detallada (CV). Mano derecha sostiene un portafolio físico con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: documento (pecho), lista (brazo izquierdo), cronología (pierna derecha), carpeta de archivos (muslo izquierdo), sello de validación (brazo derecho), historial (pierna izquierda), reloj de trayectoria (hombro derecho), marcador (pantorrilla izquierda), portafolio (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/4e1a52a0-f024-4d02-aa98-3ce49ec25aa7) |
| /unauthorized | Guardián de acceso denegado | Avatar de pie. Expresión seria y vigilante. Mano izquierda sostiene un holograma rojo con símbolo de acceso denegado. Mano derecha sostiene un escudo físico con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: señal de alerta (pecho), candado roto (brazo izquierdo), puerta cerrada (pierna derecha), símbolo de error (muslo izquierdo), muro (brazo derecho), cerradura (pierna izquierda), escáner de seguridad (hombro derecho), llave rota (pantorrilla izquierda), firewall (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/09a21c9a-04af-4e89-b02e-4eae8fa21489) |
| /playground | Explorador creativo | Avatar de pie. Expresión entusiasta y curiosa. Mano izquierda sostiene un cubo holográfico que cambia de forma. Mano derecha sostiene una caja de herramientas multifunción física con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: cubo dinámico (pecho), joystick (brazo izquierdo), engranajes (pierna derecha), rompecabezas (muslo izquierdo), lápiz (brazo derecho), herramientas (pierna izquierda), chispa creativa (hombro derecho), pincel (pantorrilla izquierda), ícono de prototipo (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/d5fa87ee-8f9a-4209-b09e-9c97cc53ff2f) |
| /stats | Monitor de rendimiento | Avatar de pie. Expresión concentrada y analítica. Mano izquierda sostiene un tablero holográfico con gráficos en tiempo real. Mano derecha sostiene un reloj de arena físico con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: velocímetro (pecho), barra de progreso (brazo izquierdo), gráfico de línea (pierna derecha), medidor (muslo izquierdo), alerta de rendimiento (brazo derecho), sensor (pierna izquierda), reloj (hombro derecho), histograma (pantorrilla izquierda), chip de monitoreo (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/090d6678-4f93-45d8-a6e6-176324ef8aac) |
| /faq | Especialista en respuestas | Avatar de pie. Expresión curiosa y servicial. Mano izquierda sostiene un holograma de signo de interrogación con enlaces dinámicos. Mano derecha sostiene una lupa física con diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: signo de interrogación (pecho), burbuja de ayuda (brazo izquierdo), conversación (pierna derecha), libro abierto (muslo izquierdo), guía (brazo derecho), búsqueda (pierna izquierda), idea (hombro derecho), foco (pantorrilla izquierda), símbolo de información (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/0051168d-1e97-4ae2-89de-b019e6e3466f) |
| /store | Vendedor futurista | Avatar de pie. Expresión entusiasta y confiada. Mano izquierda sostiene un holograma de carrito de compras con animaciones dinámicas. Mano derecha sostiene una bolsa de papel física de diseño clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: carrito de compras (pecho), etiqueta de precio (brazo izquierdo), caja (pierna derecha), tarjeta de crédito (muslo izquierdo), caja registradora (brazo derecho), bolsa (pierna izquierda), moneda (hombro derecho), recibo (pantorrilla izquierda), ícono de tienda (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/6a32be48-3823-4a6d-a308-2109f421a372) |
| /labs | Investigador experimental | Avatar de pie. Expresión curiosa e intensa. Mano izquierda sostiene un holograma de tubo de ensayo con partículas animadas. Mano derecha sostiene un frasco de muestra física con diseño clásico-futurista negro y morado. 9 tatuajes brillantes. Íconos: átomo (pecho), microscopio (brazo izquierdo), tubo de ensayo (pierna derecha), ADN (muslo izquierdo), lupa (brazo derecho), molécula (pierna izquierda), chip (hombro derecho), fórmula (pantorrilla izquierda), ecuación (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/f0cb195e-6bfc-4892-8059-b7ac2372889f) |

## Tabla 2: Avatares a Crear para Mensajes Comunes del Aplicativo

| Mensaje/Pantalla | Rol/Función del Avatar | Características detalladas | Imagen |
|------------------|------------------------|----------------------------|--------|
| Error 400 (Bad Request) | Intérprete de solicitudes | Avatar de pie. Expresión confundida y alerta. Mano izquierda sostiene un holograma distorsionado de una solicitud fallida. Mano derecha sostiene un documento físico en negro y morado con símbolos ilegibles. 9 tatuajes brillantes. Íconos: signo de exclamación (pecho), documento roto (brazo izquierdo), símbolo de error sintáctico (pierna derecha), ícono de formulario incompleto (muslo izquierdo), código inválido (brazo derecho), solicitud con tachones (pierna izquierda), símbolo de alerta (hombro derecho), carácter no permitido (pantorrilla izquierda), paquete rechazado (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/9f8f9d3d-6d39-483c-965f-614e4000cbbd) |
| Error 401 (Unauthorized) | Guardián de permisos | Avatar de pie. Expresión seria. Mano izquierda sostiene un holograma de acceso denegado. Mano derecha sostiene una placa de seguridad física negra y morada. 9 tatuajes brillantes. Íconos: escudo con X (pecho), candado cerrado (brazo izquierdo), símbolo de prohibido (pierna derecha), alerta (muslo izquierdo), seguridad (brazo derecho), autorización fallida (pierna izquierda), escáner (hombro derecho), control de acceso (pantorrilla izquierda), firewall (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/39cb37d7-7814-48f0-a4fa-a445f3def527) |
| Error 403 (Forbidden) | Custodio de zonas restringidas | Avatar de pie. Expresión firme y desafiante. Mano izquierda sostiene un holograma de señal de advertencia con el texto “FORBIDDEN” (objeto principal). Mano derecha sostiene una barricada de seguridad física en negro y morado con diseño futurista. 9 tatuajes brillantes. Íconos: candado con señal de alerta (pecho), escudo blindado (brazo izquierdo), puerta cerrada (pierna derecha), triángulo de advertencia (muslo izquierdo), código prohibido (brazo derecho), valla (pierna izquierda), señal de alto (hombro derecho), ojo vigilante (pantorrilla izquierda), muro de contención (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/aa1bf5bc-6e6b-4819-9344-18d195caa594) |
| Error 404 (Not Found) | Explorador perdido | Avatar de pie. Expresión confundida. Mano izquierda sostiene una brújula holográfica brillante. Mano derecha sostiene un mapa físico antiguo con toques futuristas en negro y morado. 9 tatuajes brillantes. Íconos: signo de interrogación (pecho), brújula (brazo izquierdo), camino cortado (pierna derecha), punto cardinal (muslo izquierdo), mapa (brazo derecho), sendero (pierna izquierda), aviso de error (hombro derecho), camino alterno (pantorrilla izquierda), signo de advertencia (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/531a70ac-a5b5-4c8a-a7bb-785d67e2f448) |
| Error 500 (Internal Server) | Técnico de emergencia | Avatar de pie. Expresión alerta. Mano izquierda sostiene una terminal de diagnóstico holográfica. Mano derecha sostiene un cautin negra y morada. 9 tatuajes brillantes. Íconos: señal de advertencia (pecho), chip dañado (brazo izquierdo), error (pierna derecha), rayo (muslo izquierdo), engranaje roto (brazo derecho), circuito cerrado (pierna izquierda), triángulo (hombro derecho), chispa (pantorrilla izquierda), wrench cruzado (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/96dd32a2-481d-4a29-aeb6-8302ec3bb511) |
| Error 502 (Bad Gateway) | Reparador de pasarelas digitales | Avatar de pie. Expresión determinada. Mano izquierda sostiene un holograma con una red interrumpida y nodos caídos. Mano derecha sostiene un puente tecnológico fracturado físico, con diseño negro y morado. 9 tatuajes brillantes. Íconos: símbolo de red rota (pecho), gateway con falla (brazo izquierdo), conexión caída (pierna derecha), icono de enlace roto (muslo izquierdo), pasarela digital (brazo derecho), error de protocolo (pierna izquierda), rayo partido (hombro derecho), nodo desactivado (pantorrilla izquierda), servidor caído (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/c95595c1-abe1-4c9e-93e5-c3c57164515d) |
| Error 503 (Service Unavailable) | Centinela de mantenimiento | Avatar de pie. Expresión calmada pero vigilante. Mano izquierda sostiene un holograma que muestra un letrero de "Servicio no disponible" en rotación con luces de advertencia. Mano derecha sostiene un cono de mantenimiento físico con diseño futurista en negro y morado. 9 tatuajes brillantes. Íconos: ícono de “servicio no disponible” (pecho), reloj detenido (brazo izquierdo), icono de mantenimiento (pierna derecha), señal de espera (muslo izquierdo), engranaje pausado (brazo derecho), ícono de servidor en mantenimiento (pierna izquierda), triángulo de advertencia (hombro derecho), máquina detenida (pantorrilla izquierda), interruptor apagado (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/3865dcac-86ce-4ca9-993c-ed0096d3b7fe) |
| Error de Conexión (Offline) | Viajero desconectado | Avatar de pie. Expresión introspectiva y serena. Mano izquierda sostiene una esfera holográfica apagada, representando la desconexión total. Mano derecha sostiene un antiguo conector de red física con estilo clásico-futurista en negro y morado. 9 tatuajes brillantes. Íconos: ícono de red caída (pecho), símbolo de desconexión (brazo izquierdo), señal cortada (pierna derecha), ícono sin cobertura (muslo izquierdo), cable roto (brazo derecho), ícono de router apagado (pierna izquierda), antena caída (hombro derecho), ícono de nube con X (pantorrilla izquierda), señal cruzada (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/54507174-7033-43f5-83e1-ebf91971356e) |
| Timeout | Centinela del tiempo | Avatar de pie. Expresión de urgencia contenida. Mano izquierda sostiene un reloj de arena holográfico detenido. Mano derecha sostiene un cronómetro físico estilizado, clásico-futurista, en colores negro y morado. 9 tatuajes brillantes. Íconos: reloj detenido (pecho), reloj de arena vacío (brazo izquierdo), ícono de espera con X (pierna derecha), ícono de cuenta regresiva (muslo izquierdo), reloj analógico (brazo derecho), símbolo de timeout (pierna izquierda), alarma con rayos (hombro derecho), reloj digital apagado (pantorrilla izquierda), símbolo de urgencia (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/952f9ad6-99c1-4a0e-9edf-c277df828a2b) |
| Weak-password	| Auditor de seguridad | Avatar de pie. Expresión crítica y atenta. Mano izquierda sostiene un candado holográfico resquebrajado. Mano derecha sostiene una tarjeta de autenticación física clásica-futurista en negro y morado. 9 tatuajes brillantes. Íconos: candado roto (pecho), contraseña débil (brazo izquierdo), advertencia (pierna derecha), símbolo de fuerza baja (muslo izquierdo), alerta de seguridad (brazo derecho), combinación simple (pierna izquierda), panel de login (hombro derecho), icono de contraseña (pantorrilla izquierda), escudo vulnerable (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/0b45c00c-bf62-4467-8c0c-801d845b6405) |
| Empty-fields |  Recolector de formularios | Avatar de pie. Expresión inquisitiva y algo preocupada. Mano izquierda sostiene un formulario holográfico con espacios en blanco parpadeando. Mano derecha sostiene un bolígrafo con pluma de ave futurista físico con detalles en negro y morado. 9 tatuajes brillantes. Íconos: campo vacío (pecho), lápiz (brazo izquierdo), línea punteada (pierna derecha), cursor (muslo izquierdo), ícono de formulario (brazo derecho), espacio sin texto (pierna izquierda), símbolo de edición (hombro derecho), caja de texto vacía (pantorrilla izquierda), ícono de alerta de input (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/29d7b364-0a60-438a-9602-ebc1f23d5726) |
| Invalid-format | Validador de estructuras | Avatar de pie. Expresión analítica y seria. Mano izquierda sostiene una regla de medición holográfica con datos desalineados. Mano derecha sostiene una plantilla física negra y morada con campos mal alineados. 9 tatuajes brillantes. Íconos: símbolo de formato roto (pecho), documento con error (brazo izquierdo), etiqueta cruzada (pierna derecha), campo mal cerrado (muslo izquierdo), estructura fallida (brazo derecho), línea interrumpida (pierna izquierda), ícono de advertencia (hombro derecho), símbolo de código mal formado (pantorrilla izquierda), validación fallida (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/9c700734-f932-4c00-ab73-a84aec0d9439) |
| Session-expired | Guardián del tiempo	| Avatar de pie. Expresión calmada pero determinada. Mano izquierda sostiene un reloj holográfico agrietado con la palabra “EXPIRED”. Mano derecha sostiene una tarjeta de acceso física en negro y morado, con el borde desintegrándose. 9 tatuajes brillantes. Íconos: reloj roto (pecho), símbolo de sesión (brazo izquierdo), puerta cerrándose (pierna derecha), cronómetro en cero (muslo izquierdo), ícono de expiración (brazo derecho), batería agotada (pierna izquierda), símbolo de candado abierto (hombro derecho), señal de salida (pantorrilla izquierda), reloj de arena vacío (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/7324859e-4b47-413b-840b-eb745bbb7e1e) |
| Access-limited | Centinela de restricciones | Avatar de pie. Expresión neutral con ligera preocupación. Mano izquierda sostiene un holograma de barrera translúcida con el texto "LIMITED". Mano derecha sostiene una llave física negra y morada con forma triangular. 9 tatuajes brillantes. Íconos: escudo con símbolo de límite (pecho), barrera (brazo izquierdo), advertencia triangular (pierna derecha), ícono de acceso parcial (muslo izquierdo), candado medio abierto (brazo derecho), línea punteada (pierna izquierda), señal de tráfico (hombro derecho), llave rota (pantorrilla izquierda), ícono de división (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/e6832feb-a7ec-488c-b1c1-1af61ba4bd16) |
| Form/success | Mensajero cumplido | Avatar de pie. Expresión sonriente y relajada. Mano izquierda sostiene un holograma brillante en forma de sobre con una marca de verificación verde. Mano derecha sostiene una pluma física negra y morada con detalles ornamentales. 9 tatuajes brillantes. Íconos: sobre con check (pecho), sello enviado (brazo izquierdo), hoja entregada (pierna derecha), marca de confirmación (muslo izquierdo), ícono de buzón (brazo derecho), documento (pierna izquierda), cartero (hombro derecho), firma (pantorrilla izquierda), notificación de éxito (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/10467d66-952b-460c-a736-9917b049a02e) |
| Save/success | Guardián de configuraciones | Avatar de pie. Expresión tranquila y segura. Mano izquierda sostiene un holograma con ícono de disco de guardar y un check brillante. Mano derecha sostiene un candado físico con bordes en negro y morado. 9 tatuajes brillantes. Íconos: disco con check (pecho), llave (brazo izquierdo), engranaje asegurado (pierna derecha), candado (muslo izquierdo), carpeta con escudo (brazo derecho), documento guardado (pierna izquierda), ícono de respaldo (hombro derecho), caja fuerte (pantorrilla izquierda), configuración protegida (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/90c14d58-12af-430d-aa8a-75f08abde1ee) |
| loading | Avatar en transición | Avatar de pie. Expresión paciente. Mano izquierda sostiene un reloj de arena cargando holográfico flotante. 9 tatuajes brillantes. Íconos: reloj de arena (pecho), círculo en progreso (brazo izquierdo), barra de carga (pierna derecha), actualización (muslo izquierdo), espera (brazo derecho), ciclo (pierna izquierda), sincronización (hombro derecho), reloj (pantorrilla izquierda), círculo de espera (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/ede01b3a-91b9-4d60-ad69-c3c79dd8dc63) |
| success/complete | Celebrador de logros | Avatar de pie. Expresión triunfante. Mano izquierda sostiene una estrella brillante holográfica. Mano derecha con el pulgar arriba. 9 tatuajes brillantes. Íconos: estrella (pecho), medalla (brazo izquierdo), check (pierna derecha), trofeo (muslo izquierdo), confeti (brazo derecho), cinta (pierna izquierda), cohete (hombro derecho), fuegos artificiales (pantorrilla izquierda), pulgar arriba (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/6c79078d-e71d-4374-9486-7a6c8f1d571c) |
| system/update | Mantenedor del sistema | Avatar de pie. Expresión técnica. Mano izquierda sostiene un engranaje holográfico en actualización. Mano derecha sostiene una caja de herramientas física negra y morada. 9 tatuajes brillantes. Íconos: actualización (pecho), software (brazo izquierdo), línea de comandos (pierna derecha), código binario (muslo izquierdo), archivo de sistema (brazo derecho), actualización (pierna izquierda), sistema operativo (hombro derecho), barra de progreso (pantorrilla izquierda), consola (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/f755a3c3-00ab-4da3-afef-37b124536672) |
| no-data | Buscador de registros | Avatar de pie. Expresión frustrada. Mano izquierda sostiene una lupa holográfica sin resultados. Mano derecha sostiene una carpeta vacía física en negro y morado. 9 tatuajes brillantes. Íconos: lupa vacía (pecho), archivo abierto (brazo izquierdo), signo de pregunta (pierna derecha), base de datos vacía (muslo izquierdo), ícono de búsqueda (brazo derecho), lista vacía (pierna izquierda), gráfico vacío (hombro derecho), lupa con X (pantorrilla izquierda), escáner de datos (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/71f88ec4-c1ec-405e-8ccf-d6d35cdf972a) |
| Notification/new-messages | Mensajero interdimensional | Avatar de pie. Expresión atenta y receptiva. Mano izquierda sostiene un holograma brillante de burbuja de mensaje con notificación. Mano derecha sostiene una cápsula de comunicación física futurista en negro y morado. 9 tatuajes brillantes. Íconos: sobre con señal (pecho), campana (brazo izquierdo), ícono de chat (pierna derecha), mensaje entrante (muslo izquierdo), canal abierto (brazo derecho), interfaz de conversación (pierna izquierda), ondas de señal (hombro derecho), ícono de mensaje directo (pantorrilla izquierda), burbuja de notificación (bíceps derecho). Fondo transparente. | ![image](https://github.com/user-attachments/assets/0fc5f56d-b45e-44fc-944c-a3f7fa9da0b3) |

## Tabla 3: Avatares para Eventos Especiales

| Evento Especial | Rol/Función del Avatar | Características detalladas | Imagen |
|-----------------|------------------------|----------------------------|--------|
| Concierto | Artista digital futurista | Avatar de pie. Expresión apasionada. Mano izquierda sostiene un micrófono holográfico vibrante. Mano derecha sostiene una guitarra eléctrica física de estilo clásico futurista en negro con morado. 9 tatuajes brillantes. Íconos: nota musical (pecho), ondas de sonido (brazo izquierdo), altavoz (pierna derecha), pentagrama (muslo izquierdo), amplificador (brazo derecho), ritmo (pierna izquierda), luz estroboscópica (hombro derecho), público (pantorrilla izquierda), vibración (bíceps derecho). Fondo transparente. |  |
| Película | Espectador inmersivo | Avatar de pie. Expresión entretenida. Mano izquierda sostiene una pantalla de proyección holográfica con una escena. Mano derecha sostiene un tazón de palomitas físico negro con morado. 9 tatuajes brillantes. Íconos: cámara (pecho), cinta de película (brazo izquierdo), proyector (pierna derecha), estrella (muslo izquierdo), butaca (brazo derecho), ticket (pierna izquierda), proyección (hombro derecho), cortinas (pantorrilla izquierda), máscara de drama (bíceps derecho). Fondo transparente. |  |
| Viajando | Explorador interestelar | Avatar de pie. Expresión curiosa. Mano izquierda sostiene un mapa interactivo holográfico. Mano derecha sostiene una mochila física negra con morado. 9 tatuajes brillantes. Íconos: planeta (pecho), coordenadas (brazo izquierdo), cohete (pierna derecha), brújula (muslo izquierdo), sendero (brazo derecho), viaje (pierna izquierda), satélite (hombro derecho), pasaporte (pantorrilla izquierda), maleta (bíceps derecho). Fondo transparente. |  |
| En moto | Aventurero urbano | Avatar de pie. Expresión determinada. Mano izquierda sostiene un manillar de motocicleta holográfico. Mano derecha sostiene un casco físico negro con morado. 9 tatuajes brillantes. Íconos: rueda (pecho), velocidad (brazo izquierdo), carretera (pierna derecha), motor (muslo izquierdo), curva (brazo derecho), escape (pierna izquierda), velocímetro (hombro derecho), gasolina (pantorrilla izquierda), reflejo (bíceps derecho). Fondo transparente. |  |
| Bajo la lluvia | Caminante melancólico | Avatar de pie. Expresión introspectiva. Mano izquierda sostiene un paraguas holográfico translúcido con gotas de lluvia simuladas (objeto principal). Mano derecha sostiene un libro físico cerrado negro con detalles morados. 9 tatuajes brillantes. Íconos: gota de lluvia (pecho), nube (brazo izquierdo), paraguas (pierna derecha), relámpago tenue (muslo izquierdo), charco (brazo derecho), viento (pierna izquierda), neblina (hombro derecho), hoja mojada (pantorrilla izquierda), reflejo de agua (bíceps derecho). Fondo transparente. | |
| Mision imposible | Operativo encubierto | Avatar de pie. Expresión enfocada. Mano izquierda sostiene un mapa táctico holográfico con animaciones de infiltración (objeto principal). Mano derecha sostiene un maletín físico de seguridad negro y morado. 9 tatuajes brillantes. Íconos: silueta encapuchada (pecho), mira láser (brazo izquierdo), candado (pierna derecha), túnel (muslo izquierdo), cámara de vigilancia (brazo derecho), plano arquitectónico (pierna izquierda), red de datos (hombro derecho), cronómetro (pantorrilla izquierda), chip de rastreo (bíceps derecho). Fondo transparente. |  |
| Playa | Explorador relajado | Avatar de pie. Expresión tranquila. Mano izquierda sostiene una palmera holográfica con efecto de brisa marina (objeto principal). Mano derecha sostiene un coco físico con sorbete, en negro con detalles morados. 9 tatuajes brillantes. Íconos: sol (pecho), ola (brazo izquierdo), sombrilla (pierna derecha), caracola (muslo izquierdo), arena (brazo derecho), estrella de mar (pierna izquierda), gafas de sol (hombro derecho), toalla enrollada (pantorrilla izquierda), tabla de surf (bíceps derecho). Fondo transparente. |  |
| Hackeo | Hacker digital | Avatar de pie. Expresión concentrada. Mano izquierda sostiene una consola de comandos holográfica verde brillante (objeto principal). Mano derecha sostiene un teclado físico compacto negro y morado. 9 tatuajes brillantes. Íconos: código binario (pecho), candado abierto (brazo izquierdo), firewall (pierna derecha), terminal (muslo izquierdo), escudo hackeado (brazo derecho), chip (pierna izquierda), circuito (hombro derecho), alerta digital (pantorrilla izquierda), ojo digital (bíceps derecho). Fondo transparente. |  |
| Trabajando | Profesional activo | Avatar de pie. Expresión decidida. Mano izquierda sostiene un tablero holográfico con gráficas de rendimiento (objeto principal). Mano derecha sostiene una tablet física negra con detalles morados. 9 tatuajes brillantes. Íconos: gráfico de barras (pecho), lápiz (brazo izquierdo), lista de tareas (pierna derecha), reloj (muslo izquierdo), portafolio (brazo derecho), calendario (pierna izquierda), documento (hombro derecho), gráfico de pastel (pantorrilla izquierda), engranaje de productividad (bíceps derecho). Fondo transparente. |  |

## Conclusión

Esta guía te ofrece todo lo que necesitas para crear y organizar avatares y componentes en tu portafolio web, siguiendo una estructura modular y escalable gracias a **Atomic Design**. Ahora puedes aplicar estos principios no solo en el diseño visual, sino también en la organización del código, lo que facilita el mantenimiento y la expansión del proyecto.

Si tienes alguna duda o deseas más detalles sobre alguno de los temas tratados, ¡no dudes en dejar un comentario o contactarme!
