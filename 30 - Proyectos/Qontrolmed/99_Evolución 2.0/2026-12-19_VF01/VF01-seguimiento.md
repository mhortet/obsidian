---
title: "Qontrolmed V2 · Registro de las pruebas"
type: register
status: archived
created: 2026-12-19
updated: 2026-12-19
sources: []
tags: [qontrolmed]
review_after:
---

[Índice de evolución](../00_Indice-Qontrolmed-V2.md) · Copia histórica del 19/12/2026 · Origen `41c1316 / CONTINUAR-SIGUIENTE-SESION.md`

# Qontrolmed V2 · Relevo del 18 de diciembre de 2026

## VF01 cerrada · 19 de diciembre de 2026

el responsable funcional da por cerrada la verificación. Referencia local `vf01`. El siguiente objetivo es el [ensayo aislado de servidor](docs/Plan-produccion-V2.md). El cierre no autoriza desplegar ni modificar V1.

[Prueba 10 · Balance, evidencias y mejoras aplazadas](docs/VF01-balance-2026-12-19.md). Resultado favorable para el recorrido probado. Queda por ver en pantalla el nuevo aviso de cierre de la prueba 6.3. El guion original se conserva como referencia.

### VF01 · Trabajo de campo en varias jornadas · 19 de diciembre de 2026

Registro según las comprobaciones de el responsable funcional. La tablet de Quirófanos cargó correctamente el JSON de V2. El aviso de tablas ausentes se produjo al abrirlo en Preventivos.

**Prueba 1 · Q1 · Correcta.** Solo se midió Q1. Ya había un informe en la base. Al revisar el retorno, V2 detectó el informe existente y permitió elegir qué versión conservar. el responsable funcional eligió la de campo y V2 la cargó sin errores.

**Prueba 2 · Tres salas adicionales · Correcta.** Q1 volvió a aparecer en el retorno junto con las tres salas adicionales. el responsable funcional eligió conservar la versión de la base tanto en Q1 como en la sala que ya tenía un informe iniciado. V2 cargó los otros dos informes sin problemas.

**Prueba 3 · Reimportación tras el cierre · Correcta.** el responsable funcional cerró un informe y volvió a revisar el mismo JSON. V2 lo identificó como cerrado e impidió sustituirlo. Los otros tres permitían elegir versión. No consta una nueva confirmación del lote.

**Prueba 4 · Auditoría · Correcta.** el responsable funcional confirmó la reimportación del mismo JSON. La entrada #282 del 19/12/2026 a las 12:05:54 registró tres informes conservados y uno cerrado. Al desplegarla pudo consultar el detalle de cada quirófano.

**Control de duplicados · Correcto en base de pruebas.** Consulta de solo lectura contrastada con el evento #282 para diciembre de 2026. Un único informe por sala y periodo. Q1 #83 cerrado, Q2 #119, Q3 #118 y Q4 #120 abiertos.

**Prueba 5 · Histórico y CSV · 19/12/2026**

- 5.1. el responsable funcional confirma los seis escenarios de filtros y los contadores de abiertos y cerrados.
- 5.2. Búsquedas correctas con una observación sobre las tildes. Se ajustó la búsqueda por código, sala y técnico para equiparar «quirófano» y «quirofano» en pantalla y en el CSV sin modificar los datos. Prueba automática correcta.
- 5.3. el responsable funcional confirma ordenación, paginación y retorno desde la ficha.
- 5.4. Los tres CSV originales de VF01 coinciden con la base en sus 11 columnas y orden, sin IDs duplicados. Histórico completo 18 filas, diciembre de 2026 5 filas, abiertos del Bloque Quirúrgico en ese mes 3 filas.

**Prueba 5 cerrada.** el responsable funcional confirma en la aplicación que la búsqueda con y sin tilde funciona y que los CSV se descargan con fecha, hora y fracción de segundo en el nombre.

### VF01 · Balance actualizado con el responsable funcional el 19/12/2026

