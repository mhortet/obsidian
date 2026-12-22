---
title: "VS01 · Criterios para las próximas comprobaciones"
type: project
status: active
created: 2026-12-20
updated: 2026-12-21
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# VS01 · Criterios para las próximas comprobaciones

20/12/2026 · VS01 cerrada. La siguiente fase es la [preparación del servidor de Maint Medical](VS01-servidor-Maint.md).

## Fase Android

**Paso 24 aplazado por decisión de Maxi.** No se califica como superado ni fallido. Los retornos acreditan las dos revisiones, pero no la persistencia tras cerrar y reabrir la aplicación. Tras revisar presentación y navegación, guardar dos revisiones de prueba, cerrar la aplicación, volver a abrirla y recuperar ambas. Comparar las notas, estados y medidas con lo guardado, exportar y cotejar el retorno sin sobrescribir los originales. Registrar dispositivo y versiones del sistema y la aplicación. Repetir después el circuito completo con el servidor.

## Mejoras de versión

**CECO histórico del informe · Próximas versiones.** Al crear cada informe, guardar el CECO y el nombre del hospital en la misma referencia histórica. Usar ambos en Q01QF, el histórico, los CSV y Q03QF. El alta de sala ya exige un CECO. Al editarla se puede cambiar de centro. El nombre por sí solo no distingue dos CECO con la misma denominación.

Probar una reasignación de sala y un cambio de nombre del centro. Los informes anteriores deben seguir vinculados al centro original y los nuevos al nuevo CECO. Para informes antiguos sin código guardado, recuperar solo asignaciones demostrables y dejar los casos ambiguos para revisión. Conservar los PDF cerrados. No se aplica migración en esta entrega.

## Documentos y Android

- **Q01QF.** Separar la barra de la primera letra del código. Decidir si se muestran por separado técnico asignado y responsable del cierre. Conservar los PDF ya archivados.
- **Q03QF · Pruebas complementarias.** [Cierre de Q03QF por CECO](VS01-Q03QF-cierre.md). Al cambiar de impresora, revisar el rótulo lateral a unos 4 mm y el pie del informe a unos 6 mm. Generar otro libro con un cerrado con incidencias para verificar resumen y resaltado. No cerrar el informe abierto de la muestra.
- **Android.** Partir de OK y comprobar sin tocar el selector que 49 y 50 kΩ pasan a MAL y 51 kΩ cumple el umbral. Reabrir y exportar. El retorno con 49 kΩ MAL no acredita por sí solo el cambio automático.
- **Sustitución.** Repetir con equipo y firma previamente informados para demostrar su retirada. En el paso 28 ambos campos ya estaban vacíos.
- **Decisiones aplazadas.** DT-01 mantiene OK como valor inicial y exige repasar cada punto. DT-02 deja por definir cómo conservar y seleccionar las lecturas del suelo electrostático.

## Antes de aceptar el servicio

**Entrega exclusiva a Maint Medical.** Antes de entregar, inventariar y respaldar los datos de ensayo. Incluir en la limpieza el CECO ficticio 9718, la sala TEST-18 y el borrador #4. Retirar las salas e informes de prueba y sus dependencias, revisar cuentas, certificados, ficheros y demás material provisional y conservar los maestros y la configuración necesarios. Verificar que no quedan datos ficticios visibles y que las nuevas salidas Q01QF, Q02QF y Q03QF llevan el logotipo de Maint. La limpieza queda aplazada hasta terminar las pruebas.

1. Preparar una copia de la versión vigente con Q03QF por CECO y las altas posteriores en almacenamiento independiente. Probar recuperación completa en otra máquina, con cuentas, configuración, permisos, aplicación, certificados y lectura por HTTPS. Comparar con la muestra del paso 39.
2. Verificar arranque autónomo y funcionamiento LAN sin Internet en una ventana específica. [S03](../2026-12-21_S03/S03-balance-2026-12-21.md) verificado en LAN. Comprobar caducidad en tiempo real y cupo compartido con remoto al montar el túnel.
3. Revisar mantenimiento de Ubuntu, acceso administrativo, custodia, fechas vigentes y alertas de renovación. Validar renovación y reversión. Tratar el acceso remoto por separado.
4. Recoger la aceptación de sede y documentar el alcance de producción. Preventivos y la migración de V1 quedan fuera de VS01.

[Balance](VS01-balance-2026-12-20.md) · [Incidencias](VS01-incidencias.md) · [Referencias](VS01-referencia.md)

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Archivo de VS01 · 20/12/2026

Actualización posterior al cierre · 20/12/2026. **Q03QF por CECO · 20/12/2026.** Desplegado en ensayo. Cada libro exige un único CECO, con todas sus ubicaciones o una de ellas. La portada muestra hospital, CECO y logo de Maint. Se contrastan el nombre guardado y el catálogo actual. El ensayo detectó dos centros y cero exclusiones. Se verificaron las dos portadas del CECO 9701, con siete páginas por libro, y 56 pruebas en local y Ubuntu. Maxi confirmó ambas opciones desde la web y la impresión sin recortes.

Fuente original del proyecto en `docs/VS01-pendientes.md` · Git `0dbd43a7152261fc0b2f3689bdf04e30b41a4d41`.

Cierre Q03QF · Fuente `docs/VS01-pendientes.md` · Git documental `c8f3ee931fd0ca8f96510a652d3bd942ab9443a7`.

Pasos 01 y 06 · Git documental `089cd83ab488e1ef9909a7c387292c727f939605`.

Pasos 16 y 18 · Git documental `adaecf1fa6778329561662d885ce14a5609afad8`.

Cierre de VS01 · Fuente `docs/VS01-pendientes.md` · Git documental `e29b703593390d2baf0b710c7e26cae3abc56a25`.

Actualización S03 · Git `3e9cc2b`.
