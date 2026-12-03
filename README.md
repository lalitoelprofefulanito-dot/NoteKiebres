# NoteKiebres

**¡Organiza tus ideas sin quebrarte la cabeza!**

Aplicación para personas jóvenes y adultas —docentes, madres y padres de familia, y quien estudia por su cuenta— para aprender a pensar con 26 organizadores gráficos en 4 momentos: Reconoce, Comprende, Construye y Elige. Funciona sin internet; todo se guarda en el propio navegador.

**Plan gratis y membresía (v23, 30/11/2026).** NoteKiebres es gratis y tiene una membresía opcional (**$39 MXN al mes** o **$299 MXN al año**, con 7 días gratis):

| Lo que puedes hacer | Gratis | Membresía |
|---|---|---|
| Conocer y comprender los 26 organizadores, lecturas, Mi plan, voz, letra grande, temas | ✓ | ✓ |
| Guardar y abrir tu copia en archivo, borrar tus datos | ✓ | ✓ |
| Construir en el tablero | 5 (Telaraña, Cuadro en T, Cadena de secuencia, Causa y efecto, KWL) | Los 26 |
| Mi cuaderno | 10 trabajos recientes | Sin límite |
| Retos | 3 de muestra | Todos y el juego |
| Mi avance, imprimir, guardar como imagen, respaldo automático | — | ✓ |

Hoy la membresía es una **vista previa**: los botones de precio la activan en el aparato sin cobrar. El cobro real se conectará con la facturación de Google Play (suscripción `notekiebres_membresia`, planes base `mensual` y `anual`) cuando la app esté en Play Store. Tus trabajos nunca se bloquean.

**Contenido para adultos (v23).** Las lecturas de ejemplo, los retos y los ejemplos del tablero ya no hablan de salón, recreo ni grados: usan la casa, el trabajo, la colonia y la biblioteca pública. Los cambios viven en `fuente/notekiebres_adultos.py` del repositorio Organizatones_para_Preguntones; Organizatones conserva sus ejemplos escolares.

