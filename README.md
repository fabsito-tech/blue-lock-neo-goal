# Blue Lock — Striker Evolution

Proyecto fan no oficial de fútbol 2D para GitHub Pages. Blue Lock y sus personajes pertenecen a sus respectivos titulares.

## Estado: etapa 1 en pruebas

Partido experimental con Phaser 3 (Canvas): campo, dos equipos de once, cámara fija, marcador, reloj, minimapa, jugador controlado, controles táctiles y selección automática. Hay movimiento con joystick, sprint con resistencia, tiro direccionable con joystick, regate con recarga, quite cercano, pase y cambio manual. Los personajes son dibujos provisionales generados en código, no spritesheets individuales. El comportamiento automático y los arqueros son básicos; las reglas de saque, faltas y penales no están implementadas. Las selecciones de equipo y enfrentamiento son provisionales: las plantillas y los rivales todavía no reproducen los equipos canónicos. La opción de Liga Neo Egoísta es un amistoso, no un torneo. No hay modo carrera, eliminatorias ni habilidades especiales definitivas. No se ha comprobado todavía la instalación PWA, el juego offline ni rendimiento en un Android real.

## Controles

Joystick táctil: moverse; mantener CORRER para acelerar mientras quede resistencia. TIRO patea hacia el arco rival; mover el joystick arriba o abajo orienta el tiro. REGATE intenta gambetear y tiene enfriamiento; QUITAR requiere cercanía. PASE envía a un compañero y CAMBIAR permite seleccionar manualmente. El partido dura 2, 3 o 5 minutos. Pausa y pantalla completa están en la esquina superior derecha.

## Archivos

- `index.html`, `style.css`: interfaz, pantalla de partido y controles.
- `src/main.js`: escena de partido, jugadores, física provisional, lógica y controles. Pendiente separar en módulos cuando las interfaces estén estabilizadas.
- `vendor-phaser.js`: Phaser 3.90.0 distribuido localmente; licencia MIT de Phaser (Photon Storm Ltd.).
- `sw.js`, `manifest.webmanifest`: PWA en horizontal y caché; requieren HTTPS o localhost.
- `legacy.html`: prototipo anterior conservado; su campaña y guardado previos no se migran automáticamente.

Para ejecutar localmente usar un servidor HTTP en la carpeta raíz, por ejemplo `python3 -m http.server 8000`, y abrir `http://localhost:8000/`. Para publicar, configurar GitHub Pages con la rama `main` y carpeta raíz. Los resultados sencillos se guardan en LocalStorage; borrar datos del navegador los elimina.

## Hoja de ruta

Antes de avanzar a etapa 2 hay que probar en navegador los controles, posesión, gol, final y reinicio del partido; probar el joystick multitáctil en Android, medición de rendimiento y revisar errores. Luego se trabajará en IA y físicas reales, arqueros, personajes y spritesheets, torneos, carrera y progresión, por etapas. El video de referencia es una guía de jugabilidad, no se afirma haberlo replicado.
