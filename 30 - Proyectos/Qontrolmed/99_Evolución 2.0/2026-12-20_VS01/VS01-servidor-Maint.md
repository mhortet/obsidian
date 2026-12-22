---
title: "Servidor de Maint Medical · Alcance y comprobaciones"
type: project
status: active
created: 2026-12-20
updated: 2026-12-21
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# Servidor de Maint Medical · Alcance y comprobaciones

20/12/2026 · Requisitos de Maxi al [cerrar VS01](VS01-balance-2026-12-20.md). Revisión inicial de solo lectura. Mantenimiento posterior en [S01](../2026-12-20_S01/S01-balance-2026-12-20.md). El acceso remoto forma parte de la entrega. Faltan la configuración de sede y las pruebas de aceptación.

## Decisiones para S01 y S02

- **Acceso documental.** Exclusivamente por navegador en LAN y en remoto. SFTPGo WebClient será la interfaz de usuario. No se requiere unidad compartida de Windows.
- **S02 · Decisión del 21/12/2026.** Solo Qontrolmed. Generar una copia diaria y conservar las tres últimas válidas en una carpeta protegida. El superusuario verá el aviso de éxito o fallo al abrir la aplicación y podrá descargar manualmente las copias por navegador. Se excluyen el repositorio documental y las demás bases del servidor.
- [S02 instalado y probado en ensayo](../2026-12-21_S02/S02-balance-2026-12-21.md). Aviso y descarga confirmados. Restauración verificada en Ubuntu y Windows. Pendientes primera ejecución automática, cuarta fecha y custodia definitiva.

## Servicios y acceso

| Servicio | Objetivo | Estado comprobado y criterio de aceptación |
|---|---|---|
| Documentos | Subir y descargar en la LAN y desde fuera por Cloudflare Tunnel | [S04 validado en LAN](../2026-12-21_S04/S04-intercambio-MaintMedical.md) el 21/12/2026. SFTPGo 2.8.0 activo. Pendientes reinicio de Ubuntu, cuentas de Maint y acceso remoto. |
| Qontrolmed | LAN y acceso remoto por el mismo túnel que documentos, con tres sesiones simultáneas en total | Nginx y ensayo activos. Acceso HTTPS 200 desde el PC. [S03](../2026-12-21_S03/S03-balance-2026-12-21.md) activo en ensayo. Cuarta sesión rechazada en LAN, administrador incluido en el cupo. Pendientes una hora real y prueba mixta con túnel. |
| Administración | Maxi debe poder administrar Ubuntu y MySQL completamente desde fuera de sede | SSH activo. MySQL escucha solo en 127.0.0.1. Hay antecedentes de Workbench por SSH en LAN. Falta validar en remoto acceso SSH con elevación y cuenta administrativa de base de datos con los permisos requeridos. Codex podría asistir desde el puesto autorizado de Maxi durante una sesión, sin cuenta compartida ni acceso autónomo. |

**Diseño propuesto.** Dos nombres y políticas de acceso independientes sobre un túnel cloudflared. El servicio está inactivo y enmascarado. Usar autenticación multifactor y probar revocación. Acceso directo local por DNS y HTTPS de sede incluso con Internet desconectado. Comprobar certificados y nombres permitidos por la aplicación. Para administración, valorar ruta privada de Cloudflare One Client en el PC autorizado y SSH con clave. Workbench por TCP/IP sobre SSH, con MySQL local al servidor. Evitar publicar MySQL o el panel administrativo. Validar desde una red externa distinta. El método administrativo queda por acordar.

## Orden de trabajo propuesto

1. Acordar red, DNS, dominio, responsables, destinatarios, permisos y acceso de recuperación por consola. Confirmar destino independiente de copias y objetivos de pérdida de datos y tiempo de recuperación.
2. Actualizar respaldo de aplicación, bases, configuración, certificados y documentos. Probar la restauración aislada y conservar claves recuperables por separado.
3. Revisar actualizaciones, cortafuegos, arranque de SSH y certificados. Reinicio asistido y arranque de servicios comprobados en S01. Queda acordar el desbloqueo LUKS en sede y probar la LAN sin Internet.
4. Continuar [S07](../2026-12-21_S07/S07-mantenimiento.md) y mantener S03 en un solo proceso. Configurar el túnel de sede y el acceso administrativo. Probar ambos portales, Workbench, límites, caída de conexión y revocación. Configurar supervisión, renovación y alertas.
5. Tras la fase Android, prueba integral, limpieza controlada de datos ficticios y aceptación de Maint Medical. Conservar los maestros y realizar copia final. Ver [pendientes y limpieza](VS01-pendientes.md).

## Referencias

Revisión de servicios, puertos y acceso HTTPS del 20/12/2026. Antecedentes en la auditoría del repositorio y en Servidor_MM, runbook de SFTPGo y relevo. La revisión no acredita acceso desde Internet ni recuperación integral.

[Aplicaciones publicadas en Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/routing-to-tunnel/) · [Cloudflare One Client](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/) · [Workbench por SSH](https://dev.mysql.com/doc/workbench/en/wb-mysql-connections-methods-ssh.html)

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md)

Cierre de VS01 · Fuente `docs/VS01-servidor-Maint.md` · Git documental `e29b703593390d2baf0b710c7e26cae3abc56a25`.

Actualización S01 · Git `82acc1fda3e20b5eda98b25060562e90a0ceb3a7`.

Actualización S03 y S02 · Git `8e985d0`.

Implantación S02 · Git `af05c78`.

S04 y S07 · Git `f778036`.
