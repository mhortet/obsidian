---
title: "Qontrolmed V2 · Referencia técnica"
type: register
status: archived
created: 2026-12-19
updated: 2026-12-19
sources: []
tags: [qontrolmed]
review_after:
---

[Índice de evolución](../00_Indice-Qontrolmed-V2.md) · Copia histórica del 19/12/2026 · Origen `41c1316 / README.md`

# Qontrolmed V2

[Guion interactivo de verificación](docs/Guion-verificacion-quirofanos.html) · [Versión A4](docs/Guion-verificacion-quirofanos.pdf) · [Continuidad](VF01-seguimiento.md)

Aplicación web de laboratorio para Gestión y Quirófanos con FastAPI, Jinja2, JavaScript y MySQL. Preventivos sigue pendiente. La verificación con tablet se recoge en el [balance de VF01](docs/VF01-balance-2026-12-19.md). El guion se abre desde disco con un navegador. Para mantener los recursos gráficos, conservar juntos docs/ y static/ en el proyecto.

**Límites de la copia Git.** Se necesita una instalación local de MySQL con las dos bases de laboratorio ya aprovisionadas. El repositorio no incluye las bases, los usuarios ni los datos iniciales. Los scripts de migración son incrementales y ya se aplicaron en este equipo. No ejecutarlos para iniciar la aplicación. La plantilla .env.example solo contiene los nombres de las variables. No sustituir el .env existente.

## Retomar el laboratorio

Desde PowerShell, con Python 3 instalado:

```powershell
Set-Location 'D:\trabajo\Proyectos\qontrolmed_V2'
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m unittest -v
.\.venv\Scripts\python.exe -m uvicorn main:app --host 127.0.0.1 --port 8012
```

