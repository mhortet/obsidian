---
title: "Qontrolmed V2 · Plan de ensayo en servidor"
type: register
status: archived
created: 2026-12-19
updated: 2026-12-19
sources: []
tags: [qontrolmed]
review_after:
---

[Índice de evolución](../../00_Indice-Qontrolmed-V2.md) · Copia histórica del 19/12/2026 · Origen `41c1316 / docs/Plan-produccion-V2.md`

# Qontrolmed V2 · Propuesta de puesta en producción

19 de diciembre de 2026 · VF01 cerrada · Pendiente de ensayo en Ubuntu y MySQL

## Paquete de ensayo tras el cierre de VF01

[Instrucciones del paquete de ensayo](Ensayo-a365d5d2.md) · Archivo local `Qontrolmed-V2-ensayo-a365d5d2.zip` · Base Git `vf01` (`a365d5d2fbff505576a37ed36885b8327de0e219`). El ZIP queda fuera de Git por la regla del proyecto. Se conserva en la carpeta docs del proyecto de desarrollo. Extraer fuera del laboratorio. Leer LEEME.md antes de usarlo.

SHA-256 del ZIP de 445 125 bytes

`a09b748ea0c6670e2ea1f7e4e3f08fc56e052be2d80f46de8e8b54abf93c323d`

La variante incorpora la auditoría de importaciones, los filtros sin tildes y los CSV fechados, el aviso de cierre y los tres formatos Q02QF. Se conservaron la configuración de ensayo, los esquemas sin datos y las plantillas de servicio y proxy del ZIP anterior de base `4fcfce35`, que queda como referencia histórica. El parche se aplica a una copia limpia de la etiqueta, nunca a la carpeta app ya adaptada.

El propietario confirma que el servidor contiene las bases previstas para V1. La primera actuación tras la revalidación será comparar sus definiciones con V2 mediante comparar.py. Conservar V1 intacta durante el ensayo. La decisión entre reutilizar una copia compatible o transformar los datos se tomará con ese resultado.

La consulta local de metadatos mostró 6 tablas de Gestión y 13 de Quirófanos. Se conservaron definiciones sin filas ni contadores y permisos de tabla y columna de tres perfiles. Frente a los archivos base homónimos de V1 destacan revision en roles y usuarios, campos de contacto en cecos e id_ceco, revision y revision_puntos en quirofanos. Las migraciones posteriores de V1 podrían cubrir parte de estas diferencias. Verificar también operadores_v2, pdf_cierres, referencia_informe, referencia_punto, certificados_v2 y las auditorías.

En la copia se adaptaron ocho consultas de siete archivos y la referencia de la clave externa de salas a centros del esquema vacío. Por ejemplo, ficha.py leía usuarios de Gestión de pruebas incluso si se cambiaba la conexión de Quirófanos. La variante utiliza una pareja fija de esquemas por entorno y tres cuentas separadas. Incluye configuración HTTPS, cookies seguras y plantillas de servicio y proxy.

Se verificaron los 75 archivos del manifiesto y la correspondencia de la aplicación con el parche aplicado en una copia limpia. Pasaron 40 pruebas en Windows desde la copia extraída con conexiones a MySQL bloqueadas. No se ha ejecutado el SQL ni validado el servicio en Linux. Quedan pendientes las semillas mínimas, la carga de datos, la revisión de permisos efectivos y la restauración. Las tareas siguientes describen el plan completo, incluidas las ya adelantadas en la variante.

## Decisión propuesta

Instalar Gestión y Quirófanos en srv-mm-01 para uso interno desde el navegador del PC. Mantener el intercambio JSON con la tablet sin conexión. Validar primero que estos dos módulos cubren el servicio comprometido. Si se necesita Preventivos desde el primer día, aplazar la sustitución completa. Acordar qué aplicación será responsable de cada registro y evitar la doble escritura.

