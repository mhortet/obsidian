---
title: "VS01 · Criterios para las próximas comprobaciones"
type: project
status: active
created: 2026-12-20
updated: 2026-12-20
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# VS01 · Criterios para las próximas comprobaciones

20/12/2026 · Prioridad propuesta para la siguiente ventana. Conservar la muestra y realizar las nuevas pruebas sobre datos separados.

## Completar el recorrido

| Paso | Qué falta | Evidencia para resolverlo |
|---|---|---|
| 01 | Versión de Android | Registrar versión del sistema y, si está disponible, de la aplicación empleada. |
| 06 | Segunda alta del mismo CECO | En un conjunto desechable, comprobar rechazo explícito y un solo registro sin alteración. El guion automatizado evitó enviar el duplicado. |
| 15 | Centro y CECO en Q02QF | Resolver VS01-01 y revisar los tres formatos. |
| 16 | Tres perfiles visibles simultáneamente | Contrastar en tres ventanas aisladas identidad, menús y permisos. Las tres sesiones HTTPS se comprobaron por programa. |
| 18 | Lectura de la primera referencia desde consulta | En otro borrador, guardar valores y nota, reabrir como consulta antes de modificarlo y contrastar unidades y ausencia de edición. |
| 24 | Reapertura en tablet | Cerrar y abrir de nuevo la aplicación, verificar ambas revisiones y comparar el retorno guardado. |

## Documentos y Android

- **Q01QF.** Separar la barra de la primera letra del código. Decidir si se muestran por separado técnico asignado y responsable del cierre. Conservar los PDF ya archivados.
- **Q03QF.** Impresión sin recortes confirmada. Al cambiar de impresora, revisar el rótulo lateral a unos 4 mm y el pie del informe a unos 6 mm. Evaluar el CECO en portada. Generar otro libro con un cerrado con incidencias para verificar resumen y resaltado. No cerrar el informe abierto de la muestra.
- **Android.** Partir de OK y comprobar sin tocar el selector que 49 y 50 kΩ pasan a MAL y 51 kΩ cumple el umbral. Reabrir y exportar. El retorno con 49 kΩ MAL no acredita por sí solo el cambio automático.
- **Sustitución.** Repetir con equipo y firma previamente informados para demostrar su retirada. En el paso 28 ambos campos ya estaban vacíos.
- **Decisiones aplazadas.** DT-01 mantiene OK como valor inicial y exige repasar cada punto. DT-02 deja por definir cómo conservar y seleccionar las lecturas del suelo electrostático.

## Antes de aceptar el servicio

1. Preparar una copia de la versión final VS01-04 en almacenamiento independiente. Probar recuperación completa en otra máquina, con cuentas, configuración, permisos, aplicación, certificados y lectura por HTTPS. Comparar con la muestra del paso 39.
2. Verificar arranque autónomo y funcionamiento LAN sin Internet en una ventana específica. Probar el límite de tres sesiones y el rechazo de la cuarta al instalar el candidato S03 en ensayo.
3. Revisar mantenimiento de Ubuntu, acceso administrativo, custodia, fechas vigentes y alertas de renovación. Validar renovación y reversión. Tratar el acceso remoto por separado.
4. Recoger la aceptación de sede y documentar el alcance de producción. Preventivos y la migración de V1 quedan fuera de VS01.

[Balance](VS01-balance-2026-12-20.md) · [Incidencias](VS01-incidencias.md) · [Referencias](VS01-referencia.md)

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Archivo de VS01 · 20/12/2026

Fuente del proyecto en `docs/VS01-pendientes.md` · Git `b7ba9e3c653bd296df5fce18b8ce97c3420bea9c`.
