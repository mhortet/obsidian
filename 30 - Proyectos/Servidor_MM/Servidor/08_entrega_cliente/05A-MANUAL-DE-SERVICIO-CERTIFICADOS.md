# Manual de servicio · Certificados

**Qontrolmed V2 · Servidor_MM · 19/12/2026 · Edición 1**

## 01 · Qué está funcionando hoy

**Estado al cierre de esta edición.** Los certificados del piloto continúan en servicio. La automatización está preparada en el proyecto y pendiente de ensayo en Ubuntu. No hay renovación automática ni avisos externos activos. El responsable técnico debe supervisar las fechas hasta que se acredite la puesta en marcha.

| Conexión | Qué comprueba | Próximo vencimiento en Madrid |
|---|---|---|
| Navegador → Nginx | El navegador reconoce el sitio del servidor. En el ensayo se confía en un certificado concreto de qm2.home.arpa. | 19 de marzo de 2027, 21:12 |
| Qontrolmed → MySQL | La aplicación comprueba la identidad de la base de datos en 127.0.0.1. El certificado del piloto se emitió el 05/11/2026 por 90 días. | **3 de febrero de 2027, 11:43** |
| Autoridad de MySQL | La aplicación usa una copia pública de la autoridad que firmó el certificado de MySQL. | 5 de noviembre de 2027, 11:43 |

**Primera intervención propuesta para enero de 2027.** Si la infraestructura nueva no ha pasado las pruebas a tiempo, renovar el certificado MySQL con la autoridad anterior mientras siga siendo válida, esté disponible y su custodia sea fiable. Verificarlo antes del vencimiento. No retrasar la intervención por el traslado ni por el proyecto de acceso remoto.

### Qué debe saber el usuario

- La contraseña de Qontrolmed identifica al usuario. El certificado identifica al servicio. Renovarlo no cambia la contraseña de acceso ni las credenciales de la base de datos.
- Un aviso en el navegador afecta al acceso web. Si la página abre pero fallan el inicio de sesión o las consultas, también puede fallar la conexión interna a MySQL. Un síntoma idéntico puede tener otras causas.
- Si aparece una advertencia, detenerse y anotar hora, nombre del sitio, operación y texto sin contraseñas ni datos personales. No aceptar excepciones, instalar certificados recibidos por correo ni reenviar la operación a ciegas.
- Si falla una importación o un cierre, guardar el original de trabajo y comprobar con el técnico si la operación quedó registrada antes de repetirla.

Este procedimiento cubre la web interna y MySQL. Los certificados de Cloudflare, SFTPGo y de calibración de equipos tienen usos y ciclos de vida distintos. Ninguno se sustituye mediante esta automatización.

## 02 · Infraestructura prevista y custodia

**Modelo propuesto.** Una autoridad raíz fuera de línea firma una autoridad intermedia. Esta última emite dos certificados de servicio con claves diferentes. Antes de confiar en la raíz deben aprobarse su custodia, las identidades de sede y el alcance de los equipos que la aceptarán.

| Elemento | Vigencia de diseño | Custodia y relevo |
|---|---|---|
| Autoridad raíz | 3.650 días, unos diez años | Clave cifrada fuera del servidor y sin conexión habitual. Custodio y sustituto identificados. Relevo manual. |
| Autoridad intermedia | 1.825 días, unos cinco años | Clave en el servidor bajo control de root, sin acceso de los procesos web o MySQL. Firma de servicios TLS, sin delegar otra autoridad. Relevo manual. |
| Servicio de base de datos | 730 días | Identidad IP 127.0.0.1. Solo MySQL necesita leer su clave privada. El certificado identifica al servidor en la conexión local de V2. |
| Servicio web | 365 días | Nombre DNS interno validado. La clave la lee el proceso principal de Nginx. Distribuir solo la confianza pública a los puestos autorizados. |

### Cómo interpretar los plazos

La renovación se intenta cuando quedan **60 días o menos** de vigencia. Se crea otra pareja de claves. La nueva emisión se rechaza si su vigencia alcanza o supera la de la autoridad que firma. Nunca se prolonga la fecha de un certificado ya emitido.

