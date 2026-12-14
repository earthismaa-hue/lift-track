# LIFT TRACK — instalación en iPhone

## Qué incluye
- App web instalable (PWA), con mapa muscular frontal y trasero.
- Registro de marcas por ejercicio, historial y análisis de fuerza relativa.
- Guarda datos localmente en el navegador de este dispositivo.
- Caché para volver a abrirla sin conexión después de la primera carga.
- Exportación de copia de seguridad JSON.

## Importante
Para instalarla como app en iPhone y habilitar el funcionamiento offline, los archivos deben estar publicados en una dirección HTTPS. Abrir `index.html` directamente desde Archivos no instala la PWA.

## Publicación sencilla y gratuita con GitHub Pages
1. Entra en https://github.com/ y crea una cuenta si no tienes.
2. Crea un repositorio nuevo llamado `lift-track` (público).
3. Sube **todos los archivos** de esta carpeta a la raíz del repositorio.
4. En el repositorio, abre **Settings → Pages**.
5. En “Build and deployment”, selecciona **Deploy from a branch**, rama **main**, carpeta **/(root)** y guarda.
6. Espera a que GitHub Pages publique la web. La dirección será parecida a `https://TU-USUARIO.github.io/lift-track/`.
7. En tu iPhone, abre esa dirección con **Safari**.
8. Pulsa **Compartir → Añadir a pantalla de inicio → Añadir**.

## Datos
Los datos se guardan en el almacenamiento local de Safari/PWA. No se sincronizan automáticamente entre dispositivos. Entra en Marcas → Exportar para descargar un respaldo antes de cambiar de móvil o limpiar datos del navegador.

## Nota sobre estándares
Los multiplicadores incluidos son referencias generales masculinas por peso corporal, no una evaluación clínica ni una medición directa de cada músculo. El mapa colorea los grupos asociados a ejercicios de referencia. Los grupos sin un estándar fiable permanecen como “Sin datos”; el peso muerto se usa como referencia aproximada para isquios/glúteos.