Abrir [el histórico local](http://127.0.0.1:8012/quirofanos), buscar un código de quirófano y abrir el detalle. La selección de salas y el intercambio con Android requieren JavaScript. La instalación inicial de dependencias requiere acceso al índice de paquetes. Detener Uvicorn con Ctrl+C.

La aplicación necesita MySQL local y el archivo .env de V2. Las pruebas unitarias usan ejemplos en memoria. El histórico requiere una sesión de Gestión. Mantener el servicio en loopback.

## Referencias del origen

Origen local en `D:\trabajo\Proyectos\maxgesth`, revisado en `f282143`. En la carpeta local referencias/ está la copia del informe de evaluación. Sus estimaciones y criterios de piloto quedan como contexto histórico. Para esta etapa manda el aprendizaje, sin calendario de implantación.

Consultar en el origen, por este orden:

1. `src/Quirofanos/ui/historico_quirofanos_ui.py` para observar listado, filtros, apertura y permisos.
2. `src/Quirofanos/services/informe_service.py` para identificar los datos y las reglas de consulta.
3. `src/compartido/autorizacion.py` y `src/compartido/db.py` para entender cómo se obtienen permisos y conexiones.

Se referencian los fuentes en su ubicación original para evitar duplicar código de escritorio. Las piezas reutilizables se elegirán por recorrido.


## Histórico de Quirófanos · 18 de diciembre de 2026

Escritorio (local, docs/escritorio.png) · Móvil (local, docs/movil.png)

El histórico muestra ocho filas por página. Busca por código, nombre de sala o técnico y combina ubicación, estado, año y mes. Los contadores y el CSV corresponden a toda la selección. Al abrir una ficha, el enlace de vuelta conserva la consulta y la página. Gestión administra el acceso. Preventivos sigue pendiente.

El filtro de periodo utiliza informes.anio y mes, independientemente de fecha_realizacion. El estado se determina por cerrado. La consulta admite equipos y técnicos ausentes.

La sesión y los permisos de Gestión se aplican en el servidor. Mantener el laboratorio en loopback.

## Copia MySQL de pruebas

El 18/12/2026 se copiaron desde quirofanos las tablas quirofanos (44), equipos_medida (2) e informes (12) mediante CREATE TABLE LIKE y una lectura consistente. La base qontrolmed_v2_pruebas reside en la misma instancia local (127.0.0.1, puerto 3306). Es una copia de tablas sin sincronización, claves foráneas ni disparadores. No sustituye una copia completa de V1.

repositorio.py usa qm_v2_historico con SELECT sobre las siete tablas. La contraseña independiente se guarda en QM_V2_PASSWORD dentro de .env, excluido del control de versiones. No copiar credenciales de V1. El editor emplea una cuenta distinta. La aplicación consulta MySQL por petición y no sustituye fallos por datos simulados.

La identidad visual reutiliza copias locales de css/variables.css y assets/img/logo.png de qontrolmed-web. Inter se usa cuando está instalada, con Segoe UI como alternativa.

## Ficha individual · 18 de diciembre de 2026

Se completó la copia con hospitales (2), puntos_control (136), quirofano_puntos_control (1785) y resultado_puntos (663). Se contrastaron las siete tablas con la V1 en una lectura consistente. No se copiaron ficheros ni certificados.

[Informe 43](http://127.0.0.1:8012/quirofanos/43) · Escritorio (local, docs/ficha.png) · Móvil (local, docs/ficha-movil.png)

La ficha sigue informes_quirofanos_ui.py de V1 en modo consulta. Lee solo resultados guardados, sin crear puntos faltantes. El esquema local usa la combinación de sala y punto para determinar el orden. Incidencias usa el indicador incidencia independientemente del estado MAL. Mediciones incluye el cero. La calibración procede del informe, mientras que los datos identificativos del equipo proceden del catálogo copiado.

## Creación y edición en el laboratorio

1. Abrir [Iniciar sesión](http://127.0.0.1:8012/acceso) con una cuenta habilitada del laboratorio.
2. Consultar Gestión → Mi cuenta para ver los permisos efectivos. Al crear un informe se ofrece la lista de técnicos activos. El usuario actual queda preseleccionado si es técnico.
3. Elegir Nuevo informe o abrir una ficha y pulsar Editar informe. El cierre y los documentos requieren permisos propios. Salir invalida la sesión.

Creación (local, docs/nuevo.png) · Edición (local, docs/editar.png)

### Gestión y alcance de los permisos

La base qontrolmed_gestion_pruebas es una copia independiente del 18 de diciembre de 2026. Contiene 8 usuarios, 6 roles, 40 permisos, 112 vinculaciones y los identificadores, nombres y estados de 4 centros. Se excluyó el campo de contraseñas heredado. Se conservaron los hashes de V1 de seis cuentas. Las otras dos necesitan que un administrador asigne contraseña en Gestión → Usuarios. La copia no se sincroniza con V1.

La conexión local qm_v2_gestion utiliza QM_GESTION_PASSWORD del archivo .env. No publicar ni compartir este archivo ni las copias de MySQL. Un solo proceso de Uvicorn, solo loopback. Las sesiones duran una hora, caducan al reiniciar y comprueban usuario, rol y permisos en cada petición. El código temporal de edición queda retirado.

- Mi cuenta muestra los permisos efectivos de Quirófanos. Cualquiera de los cuatro permisos de informe permite consultar el histórico, igual que en V1. La exportación CSV utiliza informes_imprimir.
- Usuarios requiere seguridad.usuarios_gestionar. Permite alta, edición, cambio de contraseña, asignación de centro, rol y condición de técnico, y desactivación. Los cambios invalidan las sesiones de la cuenta.
- Roles y permisos requiere seguridad.roles_gestionar. Los cambios de permisos afectan a todos los usuarios del rol. Se protege el acceso total y se impide delegar privilegios superiores o desactivar la cuenta propia. Las identidades se desactivan en vez de eliminarse.
- Los accesos y cambios administrativos se registran en auditoria. Las modificaciones de informes registran nombre e identificador en auditoria_eventos. El técnico del informe y el usuario que lo cierra son independientes.
- Ejecutar python comprobar_gestion.py y python comprobar_edicion.py con la copia de laboratorio. Crean cuentas temporales en transacciones revertidas. Los contadores AUTO_INCREMENT pueden avanzar.

Acceso (local, docs/acceso.png) · Roles (local, docs/roles.png)

qm_v2_historico mantiene SELECT sobre las siete tablas originales. qm_v2_editor usa QM_EDITOR_PASSWORD en .env, puede insertar y actualizar columnas concretas de informes y resultados, consultar catálogos y leer e insertar en auditoria_eventos. No tiene permisos de borrado ni modificación del historial. Los permisos de cierre se describen a continuación.

### Reglas y diferencias respecto a V1

- Un informe por sala y periodo. La fecha determina el mes al crear o cambiar la realización. Un duplicado devuelve un aviso sin sobrescribir. Las fichas importadas mantienen el periodo si la fecha no cambia. Firma opcional desde el primer día del periodo.
- Al crear se copian los puntos de la sala en su orden con OK inicial según V1. Ese valor inicial no acredita revisión. No se crean puntos al consultar. Se impide seleccionar un equipo caducado al crear, sustituir el equipo o cambiar la fecha. Una edición de notas conserva la calibración histórica.
- El estado manual permite OK, MAL y NA. MAL activa la incidencia. Automático aplica las comparaciones estrictas de informe_service.py de V1 cuando hay regla y valor interpretables. Son reglas heredadas para pruebas, sin validación normativa. Solo se evalúa al elegir Automático.
- La escritura bloquea la fila del informe, rechaza cerrados y versiones desactualizadas y guarda en una transacción con su evento. Cada evento registra actor, hora, acción, informe, campos modificados y transiciones por punto. Se indica si cambian valores y notas sin duplicar su contenido. No permite reconstruir versiones completas. Los rechazos no se guardan en la tabla. El control de versiones cubre escrituras desde V2.
- Para verificar, ejecutar python -m unittest -v y, con el laboratorio configurado, python comprobar_edicion.py. El ensayo usa una transacción revertida y puede avanzar los contadores AUTO_INCREMENT.
## Cierre, unidades y PDF Q01QF · 18 de diciembre de 2026

Inicia sesión con los permisos correspondientes y abre una ficha. PDF borrador genera un documento de prueba del estado guardado. Revisar cierre muestra los campos pendientes, las incidencias y las advertencias. Tras confirmar, Descargar PDF recupera el documento archivado. No hay reapertura.

Los permisos de cierre e impresión proceden de Gestión. Los cierres originales se resuelven por identificador de usuario. operadores_v2 solo sirve para resolver nombres históricos del laboratorio. El PDF de una ficha importada se reconstruye con los datos copiados.

Como en V1 se exige técnico, equipo, fecha de realización y firma desde el inicio del mes. Se recalcula la calibración al cerrar. Las incidencias y la caducidad se advierten sin impedir el cierre. Los periodos importados no se reasignan al cerrar. La confirmación requiere la versión revisada. El cierre, autor local, fecha, PDF y eventos de auditoría se guardan en la misma transacción. Si falla el PDF se revierte el cierre. La descarga verifica SHA-256. El archivo no tiene firma electrónica.

Se ha adaptado la plantilla Q01QF de src/Quirofanos/services/pdf_service.py y su logo de Qontrolmed. Los textos extensos pasan a anexo. Las unidades se presentan sin convertir los datos originales. Equipotenciales y protecciones usan mΩ, suelo y resistencia de disparo kΩ, tensiones V o Vcc, fugas µA, corriente de disparo mA y tiempo de disparo ms. Las pruebas cualitativas no llevan unidad. Las reglas son las del laboratorio de V1.

Ejemplo de borrador (local, docs/Q01QF-43.pdf) · Ejemplo cerrado reconstruido (local, docs/Q01QF-50.pdf)
## Catálogos de Quirófanos · 18 de diciembre de 2026

Desde el menú de Quirófanos se accede a cuatro pantallas según los permisos de Gestión. En móvil se despliega el menú encima de la ficha.

| Pantalla | Permiso de V1 | Operaciones |
| --- | --- | --- |
| Salas | quirofanos.quirofanos_editar | Código, nombre, ubicación y hospital |
| Puntos de control | quirofanos.puntos_control_editar | Código, descripción, orden y unidad deducida del código |
| Puntos por sala | quirofanos.qpc_editar | Asignación individual y por rangos E y P, orden y texto específicos |
| Equipos de medida | quirofanos.equipos_medida_editar | Marca, modelo, serie, calibración, caducidad, aviso, observaciones y certificado |

Asignaciones (local, docs/asignaciones.png) · Equipo de medida (local, docs/equipo.png)

Los registros se desactivan y se pueden recuperar con el filtro de inactivos. En Puntos por sala se pueden filtrar los asignados y disponibles. Los rangos añaden códigos existentes y activos. Si falta un código se rechaza el rango completo. El orden inicial procede del catálogo y cada sala conserva su configuración. Para los nuevos informes se utilizan únicamente puntos activos asignados a la sala.

La migración catalogos_v2.sql ya se ejecutó una vez en qontrolmed_v2_pruebas. No repetirla. Las tablas referencia_informe y referencia_punto conservan la identificación de sala, hospital y equipo y los códigos, textos y orden de la revisión. Para los 12 informes anteriores se tomó el catálogo disponible en la fecha de la migración. Cambiar explícitamente el equipo de un informe abierto actualiza sus datos. Los cambios de catálogo generan entradas independientes en auditoria_eventos.

Los dos certificados de V1 solo tenían referencia en la copia. Los archivos adjuntos nuevos se guardan en certificados_v2 en MySQL, con límite de 8 MB, validación de lectura y comprobación SHA-256 al descargar. Los archivos se sustituyen o retiran desde la ficha del equipo. No se accede a rutas de V1 desde el navegador.

Verificación local adicional mediante python comprobar_catalogos.py. Usa cuentas y datos de ensayo con reversión, incluido un PDF de ejemplo. Los identificadores automáticos pueden avanzar.

## Impresos de Quirófanos · 18 de diciembre de 2026

En todos los documentos y presentaciones con logotipo se usa exclusivamente Qontrolmed. Los recursos locales son static/logo.png y static/logo-pdf.png. No tomar logos de hospitales, empresas ni rutas de V1. Los originales archivados se conservan inmutables. Antes de importar PDF externos hay que verificar su marca.

- [Libro Q03QF](http://127.0.0.1:8012/quirofanos/impresos/libro). Acceso con quirofanos.libro_ver o quirofanos.libro_imprimir. Solo el segundo permite descargar. Elegir año, mes final y ubicación, aplicar filtros y marcar salas. Sin marcas se incluye todo el listado. Solo se usan informes cerrados del periodo guardado. Se verifica el SHA-256 de las copias archivadas y se reconstruyen los importados con referencias conservadas. La portada cuenta como página 1 y se omite su número. El índice incluye separadores, meses y resumen, contando también los anexos. El resumen separa las observaciones sin incidencia y deja sin determinar las resoluciones, como en V1.
- [Plantillas Q02QF](http://127.0.0.1:8012/quirofanos/impresos/plantillas). Requiere quirofanos.plantillas_blanco_generar. Una sala descarga PDF y varias descargan un ZIP. Sin selección se incluyen todas las activas del filtro. El anexo contiene la lista completa y ordenada de puntos activos asignados con las denominaciones personalizadas y las unidades. Si una sala carece de puntos activos se detiene el lote y se identifica la sala.
- Ambas descargas requieren sesión y CSRF. Solo se registra auditoría de generación con huella, ámbito e identificadores. No se crean informes ni resultados.

Ejemplos locales de pruebas Q02QF de Q11 (local, docs/Q02QF.pdf) y Q03QF hasta septiembre de 2026 (local, docs/Q03QF.pdf). No distribuir los ejemplos del laboratorio.

Validación con python -B -m unittest -q y python -B comprobar_impresos.py. Este último usa las copias de laboratorio con reversión y comprueba los recuentos del conjunto de diciembre de 2026. Si cambian los cierres hay que revisar dichos recuentos. Los ensayos pueden avanzar identificadores automáticos.


## Selección de salas y presentación de Q02QF

Libro y plantillas muestran un mosaico por ubicación con búsqueda instantánea. Marcar visibles añade las coincidencias a la selección. Borrar selección desmarca también las ocultas. Con búsqueda activa hay que marcar alguna sala para descargar. Sin búsqueda ni selección se incluye todo el ámbito de los filtros aplicados.

**Formatos Q02QF.** Plantilla (predeterminado) genera solo la hoja gráfica. Listado puntos genera la relación completa de puntos y Todo reúne ambos en ese orden. La elección se aplica a cada PDF del ZIP. Si la hoja gráfica no admite todos los puntos, su pie avisa de que se debe descargar el listado.

## Gestión · Centros CECO · 18 de diciembre de 2026

Migración de centros aplicada en las dos copias locales. No volver a ejecutar Actualizar-centros.cmd. El catálogo común es qontrolmed_gestion_pruebas.cecos. La clave permanente idCECOS se vincula mediante quirofanos.id_ceco y usuarios.id_ceco. San Agustín (707) reactivado y vinculado a 43 salas, Mérida (204) a una. El anterior id_hospital queda solo como referencia de origen. Se conserva referencia_informe para los informes anteriores. Usar id_ceco al incorporar equipos de Preventivos, módulo pendiente.

En /gestion/centros se consulta con gestion.centros_ver y se administra con gestion.centros_editar. Se respetan los roles configurados. La cuenta qm_v2_gestion tiene SELECT, INSERT y UPDATE sobre cecos. qm_v2_editor solo puede consultar idCECOS, Proyecto y activo. Los centros inactivos mantienen vínculos previos. Los nuevos requieren código numérico y nombre. Los demás datos de identificación y contacto son opcionales. Validar los perfiles de desarrollo mediante python -B comprobar_centros.py con reversión.

## Intercambio con Android · Quirófanos

Exportar a Android e Importar de Android en el menú de Quirófanos. Permisos quirofanos.android_exportar y quirofanos.android_importar, actualmente superusuario y jp_centros. El CSV del histórico sigue independiente.

- Exportación JSON maxgestq_mov.quirofanos.v1. Seleccionar CECO activo, ubicación y salas. Todas solo marca las de la ubicación actual. Cambiar de filtro borra la selección. Se requiere una sala como mínimo. Se envían las asignaciones y puntos en vigor, sin informes, resultados, logotipos heredados ni cuentas. El campo id_hospital del formato móvil contiene el código CECO.
- Importación JSON de hasta 8 MB y 500 revisiones. Revisar y confirmar. Las altas y sustituciones quedan abiertas, sin firma ni equipo. Se conserva el periodo de campo. Se pueden sustituir los borradores compatibles tras comparar las dos versiones. Se exige correspondencia de sala, asignaciones y puntos completos para las altas. Si la tablet devuelve identificadores antiguos de hospital o puntos reasignados se debe revisar la correspondencia antes de importar.
- Comprobación local python -B comprobar_android.py con reversión. Pendiente verificar el viaje completo con el dispositivo real y una exportación V2 reciente. Revisar posibles variantes de escritura en ubicaciones de UCI y Hemodiálisis del 707 antes de unificarlas.
- **Pendiente de estudio** permitir marcar un CECO como preferente al exportar. Decidir si se configura por usuario o globalmente. Actualmente no se preselecciona ningún centro.

### Resolución de conflictos en la importación Android

Una coincidencia se identifica por sala, año y mes. Por defecto se mantiene el abierto local. Comparar técnico, realización, puntos, mediciones, incidencias, notas, equipo y firma. Se puede aplicar una decisión global y ajustarla informe por informe. Sustituir actualiza el mismo identificador, conserva sus referencias de sala y puntos, retira equipo y firma y reemplaza los datos de trabajo. Se audita con sustituir_android. El historial de eventos no constituye una copia recuperable de las mediciones anteriores.

Los cerrados se omiten y se enumeran en el resumen final. Los abiertos incompatibles se conservan. Se comprueba la versión de cada informe al confirmar y se bloquean los registros durante la operación. Las modificaciones concurrentes se indican para nueva revisión. Un archivo mal formado o una revisión nueva incompleta impiden confirmar el lote. Ensayo con reversión en comprobar_android.py, incluido un lote mixto y cambios entre revisión y confirmación. La prueba VF01 con tablet confirmó la carga del catálogo, la sustitución y conservación de abiertos, las altas y la protección de cerrados.

### Auditoría de Quirófanos

En Gestión → Auditoría de Quirófanos, el permiso `seguridad.auditoria_ver` permite consultar el historial del módulo y filtrar los intercambios con Android. Cada importación confirmada registra un evento de lote en la misma transacción, incluso cuando todos los informes se conservan o están cerrados. Incluye fecha, usuario, huella SHA-256, recuentos y decisiones por CECO, sala, periodo e informe, sin copiar las mediciones. Los eventos individuales de alta y sustitución permanecen en la ficha. Las revisiones previas y los intentos rechazados no generan resúmenes de lote. No se reconstruyen importaciones anteriores.
