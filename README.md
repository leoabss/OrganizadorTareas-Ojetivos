# Tablero

Organizador visual de tareas y objetivos sobre un lienzo grande. Es un único archivo (`index.html`), sin dependencias, en modo oscuro al estilo de Recordatorios de iOS. Funciona con el dedo en el iPhone y con el ratón en la computadora.

## Qué incluye

- **Lienzo** infinito: se mueve arrastrando el fondo o con dos dedos, y tiene zoom entre 25% y 200% (pellizco o Ctrl+rueda).
- **Cajas de tema** con color propio, pestañas *Pendientes / Completadas* y un botón **+** para añadir tareas.
- **Tareas** con nota, fecha, prioridad y objetivos. Se editan en el sitio, se reordenan arrastrando y se pueden mover entre cajas.
- **Foco**: una caja principal que guarda referencias a tareas de otras cajas. Completar una tarea en Foco la completa también en su caja original.
- **Objetivos**: textos grandes en el fondo con una barra de progreso. Al tocar uno se resaltan sus tareas.
- **Datos**: guardado automático en el navegador, deshacer y rehacer, exportar e importar en JSON, y buscador.

## Uso

Abre `index.html` en el navegador, o activa GitHub Pages en *Settings → Pages* (rama `main`, carpeta `/`).

Los datos se guardan en el navegador donde uses la app. Para llevarlos a otro dispositivo, usa **Exportar JSON** e **Importar JSON** en el menú ⋯.