| Bloque | Estado y alcance |
|---|---|
| Informes | el responsable funcional confirma validaciones, cálculos, asignación de equipos y firma. |
| Libro Q03QF | Generación verificada. |
| Documentos A4 | Revisión visual en pantalla realizada. No consta prueba en papel. |
| Importación | Pendiente de prueba manual la edición y el cierre entre revisión y confirmación. Los ensayos automáticos cubren ambos casos. |
| Puntos incompatibles · paso 35 | Prueba 8 correcta. Con 76 de los 77 resultados de Q3, el responsable funcional vio el aviso de puntos no coincidentes y comprobó que V2 impedía sustituir el informe. No confirmó la importación. |
| Histórico | Prueba 5 completada, incluidos los dos ajustes verificados por el responsable funcional. |
| Cierre | Pruebas 6.1 a 6.3 correctas en protección. Pendiente revisión visual del aviso nuevo. |
| Plantilla Q02QF | Prueba 7 cerrada. el responsable funcional revisó PDF y ZIP y confirmó que funcionan Plantilla, Listado puntos y Todo. |
| Casos negativos y permisos | Prueba 9 completa. el responsable funcional verificó los cuatro casos, incluido el acceso con rol Consulta. |
| Final | Prueba 10 documentada. Alcance y comprobaciones pendientes en el balance. |

### VF01 · Prueba 6 · Cierre e integridad

- 6.1. el responsable funcional confirma que Q1 #83 de diciembre de 2026 no permite edición tras el cierre y conserva todos sus datos.
- 6.2. Comparación directa de Q1_2026_12.pdf y Q1_2026_12 (2).pdf en VF01. Idénticos byte a byte, 241 589 bytes cada uno. SHA-256 común `2fd88f8831babbdb3784f65426b2dd78d8b2c966c41dc2cf6fcda5dba51183e3`.
- 6.3. el responsable funcional confirmó que la primera pestaña rechazó el guardado tras cerrar en la segunda, pero mostró JSON. Se corrigió la presentación con un aviso emergente. El ensayo con reversión verificó la redirección y que el informe permanece intacto. Pendiente comprobación visual. Aunque se había previsto cerrar Q2, al preparar la prueba 8 se comprobó que Q4 #120 está cerrado y Q2 #119 sigue abierto.

### VF01 · Estudio futuro de cambios de puntos durante una campaña de medición

Propuesta de el responsable funcional, aplazada por su baja frecuencia. No modifica la importación actual ni condiciona el cierre de VF01.

- Al exportar una sesión de medidas, marcar las salas como «Lanzadas» hasta que se importe cada una. Estudiar cómo identificar la tanda y los puntos enviados para gestionar retornos parciales o sucesivas exportaciones.
- Al modificar los puntos de una sala lanzada, avisar de que hay una verificación en curso. Valorar según el caso lanzar una nueva tanda limitada a las salas afectadas, avisar a los técnicos de campo o emitir una nota escrita con los puntos añadidos o sustituidos.
- Altas posteriores a la exportación. Estudiar admitir el retorno original y dejar los puntos nuevos pendientes de cumplimentar manualmente en la base con las mediciones de la nota, sin asignar un resultado favorable automático.
- Bajas. Mostrar en la revisión los puntos retirados y exigir una decisión individual sobre cada uno. En sustituciones, estudiar por separado el punto retirado y el nuevo.

### VF01 · Prueba 9 · Casos negativos y permisos · Correcta

el responsable funcional confirmó las cuatro comprobaciones manuales en Importar de Android.

- 9.1. Sin archivo, el navegador pidió seleccionar uno.
- 9.2. Al revisar quirofanos_android_export_V2.json, el catálogo sin resultados se rechazó con el mensaje «Se requieren entre 1 y 500 revisiones de campo».
- 9.3. Al revisar NEGATIVO-09-texto-invalido.json, se mostró «Archivo JSON inválido».
- 9.4. Con rol Consulta, la opción de importar no aparecía en el menú y se denegó el acceso directo a /quirofanos/android/importar.

