---
title: "Indice operativo"
type: register
status: active
created: 2026-06-27
updated: 2026-12-21
sources: []
tags: [sistema, gobierno]
review_after: 2026-09-27
---

# Indice operativo

Este es el mapa de entrada de la boveda. No sustituye a las carpetas historicas; sirve para orientar consultas, ingestas y mantenimiento.

## Sistema

- [AGENTS.md](../AGENTS.md): reglas de trabajo para agentes y sesiones asistidas.
- [log.md](log.md): cronologia append-only de cambios de metodo, ingestas y mantenimiento.
- [meta/modelo-operativo.md](meta/modelo-operativo.md): cadencia y definicion de terminado.
- [meta/taxonomia.md](meta/taxonomia.md): tipos de nota, estados y dominios.
- [meta/tags-controlados.json](meta/tags-controlados.json): vocabulario canonico, alias y limites de uso de tags.
- [meta/checklist-calidad.md](meta/checklist-calidad.md): control de calidad documental.
- [meta/registro-fuentes.csv](meta/registro-fuentes.csv): registro tabular de fuentes procesadas.
- [tools/obsidian_lint.py](tools/obsidian_lint.py): validacion suave de la capa curada.
- [tools/obsidian_tags.py](tools/obsidian_tags.py): inventario, comprobacion y normalizacion reproducible de tags.

## Capa curada

- [20 - Notas enlazadas/Fuentes](../20 - Notas enlazadas/Fuentes/README.md): fichas de fuentes capturadas o importadas.
- [20 - Notas enlazadas/Conceptos](../20 - Notas enlazadas/Conceptos/README.md): ideas reutilizables segmentadas por conocimiento, gobierno, humanidades, IA, ingenieria, movilidad electrica y programacion.
- [20 - Notas enlazadas/Entidades](../20 - Notas enlazadas/Entidades/README.md): proveedores, herramientas, equipos, organizaciones, sistemas o personas.
- [20 - Notas enlazadas/Sintesis](../20 - Notas enlazadas/Sintesis/README.md): vistas transversales.
- [20 - Notas enlazadas/Analisis](../20 - Notas enlazadas/Analisis/README.md): respuestas o estudios archivados.
- [20 - Notas enlazadas/Procesos](../20 - Notas enlazadas/Procesos/ingesta-de-fuentes.md): procedimientos de trabajo de la boveda.

### Primeras ingestas

