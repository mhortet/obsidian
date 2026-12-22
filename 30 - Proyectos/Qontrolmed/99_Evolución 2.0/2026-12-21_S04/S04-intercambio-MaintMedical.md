---
title: "S04 · Intercambio de trabajos de campo · 21/12/2026"
type: project
status: active
created: 2026-12-21
updated: 2026-12-21
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# S04 · Intercambio de trabajos de campo · 21/12/2026

**Validado por Maxi en LAN el 21/12/2026.** Aceptación funcional del intercambio de archivos por navegador con cuentas de ensayo. Quedan fuera el arranque tras reiniciar Ubuntu, los usuarios definitivos de Maint y el acceso remoto de S06.

Se creó /srv/compartido/repositorio/MaintMedical con propietario sftpgo y modo 0700. Los técnicos accederán por navegador mediante cuentas individuales con la misma raíz. Organizar por temas, sin cuotas personales acordadas ni copias S02. Conservar los originales fuera del portal. En oficina se prevé usuario y contraseña. El acceso remoto queda aparte.

## Prueba aislada en srv-mm-01

SFTPGo 2.7.6, SQLite temporal y escucha en 127.0.0.1:19841. Prueba reproducible en instalacion/documentos/probar_s04.py. Solo ejecutar contra una carpeta vacía y con el puerto libre. La prueba arranca WebClient y usa la API local temporal para comprobar los permisos. Los permisos Linux protegen el directorio, mientras SFTPGo distingue a los usuarios.

- Dos técnicos con list, download, upload y create_dirs. Uno creó la subcarpeta y subió un archivo. Otro descargó el contenido idéntico. Ambos recibieron HTTP 403 al sobrescribir, renombrar o borrar el archivo y al borrar la carpeta. Se bloqueó la sustitución para evitar pérdida de originales. Usar otro nombre para versiones sucesivas.
- El responsable documental recibió además delete y retiró el archivo y su carpeta. Sin administración de cuentas. Enlaces compartidos deshabilitados en estos perfiles.
- Se comprobó que la carpeta quedó vacía y que los puertos de prueba quedaron cerrados. No se modificaron cuentas del piloto ni se publicó el portal. Para revertir, dejar la carpeta aislada y retirar solo si sigue vacía y se autoriza.

## Portal LAN operativo · 21/12/2026

SFTPGo Community actualizado de 2.7.6-1 a 2.8.0-1 con paquete APT verificado. El servicio está habilitado al arranque. WebClient escucha en 127.0.0.1:18080. Nginx atiende https://documentos.home.arpa en 192.168.1.31:443 y permite 192.168.1.0/24. WebAdmin y API cerrados. Túnel inactivo. Configuración separada en /etc/sftpgo-s04 y /var/lib/sftpgo-s04. El piloto previo no da acceso al portal nuevo.

En el PC de Maxi se añadió la entrada hosts y el certificado de servidor en CurrentUser/Root. Caduca el 21/03/2027. Para otros equipos autorizados se requiere resolución local y confianza en el certificado. Huella SHA-256 `8C009604FF3A1C4545F1DA87DEAE24C0D54FC53F1FF7370B3D4AFB112A924D48`.

- Usuarios de ensayo campo04a y campo04b. Responsable de borrado responsable04. Acceso con contraseña, sin segundo factor obligatorio en LAN. Límite inicial de ensayo de 1 GiB por fichero. Sin cuotas personales ni copia documental automatizada.
- Ejecutar instalacion/documentos/Usuarios-ensayo.ps1 con el usuario Windows autorizado. Las claves están protegidas con DPAPI en el perfil local, fuera del repositorio. La cuenta interna control04 no es un usuario de archivos.
- Pruebas de Edge con tres sesiones. Subida HTTP 201, descarga idéntica por otro usuario y retirada del fichero ficticio solo por el responsable. Los dos técnicos carecían del control de borrado. Ambos portales devolvieron 200 desde el PC y las rutas de administración y API devolvieron 404.
- El primer intento se detuvo por un 403 al verificar Qontrolmed desde la IP del servidor. Se retiró la publicación y se reanudó verificando Qontrolmed por loopback, sin alterar sus políticas. El instalador corregido y la reanudación requieren los artefactos de ensayo. No repetir sobre la instalación activa.

## Reversión y pendientes

Respaldo restringido en /var/backups/s04-pre-28 con piloto.tar, SHA256SUMS y paquete reconstruido de 2.7.6. Se verificaron el contenido del tar y las huellas. La reconstrucción avisó sobre la redirección de /lib de Ubuntu. No se ha ensayado una reinstalación. Para retirar el portal, preservar los documentos nuevos, retirar solo documentos-s04.conf, comprobar nginx -t y recargar Nginx. Deshabilitar y detener SFTPGo. Para volver al piloto verificar antes el paquete y el respaldo, retirar el ajuste 20-maint.conf y recuperar solo los elementos anteriores necesarios. En Windows retirar únicamente la línea S04 y el certificado de huella verificada.

Falta comprobar el arranque tras reiniciar Ubuntu. Antes de entregar, sustituir las cuentas de prueba, configurar DNS y confianza de sede, y acordar responsable de altas y bajas. Pedir nombre, identificador único y permiso de borrado. Correo solo para recuperación o acceso remoto. No solicitar contraseñas.

## Transferencias en LAN · 21/12/2026

Prueba por HTTPS en Edge sobre Ethernet de 100 Mbps. Se usaron exclusivamente archivos sintéticos dentro de S04-LAN-44633458.

- Arrastrar una carpeta a la zona de carga y esperar a que aparezcan los archivos antes de enviar. Cuatro respuestas HTTP 201. La carpeta incluía un AVI de 131,8 MiB, nombres con tildes y dos Notas.txt en rutas distintas.
- Otro técnico descargó la carpeta en ZIP. Las cuatro rutas y las cuatro huellas SHA-256 coincidieron. Las carpetas vacías no se transfieren por arrastre en esta prueba. Si interesa conservarlas, crear la carpeta en el portal o comprimir previamente el árbol en un ZIP.
- Archivo binario de 1.073.741.824 bytes, justo el límite configurado. Subida en 91 s y descarga por otro técnico en 92 s. SHA-256 idéntico `0361469c0148afe48f7902beb0d6109ed980d036ba021bc7817491af77c2ce42`. No se evaluó el túnel remoto.
- El responsable retiró la carpeta tras validar el listado. Se retiraron también los archivos temporales del PC. No se modificaron otros trabajos.

## Cabecera MaintMedical · 21/12/2026

Se configuraron name y short_name del WebClient con MaintMedical. Edge confirmó el texto de identificación, la cabecera interior y el título tras entrar con campo04a. Solo se reinició SFTPGo. La configuración previa queda protegida en /var/backups/s04-pre-28/antes-marca.json. El script de marca evita sobrescribir ese respaldo.

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Fuente `docs/S04-intercambio-MaintMedical.md` · Git `f778036`.
