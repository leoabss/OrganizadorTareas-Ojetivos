# Tablero

Organizador visual de tareas y objetivos sobre un lienzo grande. Es un único archivo (`index.html`), sin dependencias, en modo oscuro al estilo de Recordatorios de iOS. Funciona con el dedo en el iPhone y con el ratón en la computadora.

## Qué incluye

- **Lienzo** infinito: se mueve arrastrando el fondo o con dos dedos, y tiene zoom entre 25% y 200% (pellizco o Ctrl+rueda).
- **Cajas de tema** con color propio, pestañas *Pendientes / Completadas* y un botón **+** para añadir tareas.
- **Tareas** con nota, fecha, prioridad y objetivos. Se editan en el sitio, se reordenan arrastrando y se pueden mover entre cajas.
- **Foco**: una caja principal que guarda referencias a tareas de otras cajas. Completar una tarea en Foco la completa también en su caja original.
- **Alarmas en Foco**: las tareas en Foco pueden tener alarma (fecha y hora, o atajos como «En 15 min»). Suena dentro de la app, avisa con una notificación si diste permiso y se puede añadir al calendario del dispositivo con «Al calendario».
- **Objetivos**: textos grandes en el fondo con una barra de progreso. Al tocar uno se resaltan sus tareas.
- **Datos**: guardado automático en el navegador, deshacer y rehacer, exportar e importar en JSON, y buscador.

## Uso

Abre `index.html` en el navegador, o activa GitHub Pages en *Settings → Pages* (rama `main`, carpeta `/`).

Los datos se guardan en el navegador donde uses la app. Para llevarlos a otro dispositivo, usa **Exportar JSON** e **Importar JSON** en el menú ⋯.

## Sobre las alarmas

- **Con la app abierta** (aunque esté en otra pestaña): aparece un aviso con sonido y vibración, con las opciones Completar, Posponer 10 min o Cerrar.
- **En segundo plano**: si diste permiso de notificaciones, llega una notificación del sistema. En el iPhone esto solo funciona con la app añadida a la pantalla de inicio (iOS 16.4 o posterior).
- **Con la app cerrada**: una página web no puede sonar. Para no perderte la alarma, usa **Al calendario**: descarga un evento `.ics` con aviso que tu calendario (iPhone, Google Calendar u Outlook) hará sonar aunque la app esté cerrada.
- Si una alarma venció mientras la app estaba cerrada, se muestra al abrirla.