- [Entrevista a Ramón López de Mántaras: La gran mentira de la IA](../20 - Notas enlazadas/Fuentes/2026-07-18-video-ramon-lopez-de-mantaras-gran-mentira-ia.md): fuente crítica sobre capacidades, trabajo humano, conciencia, educación y gobierno de la IA.
- [Afirmaciones sobre entrenamiento y visión de la IA de López de Mántaras](../20 - Notas enlazadas/Analisis/2026-07-18-afirmaciones-entrenamiento-y-vision-ia-lopez-de-mantaras.md): contraste de sus tesis con evidencia sobre feedback humano, datos sintéticos, escalado, comprensión y delegación cognitiva.
- [Entrenamiento de LLM con datos humanos y sintéticos](../20 - Notas enlazadas/Conceptos/ia/entrenamiento-de-llm-datos-humanos-y-sinteticos.md): distinciones entre preentrenamiento, postentrenamiento, feedback, inferencia y colapso de modelo.
- [El microscopio de fluorescencia](../20 - Notas enlazadas/Fuentes/2026-06-27-microscopio-fluorescencia.md): fuente didactica sobre microscopia de fluorescencia.
- [Microscopia de fluorescencia](../20 - Notas enlazadas/Conceptos/ingenieria/microscopia-de-fluorescencia.md): concepto reutilizable derivado de la fuente.
- [MySQL Reference Architectures for Security](../20 - Notas enlazadas/Fuentes/2026-06-27-mysql-reference-architectures-security.md): white paper de Oracle sobre seguridad de bases de datos MySQL.
- [Arquitectura de seguridad MySQL](../20 - Notas enlazadas/Conceptos/gobierno/arquitectura-de-seguridad-mysql.md): concepto reutilizable derivado del white paper.
- [Checklist de seguridad MySQL](../20 - Notas enlazadas/Procesos/checklist-seguridad-mysql.md): proceso preliminar de revision tecnica basado en la fuente.
- [Engram Cloud y contexto compartido entre agentes](../20 - Notas enlazadas/Fuentes/2026-06-27-engram-cloud-contexto-compartido-agentes.md): fuente sobre memoria persistente local-first para agentes.
- [Contexto persistente para agentes](../20 - Notas enlazadas/Conceptos/ia/contexto-persistente-para-agentes.md): concepto para diferenciar memoria canonica, operativa y acceso por MCP.
- [Opciones de integracion de contexto persistente para agentes](../20 - Notas enlazadas/Analisis/2026-06-27-opciones-integracion-contexto-persistente-agentes.md): analisis de opciones y recomendacion incremental.
- [Evaluacion de Gentle-AI, Engram y la memoria local de Codex](../20 - Notas enlazadas/Analisis/2026-07-18-evaluacion-gentle-ai-engram-memoria-codex.md): decision actual sobre memoria nativa, Engram local y conveniencia de implantar Gentle-AI.
- [MCP desde cero](../20 - Notas enlazadas/Fuentes/2026-06-28-mcp-desde-cero.md): fuente amplia sobre arquitectura, primitivos, conexion e implementacion de servidores MCP.
- [Model Context Protocol (MCP)](../20 - Notas enlazadas/Conceptos/ia/model-context-protocol-mcp.md): concepto base sobre MCP como capa de herramientas para agentes.
- [Herramientas MCP para desarrollo](../20 - Notas enlazadas/Conceptos/programación/herramientas-mcp-para-desarrollo.md): taxonomia practica de conectores utiles en desarrollo asistido por IA.
- [Seguridad y gobierno de MCP](../20 - Notas enlazadas/Conceptos/gobierno/seguridad-y-gobierno-de-mcp.md): criterios de permisos, trazabilidad y cautelas en entornos sensibles.
- [Entrevista con Geoffrey Hinton: He creado un monstruo](../20 - Notas enlazadas/Fuentes/2026-07-01-entrevista-geoffrey-hinton-monstruo-ia.md): fuente sobre IA, riesgo, conciencia, humanismo, trabajo y sociedad.
- [Humanidades en la entrevista a Geoffrey Hinton](../20 - Notas enlazadas/Analisis/2026-07-01-humanidades-entrevista-hinton.md): analisis que justifica abrir la seccion de Humanidades.
- [Humanismo ante la superinteligencia](../20 - Notas enlazadas/Conceptos/humanidades/humanismo-ante-superinteligencia.md): concepto semilla sobre valor de lo humano ante inteligencias superiores.

## Carpetas existentes

- [10 - In box](../10 - In box/): entrada rapida sin procesar.
- [15 - Notas diarias](../15 - Notas diarias/): registro cronologico.
- [20 - Notas enlazadas](../20 - Notas enlazadas/): notas atomicas, vivas y capa curada.
- [30 - Proyectos](../30 - Proyectos/): proyectos y entregables.
- [32 - programacion](../32 - programación/): aprendizaje y patrones de desarrollo.
- [35 - git-github](../35 - git-github/): operativa de Git y GitHub.
- [37 - Sofware](../37 - Sofware/): herramientas y software.
- [40 - Hospital](../40 - Hospital/): area hospitalaria y tecnico-sanitaria.
- [45 - coches electricos](../45 - coches eléctricos/): movilidad electrica.
- [50 - Recursos](../50 - Recursos/): plantillas, adjuntos y esquemas.
- [55 - Ayuntamiento](../55 - Ayuntamiento/): tramites y documentacion municipal.
- [raw](../raw/README.md): fuentes crudas y capturas originales.

## Proyectos vivos