| Opción | Trabajo específico | Cuándo elegirla |
|---|---|---|
| Ubuntu, entorno Python aislado y systemd | Empaquetar una versión reproducible, configurar servicio y proxy inverso, probar reinicio | Primera elección para una sede y una instancia. Aprovecha MySQL local y conserva su aislamiento. |
| Contenedor para la web y MySQL en el anfitrión | Mantener imágenes y resolver el acceso a MySQL. En una red de contenedor separada, 127.0.0.1 apunta al propio contenedor. Evaluar socket compartido y permisos. | Si la operación ya mantiene contenedores y puede probar actualizaciones y recuperación. |
| Máquina virtual independiente con MySQL propio | Verificar recursos y almacenamiento, mantener otro sistema y sus copias, definir traspaso de datos | Si se exige aislamiento de la instalación anterior o existen incompatibilidades demostradas. |

El acceso remoto es una decisión separada. No activar cloudflared ni SFTPGo por desplegar V2. Si se requiere trabajo fuera de sede, definir usuarios, dispositivos, autenticación adicional, revocación y trazabilidad antes de habilitarlo.

## Qué sabemos

El propietario confirma que el servidor está desconectado. El relevo de Servidor_MM del 21/11 documenta MySQL 8.4 en loopback, trabajos previos de Gestión y ensayos de copia. El relevo de maxgesth documenta una RC de escritorio probada en portátil. Ninguna de esas pruebas acredita la instalación de V2. Quedan por confirmar en sede la red, recursos libres, certificados, servicios activos y recuperación tras apagado.

Fuentes locales en H:\02.Trabajo\obsidian\30 - Proyectos\Servidor_MM\Servidor (AGENTS.md y VF01-seguimiento.md), D:\trabajo\Proyectos\maxgesth (mismos archivos) y el README, relevo y código de V2. El plan no modifica esos proyectos ni autoriza intervenciones.

## Trabajo de aplicación que puede prepararse sin el servidor

1. **Reconstruir las bases.** El README indica que Git carece de las bases y datos iniciales. Obtener de una copia autorizada las definiciones sin filas ni secretos, revisar vistas, claves, índices, procedimientos y permisos. Crear una versión inicial para Gestión y Quirófanos, semillas mínimas de roles, permisos y catálogos y un alta segura del primer administrador. Registrar versiones y probar instalación vacía y actualización por separado. Los scripts migrar_centros.py y catalogos_v2.sql son incrementales. El primero presupone centros concretos. No lanzarlos sobre la sede.
2. **Separar entornos.** Sustituir en acceso.py y repositorio.py las bases fijas qontrolmed_gestion_pruebas y qontrolmed_v2_pruebas. Revisar también SQL cruzado en catalogos.py, cierre.py, impresos.py, intercambio.py y el resto de consultas. Usar identificadores de una lista cerrada. Fallar al arrancar si producción apunta a pruebas. Sacar la configuración del directorio de código y mantener independientes los perfiles de Gestión, edición e histórico. Documentar privilegios por operación, incluidos los cruces de esquemas. Reservar cambios de estructura a una identidad de migración.
3. **Adaptar la web.** En rutas_edicion.py admitir el nombre interno acordado, retirar testserver en producción y activar Secure en la cookie conservando HttpOnly, SameSite y caducidad. Mantener CSRF. Verificar intentos de acceso, revocación y permisos por centro con dos usuarios. Revisar la exposición de /openapi.json en main.py. Limitar tamaño de importaciones y evitar contenido de informes o tokens en logs.
4. **Preparar Ubuntu.** Fijar versiones de Python y dependencias probadas. Construir un paquete con plantillas, estáticos y fuentes Vera que usa plantilla_q01.py. Excluir .env, ejemplos de campo y evidencias. Probar desde el directorio real del servicio con usuario sin privilegios. Comparar nombres exactos de tablas con el DDL en Linux y validar acentos, fechas, decimales y PDF. La revisión de código no demuestra incompatibilidad de mayúsculas.
5. **Probar el flujo real.** Incorporar las incidencias del guion de 45 pasos cuando termine la verificación. Repetir con datos ficticios en Ubuntu la edición concurrente, importación duplicada, sustitución autorizada, cierre durante revisión, inmutabilidad del PDF cerrado, CSV, impresos y auditoría. Verificar que un reinicio obliga a autenticarse y permite comprobar el Histórico antes de repetir una operación.

