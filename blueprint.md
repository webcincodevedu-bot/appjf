# Blueprint de la Aplicación WebView

## Visión General

El objetivo de este proyecto es crear una aplicación móvil para Android y iOS que envuelva el sitio web `https://corporacionjf.com/`. La aplicación se centrará en proporcionar una experiencia de usuario fluida, asegurando que todas las funcionalidades de la web, incluyendo el acceso a la cámara y al micrófono, funcionen correctamente.

## Estilo y Diseño

La aplicación tendrá un diseño minimalista, ya que su propósito principal es mostrar el contenido de la web. La pantalla principal consistirá en un `WebView` que ocupe toda la pantalla, sin barras de navegación ni otros elementos de la interfaz de usuario que puedan distraer.

## Características Implementadas

- **Visualización de la web:** La aplicación muestra el sitio web `https://corporacionjf.com/`.
- **Gestión de permisos:** La aplicación solicita los permisos de cámara y micrófono en tiempo de ejecución para garantizar que el sitio web pueda acceder a estas funciones.
- **Compatibilidad con Android:** Se han realizado los ajustes necesarios en el `AndroidManifest.xml` para declarar los permisos de cámara, micrófono y bluetooth.

## Plan Actual

1.  **Solucionar el error de la imagen:** Crear una carpeta de `assets` y añadir una imagen de marcador de posición para reemplazar la que está dañada.
2.  **Añadir el permiso de Bluetooth:** Actualizar el `AndroidManifest.xml` para incluir los permisos de `BLUETOOTH` y `BLUETOOTH_CONNECT`.
3.  **Verificar la aplicación:** Ejecutar la aplicación de nuevo para confirmar que los cambios se han aplicado correctamente y que no hay errores.