Para poder expedir otro certificado MySQL de dos años, la automatización avisa cuando a la emisora le quedan 910 días o menos. La raíz avisa cuando quedan 2.005 días o menos para poder firmar otra intermedia. Son avisos de planificación anticipada. Las autoridades no se renuevan solas.

### Reglas de custodia

1. Crear la raíz en un equipo desconectado y fiable. Conservar dos copias cifradas independientes, al menos una fuera de sede. Mantener la frase de custodia por otra vía. Verificar una recuperación con el sustituto antes de distribuir confianza.
2. Generar en el servidor la clave intermedia y llevar al custodio únicamente la solicitud pública. Comparar huellas por un segundo canal. Devolver únicamente certificados públicos.
3. Separar las copias de claves del expediente de mantenimiento. Si hay indicios de exposición, detener la firma y evaluar sustitución y retirada de confianza. Cambiar solo el certificado web no resuelve el compromiso de una autoridad.

## 03 · Puesta en servicio controlada

La activación corresponde a Servidor_MM con validación funcional de Qontrolmed. Requiere ventana aprobada y VS01 en pausa. Antes de actuar, disponer de acceso por consola, recuperación LUKS, estado inicial verificable y posibilidad de volver atrás. El primer cambio de configuración puede exigir reiniciar MySQL o la aplicación.

| Orden | Actuación | Evidencia para continuar |
|---|---|---|
| 1 · Inventario | Confirmar nombre interno de sede, puestos, dependencias, rutas de certificados, versiones, reloj y destinatarios de alertas. | Registro de nombres, huellas, vigencia y responsables. Revisar otros consumidores de MySQL antes de limitar su identidad a loopback. |
| 2 · Preparación | Simular en Ubuntu aislado la emisión, una renovación adelantada y una reversión. Comprobar permisos, AppArmor y arranque tras reiniciar. | Prueba del temporizador y aviso recibido. No usar fechas falsas en el servidor activo. |
| 3 · Confianza | Entregar y verificar solo la raíz pública a los puestos que la necesiten. Preparar la confianza de la aplicación para la CA anterior y la nueva durante la transición. | Verificar el funcionamiento antiguo antes de cambiar ninguna identidad. |
| 4 · MySQL | Instalar cadena y clave del servicio. Configurar el archivo de confianza del servidor con raíz e intermedia. Verificar el certificado servido y las tres conexiones de V2. | Lecturas nuevas de Gestión, Editor e Histórico, rechazo de identidad equivocada y sesión funcional correcta. |
| 5 · HTTPS | Probar configuración, recargar Nginx y comprobar nombre y cadena desde un puesto real. Mantener la regla de acceso de la LAN. | Acceso sin avisos, consulta, apertura de PDF y funcionamiento sin Internet. |
| 6 · Automatización | Validar primero el control sin rotación. Activar el temporizador solo con la autorización registrada y supervisión disponible. | Primera ejecución registrada, próxima fecha visible y prueba de aviso y recuperación. |

**Cambio respecto al piloto.** Actualmente el PC confía en una identidad web autofirmada concreta. Habrá una intervención inicial en los puestos. Después, mientras se mantengan la raíz, el nombre validado y la compatibilidad de los clientes, no hará falta volver a instalar la confianza en cada renovación ordinaria.

**Criterio de parada.** Si una conexión falla, conservar la otra ruta operativa, recuperar la configuración de ese servicio y comprobar su identidad anterior. No retirar la confianza antigua antes de probar los clientes y disponer de una reversión válida.

## 04 · Operación, avisos e incidencias

### Qué hará el servicio tras su aceptación

Cada día a partir de las 06:15 de Madrid, con hasta 15 minutos de margen aleatorio, el temporizador pedirá una revisión. Si el servidor estaba apagado, recuperará la ejecución pendiente al volver a estar disponible. No podrá ejecutarla mientras el disco esté bloqueado.

