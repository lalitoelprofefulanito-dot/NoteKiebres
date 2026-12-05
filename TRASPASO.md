# TRASPASO · en qué se quedó el trabajo (máximo 40 líneas)
> Lo actualiza la IA al terminar cada sesión. La siguiente IA lo lee junto con AGENTS.md antes de empezar.

- Fecha y quién trabajó: 05/12/2026 · Claude
- Qué se pidió: resolver el conflicto del PR #1 (rama vieja claude/project-thread-nlama8, «v17»). Eduardo lo cerró sin fusionar; esa rama salió antes de la v16 y fusionarla habría borrado trabajo posterior.
- Qué se cambió: index.html y sw.js recompilados desde fuente/motor.html de Organizatones (main con las #7 y #8 ya integradas). Así llega a NoteKiebres lo útil de la v17 por el camino correcto:
  · celular: organizador completo al abrirlo, «Ampliar»/«Completo», barras mínimas («🛠 ▸» arriba, momentos como botón abajo), botones de las ventanas siempre a la vista;
  · voz: «guarda», «guarda copia en archivo», «familias» abre los organizadores; Voz Accesible 2.5.2 («scroll up» sube, «avanza la pantalla», «hasta el inicio»);
  · el tablero ampliado o acercado ya no regresa arriba cuando solo cambia el alto (franja «Te escucho», teclado).
- Decisiones: no se usó «Resolve conflicts» en el PR #1; la app se regenera desde el motor común, como dice AGENTS.md.
- Pendiente:
  · Sincronizar Voz Accesible 2.5.2 a EVAU, Tandas, Vozcalizador y El cajero (voz-accesible/sincronizar.py en Organizatones).
  · Actualizar el TRASPASO de Organizatones: su pendiente «recompilar NoteKiebres» ya quedó hecho aquí.
  · Ya fallaba antes (igual con el index.html anterior): tablero.py da 5/26 en NoteKiebres porque el plan gratis bloquea los demás organizadores; voz 90/92 por «toca registrar horario» (es de Organizatones).
- Qué NO tocar: index.html a mano; tests/ (no se modificó).
- Pruebas: voz 90/92 (igual que antes) · lenguaje 76/76 · membresía 56/56 · tablero 26/26 en Organizatones (grado y colores), NoteKiebres 5/26 igual que la versión publicada · ESLint 0 errores · 100 líneas cambiadas en index.html (límite 400) · las páginas de Organizatones salen idénticas del motor.
