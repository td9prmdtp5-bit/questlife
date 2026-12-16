# Questlife 0.3.1 — Base de facciones (corrección de fecha)

PWA instalable para iPhone, desarrollada en HTML/CSS/JavaScript sin frameworks ni backend.

## Incluye
- Actualización de la fecha local al reanudar la PWA y al cambiar de día, incluso si permanecía abierta en segundo plano.
- Selección inicial de cinco facciones: Caballeros (Guardián), Samuráis (Kensei), Vikingos (Invasor), Wu Lin (Tiandi) y Forasteros (Pirata).
- Progreso de facción independiente: nivel, XP, oro, atributos, misiones, programación semanal, historial y compras.
- Cambio de facción en cualquier momento.
- Misiones compartidas con XP y oro de aventurero globales, separadas de la progresión de cada facción.
- Misiones específicas de la facción activa.
- Misiones programables por día, descansos sin penalización, rachas y registro de siete días.
- Exportación e importación de respaldo JSON.
- Migración automática del guardado v0.1/v0.2: la partida anterior se conserva en Caballeros.
- Guardado automático local mediante `localStorage`.

## Publicación en GitHub Pages
Subir/reemplazar en la raíz del repositorio `index.html`, `sw.js`, `manifest.webmanifest`, `README.md` y conservar `icons/` con `icon-192.png` y `icon-512.png`.

## Modelo de progreso
- Las misiones compartidas aportan al contador global de XP/oro de aventurero. No modifican XP, nivel ni atributos de las cinco facciones.
- Las misiones específicas solo afectan a la facción activa.
- Cada facción tiene su propio registro de completados y progreso.
- El catálogo de misiones iniciales es provisional y se podrá personalizar.

## Privacidad y respaldo
Los datos permanecen en el almacenamiento local del navegador/PWA. No hay cuentas ni sincronización en la nube. Exportar respaldo periódicamente antes de borrar datos del navegador o reinstalar la app.


## Actualización 0.3.1
- Se conserva la clave de guardado `questlife_save_v1` y la migración automática de v0.1/v0.2.
- Se incrementó el nombre de caché del service worker para forzar la descarga de los archivos actualizados.
