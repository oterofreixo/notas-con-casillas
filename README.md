# Notas con casillas

App de notas para el móvil, en un solo archivo `index.html`.

- **Foto a casillas**: haces una foto a una hoja escrita a mano y se convierte en una lista editable con casillas para marcar.
- **Carpetas**: Ferretería, Supermercado, Personal y Relevos (se pueden renombrar).
- **Relevos con calendario**: calendario mensual para ver y apuntar los relevos de cada día.
- **Alarmas**: cada nota puede tener alarmas que se pasan al calendario del móvil (archivo .ics o Google Calendar) o al reloj de Android.

## Dónde funciona cada cosa

La versión completa está pensada para abrirse como artifact en claude.ai. Ahí se lee la letra de las fotos con Claude, las notas se guardan en tu cuenta y se puede descargar el archivo de calendario.

Si abres `index.html` desde otro sitio (por ejemplo GitHub Pages), la app funciona con las notas guardadas en ese navegador, las carpetas, el calendario de relevos, las alarmas con Google Calendar y el reloj de Android.

Fuera de claude.ai, las fotos se leen con un detector de texto que funciona en el propio móvil ([Tesseract.js](https://github.com/naptha/tesseract.js), en español). Lee bien la letra impresa o de molde clara; la letra a mano corrida la lee peor que Claude. La primera vez descarga unos 10 MB. Lo que no funciona fuera de claude.ai es sincronizar entre dispositivos y descargar el archivo .ics.
