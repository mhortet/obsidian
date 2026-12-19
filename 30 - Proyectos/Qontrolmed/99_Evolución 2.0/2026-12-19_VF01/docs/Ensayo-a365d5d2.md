---
title: "Qontrolmed V2 · Instrucciones del paquete de ensayo"
type: register
status: archived
created: 2026-12-19
updated: 2026-12-19
sources: []
tags: [qontrolmed]
review_after:
---

[Índice de evolución](../../00_Indice-Qontrolmed-V2.md) · Copia histórica del 19/12/2026 · Origen `Qontrolmed-V2-ensayo-a365d5d2.zip / LEEME.md`

# Preparación aislada de Qontrolmed V2 · 19/12/2026 · VF01

Base Git a365d5d2fbff505576a37ed36885b8327de0e219. Variante de ensayo sin datos, claves ni servidor instalado. No sustituir el laboratorio, no extraer dentro de la aplicación activa y no ejecutar SQL en la instancia de campo o V1.

## Revisión posterior al trabajo de campo

1. La versión vf01 incorpora los cambios de campo. Revisar servidor.patch contra esa etiqueta en una copia aislada. El parche incluye el código de servidor, las plantillas y las pruebas HTTPS. La carpeta app ya incorpora esos cambios y contiene también las pruebas adaptadas a HTTPS. La variante sustituye la configuración local. No aplicar el parche sobre el laboratorio activo.
2. En un directorio aislado verificar con sha256sum -c SHA256SUMS. Crear un entorno Python nuevo, instalar app/requirements.txt y ejecutar python -B validar.py desde app. El guion asigna valores ficticios al proceso y bloquea mysql.connector.connect durante la batería. Las versiones directas de Windows son una referencia. Validar y fijar las dependencias completas en Ubuntu antes de distribuir.
3. Tras revalidar el servidor y con una cuenta autorizada de lectura, ejecutar localmente python comparar.py --gestion NOMBRE_GESTION --quirofanos NOMBRE_QUIROFANOS --usuario CUENTA. Solicita contraseña en terminal. Solo usa SHOW CREATE TABLE de las 19 tablas esperadas. Devuelve 0 si coinciden, 1 si hay diferencias o fallo. Revisar siempre la salida. Ignora contadores y normaliza referencias cruzadas. Las versiones de MySQL pueden cambiar el formato. No comprueba tablas extra, vistas, disparadores, rutinas, permisos, datos ni equivalencias de IDs.
4. En una instancia MySQL 8.4 desechable y vacía, revisar esquema-ensayo.sql antes de cargarlo sin --force. La definición procede de tablas visibles a las cuentas de V2 y conserva las codificaciones observadas. No incluye filas ni usuarios. Un error DDL puede dejar objetos parciales. Desechar la instancia de ensayo si falla. Revisar permisos.sql antes de conceder privilegios. Solo recoge permisos explícitos de tabla y columna, adaptados a tres cuentas nuevas que deben aprovisionarse por separado. Sin privilegios globales ni de administración.
5. Preparar datos sintéticos, administrador y permisos funcionales antes de probar el acceso. Acordar cómo se importan los datos de V1 y verificar los vínculos de técnicos, centros, informes y PDF. No ejecutar los scripts incrementales del laboratorio. Comparar ambos esquemas de ensayo y probar permisos positivos y negativos, cierre, reapertura de sesión, descarga, duplicados, restauración y procedimiento de vuelta.
6. Las plantillas son para revisión de Servidor_MM. Sustituir marcadores, preparar usuario sin privilegios, entorno virtual, certificados y archivo de entorno protegido fuera del código. Usar contraseñas independientes. Confirmar puerto, nombre de unidad MySQL y política de red. Validar nginx -t y systemd-analyze verify sobre los archivos definitivos antes de habilitar servicios. Solo el proxy local debe llegar a Uvicorn. Un único proceso conserva las sesiones en memoria. Limitar HTTPS a los puestos autorizados.
7. El perfil produccion seleccionaría qm2_produccion_gestion y qm2_produccion_quirofanos y cuentas qm2_produccion con sufijos _gestion, _editor e _historico. No hay script de producción. Revisar esta convención antes de adoptar. Los nombres de V1 quedan fuera de las escrituras. No habilitar producción hasta completar ensayo, conciliación y recuperación.
