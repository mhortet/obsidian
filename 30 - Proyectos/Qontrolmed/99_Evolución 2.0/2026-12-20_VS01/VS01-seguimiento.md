---
title: "VS01 · Seguimiento de los 40 pasos"
type: project
status: active
created: 2026-12-20
updated: 2026-12-20
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# VS01 · Seguimiento de los 40 pasos

20/12/2026 · Ensayo de Gestión y Quirófanos · 39/40 correctos · 1 aplazado a Android · 0 fallos · 0 bloqueados

Se usa el resultado de la última repetición. «Aplazado» indica una comprobación trasladada a otra fase por decisión de planificación. «Fallo» identifica un criterio incumplido. No hubo bloqueos que impidieran continuar. El guion se adaptó a cinco puntos por sala y a un retorno sin notas generales. El responsable confirmó la impresión de Q02QF y Q03QF sin recortes.

| Paso | Prueba | Estado final | Evidencia y límites |
|---:|---|---|---|
| 01 | Identifica la ejecución | Correcto | 20/12/2026, diciembre, PC Windows y Edge InPrivate. Maxi confirmó que usó el mismo móvil para ambas revisiones, Android 17, compilación CP4A.261205.008.B4. |
| 02 | Comprueba el destino | Correcto | Acceso al ensayo por HTTPS y comprobación del certificado desde el PC. |
| 03 | Reserva el conjunto de prueba | Correcto | La copia previa permitió identificar el conjunto libre. Se preservó el informe anterior ajeno al bloque. |
| 04 | Prepara las evidencias | Correcto | Evidencias separadas en PC, PDF, salida y retorno. Progreso independiente del intercambio Android. |
| 05 | Protege el trabajo previo | Correcto | Aislamiento de tablet y ausencia de retornos pendientes confirmados. Se utilizaron datos ficticios. |
| 06 | Da de alta el centro | Correcto | Alta y consulta originales del 9701. [Repetición con CECO temporal](VS01-referencia.md#pasos-01-y-06). Dos rechazos HTTP 409, una única fila intacta y reversión verificada. |
| 07 | Crea al técnico | Correcto | Técnico de ensayo activo. Acceso y capacidad de edición contrastados en los pasos 30 y 37. |
| 08 | Crea el perfil de consulta | Correcto | Consulta activa. Lectura permitida y edición y administración rechazadas en el paso 37. |
| 09 | Prueba una denegación | Correcto | Importación Android denegada con HTTP 403 a consulta. |
| 10 | Comprueba la baja | Correcto | Desactivación, pérdida de acceso, rechazo de nueva entrada y reactivación comprobados. |
| 11 | Registra un equipo | Correcto | Equipo 2, serie VS01-001, calibración vigente y selección comprobada antes del cierre. |
| 12 | Prueba el certificado | Correcto | Certificado de prueba recuperado con la misma huella. Anexo contrastado en los pasos 35 y 39. |
| 13 | Crea dos salas | Correcto | Salas 2 y 3 en Bloque VS01. Coinciden con el catálogo de salida. |
| 14 | Asigna los puntos | Correcto | Cinco puntos iguales por sala, incluido R_disparo para M01. Diez asignaciones verificadas. |
| 15 | Revisa la plantilla | Correcto | [Cierre de VS01-01](VS01-paso15-repeticion.md). Tras la omisión inicial, las tres modalidades identifican centro, CECO y sala. Listado con cinco puntos. Maxi confirmó generación web e impresión sin recortes. |
| 16 | Abre tres sesiones | Correcto | [Tres ventanas de Edge](VS01-referencia.md#pasos-16-y-18). Identidades y menús diferenciados. Usuarios devolvió 200 a administración y 403 a técnico y consulta. |
| 17 | Crea el informe de A | Correcto | A abierta con cinco puntos. B todavía sin informe. |
| 18 | Guarda una referencia | Correcto | [Repetición independiente](VS01-referencia.md#pasos-16-y-18). Informe #4 abierto, primera edición PC-A-1 verificada desde consulta. Valores, unidades e incidencia correctos. GET y POST de edición rechazados con 403. |
| 19 | Detecta edición antigua | Correcto | La edición obsoleta recibió 409. Se mantuvo PC-A-2. |
| 20 | Revisa el cierre incompleto | Correcto | Se solicitaron equipo y fecha de firma. A permaneció abierta. |
| 21 | Exporta el catálogo | Correcto | Catálogo del centro con dos salas y diez asignaciones, sin informes ni operaciones. Evento 30. |
| 22 | Carga y contrasta | Correcto | El retorno coincide con el centro, salas y puntos de la salida. Evidencia por ficheros, sin observación directa de la pantalla. |
| 23 | Completa dos revisiones | Correcto | Dos revisiones distinguibles por sala y mediciones. Se sustituyó el criterio de notas CAMPO-A y CAMPO-B por el contenido real del retorno. |
| 24 | Comprueba persistencia | Aplazado | [Trasladado a Android](VS01-pendientes.md#fase-android). Los dos retornos se conservan. Falta demostrar la reapertura con ambas revisiones antes de exportar. |
| 25 | Revisa sin confirmar | Correcto | Dos vistas previas sin confirmar y control sintético de umbral. El histórico no cambió. |
| 26 | Cambia A durante la revisión | Correcto | VS01-02. Tras la corrección, confirmación obsoleta rechazada con 409. A conservó PC-A-4 y B no se creó. |
| 27 | Confirma el lote actualizado | Correcto | Evento 34. Una confirmación conservó A y creó B una sola vez. Se contrastaron los cinco puntos. |
| 28 | Prueba la sustitución | Correcto | Evento 36. A sustituida por datos de campo. B intacta. Equipo y firma estaban vacíos antes de sustituir. |
| 29 | Contrasta la auditoría | Correcto | Auditoría general y Android coincidentes en decisiones, actor y huella. Diferencias de uno y dos segundos con el reloj del PC. |
| 30 | Prepara una edición antigua | Correcto | Edición anterior de A abierta en Edge. Segunda sesión guardó la versión 37 con técnico, equipo vigente y fechas. |
| 31 | Cierra A | Correcto | A cerrada tras revisar el borrador. Eventos 39 y 40. B abierta. La firma final corresponde a quien cerró. |
| 32 | Verifica el aviso pendiente de VF01 | Correcto | Aviso visible y enlace a la misma ficha cerrada. Cambio descartado y PDF idéntico. |
| 33 | Reimporta el cerrado | Correcto | Evento 41. A omitida por cierre y B conservada. Solo dos informes. |
| 34 | Comprueba histórico y CSV | Correcto | VS01-03. Centro con y sin tilde y CECO devuelven las dos salas. Filtros y CSV coherentes. |
| 35 | Verifica el libro | Correcto | [Cierre de Q03QF por CECO](VS01-Q03QF-cierre.md). Maxi verificó desde la web todas las ubicaciones y una sola, con impresión sin recortes. Prueba inicial del evento 42. Siete páginas A4. Solo A y su certificado. Resumen sin incidencias. Impresión en papel sin recortes confirmada. |
| 36 | Recupera el PDF | Correcto | Nueva sesión. Ambas descargas idénticas, 240048 bytes y misma huella SHA-256. |
| 37 | Verifica los perfiles | Correcto | Consulta sin edición. Técnico accede al editor. Administración denegada y B abierta en versión 33. |
| 38 | Comprueba la salida | Correcto | VS01-04. Salida y recarga verificadas en dos pestañas de Edge. Formulario con aviso, sin información de la ficha. |
| 39 | Entrega la muestra | Correcto | Muestra separada e inventariada. Contraste con MySQL temporal sobre copia anterior a VS01-04. |
| 40 | Cierra la ejecución | Correcto | Balance, incidencias y pendientes documentados. Copia de progreso guardada y recargada con las funciones del guion. |

## Lectura del progreso

Registro reconstruido con el seguimiento, la auditoría, los ficheros y las confirmaciones de la ejecución. Se probaron los manejadores de guardar y cargar del HTML original con Node y controles simulados nuevos, sin reemplazar el almacenamiento del navegador. Coincidieron los 82 campos, dos de cabecera y dos por paso. No es una prueba de los diálogos de descarga de Edge.

El JSON refleja el primer cierre, anterior a la repetición del paso 15. El original se conserva en `evidencias/VS01/PC/Progreso-Qontrolmed-VS01-2026-12-20.json`. Para revisarlo, abrir el guion en un perfil de prueba vacío y usar la opción de cargar la copia. Conservar antes cualquier progreso local que interese. Este JSON no se importa en Quirófanos.

[Balance](VS01-balance-2026-12-20.md) · [Incidencias y decisiones](VS01-incidencias.md) · [Referencias técnicas](VS01-referencia.md)

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Archivo de VS01 · 20/12/2026

Fuente del proyecto en `docs/VS01-seguimiento.md` · Git `0dbd43a7152261fc0b2f3689bdf04e30b41a4d41`.

Cierre Q03QF · Fuente `docs/VS01-seguimiento.md` · Git documental `c8f3ee931fd0ca8f96510a652d3bd942ab9443a7`.

Pasos 01 y 06 · Git documental `089cd83ab488e1ef9909a7c387292c727f939605`.

Pasos 16 y 18 · Git documental `adaecf1fa6778329561662d885ce14a5609afad8`.

Cierre de VS01 · Fuente `docs/VS01-seguimiento.md` · Git documental `e29b703593390d2baf0b710c7e26cae3abc56a25`.