### VF01 · Control de edición aplazado por baja frecuencia prevista

- La primera sesión que entre en edición reserva el informe. Las demás pueden consultarlo en solo lectura y ven «En edición por [usuario]». Abrir una ficha para consultarla no reserva el informe.
- Al revisar una importación, identificar las sesiones abiertas y los usuarios afectados, ofrecer enviarles un aviso emergente y permitir el bloqueo. Aplicar también al cierre durante la revisión.
- Alcance por concretar con el responsable funcional. Se propone limitar el bloqueo a editar y cerrar los informes afectados, permitir terminar o guardar cambios antes de bloquear y repetir la revisión si se modifica el informe. No descartar cambios pendientes. Prever liberación al salir y caducidad por desconexión.
- Mantener la comprobación de versiones al guardar y confirmar. V2 ya detecta cambios guardados y cierres, pero todavía no identifica quién tiene abierto cada editor.

### Pendiente · Actualizar la aplicación Android de Quirófanos

el responsable funcional no ha localizado cómo volver al menú principal desde la pantalla de Informes en la versión actual. Revisar la navegación en la tablet. Si el acceso falta o resulta difícil de encontrar, añadirlo o hacerlo más visible y comprobar que permite volver al menú principal.

### Guion original de referencia

**Estado inicial del guion: 45 pasos pendientes.** La comprobación de la interfaz del guion y los ensayos automáticos no acreditan el recorrido real del dispositivo. No dar por ejecutado ningún paso sin el registro del usuario.

1. Abrir docs/Guion-verificacion-quirofanos.html en el navegador habitual. Para papel usar docs/Guion-verificacion-quirofanos.pdf. Si hay una copia Progreso-Qontrolmed-*.json más reciente, cargarla en el guion. No importarla en la aplicación. Revisar las notas de pausa, fallos y bloqueos y pulsar Retomar.
2. Comprobar si 127.0.0.1:8012 ya responde antes de arrancar otro servidor. Solo se usa la web desde el PC. Transferir el JSON de campo a la tablet, sin exponer el servidor local a la red. Probar con datos ficticios y conservar originales separados.
3. Reservar un periodo libre en las cinco salas del Bloque Quirúrgico del 707. En la consulta preparatoria ya existía un borrador de diciembre de 2026 en Q1. Comprobar de nuevo antes de empezar. No sustituir informes ajenos al ensayo.
4. Si se detiene la prueba, anotar el último paso, el siguiente, periodo, IDs, archivos de salida y retorno y los resultados observados. Guardar copia del progreso en evidencias/ fuera de Git. Si se interrumpe tras confirmar, comprobar el Histórico antes de repetir. No recrear registros de bloques completados.

| Sala | Preparación | Resultado esperado en el primer lote |
|---|---|---|
| Q2 | Sin informe | Borrador nuevo con datos del móvil |
| Q3 | Abierto, mantener | Permanece la versión local |
| Q4 | Abierto, sustituir | Mismo ID, medidas del móvil, sin equipo ni firma |
| Q5 | Cerrado antes de revisar | Omitido y enumerado, PDF idéntico |
| Q6 | Abierto, editar después de revisar | Cambio local protegido, pendiente de revisar |

Segunda pasada sin sustituciones para verificar duplicados. Después cerrar Q6 durante una revisión y comprobar que Q5 y Q6 constan como cerrados. Al finalizar revisar CSV, impresos, auditoría y resultado de los 45 pasos. El laboratorio guarda los cambios manuales. Los cierres y sustituciones requieren especial atención.

## Observaciones de la verificación manual

### 01 · Abrir el editor tras crear un informe · Pendiente

