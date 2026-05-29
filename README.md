# Diseño Responsivo del Inicio de Sesión de la Banca Móvil - Banco Pichincha

Este repositorio contiene el código fuente y los recursos para la implementación de un diseño responsivo de la pantalla de inicio de sesión de la aplicación móvil de Banco Pichincha. El proyecto se ha desarrollado de manera nativa para la plataforma Android, empleando buenas prácticas de diseño y adaptabilidad de interfaces.

## Descripción del Proyecto

El objetivo principal de esta actividad es recrear la interfaz de inicio de sesión de la aplicación móvil de Banco Pichincha (Versión 9.5.0), asegurando que el diseño sea completamente responsivo. Esto significa que la pantalla se adapta correctamente a diferentes resoluciones de pantalla, densidades de píxeles y orientaciones de dispositivos sin deformar los elementos ni provocar recortes de contenido.

## Características de Implementación

Para cumplir con los criterios de adaptabilidad, calidad visual y fidelidad al diseño oficial, se realizaron las siguientes optimizaciones en el código:

1. **Recorte y optimización del logo principal:**
   - Se removieron los márgenes transparentes excedentes del logotipo original (reduciendo su ancho de 3000px a 2258px de contenido real).
   - Esto resolvió el problema de descentrado y permitió utilizar restricciones absolutas de alineación horizontal en `ConstraintLayout` sin necesidad de aplicar valores de sesgo manuales (bias).

2. **Diseño Responsivo con ConstraintLayout:**
   - Se implementaron restricciones relativas entre elementos para asegurar que el contenido se distribuya proporcionalmente en cualquier tamaño de pantalla.
   - El componente de animación `LottieAnimationView` se configuró con un alto y ancho flexibles (`0dp`), lo que permite que el área de la ilustración se expanda o contraiga dinámicamente según la altura total de la pantalla del dispositivo. Esto evita que los botones inferiores se desplacen fuera del área visible en pantallas pequeñas.

3. **Elementos Horizontales Distribuidos:**
   - La sección de opciones de acceso ("Usuario y contraseña", "Huella / Face ID", "Pin de 6 dígitos") se estructuró con un `LinearLayout` horizontal usando pesos proporcionales (`layout_weight="1"` y `layout_width="0dp"`). Esto garantiza que las tarjetas ocupen exactamente un tercio del espacio disponible en cualquier ancho de dispositivo.

4. **Uso de Vector Drawables Natales:**
   - Se reemplazaron imágenes en formato PNG/JPG por gráficos vectoriales nativos en formato XML (`ic_person.xml`, `ic_fingerprint.xml`, `ic_pin.xml`, `ic_location.xml`, `ic_key.xml`, `ic_call.xml`).
   - El uso de vectores garantiza que los iconos se rendericen con una nitidez absoluta en pantallas de alta resolución (Full HD, Quad HD, etc.) sin pixelarse.
   - Se diseñó el icono de PIN con la representación oficial de tres puntos horizontales (en lugar del icono de suma anterior).

5. **Interactividad Dinámica:**
   - En el archivo `MainActivity.java`, se programó un `OnTouchListener` para el enlace inferior "¿Ingresar con otro usuario?". Este cambia de color dinámicamente al ser presionado para simular un comportamiento nativo de enlace web/botón táctil.
   - Se configuraron los insets del sistema (`WindowInsetsCompat.Type.systemBars()`) para evitar que el contenido de la aplicación se solape con la barra de estado o la barra de navegación del sistema operativo Android.

## Estructura de Archivos Clave

- **activity_main.xml** (`app/src/main/res/layout/activity_main.xml`): Contiene la declaración jerárquica de la interfaz, el uso de cadenas de restricción, las directrices de alineación y la configuración de los componentes de diseño.
- **MainActivity.java** (`app/src/main/java/com/example/tareadiseoresponsivoiniciodesesion/MainActivity.java`): Código lógico en Java que maneja el ajuste de ventanas del sistema, los eventos de clic en los botones de acceso y el efecto táctil del enlace inferior.
- **Carpeta drawable** (`app/src/main/res/drawable/`): Recursos gráficos del proyecto que incluyen el logo recortado y las definiciones vectoriales de los iconos utilizados en las tarjetas y botones de acción.
- **Carpeta raw** (`app/src/main/res/raw/`): Contiene el archivo JSON `banco.json` con la animación de Lottie correspondiente a la ilustración central de la pantalla.

## Ejecución del Proyecto

1. Clone este repositorio en su entorno de desarrollo local.
2. Abra el proyecto con Android Studio.
3. Sincronice el proyecto con los archivos de Gradle.
4. Ejecute la aplicación en un dispositivo físico o emulador con Android 7.0 (API 24) o superior.

## Captura de Pantalla del Diseño

A continuación se muestra el diseño corriendo en el emulador de Android:

<div align="center">
  <img width="360" alt="Captura del Inicio de Sesión de la Banca Móvil" src="https://github.com/user-attachments/assets/f94a9912-5541-4173-b006-71dfb8425f6c" />
</div>