## Ensayo en sede y puesta en marcha

| Orden y responsable | Actuación | Evidencia para avanzar |
|---|---|---|
| 1 · Servidor_MM | Al reconectar, inventario de solo lectura de arranque, discos y cifrado, espacio, reloj, red, UFW, puertos, proxy existente, MySQL, copias y alertas | Estado fechado, capacidad disponible, nombre DNS y responsable de desbloqueo tras reinicio |
| 2 · Aplicación y responsable funcional | Comparar en copia los esquemas existentes con V2. Decidir arranque vacío o importación selectiva de centros, usuarios, equipos e informes | Mapa de IDs, roles y diferencias. Recuentos conciliados, cero referencias rotas y PDF cerrados verificados por hash. No copiar cuentas de prueba |
| 3 · Servidor_MM, con plan aprobado | Crear servicio dedicado, directorios de versiones y configuración protegida. Navegador → HTTPS interno 443 → proxy → Uvicorn 127.0.0.1:8012 → MySQL 127.0.0.1:3306. Validar antes que los puertos estén libres o integrados | Certificado confiable en puestos, renovación probada, cabeceras reenviadas solo desde el proxy, acceso limitado a redes autorizadas y puertos internos inaccesibles desde otro puesto |
| 4 · Ambos | Arrancar un solo proceso por las sesiones en memoria de acceso.py. Medir carga simultánea de consultas, importaciones y PDF. Ensayar fallo de MySQL, reinicio y recuperación | Tiempos aceptados por los usuarios, alertas operativas y ausencia de escrituras duplicadas. Antes de escalar, externalizar sesiones y revisar cualquier otro estado en memoria |
| 5 · Operación | Acordar pérdida de datos y tiempo de parada admisibles. Copia coherente de ambos esquemas, documentos persistentes, configuración y versión. Mantener copia cifrada independiente y claves recuperables por separado | Restauración aislada cronometrada con inicio de sesión, permisos, auditoría, recuentos y apertura de informes. Un ensayo local de restic no acredita esta recuperación |
| 6 · Responsable funcional | Aprobar ventana, suspender escrituras de origen, copiar, migrar y conciliar. Abrir primero a usuarios designados y después al resto | Acta de aceptación, versión identificada, soporte asignado y revisión de la primera copia posterior |

### Cuándo detenerse y cómo volver

Ante diferencias de datos, permisos indebidos, documentos alterados o restauración fallida, bloquear escrituras y conservar evidencia. Antes de aceptar altas reales, retirar la ruta web nueva y volver al origen intacto. Si ya hubo operaciones reales, preservar primero el estado nuevo y reconciliar los cambios. Volver al paquete anterior solo con esquema compatible. Si hace falta restaurar, hacerlo en bases separadas, validar y conmutar con autorización. No sobrescribir informes posteriores al corte.

## Prioridad de planificación

El mayor trabajo incierto es reconstruir y conciliar los dos esquemas. El primer entregable técnico debería ser una instalación limpia en Ubuntu con datos sintéticos y una segunda ejecución que conserve los datos. Estimar la migración definitiva después de conocer el volumen, la calidad de los históricos y las incidencias de campo. La opción de arranque vacío reduce el trabajo de conversión si se conserva un histórico consultable y el responsable lo acepta.

Referencias técnicas para el ensayo de [nombres de tablas en MySQL](https://dev.mysql.com/doc/refman/8.4/en/identifier-case-sensitivity.html), [proxy y procesos de Uvicorn](https://www.uvicorn.org/settings/) y [cookies de Starlette](https://www.starlette.io/responses/).
