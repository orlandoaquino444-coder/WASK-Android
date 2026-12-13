WASK PARA ANDROID
=================

Este paquete prepara una app Android llamada WASK que abre la web oficial:
https://wask.onrender.com

Incluye el logo minimalista WASK proporcionado y una automatización de GitHub
Actions que compila un APK de prueba (debug). El APK todavía no está compilado
ni firmado para distribución en Play Store.

CÓMO GENERAR EL APK SIN INSTALAR ANDROID STUDIO:

1. Crea un repositorio NUEVO en GitHub, por ejemplo: WASK-Android.
2. Descomprime este ZIP en tu teléfono o computadora.
3. Sube TODOS los archivos y carpetas de este proyecto al repositorio nuevo.
   Es importante que la carpeta .github también se suba.
4. En GitHub, abre la pestaña Actions del repositorio.
5. Si GitHub solicita habilitar Actions, acepta.
6. Espera a que termine el flujo "Build WASK APK" con un visto verde.
7. Abre esa ejecución y baja el artefacto "WASK-APK". Dentro estará app-debug.apk.
8. En Android, abre el APK descargado y autoriza la instalación desde esa fuente
   si el teléfono lo solicita.

IMPORTANTE:
- Este es un contenedor Android que carga la web alojada en Render; necesita
  conexión a Internet y la web debe seguir disponible.
- Los datos y funciones web (incluido Firebase) permanecen en el servicio web.
- Este APK debug sirve para probar e instalar manualmente. Para Play Store o
  distribución profesional hace falta generar una versión release firmada.
- El archivo www/index.html es una copia de respaldo del HTML que se adjuntó,
  pero la app abre la dirección de Render indicada en capacitor.config.json.
