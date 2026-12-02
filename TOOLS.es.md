*Lee en [English](TOOLS.md) · [Português](TOOLS.pt.md).*

# Herramientas y skills usadas en este proyecto

Registro de lo que este proyecto realmente instaló y usa, no solo de lo que cita. Un proyecto sobre ingeniería de harness que no instrumentara su propia creación sería solo un argumento bonito. Este documento es la instrumentación.

Actualizado el 5 de octubre de 2026. Crece con cada skill nueva que entra en uso, nunca se reescribe por completo.

Una forma legible por máquina de esta misma lista de skills instaladas, generada a partir de este archivo y de `sources/inventory.md`, vive en `toolkit.json`, ver `AGENTS.md`.

---

## Colecciones de terceros instaladas

Nueve colecciones, treinta y siete skills, todas MIT. Una de ellas, la guía inspirada en Karpathy, declara MIT solo en su README y no tiene archivo LICENSE; la licencia de cada colección, tal como se leyó en su origen, está en la tabla de procedencia de abajo. Instaladas localmente en `.claude/skills/`, fuera del control de versiones (ver `.gitignore`): funcionan en este entorno, pero el código de terceros no entra en el historial público de este repositorio. Las nueve se citan como entrada en la [guía compacta](harness-toolkit.html): las primeras cinco desde el 30 de agosto de 2026, las cuatro más recientes desde la ronda del 10 al 11 de septiembre de 2026. Suma `intake-briefing` y `milestone-loc-tokens-ai-ledger`, las skills propias del proyecto tratadas en la sección siguiente, y el entorno tiene 39 skills activas en total.

