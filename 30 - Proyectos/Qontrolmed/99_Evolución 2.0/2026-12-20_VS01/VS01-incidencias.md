---
title: "VS01 · Incidencias y decisiones"
type: project
status: active
created: 2026-12-20
updated: 2026-12-20
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# VS01 · Incidencias y decisiones

20/12/2026 · Resultado de la última repetición. Los fallos iniciales se conservan para explicar qué cambió y cómo se verificó.

## VS01-01 · Identificación de las plantillas · Abierta

**Paso 15.** Plantilla, listado y documento combinado Q02QF permiten reconocer la sala pero omiten el centro y el CECO. Una hoja separada de su lote puede quedar sin contexto. El responsable confirmó la impresión sin recortes. La falta de identificación persiste.

**Repetición necesaria.** Incorporar nombre del centro y CECO en los tres formatos. Generar para dos centros con salas de nombres parecidos. Verificar identificación inequívoca, cinco puntos en el listado, textos largos, márgenes y copia impresa. Comparar con los tres originales Q02QF del paso 15 conservados en la muestra.

## VS01-02 · Importación parcial ante conflicto · Resuelta en ensayo

**Paso 26.** La primera reproducción local mostró que se podía omitir un informe cambiado y crear otro del mismo lote. No se confirmó la revisión antigua contra el servidor vulnerable. La corrección valida todas las versiones con bloqueo antes de escribir.

**Repetición.** En Ubuntu la revisión obsoleta devolvió HTTP 409, solicitó revisar de nuevo, conservó la edición local y dejó la segunda sala sin informe. La auditoría de Android no cambió. Después, una revisión nueva creó un único borrador. Evidencias en el registro del paso 26 y el evento 34. Conservar en regresión ambos órdenes del lote, altas y cierres concurrentes.

## VS01-03 · Búsqueda del centro · Resuelta en ensayo

**Paso 34.** El buscador original omitía centro y CECO. Las búsquedas por técnico ya funcionaban con y sin tilde. Se amplió el filtro compartido por histórico y exportación.

**Repetición.** Las dos grafías, el nombre completo y el CECO devolvieron los mismos informes. Las exportaciones de cada estado coincidieron byte a byte entre variantes. Evidencias en los controles de los dos pases del paso 34. Si cambia la adscripción de una sala, revisar el criterio histórico. El nombre se conserva al crear el informe y el CECO se obtiene de la sala actual.

## VS01-04 · Salida con mensaje JSON · Resuelta en ensayo

**Paso 38.** La recarga anónima ya impedía recuperar la ficha, pero mostraba un error técnico. El cambio redirige al acceso y muestra «Sesión finalizada. Vuelve a iniciar sesión para continuar». Se mantiene la denegación 403 para usuarios autenticados sin permiso.

**Repetición.** En Edge se confirmó el formulario al salir y al recargar la pestaña anterior. Las pruebas HTTPS verificaron la redirección, la ausencia de datos y el acceso directo sin mensaje. La captura inicial documenta el comportamiento anterior. Conservar en regresión la distinción entre sesión finalizada y falta de permiso.

[Balance](VS01-balance-2026-12-20.md) · [Pendientes](VS01-pendientes.md)

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Archivo de VS01 · 20/12/2026

Fuente del proyecto en `docs/VS01-incidencias.md` · Git `b7ba9e3c653bd296df5fce18b8ce97c3420bea9c`.
