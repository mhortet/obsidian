# SRV-MM-01 · Procedimiento técnico de certificados V2

19/12/2026 · Revisión 1 · Preparación local para ensayo Ubuntu. Uso interno de Servidor_MM y Qontrolmed. La aprobación para preparar no habilita ejecución en servidor. No ejecutar con VS01 en curso.

## 1. Estado y separación de funciones

El certificado MySQL actual vence el 3 de febrero de 2027 a las 10:43 UTC. HTTPS vence el 19 de marzo de 2027 a las 20:12 UTC. La CA del piloto vence el 5 de noviembre de 2027 a las 10:43 UTC. Mantener el control de lectura existente mientras no haya sustitución aceptada. Si la nueva jerarquía se retrasa, aplicar la contingencia de enero descrita en docs/Copias-y-certificados-V2.md, sin intentar recrear el piloto.

- Titular y suplente de la raíz, responsable de operación, receptor de avisos y responsable funcional por asignar. Las operaciones de firma raíz requieren custodia física. No copiar nunca la raíz privada al servidor.
- Código de referencia en D:/trabajo/Proyectos/qontrolmed_V2/instalacion/pki. Paquete sin claves en docs/QM2-PKI-ensayo-r1.zip. Comparar su SHA-256 con el registro del proyecto antes de utilizarlo. No confiar solo en una huella incluida en el propio ZIP.
- El programa bloquea cualquier host distinto de qm2.home.arpa y espera el entorno de ensayo. No está listo para ejecutar sobre producción. Para sede se debe revisar DNS, SAN, directorios, cuenta de servicio, configuración local de credenciales, nombres de cuentas y esquemas, respuesta HTTP esperada y acceso de los puestos. No cambiar solo el nombre del archivo.
- Linux objetivo con Python 3.12 en entorno propio, OpenSSL, curl, mysql cliente, systemd y reloj sincronizado. Revisar versiones, soporte y avisos de seguridad antes de instalar. requirements.txt refleja las versiones directas del laboratorio, no un bloqueo completo de dependencias Linux. Preparar ruedas y huellas verificadas, instalar sin conexión desde un conjunto controlado y ejecutar pip check. No compartir el entorno de la web. En el equipo fuera de línea basta cryptography y sus dependencias.
- La emisora en línea tiene capacidad de firma. La raíz limita la profundidad y la emisora contiene restricciones críticas para el subárbol DNS autorizado y la IP 127.0.0.1/32, además del uso de servidor TLS. El perfil del programa emite un único SAN exacto. Los límites de nombre de X.509 no sustituyen al control de acceso a la clave ni restringen por puerto. La confianza de una raíz en un puesto tiene alcance amplio. Acordar si se requieren CA separadas o firma externa antes de autorizar la distribución. No incorporar una CA privada al almacén de equipos ajenos.

## 2. Prueba aislada reproducible

Desde la carpeta del código local ejecutar las pruebas por separado. No ejecutarlas en los directorios de datos del cliente.

```text
python -B test_pki.py
python -B probar_mysql_windows.py
```

La primera prueba negocia TLS en memoria. Comprueba raíz y restricciones, claves, nombres, rechazo de certificados no confiables, umbral y vuelta atrás simulada. La segunda crea y retira un MySQL Windows 8.4 temporal, usa memoria compartida y en la prueba de red solo loopback con puerto aleatorio, credenciales efímeras y transporte seguro. No necesita acceso a las instancias existentes. En esta revisión pasaron 11 pruebas y el ensayo TLS_ROTACION_OK con MySQL 8.4.9 y Connector/Python 9.7.0. Se comparó el certificado recibido, se abrió conexión con los dos modos del conector y se conservó una sesión anterior a la recarga.

En Ubuntu aislado repetir los casos antes del cambio real. Simular certificados a 61 y 60 días mediante material de laboratorio con fecha de emisión anterior. No modificar el reloj de un equipo operativo. Ejercitar permisos, cronología, doble invocación, caída de consulta, error de recarga, reversión y reinicio durante una transición. Verificar que sus registros no contienen secretos.

## 3. Ceremonia inicial en el laboratorio Linux

Los destinos de generación deben estar vacíos y fuera del repositorio. Los ejemplos suponen código revisado en /opt/qm2-pki y entorno /opt/qm2-pki/venv. Ejecutar las operaciones en máquinas distintas. La ruta /media/custodia es ilustrativa. Verificar el montaje cifrado y su identidad para no escribir en el disco equivocado. Nunca conservar la frase en argumentos ni en historial.

**Equipo de custodia desconectado.** Crear una sola raíz por dominio de confianza. Para la prueba crear una raíz de laboratorio que se retirará. Conservar su certificado público y la huella contrastada en un canal independiente.

```bash
cd /opt/qm2-pki
venv/bin/python -E -s -B autoridad.py root /media/custodia/raiz
```

La clave root.key queda cifrada con la frase introducida dos veces. Utilizar una frase larga y exclusiva. Comprobar dos copias protegidas y su recuperación por el sustituto antes de seguir.