- Bloque 3 del guion, alta manual. Al completar la cabecera y pulsar «Crear informe», se abre la ficha de consulta con los puntos aún sin revisar. Hay que pulsar «Editar informe» para continuar.
- Cambio solicitado. Abrir directamente la edición del informe recién creado para introducir mediciones, estados y notas. En rutas_edicion.py, persistir comparte la redirección de alta y edición. Distinguir el alta correcta y conservar los filtros de retorno.
- Comprobación. A partir del paso 12, verificar que se abre el editor del mismo ID con la cabecera guardada y los puntos asignados, sin crear duplicados al recargar. Al guardar cambios debe seguir abriéndose la ficha de consulta. Los errores de alta deben mantener el formulario y sus datos.

## Estado técnico

Gestión, catálogos, histórico, edición, cierre, PDF, libro, plantillas e intercambio Android implementados en desarrollo. Ver README.md para los detalles de cada función. Los ejemplos de informes y capturas previos permanecen solo en el equipo.

**Identidad visual permanente.** En todos los documentos y presentaciones que lleven logo utilizar exclusivamente el de Qontrolmed. No reutilizar las marcas empresariales de V1. Recursos en static/logo.png y static/logo-pdf.png.

Trabajar exclusivamente en qontrolmed_V2 con qontrolmed_v2_pruebas y qontrolmed_gestion_pruebas. Consultar ../maxgesth solo como referencia. No ejecutar generadores de V1 contra bases originales. No repetir catalogos_v2.sql.

## Validación

37 pruebas unitarias correctas. Ensayos comprobar_edicion.py, comprobar_gestion.py, comprobar_centros.py, comprobar_catalogos.py, comprobar_impresos.py y comprobar_android.py con reversión. Los contadores automáticos pueden avanzar. Verificados filtros de 2026 hasta mayo, junio, agosto y septiembre con 0, 4, 5 y 6 cerrados. Libro de septiembre de 14 páginas. ZIP de 44 salas activas. Se ensayó la reutilización del archivo de un cierre temporal sin alterar su contenido. El índice multipágina se comprobó con datos sintéticos.

## Próxima revisión

Revisar con el responsable funcional los ejemplos y el flujo de selección. La plantilla permite elegir el listado completo y se bloquean salas sin puntos. El libro separa observaciones sin incidencias. Pendiente de decisión funcional cómo registrar incidencias resueltas. No se ha hecho una prueba en impresora física. Si se incorporan archivos PDF externos, revisar la marca antes de incorporarlos, pues la comprobación de integridad no valida logotipos. Consultar el balance de VF01 para las comprobaciones pendientes.


## Selección de salas y presentación de Q02QF

Libro y plantillas muestran un mosaico por ubicación con búsqueda instantánea. Marcar visibles añade las coincidencias a la selección. Borrar selección desmarca también las ocultas. Con búsqueda activa hay que marcar alguna sala para descargar. Sin búsqueda ni selección se incluye todo el ámbito de los filtros aplicados.

**Formatos Q02QF.** Plantilla (predeterminado) genera solo la hoja gráfica. Listado puntos genera la relación completa de puntos y Todo reúne ambos en ese orden. La elección se aplica a cada PDF del ZIP. Si la hoja gráfica no admite todos los puntos, su pie avisa de que se debe descargar el listado.

## Menú principal
Gestión es desplegable e incluye Mi cuenta, Usuarios, Roles y permisos, Centros · CECO y Equipos de medida. Mantiene su ruta y permisos de catálogo. Quirófanos es desplegable y contiene Nuevo informe, Histórico, Exportar a Android, Importar de Android, Plantillas, Libro, Salas, Puntos por salas y Puntos de control, según permisos. Preventivos queda visible sin enlace hasta contar con pantalla propia.

## Gestión · Centros CECO · 18 de diciembre de 2026

