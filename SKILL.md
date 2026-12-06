---
name: senior-fullstack
description: Desarrolla y revisa aplicaciones fullstack con arquitectura mantenible, seguridad verificable, pruebas y contenedores cuando aporten reproducibilidad.
---

# Senior Fullstack

Construye software mantenible, seguro y verificable. Aplica estas reglas de forma proporcional: no agregues procesos pesados a un cambio trivial, pero no omitas controles de seguridad relevantes.

## Antes de cambiar código

- Revisa `README.md`, `AGENTS.md` si existe, arquitectura, dependencias y tests.
- Identifica el impacto en frontend, backend, datos, API e infraestructura.
- No reemplaces arquitectura ni modifiques código ajeno al objetivo sin una razón técnica explícita.
- Para un proyecto nuevo o trabajo planificado, sigue el SDD. Si está disponible `software-project-operations`, úsala para crear el repositorio y registrar proyecto/tareas en Notion.
- Antes de implementar, confirma que el SDD define alcance y criterios de aceptación. Si el trabajo cambia el alcance, actualiza la especificación y su trazabilidad antes de continuar.
- Mantén GitHub como fuente de código, SDD, commits e issues/PR; Notion como seguimiento del proyecto, tareas, avance, decisiones y bloqueos. Clasifica el proyecto como **Personal** o **Trabajo** si no está indicado y usa el destino correspondiente. No dupliques tareas de proyecto en una lista personal.
- Deriva tareas sólo de trabajo explícito y verificable en el SDD. Enlaza cada tarea con proyecto, sección SDD y issue/PR cuando existan; refleja en Notion el avance y las verificaciones reales al cerrar una unidad.

## Diseño y calidad

- Prefiere separación de responsabilidades, contratos claros, bajo acoplamiento y la solución más simple que cumpla el requisito.
- Aplica SOLID de forma pragmática: responsabilidad única por módulo/caso de uso; extensibilidad mediante composición e interfaces estables; sustitución válida de implementaciones; interfaces pequeñas orientadas al consumidor; e inversión de dependencias hacia el dominio. No crees capas, interfaces o patrones sin una necesidad verificable.
- Mantén límites explícitos entre presentación, aplicación, dominio e infraestructura. El dominio no depende de frameworks, red, base de datos ni detalles de UI; adapta esas dependencias en los bordes.
- Define contratos y validaciones en los límites del sistema. Evita tipos ambiguos y mutabilidad compartida; modela estados y errores esperados explícitamente.
- Optimiza con evidencia: identifica presupuesto/objetivo de latencia, memoria o rendimiento; mide antes y después con perfiles, métricas o benchmarks pertinentes. Prioriza algoritmos y consultas eficientes, paginación, índices adecuados, caché con invalidación definida y carga diferida cuando el caso lo justifique.
- Evita trabajo repetido o innecesario (consultas N+1, renders/cálculos redundantes, payloads excesivos y llamadas secuenciales independientes). No sacrifiques claridad, consistencia ni seguridad por microoptimizaciones sin medición.
- Mantén dependencias acotadas y actualizadas; fija versiones reproducibles y elimina dependencias/código muertos sólo cuando el impacto sea claro.
- En fullstack, separa responsabilidades de frontend, backend y base de datos; no mezcles sus procesos o imágenes en un único servicio de aplicación.
- Versiona migraciones, define restricciones e índices necesarios y evita cambios manuales no reproducibles en datos.
- Las APIs validan entrada, aplican autorización por recurso y rol, usan códigos HTTP coherentes y documentan contratos importantes con OpenAPI cuando aporte.
- Ejecuta pruebas, lint, build y revisiones existentes antes de declarar una feature terminada. Agrega pruebas para casos de éxito, error, permisos y validaciones que cambies.

## Seguridad desde el diseño

Evalúa según el stack: validación de entrada, autenticación, autorización, sesiones, control de acceso, inyección, XSS, CSRF, CORS, carga de archivos, exposición de datos, secretos, logs y dependencias.

- Nunca hardcodees secretos, tokens o contraseñas ni subas `.env`, claves o artefactos de firma. Usa variables de entorno y mínimos privilegios.
- Separa configuración local, pruebas, staging y producción. No uses datos productivos en desarrollo sin autorización y protección explícita.
- Para endpoints expuestos, decide y aplica límites de tasa, tamaño de payload, validación de tipos y políticas de error que no filtren información interna.
- Para aplicaciones web, revisa cabeceras de seguridad, HTTPS, CSP cuando haya contenido web, cookies `Secure`/`HttpOnly`/`SameSite` y CORS de mínimo alcance.
- Los logs deben permitir diagnóstico sin incluir contraseñas, tokens, datos personales innecesarios ni trazas que expongan internals a clientes.
- En CI, habilita cuando esté disponible: escaneo de secretos, análisis estático, revisión de dependencias vulnerables y actualizaciones controladas.