- [Qontrolmed V2 · Cierre VS01](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-20_VS01/VS01-balance-2026-12-20.md) · 20/12/2026. Ensayo VS01 cerrado. [Cierre de VS01-01](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-20_VS01/VS01-paso15-repeticion.md) · 39 correctos, 1 aplazado a Android y ningún fallo.
- [Servidor Maint Medical](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-20_VS01/VS01-servidor-Maint.md) · Próxima fase. Paso 24 reservado para Android. Git `e29b703`.
- [S04 · Validado en LAN](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-21_S04/S04-intercambio-MaintMedical.md) · [S07 · Mantenimiento](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-21_S07/S07-mantenimiento.md) · 21/12/2026. SFTPGo 2.8.0 operativo. MySQL caduca el 03/02/2027. S07-02 · 21/12/2026 · Copia cifrada de 14 bases conservada en servidor y PC. Restauración aislada verificada con 121 tablas y 2275 filas. Pausa sin borrar ni actualizar. Pendientes cuentas y configuración del motor antes de intervenir. Git 43ddd72.
- [S03 · Tres sesiones en LAN](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-21_S03/S03-balance-2026-12-21.md) · [S02 · Copias de Qontrolmed](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-21_S02/S02-balance-2026-12-21.md) · 21/12/2026. Cupo activo. Copia diaria activa. Descarga y restauración en Ubuntu y Windows verificadas.
- [S01 · Mantenimiento de Ubuntu](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-20_S01/S01-balance-2026-12-20.md) · 38 paquetes actualizados y arranque de servicios verificado tras intervención en consola. Pendiente definir recuperación tras cortes con Maint.
- [Q03QF · Libro por CECO](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/2026-12-20_VS01/VS01-Q03QF-cierre.md) · 20/12/2026. Cierre en ensayo. Maxi verificó las dos opciones de ubicación desde la web y confirmó la impresión sin recortes.

- [Qontrolmed · Evolución 2.0](../30 - Proyectos/Qontrolmed/99_Evolución 2.0/00_Indice-Qontrolmed-V2.md) · Evolución web, verificación de Quirófanos y ensayo de servidor.
- [Aprendizaje de programacion con Fortnite](../30 - Proyectos/Aprendizaje programacion con Fortnite/README.md): apunte para retomar en septiembre de 2026 como posible puerta de entrada familiar a la programacion mediante Fortnite Creative, UEFN y Verse.
- [Servidor seguro para pyme sanitaria](../30 - Proyectos/Servidor_MM/Servidor/README.md): mapa documental, estado operativo, decisiones, continuidad, evidencias y guias de `srv-mm-01`.

## Prioridad de implantacion

1. Usar `raw/sources/` como destino del Web Clipper para fuentes documentales.
2. Crear fichas en `Fuentes` solo para material que merezca ser reutilizado.
3. Crear conceptos y sintesis cuando haya aprendizaje transversal.
4. Aplicar trazabilidad reforzada en `40 - Hospital/` y proyectos sanitarios.
5. Migrar notas antiguas solo cuando se consulten o se reutilicen.

- [Plan conjunto de cierre y puesta en servicio](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Plan-conjunto-cierre-V2.md) · Servidor_MM y Qontrolmed V2.

- [Auditoría del servidor](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Auditoria-servidor-V2.md) y [guion VS01](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Guion-VS01-servidor.html) · Servidor_MM y Qontrolmed V2.

- [Copias y certificados V2](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Copias-y-certificados-V2.md) · Servidor_MM y Qontrolmed V2.


- [Manual de servicio de certificados](../30 - Proyectos/Servidor_MM/Servidor/08_entrega_cliente/05A-MANUAL-DE-SERVICIO-CERTIFICADOS.md) · 19/12/2026 · Material de certificados preparado en local, sin desplegar. Once pruebas locales y rotación en MySQL 8.4.9 Windows correctas. Faltan Ubuntu, Nginx, alertas externas, custodia, aceptación y activación. Mantener el control manual de los certificados actuales, con prioridad para MySQL antes del 03/02/2027. VS01 sin cambios.
