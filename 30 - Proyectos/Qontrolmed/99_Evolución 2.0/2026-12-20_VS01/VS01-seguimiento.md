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

20/12/2026 · Ensayo de Gestión y Quirófanos · 34/40 correctos · 5 pendientes · 1 fallo · 0 bloqueados

Se usa el resultado de la última repetición. «Pendiente» señala una comprobación parcial o no acreditada. «Fallo» identifica un criterio incumplido. No hubo bloqueos que impidieran continuar. El guion se adaptó a cinco puntos por sala y a un retorno sin notas generales. El responsable confirmó la impresión de Q02QF y Q03QF sin recortes.

| Paso | Prueba | Estado final | Evidencia y límites |
|---:|---|---|---|
| 01 | Identifica la ejecución | Pendiente | 20/12/2026, diciembre, PC Windows, Edge InPrivate, tablet de ensayo y perfiles ficticios. Falta versión de Android. |
| 02 | Comprueba el destino | Correcto | Acceso al ensayo por HTTPS y comprobación del certificado desde el PC. |
| 03 | Reserva el conjunto de prueba | Correcto | La copia previa permitió identificar el conjunto libre. Se preservó el informe anterior ajeno al bloque. |
| 04 | Prepara las evidencias | Correcto | Evidencias separadas en PC, PDF, salida y retorno. Progreso independiente del intercambio Android. |
| 05 | Protege el trabajo previo | Correcto | Aislamiento de tablet y ausencia de retornos pendientes confirmados. Se utilizaron datos ficticios. |
| 06 | Da de alta el centro | Pendiente | Centro 9701 creado y consultado. El script evita repetir el alta. Queda probar que el servidor rechaza el duplicado. |
| 07 | Crea al técnico | Correcto | Técnico de ensayo activo. Acceso y capacidad de edición contrastados en los pasos 30 y 37. |
| 08 | Crea el perfil de consulta | Correcto | Consulta activa. Lectura permitida y edición y administración rechazadas en el paso 37. |
| 09 | Prueba una denegación | Correcto | Importación Android denegada con HTTP 403 a consulta. |
| 10 | Comprueba la baja | Correcto | Desactivación, pérdida de acceso, rechazo de nueva entrada y reactivación comprobados. |
| 11 | Registra un equipo | Correcto | Equipo 2, serie VS01-001, calibración vigente y selección comprobada antes del cierre. |
| 12 | Prueba el certificado | Correcto | Certificado de prueba recuperado con la misma huella. Anexo contrastado en los pasos 35 y 39. |
| 13 | Crea dos salas | Correcto | Salas 2 y 3 en Bloque VS01. Coinciden con el catálogo de salida. |
| 14 | Asigna los puntos | Correcto | Cinco puntos iguales por sala, incluido R_disparo para M01. Diez asignaciones verificadas. |
| 15 | Revisa la plantilla | Fallo | VS01-01. Los tres Q02QF identifican la sala y omiten centro y CECO. El listado recoge los cinco puntos. Impresión en papel sin recortes confirmada. |
| 16 | Abre tres sesiones | Pendiente | Tres sesiones HTTPS independientes comprobadas. Falta el contraste visual simultáneo de tres ventanas y sus menús. |
| 17 | Crea el informe de A | Correcto | A abierta con cinco puntos. B todavía sin informe. |
| 18 | Guarda una referencia | Pendiente | Se guardó PC-A-1 y se verificó la secuencia hasta PC-A-2. Falta lectura de esa primera versión desde consulta. |
| 19 | Detecta edición antigua | Correcto | La edición obsoleta recibió 409. Se mantuvo PC-A-2. |
| 20 | Revisa el cierre incompleto | Correcto | Se solicitaron equipo y fecha de firma. A permaneció abierta. |
| 21 | Exporta el catálogo | Correcto | Catálogo del centro con dos salas y diez asignaciones, sin informes ni operaciones. Evento 30. |
| 22 | Carga y contrasta | Correcto | El retorno coincide con el centro, salas y puntos de la salida. Evidencia por ficheros, sin observación directa de la pantalla. |
| 23 | Completa dos revisiones | Correcto | Dos revisiones distinguibles por sala y mediciones. Se sustituyó el criterio de notas CAMPO-A y CAMPO-B por el contenido real del retorno. |
| 24 | Comprueba persistencia | Pendiente | Se conservaron los dos retornos. El responsable confirma que no comprobó la reapertura antes de exportar. |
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
| 35 | Verifica el libro | Correcto | Evento 42. Siete páginas A4. Solo A y su certificado. Resumen sin incidencias. Impresión en papel sin recortes confirmada. |
| 36 | Recupera el PDF | Correcto | Nueva sesión. Ambas descargas idénticas, 240048 bytes y misma huella SHA-256. |
| 37 | Verifica los perfiles | Correcto | Consulta sin edición. Técnico accede al editor. Administración denegada y B abierta en versión 33. |
| 38 | Comprueba la salida | Correcto | VS01-04. Salida y recarga verificadas en dos pestañas de Edge. Formulario con aviso, sin información de la ficha. |
| 39 | Entrega la muestra | Correcto | Muestra separada e inventariada. Contraste con MySQL temporal sobre copia anterior a VS01-04. |
| 40 | Cierra la ejecución | Correcto | Balance, incidencias y pendientes documentados. Copia de progreso guardada y recargada con las funciones del guion. |

## Lectura del progreso

Registro reconstruido con el seguimiento, la auditoría, los ficheros y las confirmaciones de la ejecución. Se probaron los manejadores de guardar y cargar del HTML original con Node y controles simulados nuevos, sin reemplazar el almacenamiento del navegador. Coincidieron los 82 campos, dos de cabecera y dos por paso. No es una prueba de los diálogos de descarga de Edge.

El original se conserva en `evidencias/VS01/PC/Progreso-Qontrolmed-VS01-2026-12-20.json`. Para revisarlo, abrir el guion en un perfil de prueba vacío y usar la opción de cargar la copia. Conservar antes cualquier progreso local que interese. Este JSON no se importa en Quirófanos.

[Balance](VS01-balance-2026-12-20.md) · [Incidencias y decisiones](VS01-incidencias.md) · [Referencias técnicas](VS01-referencia.md)

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Archivo de VS01 · 20/12/2026

Fuente del proyecto en `docs/VS01-seguimiento.md` · Git `b7ba9e3c653bd296df5fce18b8ce97c3420bea9c`.