**Servidor de laboratorio.** Verificar que no existe instalación previa. Preparar /etc/qm2-pki en un directorio propiedad de root sin escritura de terceros. Permitir solo tránsito hacia los ficheros públicos y el grupo mysql. El comando request crea por sí mismo private con modo 0700.

```bash
cd /opt/qm2-pki
sudo install -d -o root -g root -m 0755 /etc/qm2-pki
sudo install -d -o root -g mysql -m 0750 /etc/qm2-pki/mysql
sudo install -d -o root -g root -m 0700 /etc/qm2-pki/web
sudo venv/bin/python -E -s -B autoridad.py request /etc/qm2-pki/private
```

Trasladar solo issuer.csr al custodio. Comparar SHA-256 del archivo con la salida del generador. No transferir issuer.key. La clave operativa reside sin frase de arranque en el volumen cifrado con permiso 0600 para root. El aislamiento del proceso y la seguridad del servidor son esenciales.

**De nuevo en el equipo desconectado.** Tras confirmar identidad y destino aprobar la solicitud, firmar y registrar serie y huella. El programa no acepta extensiones elegidas por el solicitante.

```bash
cd /opt/qm2-pki
venv/bin/python -E -s -B autoridad.py sign /media/custodia/raiz --csr /media/intercambio/issuer.csr --host qm2.home.arpa
```

Devolver únicamente root.crt e issuer-<serie>.crt. Contrastar huellas con openssl x509 -noout -fingerprint -sha256 y verificar la cadena. Guardar como /etc/qm2-pki/root.crt e issuer.crt con root:root 0644. Crear hostname con la única línea qm2.home.arpa. El material público de una prueba nunca se distribuye a los puestos reales.

## 4. Preparación y primera conmutación

1. Confirmar configuración de ensayo en /etc/qm2/ensayo.env, permisos root 0600 y las tres cuentas locales. Aislar el laboratorio de las bases y secretos del servidor activo. Crear credenciales propias. El comprobador espera asignaciones simples sin comillas, como las del generador de ensayo.
2. En /opt/qm2-pki ejecutar en el laboratorio lo siguiente. El comando prepara versiones sin recargar servicios y rechaza sustituir un current existente. Si solo se completó un perfil, revisar antes de usar prepare mysql o prepare web por separado.

```bash
sudo venv/bin/python -E -s -B renovar.py prepare all
```

3. Comprobar el enlace current relativo a v-<serie> de cada servicio. Cada versión contiene chain.pem con certificado final e intermedia, en ese orden, y key.pem. La raíz se entrega por separado. MySQL utiliza grupo mysql con directorio 0750 y ficheros 0640. Web queda restringida a root. Comprobar también permisos de recorrido sobre directorios superiores y política AppArmor. Autorizar solo lectura de rutas necesarias, sin deshabilitar AppArmor.
4. Custodiar fuera del árbol de despliegue una copia protegida de archivos y configuración activos. Registrar valores de ssl_ca, ssl_cert y ssl_key, versiones y huellas previas. Antes de cambiar el servidor, habilitar en el cliente V2 la confianza anterior y la nueva en /etc/qm2/mysql-ca.pem y comprobar conexión anterior. Revisar consumidores adicionales. No modificar a ciegas las opciones de autenticación de clientes MySQL.
5. Rutas exactas esperadas en el bloque mysqld del archivo de configuración aprobado para la prueba.

```ini
[mysqld]
ssl-ca=/etc/qm2-pki/mysql-ca.pem
ssl-cert=/etc/qm2-pki/mysql/current/chain.pem
ssl-key=/etc/qm2-pki/mysql/current/key.pem
```

El archivo ssl-ca del servidor debe incluir raíz e intermedia, generado por prepare mysql. La prueba con la raíz sola permitió conexión inicial pero falló la recarga con 3888. La ruta de confianza del cliente Python es otra y puede confiar en la raíz si el servidor presenta la intermedia. Verificar los tres valores realmente activos. El primer cambio de rutas requiere aplicarlos en la instancia y en configuración persistente durante una ventana. No asumir que una recarga lee los cambios del archivo de configuración. Si se programa un reinicio de MySQL, comprobar y volver a levantar el servicio dependiente de V2 cuando corresponda.

6. Web. Distribuir la raíz pública verificada y mantener la confianza antigua durante la transición. Mantener el nombre DNS autorizado y el resto de la política Nginx. Ajustar solo las rutas del sitio aprobado.

```nginx
ssl_certificate /etc/qm2-pki/web/current/chain.pem;
ssl_certificate_key /etc/qm2-pki/web/current/key.pem;
```

Ejecutar nginx -t antes de la recarga. Verificar desde la LAN nombre, cadena, acceso, documento y cierre de sesión. El comprobador local requiere también listener 127.0.0.1:443. Una prueba local nunca acredita por sí sola el navegador de sede. Retirar confianza anterior solo después de comprobar clientes y reversión.