- `index.html`: la aplicación completa en un solo archivo. **Se genera** desde el motor común que vive en el repositorio [Organizatones_para_Preguntones](https://github.com/lalitoelprofefulanito-dot/Organizatones_para_Preguntones) (`fuente/motor.html` y `fuente/construir.py`); no se edita a mano. El mismo script actualiza el nombre de la caché en `sw.js`, así la copia instalada se renueva sola cuando cambia la aplicación.

**Mis lecturas y modo oscuro por voz (02/12/2026):** «abre las lecturas», «mis lecturas» y «llévame a mis lecturas» abren «Mis lecturas» también en NoteKiebres; el modo claro u oscuro se cambia con o sin verbo («pon el modo oscuro», «cambia al tema claro», «activa el modo noche», «pon el fondo negro»).

**Voz unificada (v22, 30/11/2026):** el micrófono es ahora el **motor común Voz Accesible 2.5** (`voz-accesible/voz-accesible.js` del repositorio Organizatones_para_Preguntones), el mismo de Vozcalizador, EVAU, Tandas de acomodo y El cajero. Se conservan todas las órdenes propias (piezas, flechas, colores, tablas, sesión, sorteo, letra, menú). Nuevo: «espera» / «sigue escuchando», «lee más despacio», «pícale a …», «el once»… La ventana «Órdenes de voz» lleva el nombre de esta app y solo muestra lo que aquí se puede decir. Desde la 2.5 (30/11/2026): no obedece negaciones («no borres…»), explica en vez de ejecutar las preguntas «¿cómo puedo…?», y «háblame» lee los avisos en voz alta.

**Piezas siempre a la mano (desde la v22, motor común):** en la barra del tablero hay un botón **🧩 Piezas** (también en celular, junto a «🛠 Herramientas») que abre un panel con todas las piezas del organizador: **+** para agregar, **−** para quitar o arrastrar al tablero; abajo, «Volver a armar el organizador» con cada forma **📄 En blanco** o **Con ejemplo**. Si el tablero queda vacío (por «Vaciar» o al quitar todo), aparece al centro: **Plantilla en blanco**, **Con el ejemplo**, **Pieza por pieza** y **↶ Deshacer**. Por voz: «abre piezas», «vacía el tablero», «plantilla en blanco», «pon el ejemplo», «cierra piezas».

**Voz y celular (desde la v21, motor común):** moverse por voz con frases naturales («baja la pantalla», «bájale tantito», «más abajo», «hasta arriba», «regresa a la página anterior»); con una pieza elegida en el tablero, «sube» y «baja» siguen moviendo la pieza. Botón **🎤 Órdenes de voz** al pie de cada pantalla con la lista completa, y «📋 Qué decir» en la franja del micrófono. En celular, el ícono de cada encabezado va al lado del título, los botones de acción llenan su renglón y las tablas anchas se leen como fichas.

**Texto equilibrado (desde la v20, motor común):** en pantalla, los párrafos se justifican con división de palabras en español; lo que ya estaba centrado a propósito (portada, tarjetas de presentación) sigue centrado; las filas de botones, chips y filtros se centran y llenan su renglón; el menú de colores se centra (en celular también su segundo renglón) y la última tarjeta impar ocupa todo el renglón. Ningún texto cambió y la impresión queda igual.

En el organizador, los recuadros del panel se pliegan tocando su título; los de «Reconoce» y las preguntas para comprobar empiezan plegados (en el celular, todos). En el celular, las herramientas quedan detrás del botón «🛠 Herramientas» y los momentos se resumen en una línea con «Cambiar ▾»: se abren con un toque y se contraen solos tras 5 segundos sin usarlos. ▾ oculta el panel y el tablero se amplía para llenar la pantalla (se recorre con el dedo; «Completo» lo muestra entero). Con el micrófono 🎤 se puede decir «guardar», «salir al menú» o «abre primer grado».

El micrófono entiende la puntuación al dictar («coma», «punto», «punto final»), no obedece lo que la app lee en voz alta, elige en listas («elige escolar en tipo de letra»), numera los botones repetidos para decir «el dos» y se prende o apaga con **Alt+M**. La barra «Te escucho» es una franja abajo de la pantalla con el micrófono dentro; la app se acorta lo que mide, así no tapa nada. Lo que dices lo procesa el servicio de voz del navegador: no dictes datos personales.

Al pie de la página hay dos botones: **🗑 Borrar datos…** (pregunta qué borrar —organizadores, cuaderno e historial, preferencias, respaldo automático—, pide escribir BORRAR y descarga un respaldo antes) y **☁ Respaldo automático** (envía de lunes a viernes, dentro del ciclo escolar y fuera de vacaciones, una copia a Google Drive y, si se quiere, al correo, mediante un puente de Google Apps Script cuyo código y pasos vienen en la misma ventana; solo envía con la página abierta, a la hora elegida o al abrirla el siguiente día hábil).

Secciones: Inicio (con «¿Qué quieres hacer hoy?»), Organizadores (los 26, con filtros por tipo de pensamiento), Mi plan (lo que sigue, a tu ritmo y sin reloj), Mi cuaderno, Método, Elegir, Retos y Mi avance (indicador de la rúbrica de 3 niveles).

Autor: Eduardo Kantún Martínez. Desarrollado con apoyo de IA (Claude), con dirección y revisión del autor.


## Instalar
Abre la página en el celular o la computadora: en Chrome, Edge o Samsung Internet el inicio ofrece **Instalar** (dentro de la página, con «Ahora no») y al pie de cada página queda **📲 Instalar la app**; en iPhone o iPad ese botón explica «Compartir → Agregar a pantalla de inicio». Funciona sin internet una vez abierta. Incluye `manifest.webmanifest`, `sw.js` e íconos, listos para empaquetar después para Play Store.