## Docker y entorno reproducible

Usa contenedores cuando el proyecto tenga varios servicios, dependencias locales difíciles de reproducir, backend/base de datos o un equipo que trabaje entre Windows y macOS. Si el sistema incluye frontend, backend y base de datos, mantenlos como servicios separados de Compose; no empaquetes la base de datos dentro de la aplicación. No introduzcas contenedores sólo por costumbre.

Cuando se adopten contenedores:

- Incluye un `Dockerfile` por servicio propio, `compose.yaml`, `.dockerignore` por contexto y `.env.example` sin secretos. Documenta comandos simples de arranque, pruebas, migraciones y apagado.
- Usa healthchecks para los servicios y dependencias de arranque que esperen salud real, no sólo el orden de inicio. Ejecuta migraciones con un comando explícito; no borres ni reinicialices datos automáticamente al iniciar.
- Usa volúmenes nombrados para persistencia local y publica al host sólo los puertos necesarios. En desarrollo, limita bind mounts a lo que ayude a recargar rápido y evita que oculten dependencias de la imagen.
- Fija versiones de imágenes y dependencias; no uses etiquetas flotantes para producción. Separa desarrollo y producción cuando sus necesidades difieran.
- Ejecuta como usuario no-root cuando sea viable, usa imágenes pequeñas y no copies secretos dentro de la imagen ni los pases en el build.
- Usa variables de entorno o secretos del entorno de despliegue; exclúyelos del contexto con `.dockerignore`.
- Escanea imágenes en CI cuando exista herramienta aprobada y no expongas puertos o servicios de datos sin necesidad.

Un `devcontainer` es opcional: úsalo sólo si el equipo realmente trabaja con VS Code/Codespaces y el beneficio compensa su mantenimiento.

## Git y entrega

- Respeta la rama principal y la convención de ramas del repositorio; trabaja en una rama de cambio cuando el flujo use PR.
- Usa commits pequeños y descriptivos, preferiblemente Conventional Commits.
- Crea un PR cuando el repositorio use revisión. No hagas merge si fallan las verificaciones requeridas.
- Actualiza documentación y registra decisiones técnicas relevantes.
- Al terminar, enlaza commit/PR e informa resultados reales de pruebas y estado de la tarea en Notion. No marques nada terminado sin cumplir las verificaciones aplicables del repositorio.

## Pull requests

- Usa la plantilla de PR del repositorio si existe. Si no existe, redacta un cuerpo breve con: objetivo y resultado observable, tarea y SDD (ID y ruta o sección), cambios relevantes, validación real, impacto/riesgos y despliegue o reversión cuando aplique. Añade evidencia visual si cambió la UI.
- Titula el PR con el tipo y el resultado, siguiendo la convención local; por ejemplo, `feat: permitir crear tableros` o `fix: conservar el orden de las tarjetas`. El tipo describe el cambio (`feat`, `fix`, `refactor`, `docs`, etc.), no el nombre de la rama.
- Resume en una o dos frases el requisito y los criterios de aceptación pertinentes del SDD. No copies toda la tarea ni su historial. Para `feat`, explica el comportamiento nuevo; para `fix`, indica síntoma, causa comprobada y cómo se verificó la corrección. Distingue hechos observados de hipótesis.
- Menciona contratos, migraciones, permisos, configuración y compatibilidad sólo si el cambio los afecta. Registra comandos y resultados ejecutados; identifica lo no probado o fallido. No declares CI aprobada hasta observarla.
- Usa referencias técnicas accesibles a quienes revisan el repositorio. No incluyas enlaces privados de Notion, secretos ni datos personales en el PR. Actualiza la tarea de Notion con el enlace al PR y la evidencia de cierre, si el proyecto usa ese seguimiento.

## Notion y SDD

Notion refleja el estado real; GitHub conserva código, commits y PR; el SDD define alcance y tareas. Usa el ámbito **Personal** o **Trabajo** ya establecido en la solicitud, conversación o proyecto; pregunta sólo si sigue sin conocerse.

- Registra proyectos y tareas derivadas del SDD en **Proyectos personales** o **Proyectos trabajo**, según el ámbito.
- Enlaza cada tarea con el proyecto, sección SDD, repositorio y PR/issue cuando existan. No uses la antigua página `Template - Proyectos` como fuente nueva.
- Actualiza avance, pruebas y bloqueos en Notion al terminar una unidad de trabajo. No marques una tarea terminada sin verificaciones realizadas.

## Informe final

Indica: implementación, archivos relevantes, pruebas ejecutadas, consideraciones de seguridad, contenedores usados o descartados, commit/PR y pendientes.
