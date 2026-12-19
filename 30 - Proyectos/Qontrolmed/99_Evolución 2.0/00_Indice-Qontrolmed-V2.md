---
title: Qontrolmed · Evolución 2.0
type: project
status: active
created: 2026-12-19
updated: 2026-12-19
sources: []
tags:
  - qontrolmed
  - desarrollo
  - produccion
  - documentacion
review_after:
---

# Qontrolmed · Evolución 2.0

**19 de diciembre de 2026 · VF01 cerrada con resultado favorable en laboratorio.** El recorrido entre PC y tablet quedó verificado para Quirófanos. El ensayo aislado en Ubuntu y MySQL está pendiente. Preventivos sigue fuera del alcance de esta versión.

## Historia del proyecto

| Fecha | Hito | Documento |
|---|---|---|
| 01/12/2026 | Evaluación del paso de escritorio a web | [Alternativas y propuesta inicial](EVALUACION-EVOLUCION-QONTROLMED-HACIA-WEB-2026-12-01.md) |
| 18/12/2026 | Laboratorio de Gestión y Quirófanos, base Git `4fcfce3` | [Referencia técnica al cierre](2026-12-19_VF01/Qontrolmed-V2-referencia.md) |
| 19/12/2026 | Cierre funcional de VF01, etiqueta `vf01` | [Balance y decisiones](2026-12-19_VF01/docs/VF01-balance-2026-12-19.md) |
| 19/12/2026 | Preparación del paquete de ensayo | [Plan y condiciones para avanzar](2026-12-19_VF01/docs/Plan-produccion-V2.md) |

## Consulta rápida

- **Qué se probó.** El [seguimiento de VF01](2026-12-19_VF01/VF01-seguimiento.md) recoge el trabajo en varias jornadas, conflictos, cierres, auditoría y casos negativos. Se trabajó con cuatro salas. El guion inicial de 45 pasos se conserva como referencia.
- **Cómo repetir las comprobaciones.** [Guion en PDF](2026-12-19_VF01/docs/Guion-verificacion-quirofanos.pdf) y [versión interactiva](2026-12-19_VF01/docs/Guion-verificacion-quirofanos.html). Abrir el HTML en el navegador y mantener la carpeta de recursos junto a la de documentos.
- **Cómo preparar el ensayo.** [Instrucciones incluidas en el ZIP](2026-12-19_VF01/docs/Ensayo-a365d5d2.md) y [dependencias del laboratorio](2026-12-19_VF01/requirements.txt). El plan de producción recoge responsables, condiciones de parada y recuperación. El servidor no se modificó durante VF01.

## Pendientes al cierre

- Comprobar visualmente el aviso al guardar desde una pestaña abierta antes del cierre. La protección se verificó.
- Revisar la entrada directa al editor, la vuelta al menú en Android, el CECO preferente, la validación de mediciones y la resolución de incidencias en el libro.
- Estudiar más adelante la reserva de informes por sesión y el seguimiento de salas lanzadas cuando cambien los puntos durante el trabajo de campo.
- Antes de ensayar en el servidor, revalidar el entorno y comparar los esquemas en condiciones aisladas. Conservar V1 intacta.

## Procedencia y alcance del archivo

| Referencia | Valor |
|---|---|
| Proyecto | `D:\trabajo\Proyectos\qontrolmed_V2` |
| Versión funcional | `a365d5d2fbff505576a37ed36885b8327de0e219` |
| Revisión documental | `41c13160052e794a351c1daff5d1b9d0cfa406d8` |
| Paquete en la carpeta docs del proyecto | `Qontrolmed-V2-ensayo-a365d5d2.zip` |
| SHA-256 del paquete | `a09b748ea0c6670e2ea1f7e4e3f08fc56e052be2d80f46de8e8b54abf93c323d` |

Las notas son copias de consulta fechadas, con enlaces adaptados y menciones personales sustituidas por el rol. El repositorio conserva los originales. Los enlaces a localhost solo funcionan con el laboratorio en ejecución. Las capturas, salidas de campo, credenciales, bases y paquetes ejecutables quedan fuera de esta carpeta. No hay sincronización automática con Git.