| Colección | Origen | Skills instaladas | Por qué entró |
|---|---|---|---|
| superpowers | [github.com/obra/superpowers](https://github.com/obra/superpowers) | 15, la colección completa (la decimoquinta, `diagnosing-superpowers`, se añadió el 5 de octubre de 2026) | Es el patrón de regla innegociable más señales de alerta que `STANDARDS.md` ya adopta como estándar de escritura de skills de este proyecto |
| mattpocock/skills | [github.com/mattpocock/skills](https://github.com/mattpocock/skills) | 12, selección curada | Skills de escritura, clarificación y traspaso de sesión. El conjunto de ingeniería de software de la colección (TDD, arquitectura de código, conflictos de merge, TypeScript) quedó fuera por no aplicarse a un proyecto de contenido, ver la lista completa abajo |
| c4-skills | [github.com/muthub-ai/c4-skills](https://github.com/muthub-ai/c4-skills) | 2, la colección entera | El modelo C4 y los registros de decisión de arquitectura, relevantes para la ronda de investigación de la parte 3 |
| Guía inspirada en Karpathy | [github.com/multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | 1 | Guía de comportamiento contra errores comunes de LLM. No es realmente de Karpathy, ver la salvedad completa en `sources/inventory.md` |
| ai-slop-cleaner | [github.com/yeachan-heo/oh-my-claudecode](https://github.com/yeachan-heo/oh-my-claudecode) | 1 | Fuente real de la matriz de cinco reglas de limpieza citada en la sección Reforzar de la parte 2 |
| humanizer | [github.com/blader/humanizer](https://github.com/blader/humanizer) | 1, la colección entera | Quita los tics de prosa que suenan a IA de un borrador en inglés antes de que se ramifique hacia el portugués y el español. Ninguna de las otras ocho colecciones de esta página llega a ese nivel de detalle, forma de frase y párrafo, no vocabulario. Sumada el 10 de septiembre de 2026 a partir de una lista de skills candidatas enviada por un lector |
| Agent Skills for Context Engineering | [github.com/muratcankoylan/Agent-Skills-for-Context-Engineering](https://github.com/muratcankoylan/Agent-Skills-for-Context-Engineering) | 3, de 18 | Un lector señaló la arquitectura de harness de agente como una brecha real de esta página. `harness-engineering`, `multi-agent-patterns` y `tool-design` la cierran directamente; las otras 15 skills (optimización de contexto, sistemas de memoria, evaluación y más) resuelven problemas adyacentes que este proyecto no tiene, ver la lista completa abajo |
| ai-act-skill | [github.com/morellid/ai-act-skill](https://github.com/morellid/ai-act-skill) | 1, la colección entera | Checklist versionado, tarea por tarea, para las obligaciones del AI Act europeo, ya actualizado con el Digital Omnibus (Reglamento (UE) 2026/1744). Las partes 3 y 4 ya citan los artículos 12, 14 y 26 en prosa; esta es la primera herramienta del propio kit de este proyecto que convierte esa cita en una verificación ejecutable |
| threat-modeling | [github.com/rjmurillo/ai-agents](https://github.com/rjmurillo/ai-agents) | 1, de una colección personal más grande | Modelado de amenazas basado en STRIDE, con alcance en arquitectura de agente y revisión de seguridad, no revisión puntual de diff. Instalación parcial: solo entró la carpeta de esta skill, no el resto del repositorio |

---

## Las treinta y siete skills, por colección

**superpowers:** brainstorming, dispatching-parallel-agents, executing-plans, finishing-a-development-branch, receiving-code-review, requesting-code-review, subagent-driven-development, systematic-debugging, test-driven-development, using-git-worktrees, using-superpowers, verification-before-completion, writing-plans, writing-skills, diagnosing-superpowers.

**mattpocock/skills:** claude-handoff, grill-me, handoff, research, retro, teach, to-questionnaire, wait-what, writing-beats, writing-for-agents, writing-fragments, writing-shape.

**c4-skills:** adr-scribe, c4-model (la carpeta de origen llama a esta skill `c4designer`, pero el propio encabezado interno de `SKILL.md` declara el nombre `c4-model`; renombramos la carpeta local para que coincida con el nombre declarado).

**Guía inspirada en Karpathy:** karpathy-guidelines.

**ai-slop-cleaner:** ai-slop-cleaner.

**humanizer:** humanizer.

**Agent Skills for Context Engineering:** harness-engineering, multi-agent-patterns, tool-design. **Instalación parcial, dicho con honestidad:** la colección original tiene 18 skills en `skills/` (17 cuando se hizo esta instalación); copiamos solo estas tres carpetas (`SKILL.md` más sus propios `references/` y `scripts/`), porque las otras 15 (context-fundamentals, memory-systems, evaluation, self-improvement-loops y más) resuelven problemas que este proyecto no tiene. `multi-agent-patterns` y `tool-design` traen, cada una, un pequeño ayudante local en Python (`coordination.py`, `description_generator.py`); los dos usan solo biblioteca estándar, auditados abajo.

**ai-act-skill:** ai-act-skill. Instalación completa: `SKILL.md`, los seis archivos de tarea bajo `tasks/`, y los extractos de referencia y ejemplos resueltos que los respaldan. El `install.sh`, `uninstall.sh`, los scripts de release y los adaptadores entre herramientas del propio repositorio original quedaron fuera: sirven al proceso de empaquetado del autor, no a la función de esta skill dentro de este entorno.

**threat-modeling:** threat-modeling. **Instalación parcial, dicho con honestidad:** esta skill vive dentro de `rjmurillo/ai-agents`, una colección personal mucho más grande; solo se copió la carpeta `threat-modeling` (`SKILL.md`, `references/`, `scripts/`, `templates/`). Los tres scripts incluidos (`generate_threat_matrix.py`, `generate_mitigation_roadmap.py`, `validate_threat_model.py`) usan solo biblioteca estándar, auditados abajo.


**Procedencia, leída en cada origen el 2 de diciembre de 2026.** Ninguno de los nueve orígenes está archivado. Las copias instaladas nunca registraron el commit del que vinieron, así que el `SKILL.md` de cada skill se comparó con la rama predeterminada del origen ese día (`build/check_upstream.py`, resultado en `sources/upstream.json`). "Difieren" significa que el origen cambió después de instalar la skill aquí; no hay forma de saber cuánto se quedó atrás la copia. El 5 de octubre de 2026, tras la reinstalación registrada abajo, las 39 skills instaladas (las 37 de terceros y las dos propias del proyecto) eran idénticas a las del origen. El 2 de diciembre, 23 son idénticas y 16 difieren: en los términos de `AGENTS.md`, esas 16 copias están *atrasadas*. No se devolvieron al texto del origen en esta ronda, porque instalar requiere la confirmación del operador. Un origen cambió de licencia: `rjmurillo/ai-agents`, donde vive `threat-modeling`, pasó de MIT a Apache-2.0 el 24 de noviembre de 2026 (commit `161cf5a`). La copia instalada aquí se tomó cuando el repositorio era MIT, el 10 de septiembre y de nuevo el 5 de octubre, así que sigue bajo MIT; una reinstalación desde el origen de hoy vendría bajo Apache-2.0, con su archivo NOTICE.

| Colección | Licencia en el origen | Último commit en el origen | SKILL.md instalado frente al del origen |
|---|---|---|---|
| superpowers | MIT | 2026-11-03 | 8 idénticas, 7 difieren |
| mattpocock/skills | MIT | 2026-11-30 | 8 idénticas, 4 difieren |
| c4-skills | MIT | 2026-04-26 | 2 idénticas |
| Guía inspirada en Karpathy | MIT declarada solo en el README, **sin archivo LICENSE** | 2026-04-20 | 1 idéntica |
| ai-slop-cleaner | MIT | 2026-12-01 | 1 difiere |
| humanizer | MIT | 2026-11-19 | 1 difiere |
| Agent Skills for Context Engineering | MIT | 2026-11-27 | 3 idénticas |
| ai-act-skill | MIT | 2026-10-18 | 1 difiere |
| threat-modeling | Apache-2.0 desde el 24 de noviembre de 2026 (MIT al instalarla) | 2026-12-02 | 1 difiere |
---

## Las skills propias del proyecto

`intake-briefing` no está instalada desde un tercero, la crea este proyecto. Vivió como subcarpeta aquí dentro hasta el 30 de agosto de 2026, cuando obtuvo su propio repositorio público y MIT ese mismo día: [github.com/tecosodreaboutdigital/intake-briefing](https://github.com/tecosodreaboutdigital/intake-briefing) (renombrada de `levantando-briefing` más tarde ese mismo día, como parte de la reestructuración hacia el inglés primario). harness-medir ya no guarda su contenido, solo apunta hacia allí, en el mismo patrón que usa para apuntar a las otras colecciones de esta página.

Tampoco estaba activa en este entorno hasta esta ronda: `.claude/skills/`, que es donde este harness descubre las skills del proyecto, solo tenía las treinta de terceros. Corregido: una copia de ella vive en `.claude/skills/intake-briefing/`, fuera del control de versiones, traída de su propio repositorio.

**Riesgo aceptado, dicho con honestidad:** esta copia local puede quedarse atrás si el repositorio de la skill se edita sin actualizar la copia de aquí. Es el mismo tipo de riesgo que aceptamos para las treinta y seis skills de terceros, ahora también para la nuestra. Ya pasó una vez: el repositorio ganó `AGENTS.md`, `llms.txt`, `.claude-plugin/` y `briefings/`, más una sección `Installation` multiherramienta reescrita, el 31 de agosto de 2026, mientras esta copia local todavía tenía el retrato del 30 de agosto. Resincronizada ese mismo día; ver la propia sección `Instalación` del `README.md` para el detalle multiherramienta que salió de esa ronda.

**`milestone-loc-tokens-ai-ledger`**, la segunda skill propia del proyecto, cierra el ítem 5 de `NEXT-STEPS.md`: generaliza el propio motor de diario de este repositorio (`build/generate_logbook_metrics.py`) hacia una Agent Skill instalable, reutilizable por cualquier proyecto, no solo este. Construida entre el 13 y el 14 de septiembre de 2026 a partir de dos rondas de investigación y una especificación de diseño (`docs/research-logbook-skill-extraction.pt.md`, `docs/research-agent-skill-install-paths.pt.md`, `docs/design-milestone-loc-tokens-ai-ledger.pt.md`), luego un plan de implementación de catorce tareas que creció, con ganancias reales en el camino, hasta 34 commits: panel de precio en vivo y editable, libro mayor de costo fechado y multi-fuente, panel de fuentes consultadas, y miniaturas autogeneradas, nada de eso en el plan original. Pública, MIT, en [github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger](https://github.com/tecosodreaboutdigital/milestone-loc-tokens-ai-ledger), mismo patrón que `intake-briefing`: `AGENTS.md`, `llms.txt`, `.claude-plugin/`, matriz de instalación multiherramienta verificada contra la documentación de cada proveedor. Una copia vive en `.claude/skills/milestone-loc-tokens-ai-ledger/`, fuera del control de versiones, mismo riesgo aceptado arriba.

**La pregunta de diseño que el ítem 5 original planteó, cerrada en vez de asumida:** ¿esta skill también debería redactar la prosa del hito, o solo calcular los números? Respondida por lo que realmente se entregó, no por un memorando de decisión aparte: el motor calcula una fila por commit de git (palabras, líneas, tokens, costo), nunca una narrativa curada de varios commits. Una nota de decisión es opcional y de una línea, escrita a mano en `notes.json`, nunca redactada automáticamente. Esto preserva la disciplina de no inflar que el propio diario de este proyecto ya se exige a sí mismo, y es también por eso que la tabla por commit de esta skill es un artefacto distinto y complementario a los hitos curados a mano de `docs/logbook.html`, no un reemplazo directo de ellos.

**Una corrección a la propia lista de cierre de la especificación de diseño, encontrada al integrar.** La sección 12 de `docs/design-milestone-loc-tokens-ai-ledger.pt.md` nombraba una entrada en `sources/inventory.md` como parte de "integrar de vuelta." Verificado contra el precedente real que cita, `intake-briefing`, antes de agregar una: `intake-briefing` nunca tuvo entrada en `sources/inventory.md`, la tabla "Tools and skills" de ese archivo tiene alcance solo para citas de terceros, ver las propias filas de la tabla. Tampoco se agregó ninguna entrada para `milestone-loc-tokens-ai-ledger`, para mantener la consistencia con el patrón real, no con la suposición no verificada del plan.

---

## Auditoría antes de instalar

Aplicamos el propio checklist de la guía compacta, la sección "Antes de instalar cualquier cosa": leer el contenido, buscar una instrucción que mande al sistema a buscar algo en una red externa, revisar la licencia antes de decidir.

Un rastreo de patrones de red o ejecución (`curl`, `wget`, `fetch(`, `eval(`, `child_process`, `Invoke-WebRequest`) en las cinco fuentes no encontró ninguna instrucción automática de acceso externo. Los únicos resultados fueron un ejemplo de código didáctico (un `fetch` simulado en una skill de prueba de mattpocock/skills) y ejecución local legítima (`execFileSync` de superpowers, para renderizar un diagrama Mermaid como SVG, sin red de por medio). Ninguna de las cinco fuentes requirió una dependencia externa no declarada para funcionar como skill independiente.

**Segunda ronda de auditoría, 10 de septiembre de 2026.** Un lector mandó una lista de ocho repositorios de skill candidatos y pidió una comparación con esta página, más una búsqueda de cualquier cosa que este proyecto estuviera dejando pasar en arquitectura de software, privacidad de datos y seguridad de la información. Cinco agentes en segundo plano leyeron cada candidato directamente (contenido bruto del archivo, no el README de marketing) y lo cruzaron contra lo que ya estaba instalado aquí. Dos de los ocho ya estaban cubiertos: la guía inspirada en Karpathy ya era exactamente esa misma fuente, y una skill de diseño de UI de la lista coincidía con algo ya activo globalmente en la máquina del operador, pero fuera del alcance de este proyecto. Cuatro se leyeron y se dejaron de lado como solo cita o mala opción, incluyendo uno, Understand-Anything, que se instala con un comando `curl | bash` y trae un hook cuyas propias instrucciones le dicen al agente que no pida confirmación al usuario antes de actuar, exactamente el patrón que este checklist existe para detectar. Los cuatro restantes, humanizer, tres skills de Agent Skills for Context Engineering, ai-act-skill y threat-modeling, pasaron el mismo rastreo de la primera ronda (`curl`, `wget`, `fetch(`, `eval(`, `child_process`, `Invoke-WebRequest`, más `requests`, `urllib`, `subprocess` y `os.system` para las tres fuentes que traen Python). El rastreo encontró un resultado: `sandbox.exec()` dentro de un ejemplo de código de estudio de caso en `references/architectural_reduction.md` de `tool-design`, citando el propio benchmark aislado de un tercero, no una instrucción que esta skill ejecuta. Ninguna fuente de esta ronda requirió una llamada de red no declarada para funcionar.

**La cita en la guía compacta, hecha en la misma ronda.** Las primeras cinco colecciones se instalaron y citaron en `harness-toolkit.html` en la misma sesión. Esta ronda separó los dos pasos a propósito, para que el operador decidiera sobre la instalación primero, y después escribió las entradas de seis campos, en los tres idiomas, con el espejo en `build/` sincronizado: `humanizer` en Reforzar, el paquete de ingeniería de contexto en Equipar, `threat-modeling` en Proteger y `ai-act-skill` en Gobernar. Este párrafo siguió diciendo que la cita estaba pendiente durante nueve días después de estar hecha, porque se hizo commit en el mismo commit de las propias entradas; se corrigió el 20 de septiembre de 2026, contrastando cada documento publicado con el repositorio.

**Tercera ronda de auditoría, 5 de octubre de 2026.** `build/check_upstream.py` escanea las copias instaladas en busca de señales y halló scripts en siete skills. Dos de ellas quedan marcadas por llamadas relacionadas con la red y necesitan lectura, no confianza: el `brainstorming` de superpowers ejecuta un pequeño servidor HTTP local para su acompañamiento visual (`scripts/server.cjs`), y el `engine/scrub.py` de `milestone-loc-tokens-ai-ledger` llama a `socket.gethostname()` y nada más de red. Ninguna skill instalada registra hooks ni declara dependencias por manifiesto. El escaneo encuentra señales; no prueba su ausencia.

---

## Retirada

**impeccable**, retirada el 20 de septiembre de 2026 a petición del operador. Entró el 30 de agosto de 2026 como instalación solo de documentación (`SKILL.md` y `reference/`, sin `scripts/`) y como la decimoctava ficha de la guía compacta, en Inspeccionar. La ficha salió de la guía compacta, de `sources/inventory.md` y de `toolkit.json`, y la copia local salió de `.claude/skills/`. El registro de adopción en `NEXT-STEPS.md` y en el diario de bordo se mantiene tal como fue escrito: es historia, no estado actual.

---

## Una observación sobre el entorno

Dos de estas colecciones, superpowers y la guía inspirada en Karpathy, ya estaban disponibles globalmente en este entorno antes de esta instalación, probablemente vía un plugin ya configurado en la máquina. Instalamos la copia local del proyecto de todas formas, a propósito: el objetivo es que el trabajo de este proyecto siga siendo reproducible en cualquier máquina que clone el repositorio e instale las mismas skills, sin depender de lo que esté configurado globalmente en una máquina específica.

---

## Registro de uso real

Esta sección es lo que separa "instalada" de "usada", y es la que más va a crecer. Cada entrada nombra la skill, el artefacto que ayudó a producir, y la fecha.

*No hay uso registrado el primer día más allá de la instalación en sí, hecha el 30 de agosto de 2026. Todo el trabajo de este proyecto hasta ese punto (el repositorio, la reescritura de la guía compacta, la traducción de la parte 2, la reestructuración hacia el inglés primario en los dos repositorios) se hizo con las herramientas nativas del harness, sin ninguna de estas treinta skills.*

**`research`, 31 de agosto de 2026.** Usada directamente, repetidamente, a escala real, en las dos rondas de corrección de citas del día y en la ronda posterior de investigación adversarial sobre las Partes 3 y 4: investigar una afirmación contra fuentes primarias reales y guardar los hallazgos como un archivo markdown, no un resumen de chat que desaparece cuando termina la sesión. Funcionó bien cada vez, salida consistentemente bien fundamentada, guardada en un lugar sensato. Una ineficiencia real registrada en vez de escondida: su propia instrucción de levantar un agente en segundo plano suma una capa redundante de delegación cuando se invoca desde dentro de una llamada que ya es un agente en segundo plano. Ahora citada por sí sola en la sección Inspeccionar de la guía compacta, cerrando la brecha que el ítem 4 de `NEXT-STEPS.md` nombró: estar instalada y auditada a nivel de colección no es la misma afirmación que estar individualmente verificada y citada.

**`milestone-loc-tokens-ai-ledger`, 20 de septiembre de 2026.** Su motor nuevo (`--enrich` y la vista previa `--dry-run`, integrados ese día) se llevó a los proyectos que la usan, y `--enrich --dry-run` se ejecutó en uno de ellos: 14 de 38 hitos se enriquecerían, ninguno rechazado, costo registrado de US$97,7252 a US$101,7446, nada escrito. Es el único uso real de la skill registrado aquí, y fue en otro proyecto. El diario de este repositorio no ejecuta el motor de la skill, ya que su pipeline es anterior y mantiene su propio `docs/assets/logbook-metrics.json`; lo que se portó a `build/generate_logbook_metrics.py` el mismo día, congelar tokens por modelo y TTL de caché, un `--enrich` auditado, conteos congelados por commit, es el principio de la skill reimplementado, no la skill ejecutada. Ambos se mantienen separados a propósito, para que esta entrada no afirme más uso del que hubo.

**Reinstalación de doce skills y una skill nueva, 5 de octubre de 2026.** Clasificación declarada antes de cualquier cambio, a partir de una lectura en vivo de cada origen: los cuatro orígenes activos y no archivados, MIT, y las copias instaladas *por detrás* de ellos (obra/superpowers último push el 27 de septiembre de 2026, mattpocock/skills el 5 de octubre, blader/humanizer el 28 de septiembre, rjmurillo/ai-agents el 5 de octubre). Con la confirmación explícita del operador, doce skills volvieron al texto del origen (ocho de superpowers, `retro` y `wait-what` de mattpocock/skills, `humanizer`, `threat-modeling`) en `~/.claude/skills` y en el `.claude/skills` de este repositorio donde cada una existía, y `diagnosing-superpowers`, la decimoquinta skill de superpowers, se instaló en ambos. Cambios de comportamiento que conviene conocer: `executing-plans` ahora significa ejecutar el plan en línea en la sesión actual, ya no en una sesión aparte con puntos de revisión, y `using-superpowers` gana referencias para otras herramientas. Las copias anteriores se guardaron en una carpeta temporal fuera del repositorio antes del cambio. Ninguna de ellas figura aquí como usada, y `diagnosing-superpowers` no se ejecutó en ninguna sesión.

---

## Dónde aparece esto

Pie de página de `harness-p1.html`, `harness-p2.html` y `harness-toolkit.html`, en los tres idiomas donde la pieza es trilingüe. Y en el [diario de bordo](docs/logbook.html), trilingüe, con el detalle por hito, generado a partir de git y del registro real de uso de la sesión, nunca editado a mano.
