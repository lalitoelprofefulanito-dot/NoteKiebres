# NoteKiebres — ficha para cualquier IA
> Ficha oficial, aprobada por Eduardo el 01/12/2026. Solo Eduardo autoriza cambiar sus reglas.

Propósito: app de autoestudio para aprender a pensar con 26 organizadores gráficos («¡Organiza tus ideas sin quebrarte la cabeza!»).
Público: docentes, madres y padres de familia (ya no público infantil). Se planea publicar en Google Play con versión gratuita y de pago.

## Cómo está hecho
- `index.html` NO se edita aquí. Se genera desde el motor común del repo `Organizatones_para_Preguntones` (`fuente/motor.html` + `fuente/construir.py`).
- Cualquier cambio de la app se pide y se hace en ese motor; este repo solo recibe el resultado.

## Reglas de la app (no cambiar sin permiso de Eduardo)
R1. Todo se guarda en el propio navegador; funciona sin internet.
R2. El micrófono avisa claramente cuando necesita internet.
R3. Antes de borrar datos se descarga un respaldo y se pide escribir BORRAR.
R4. Solo se muestran las órdenes de voz que funcionan en NoteKiebres, no las de otras apps.

## Cómo verificar un cambio
- Guardián 4D en verde (comprueba que `index.html` sea idéntico a lo que sale del motor común).

## Nunca
- Cambios de más de 400 líneas en un solo paso. Excepción: Eduardo puede aprobar un cambio grande (p. ej. una actualización del motor de voz) con la marca `[cambio-grande-aprobado]` en el título al integrarlo; la IA nunca escribe esa marca.
- Editar `index.html` a mano: el guardián lo rechaza.
- Cambiar pruebas sin la marca `[pruebas-aprobadas]`.

## Trabajo con varias IA
Leer esta ficha, la de Organizatones y `TRASPASO.md` antes de empezar.
