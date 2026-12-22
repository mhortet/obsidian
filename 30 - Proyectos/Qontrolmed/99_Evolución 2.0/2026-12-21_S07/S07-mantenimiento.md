---
title: "S07 · Mantenimiento y supervisión del servidor"
type: project
status: active
created: 2026-12-21
updated: 2026-12-21
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# S07 · Mantenimiento y supervisión del servidor

21/12/2026 · Revisión inicial de srv-mm-01 en lectura. No se han instalado paquetes, cambiado certificados ni reiniciado servicios en esta fase.

## Prioridad de renovación

| Servicio | Vencimiento UTC | Verificación |
|---|---|---|
| MySQL | 03/02/2027 10:43 | Cadena y dirección 127.0.0.1 válidas. Aviso a 45 días |
| Qontrolmed | 19/03/2027 20:12 | qm2.home.arpa, HTTPS 200 desde el PC |
| Documentos | 21/03/2027 09:09 | documentos.home.arpa, HTTPS 200 desde el PC |
| Autoridad MySQL | 05/11/2027 10:43 | Certificado de confianza de la aplicación |

El servidor MySQL exige transporte seguro y escucha solo en 127.0.0.1:3306. Su certificado incluye srv-mm-01, 127.0.0.1 y 192.168.1.31. Antes de renovarlo, comprobar la custodia de la autoridad emisora y conservar la configuración actual. Ensayar primero fuera del servicio. Validar la cadena, identidad y acceso desde Qontrolmed y Workbench. Conservar la pareja anterior para revertir. No debilitar la validación TLS.

## Inventario y actualización

El catálogo APT local propone pasar de MySQL 8.4.11 a 8.4.13.1. La simulación afecta a ocho paquetes sin altas ni retiradas. Cloudflared 2026.10.7 tiene candidato 2026.12.2 y sigue inactivo. Tratarlo por separado con S06.

- 14 esquemas de usuario y 121 tablas InnoDB. Sin vistas, rutinas, disparadores ni eventos en esos esquemas. 11 cuentas del servidor, incluidas las internas.
- Una relación declarada entre esquemas. El esquema de instalación recoge fk_sala_ceco de Quirófanos a Gestión. El inventario confirma las tablas y la columna de origen. S02 cubre solo las dos bases de ensayo. No cubre las otras doce ni reconstruye la instancia.
- Espacio disponible aproximado de 80 GB en raíz, 62 GB en el volumen de MySQL y 217 GB en documentos. No se detectaron unidades fallidas. Smartmontools activo y habilitado. No se ha comprobado la recepción de avisos de disco.

## Control probado

Desde la raíz del proyecto, ejecutar en PowerShell con la conexión SSH de ensayo ya validada.

```powershell
Get-Content -Raw instalacion/s07/comprobar_ensayo.sh | ssh -o HostKeyAlias=192.168.1.30 -i "$HOME/.ssh/id_ed25519_srv_mm" vicente@192.168.1.31 'bash -s -- 45'
```

El control valida cuatro certificados y seis unidades sin instalar nada. Código 0 sin avisos, 1 por plazo, 2 por fallo. Resultado real con 45 días, código 1 solo por MySQL. Con 30 días, código 0. No hay programación ni aviso automático implantado por S07. Revisar IP, nombres y certificados de confianza al cambiar de sede.

## Siguiente intervención propuesta

1. Autorizar por separado el respaldo completo y el ensayo de restauración. Inventariar dependencias y permisos sin publicar datos. Conservar cifrados datos, configuración, material de recuperación y versión previa fuera del servidor, con acceso restringido.
2. Restaurar aislado y comparar inventario, permisos, integridad de datos y PDF. Probar renovación MySQL con la CA disponible. Si falta material de recuperación, detener la intervención antes de cambiar el servicio.
3. Reservar ventana para cada cambio. La actualización puede interrumpir MySQL y Qontrolmed. Aceptar solo con servicios activos, TLS verificado, acceso local, prueba funcional y copia S02 operativa. Si falla, recuperar la versión anterior con su copia probada en un entorno limpio.
4. Acordar destinatario y canal para vencimientos, indisponibilidad, espacio y errores de copia. Probar un aviso y su recuperación antes de dar por operativa la supervisión.

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Fuente `docs/S07-mantenimiento.md` · Git `f778036`.

## Inventario por base · 21/12/2026

Consulta de metadatos en srv-mm-01. No se consultaron filas de negocio. El espacio es una estimación InnoDB de datos e índices en KiB.

