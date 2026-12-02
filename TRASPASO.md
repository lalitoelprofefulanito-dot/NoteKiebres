# TRASPASO · en qué se quedó el trabajo (máximo 40 líneas)
> Lo actualiza la IA al terminar cada sesión. La siguiente IA lo lee junto con AGENTS.md antes de empezar.

- Fecha y quién trabajó: 02/12/2026 · Claude
- Qué se pidió: corregir dos fallas de voz de NoteKiebres halladas al hacer el inventario completo de funciones de voz: «abre las lecturas» / «mis lecturas» no abrían «Mis lecturas», y «pon el modo oscuro» no cambiaba el tema.
- Qué se cambió: index.html y sw.js recompilados desde fuente/motor.html de Organizatones (rama voz-lecturas-tema).
- Decisiones: «Mis lecturas» se abre por voz en las dos apps (existe en ambas); el modo claro u oscuro se revisa antes de que «pon…» se convierta en «escribe…», salvo si la frase empieza con escribe, anota, dicta, etc.
- Pendiente: integrar primero el PR de Organizatones.
- Qué NO tocar: las páginas generadas a mano; tests/ y fuente/herramientas/ (no se modificaron).
- Pruebas: voz 92/92 · lenguaje 76/76 · tablero 26/26 · membresía 56/56 · frases nuevas 24/24 (7 de lecturas en cada app y 10 de tema en NoteKiebres).
