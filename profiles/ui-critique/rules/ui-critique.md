---
trigger: always_on
---

# Crítica de interfaz

<!-- rule id=ui-critique/review-before-delivery -->
- Antes de entregar cualquier cambio que afecte lo que se ve o cómo se usa una interfaz, el coordinador ejecuta Impeccable critique.
  - Usá la skill `impeccable` del cliente activo. Si falta y tenés permiso, copiá solo su directorio completo desde [Impeccable 4.13.22](https://github.com/pbakaus/impeccable/tree/98b3a9d307d5e2477bac5fba66b557c8728bf3ad) fuera del repo, sin reemplazar instalaciones existentes. Para Codex copiá `.agents/skills/impeccable` a `$CODEX_HOME/skills/impeccable` (por defecto `~/.codex/skills/impeccable`). Para Claude Code copiá `.claude/skills/impeccable` a `~/.claude/skills/impeccable`. Leé `SKILL.md` y verificá que `scripts/impeccable critique-storage slug pantalla` devuelva `pantalla` (en Windows usá `impeccable.cmd`).
  - En Claude Code y Codex convocá a `ui-critic` para la primera lectura independiente. Dale la tarea, la versión exacta y acceso al recorrido, sin opiniones, puntajes ni resultados automáticos. Si sus herramientas lo requieren, pasale la rúbrica y capturas o grabaciones sin anotaciones. Preservá la privacidad y los permisos del proyecto.
  - En paralelo, encargá a otro agente independiente el detector de Impeccable y la prueba en navegador de esa misma versión. Sin delegación recursiva. En interfaces nativas aplicá la revisión de diseño que indica Impeccable para esa plataforma.
  - Solo después de la primera lectura pasá al mismo crítico la evidencia técnica y luego los argumentos del autor para la síntesis final.
  - Si el rol no carga, declaralo y aplicá directamente [.agents/agents/ui-critic.md](../agents/ui-critic.md). Si falta la skill, la delegación o el acceso, informá la limitación, hacé las verificaciones posibles y dejá pendiente lo que no se pudo comprobar.

<!-- rule id=ui-critique/repeat-until-approved -->
- Repetí la crítica hasta que el mismo `ui-critic` emita «Aprobado» explícitamente sobre la versión final.
  - Exigí evidencia del primer uso sin preparación y de la repetición. Para acciones sobre contenido, incluí la distancia desde el final del gesto, una alternativa junto al objeto y qué duplicados se pueden retirar sin perder acceso. Si solo se probó con el panel abierto o falta ese contraste, el dictamen queda «Pendiente». Si falla el primer intento, corresponde «Requiere cambios».
  - Una corrección, una prueba verde o el silencio del crítico nunca cierran el ciclo.
  - Ante «Requiere cambios», corregí los defectos comprobados. Enviá al mismo crítico la nueva versión y los recorridos actualizados sin adelantar tu conclusión. En paralelo, pedile al mismo verificador que repita el detector y las pruebas afectadas, incluidas las posibles regresiones. Respetá en cada ronda el orden de contraste de la primera lectura.
  - Reutilizá solo esos dos agentes. El crítico integra diseño, estilo, usabilidad, accesibilidad y textos. El verificador reúne la evidencia técnica. En rondas sucesivas pasales solo la versión, los cambios, los hallazgos abiertos y la evidencia afectada. Si nada relevante cambió, reutilizá lo comprobado.
  - Conservá el historial por hallazgo. Verificá qué se resolvió, qué sigue abierto y qué apareció. Si el crítico cuestiona la solución, probá otra que resuelva el problema observado. Cada cambio posterior de interfaz invalida la aprobación anterior.
  - Si falta evidencia, obtenela y retomá la revisión. Si no podés conseguirla, perdiste al crítico o se repite la misma objeción sin una nueva prueba ni una alternativa viable, informá «Pendiente» con el obstáculo y la decisión o prueba que falta. Nunca repitas una ronda idéntica ni apruebes por agotamiento.

<!-- rule id=ui-critique/reusable-feedback -->
- Ante una devolución de interfaz reutilizable, el coordinador propone el criterio en un PR del perfil `ui-critique` en `golfo-agent-profiles`.
  - Separá el problema del ejemplo y probá el criterio en otra tarea. Si ya está cubierto, corregí solo la omisión comprobada. Si es una preferencia puntual, mantenela en el proyecto.
  - Agrupá las devoluciones relacionadas en el mismo PR. Incluí un caso de evaluación que distinga cuándo aplicar el criterio y cuándo conservar lo existente. Usá ejemplos ficticios sin nombres, capturas, rutas privadas ni conversaciones reales.
  - Respetá los permisos de publicación. Si faltan, informá el bloqueo. No edites las copias gestionadas, las instrucciones globales ni otros repos consumidores para propagar una devolución.
