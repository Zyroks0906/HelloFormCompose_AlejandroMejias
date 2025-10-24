#  Saludador - Jetpack Compose

Aplicación Android desarrollada con **Jetpack Compose** que implementa un formulario interactivo de saludo con animaciones y feedback háptico.

##  Características

-  **TextField con validación** de límite de 20 caracteres
-  **Botón dinámico** que se deshabilita si el campo está vacío
-  **Animaciones fluidas** al mostrar el saludo (fade-in + bounce)
-  **Cambio de color de fondo** animado según el estado
-  **Contador de saludos** persistente
-  **Feedback háptico** (vibración) al interactuar
-  **Persistencia de datos** con `rememberSaveable` (sobrevive a rotaciones)
-  **Ocultamiento automático del teclado**
-  **Botón de limpieza** para resetear el formulario
-  **Diseño Material 3** con gradientes y tarjetas elevadas

##  Elementos destacados

### Composables principales
- **TextField mejorado**: Icono de persona, botón X para borrar, contador de caracteres
- **Card animada**: Aparece con efecto bounce al saludar
- **Título con gradiente**: Degradado índigo → violeta

### Animaciones implementadas
- `AnimatedVisibility` con `fadeIn` + `expandVertically`
- `animateColorAsState` para transiciones de color suaves
- Spring animations con rebote natural

##  Tecnologías utilizadas

- **Lenguaje**: Kotlin
- **UI Framework**: Jetpack Compose
- **Arquitectura**: Composables reactivos
- **Estado**: `rememberSaveable` para persistencia
- **Material Design**: Material 3 (Material You)

##  Cómo probarlo

1. Clona este repositorio:
```bash
   git clone https://github.com/TU_USUARIO/HelloFormCompose_AlejandroMejias.git
```

2. Abre el proyecto en **Android Studio Hedgehog** o superior

3. Ejecuta la app en un emulador o dispositivo físico (API 24+)

4. **Prueba el flujo**:
    - Escribe tu nombre (máximo 20 caracteres)
    - Pulsa "Saludar" para ver la animación
    - Observa cómo aumenta el contador
    - Usa el botón "Limpiar" para resetear
    - Rota el dispositivo para verificar la persistencia

##  Capturas de pantalla

Tienes un readme con la captura de pantalla del proyecto en app/readme.md

## Autor

**Alejandro Mejías Ramírez**  
Proyecto académico - Desarrollo de aplicaciones Android con Jetpack Compose

##  Requisitos cumplidos

-  Estructura básica con `setContent{}` y composable principal
-  Uso de `TextField`, `Button` y `Text`
-  Estado gestionado con `rememberSaveable`
-  **+1 punto**: Botón deshabilitado si no hay texto
-  **+1 punto**: Ocultar teclado al saludar
-  **+1 punto**: Contador de caracteres (máx. 20)

**Puntos extra obtenidos: +3** 🎉

---

_Desarrollado como parte del curso de Desarrollo de Aplicaciones Móviles_
