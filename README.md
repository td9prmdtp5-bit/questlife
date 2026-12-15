# Questlife — primera versión (0.1)

PWA básica para iPhone, con estética pixel-art y progreso RPG.

## Arquitectura
- `index.html`: interfaz y lógica en HTML, CSS y JavaScript sin frameworks.
- `manifest.webmanifest`: configuración de instalación.
- `sw.js`: caché para acceso offline.
- `icons/`: iconos de la app.
- `localStorage`: personaje, hábitos, recompensas y registros locales.

## Funciones
- Personaje editable (nombre y clase).
- Nivel y barra de XP: cada 100 XP se sube un nivel.
- Oro por completar hábitos.
- Misiones diarias editables: crear, editar recompensas, completar, deshacer y eliminar.
- Racha por hábito y registro de los últimos siete días.
- Exportar e importar respaldo JSON.
- Reiniciar partida.

## Probar
Abre `index.html` en un navegador moderno. Para instalar como PWA y usar el service worker/offline, publica esta carpeta en HTTPS o utiliza `localhost`.

## Instalar en iPhone
1. Publica el contenido de esta carpeta en un hosting estático HTTPS (por ejemplo, GitHub Pages o Netlify).
2. Abre la URL publicada en Safari.
3. Toca Compartir → Añadir a pantalla de inicio.
4. Abre Questlife desde el nuevo icono.

## Datos y privacidad
Los datos se guardan localmente en el navegador del dispositivo. No hay cuenta, servidor ni sincronización entre dispositivos. Usa “Respaldar progreso” periódicamente. Borrar los datos del navegador puede borrar la partida.