## 5. Control diario y activación

El código, su entorno y unidades deben pertenecer a root, sin escritura por la aplicación ni por usuarios ordinarios. No ejecutar código privilegiado desde temporal o desde un directorio de desarrollo modificable. Revisar los campos de salida de systemd y los permisos efectivos del monitor.

```bash
cd /opt/qm2-pki
sudo venv/bin/python -E -s -B renovar.py check all
sudo systemd-analyze verify /opt/qm2-pki/qm2-certificados*.service /opt/qm2-pki/qm2-certificados.timer
```

El control no cambia certificados. Toma un bloqueo exclusivo y comprueba reloj, CA, clave, SAN, cadena, identidad presentada, lectura de perfiles y pantalla de acceso. Emitirá un error si se debe renovar. No funciona sobre los certificados del piloto. Para esos se conserva instalacion/revisar_certificados.sh. Sustituir ese comprobador antes de retirar web.crt.

No activar la automatización hasta probar la notificación externa. La unidad de aviso solo escribe en el diario. Integrar con el canal elegido, comprobar la recepción y añadir detección independiente de falta de ejecución. Acordar la hora y el margen aleatorio con el cliente. El bloqueo requiere un archivo de autorización, que no sustituye al acta.

Solo después de la aceptación correspondiente en la instancia objetivo, con las dos pruebas de control conformes y revisión de rutas, usar las siguientes operaciones de instalación.

```bash
cd /opt/qm2-pki
sudo install -m 0644 qm2-certificados.service qm2-certificados-aviso.service qm2-certificados.timer /etc/systemd/system/
sudo systemctl daemon-reload
sudo install -o root -g root -m 0600 /dev/null /etc/qm2-pki/renovacion.autorizada
sudo systemctl start qm2-certificados.service
sudo systemctl status qm2-certificados.service --no-pager
```

Solo con primer resultado conforme y alerta externa probada se habilita el temporizador.

```bash
sudo systemctl enable --now qm2-certificados.timer
systemctl list-timers qm2-certificados.timer --all
sudo journalctl -u qm2-certificados.service -n 40 --no-pager
```

La unidad se ejecuta diariamente entre las 06:15 y las 06:30 de Madrid más la precisión del temporizador. Persistent recupera una activación omitida. Registrar último éxito por servicio y comprobar el siguiente. Tras un cambio de versión, conservar registros y anterior hasta aceptación. No hay purga automática de claves antiguas. Revisar y retirar versiones obsoletas de manera controlada.

## 6. Reversión, relevo de CA e incidentes

- Detener futuras ejecuciones con systemctl disable --now qm2-certificados.timer y comprobar si hay una operación en curso. No interrumpir una rotación entre cambio de enlace y verificación. Retirar de forma controlada el indicador de autorización para mantenimiento. No exponer claves ni copiar al chat las salidas completas.
- Si falla una recarga ordinaria, el programa intenta recuperar el enlace previo, recargar y verificar. Si falta REVERSION_VERIFICADA tras el intento o hubo apagado, comparar la versión en disco, la presentada por el servicio y la última versión válida. El cambio de enlace es atómico por servicio. La pareja de servicios no se activa como una sola transacción.
- Para recuperación manual comprobar vigencia y clave antes de restaurar. Reponer el enlace relativo previo bajo control de root, sin sobrescribir las versiones. Si se trata del primer cambio, recuperar la configuración original y los archivos protegidos de confianza anteriores. MySQL requiere ALTER INSTANCE RELOAD TLS para nuevas conexiones si las rutas activas permanecen iguales. No usar NO ROLLBACK ON ERROR. Para Nginx validar configuración y recargar. Probar nuevas conexiones y navegador. Certificado caducado o comprometido requiere emisión de emergencia supervisada, nunca rebajar la verificación.
- Relevo de CA. Generar en árbol separado otra clave y solicitud de emisora antes de perder el margen. Firmar fuera de línea y preparar también las dos hojas nuevas. No reemplazar solo issuer.crt ya que el control espera que las hojas correspondan a esa emisora. Si cambia la raíz, distribuir primero la confianza combinada, validar todos los clientes y disponer de reversión. Activar por servicio, verificar ambas rutas y retirar la identidad antigua. Documentar retirada de confianza si hay compromiso y evaluar todos los certificados afectados.
- Cierre. Conservar acta de versión, fecha, huellas públicas, responsable, resultado de pruebas, avisos y próxima revisión. Restaurar los servicios desde una copia aislada antes de declarar recuperación validada.

Referencias de [MySQL TLS](https://dev.mysql.com/doc/refman/8.4/en/using-encrypted-connections.html), [ALTER INSTANCE](https://dev.mysql.com/doc/refman/8.4/en/alter-instance.html), [Nginx HTTPS](https://nginx.org/en/docs/http/configuring_https_servers.html) y [control de Nginx](https://nginx.org/en/docs/control.html).