Se comprueban reloj, cadena, identidad, permisos y certificado presentado. Para MySQL se abren conexiones nuevas y se efectúan lecturas. Para HTTPS se verifica la página de acceso local. Al llegar al umbral se genera una versión nueva, se valida, se cambia el enlace al conjunto completo y se recarga solo el servicio afectado. Se compara lo presentado con lo emitido. Si falla la activación se intenta restaurar y verificar la versión anterior.

| Señal | Interpretación y respuesta |
|---|---|
| Código 0 | Controles terminados. Registrar fecha, versiones y próxima revisión. Que el temporizador esté activo no demuestra por sí solo que la tarea terminó bien. |
| Aviso de relevo de CA | Reservar una ventana, confirmar custodios y preparar solapamiento. Revisar también el resto del registro. Un fallo de arranque del programa también puede devolver 1. |
| ERROR o servicio fallido | Avisar al responsable y comprobar reloj, fechas, rutas, permisos, AppArmor, certificados y estado de los servicios. No repetir sin diagnóstico. |
| REVERSION_VERIFICADA | La versión anterior volvió a responder durante el control. La renovación queda pendiente y requiere intervención. Validar desde un PC. |
| Ausencia de control diario | Investigar temporizador, apagado, sistema de alertas y recuperación. Si no se conoce el último éxito, considerar la supervisión interrumpida. |
| Certificado vencido, pérdida de confianza o sesión no recuperada | Incidencia prioritaria. Detener rotación, verificar el estado real y ejecutar recuperación supervisada. No forzar certificados caducados. |

**Avisos.** Las unidades preparadas escriben en el registro local. Antes de depender de ellas, conectar la supervisión externa, probar el aviso al titular y al sustituto y detectar la ausencia de ejecución desde fuera del servidor. Proponer revisión humana a 60, 30, 14 y 7 días si un certificado sigue sin renovarse. Esos avisos externos no están instalados.

### Responsable de turno

Comprobar el último éxito cada día. Revisar mensualmente el inventario y los plazos. Después de cada cambio validar desde un puesto distinto del servidor. Antes de una operación irreversible conservar la configuración previa y confirmar su recuperación.

## 05 · Registro y aceptación

### Estado de la preparación

Se han probado once casos locales con material temporal, entre ellos negociación TLS, rechazo de identidad y raíz incorrectas, restricciones de la emisora, claves incompatibles, límites de vigencia y simulación de reversión. Un MySQL 8.4.9 temporal en Windows y Connector/Python 9.7.0 comprobaron el cambio de certificado en conexiones nuevas y la continuidad de una sesión anterior.

Queda pendiente la validación completa en Ubuntu 24.04 con MySQL 8.4.11, Nginx, permisos, AppArmor, temporizador, avisos externos y clientes de la sede. Las claves del laboratorio eran desechables. No deben distribuirse ni recuperarse para producción.

### Lista de aceptación de la instalación real

| Conformidad | Responsable, fecha y referencia de evidencia |
|---|---|
| □ Custodio y sustituto recuperaron la raíz fuera de línea | |
| □ Autoridades e identidades aprobadas para la sede | |
| □ Emisora y claves protegidas, acceso denegado a terceros | |
| □ MySQL renovado y tres perfiles comprobados | |
| □ HTTPS verificado desde puestos y sin conexión a Internet | |
| □ Fallo inducido y vuelta a la versión anterior verificados | |
| □ Temporizador activo tras reinicio y última ejecución correcta | |
| □ Alertas de fallo y de ausencia recibidas y atendidas | |
| □ Se retiró la confianza antigua tras comprobar dependencias | |

### Ficha para cada intervención

- Servicio, fecha, zona horaria, versión y técnico ___________________________________
- Nombre, emisor y vencimiento anterior __________________________________________
- Nombre, emisor y vencimiento nuevo ____________________________________________
- Referencia a huellas públicas y pruebas _________________________________________
- Resultado, incidencia, reversión y seguimiento ___________________________________
- Próximo control y responsable __________________________________________________

Guardar esta ficha sin claves privadas, contraseñas, archivos de configuración secretos ni datos del cliente. El equipo técnico conserva el procedimiento interno y el registro de versiones por separado.