| Base | Tablas | KiB | Función |
|---|---:|---:|---|
| `qm2_ensayo_gestion` | 6 | 288 | V2. Usuarios, roles, permisos, CECO y auditoría. Incluida en S02. |
| `qm2_ensayo_quirofanos` | 15 | 448 | V2. Salas, informes, mediciones, certificados y PDF. Incluida en S02. |
| `gestion` | 13 | 784 | Gestión anterior. Usuarios, CECO, equipos, compras y proveedores. |
| `preventivos` | 10 | 720 | Preventivos anterior. Inventario GMAO, campañas, plantillas e informes. |
| `quirofanos` | 8 | 288 | Quirófanos anterior. Hospitales, salas, mediciones e historial de migraciones. |
| `piloto_mm_gestion` | 13 | 784 | Piloto de Gestión. Referencia anterior a V2. |
| `piloto_mm_restore_gestion` | 1 | 16 | Restauración de conectividad de Gestión. Solo prueba_conexion. |
| `piloto_mm_restore_func3_gestion` | 14 | 800 | Restauración funcional de Gestión del 05/11/2026, con prueba_conexion. |
| `piloto_mm_preventivos` | 10 | 720 | Piloto de Preventivos. Referencia anterior a V2. |
| `piloto_mm_restore_preventivos` | 1 | 16 | Restauración de conectividad de Preventivos. Solo prueba_conexion. |
| `piloto_mm_restore_func3_preventivos` | 14 | 496 | Restauración funcional de Preventivos del 05/11/2026, con prueba_conexion. |
| `piloto_mm_quirofanos` | 7 | 256 | Piloto de Quirófanos. Referencia anterior a V2. |
| `piloto_mm_restore_quirofanos` | 1 | 16 | Restauración de conectividad de Quirófanos. Solo prueba_conexion. |
| `piloto_mm_restore_func3_quirofanos` | 8 | 272 | Restauración funcional de Quirófanos del 05/11/2026, con prueba_conexion. |

La única clave externa entre esquemas enlaza qm2_ensayo_quirofanos.quirofanos.id_ceco con qm2_ensayo_gestion.cecos. Preservar el par. Otras dependencias pueden estar en el código o en procesos externos.

Las seis restauraciones son candidatas a retirada tras copia completa, restauración independiente y aprobación expresa. El acta del 05/11 confirma el origen de las tres func3. La de Preventivos conserva centros, clientes y equipos_medida, ausentes como tablas en preventivos. No asumir equivalencia por nombre o por número de tablas. Conservar los tres originales anteriores y los tres del piloto hasta comparar contenido, permisos y consumidores. No se autorizó ninguna eliminación.

### Cuentas

Qontrolmed administra las personas en Gestión. SFTPGo usa su propio SQLite y los permisos del portal. Las 11 cuentas del motor MySQL incluyen tres técnicas V2, tres internas bloqueadas, root y otras cuatro, dos bloqueadas. No se necesitan cuentas MySQL por técnico. Usar identificadores personales coherentes y gestionar altas y bajas en ambos servicios mientras no haya identidad centralizada.

Inventario · Git `fb9cbd9`.

## S07-02 · Copia y restauración de las 14 bases · 21/12/2026

Copia lógica en una transacción de MySQL 8.4.11. Se comprobó que los inventarios previos y posteriores coincidían. Se conservan dos ejemplares cifrados de S07-14-20261221.enc, fuera de la rotación S02.

- Servidor en /var/backups/S07-14-20261221.enc.
- PC en C:/Users/Maxi/Qontrolmed-Respaldos/S07-14-20261221.enc.
- 708940 bytes. SHA-256 `ee4d9c51d6cbe4a4e0b2988c3dbd3d589b5a8d8fda1bd0672375671f5189f6d0` verificado en ambos destinos.
- Fernet con clave de ensayo S02. El PC requiere el archivo de clave DPAPI de S02 y el perfil Windows de Maxi. Preservarlos. El paquete contiene bases.sql e inventario.json. No exponerlos en el portal ni en Git.

Se restauró el ejemplar del PC en MySQL 8.4.9 temporal por memoria compartida, sin TCP. Coincidieron 14 bases, 121 tablas, 2275 filas por recuentos y huellas de contenido, 918 columnas, 430 registros de columnas de índice y el inventario de claves. Los dos PDF de cierre de V2 coincidieron con sus huellas. Se puede repetir la verificación desde la raíz con `python -B instalacion/s07/copia14.py check`.

La copia incluye usuarios de las aplicaciones guardados en esas bases. Excluye el esquema de sistema mysql, cuentas y privilegios del motor, configuración, claves TLS y documentos SFTPGo. No constituye una recuperación del servidor completo.

**Pausa solicitada.** Sin bajas, limpieza, actualizaciones ni renovaciones. Al retomar, revisar la recuperación de cuentas y configuración antes de cualquier intervención sobre MySQL. Mantener los 14 esquemas y ambos ejemplares.

Git `43ddd72`.