Migración de centros aplicada en las dos copias locales. No volver a ejecutar Actualizar-centros.cmd. El catálogo común es qontrolmed_gestion_pruebas.cecos. La clave permanente idCECOS se vincula mediante quirofanos.id_ceco y usuarios.id_ceco. San Agustín (707) reactivado y vinculado a 43 salas, Mérida (204) a una. El anterior id_hospital queda solo como referencia de origen. Se conserva referencia_informe para los informes anteriores. Usar id_ceco al incorporar equipos de Preventivos, módulo pendiente.

En /gestion/centros se consulta con gestion.centros_ver y se administra con gestion.centros_editar. Se respetan los roles configurados. La cuenta qm_v2_gestion tiene SELECT, INSERT y UPDATE sobre cecos. qm_v2_editor solo puede consultar idCECOS, Proyecto y activo. Los centros inactivos mantienen vínculos previos. Los nuevos requieren código numérico y nombre. Los demás datos de identificación y contacto son opcionales. Validar los perfiles de desarrollo mediante python -B comprobar_centros.py con reversión.

## Intercambio con Android · Quirófanos

Exportar a Android e Importar de Android en el menú de Quirófanos. Permisos quirofanos.android_exportar y quirofanos.android_importar, actualmente superusuario y jp_centros. El CSV del histórico sigue independiente.

- Exportación JSON maxgestq_mov.quirofanos.v1. Seleccionar CECO activo, ubicación y salas. Todas solo marca las de la ubicación actual. Cambiar de filtro borra la selección. Se requiere una sala como mínimo. Se envían las asignaciones y puntos en vigor, sin informes, resultados, logotipos heredados ni cuentas. El campo id_hospital del formato móvil contiene el código CECO.
- Importación JSON de hasta 8 MB y 500 revisiones. Revisar y confirmar. Las altas y sustituciones quedan abiertas, sin firma ni equipo. Se conserva el periodo de campo. Se pueden sustituir los borradores compatibles tras comparar las dos versiones. Se exige correspondencia de sala, asignaciones y puntos completos para las altas. Si la tablet devuelve identificadores antiguos de hospital o puntos reasignados se debe revisar la correspondencia antes de importar.
- Comprobación local python -B comprobar_android.py con reversión. Viaje de ida y vuelta verificado con la tablet en VF01. Revisar posibles variantes de escritura en ubicaciones de UCI y Hemodiálisis del 707 antes de unificarlas.
- **Pendiente de estudio** permitir marcar un CECO como preferente al exportar. Decidir si se configura por usuario o globalmente. Actualmente no se preselecciona ningún centro.

### Resolución de conflictos en la importación Android

Una coincidencia se identifica por sala, año y mes. Por defecto se mantiene el abierto local. Comparar técnico, realización, puntos, mediciones, incidencias, notas, equipo y firma. Se puede aplicar una decisión global y ajustarla informe por informe. Sustituir actualiza el mismo identificador, conserva sus referencias de sala y puntos, retira equipo y firma y reemplaza los datos de trabajo. Se audita con sustituir_android. El historial de eventos no constituye una copia recuperable de las mediciones anteriores.

Los cerrados se omiten y se enumeran en el resumen final. Los abiertos incompatibles se conservan. Se comprueba la versión de cada informe al confirmar y se bloquean los registros durante la operación. Las modificaciones concurrentes se indican para nueva revisión. Un archivo mal formado o una revisión nueva incompleta impiden confirmar el lote. Ensayo con reversión en comprobar_android.py, incluido un lote mixto y cambios entre revisión y confirmación. El recorrido con tablet se documentó en VF01.

## Git local y futura publicación

Repositorio independiente en main. No hay remoto configurado ni publicación autorizada en esta sesión. Revisar git status, git log -1 y git remote -v al retomar. No añadir .env, volcados de MySQL, JSON de tablet o progreso, informes, certificados, capturas, demo ni evidencias. La única excepción PDF es el guion vacío. Mantener el logotipo oficial de Qontrolmed. Las bases y los recursos de desarrollo no se reconstruyen con un clon. Antes de publicar, decidir el destino y visibilidad del repositorio y revisar las referencias locales y la configuración.
