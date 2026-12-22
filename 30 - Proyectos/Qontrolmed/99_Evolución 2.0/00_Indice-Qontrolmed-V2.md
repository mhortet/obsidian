---
title: Qontrolmed · Evolución 2.0
type: project
status: active
created: 2026-12-19
updated: 2026-12-21
sources: []
tags:
  - qontrolmed
  - programacion
  - documentacion
review_after:
---

# Qontrolmed · Evolución 2.0

## 20/12/2026 · Servidor de Maint Medical

- [S04 · Validado en LAN](2026-12-21_S04/S04-intercambio-MaintMedical.md) · [S07 · Mantenimiento](2026-12-21_S07/S07-mantenimiento.md) · 21/12/2026. SFTPGo 2.8.0 operativo. MySQL caduca el 03/02/2027. S07-02 · 21/12/2026 · Copia cifrada de 14 bases conservada en servidor y PC. Restauración aislada verificada con 121 tablas y 2275 filas. Pausa sin borrar ni actualizar. Pendientes cuentas y configuración del motor antes de intervenir. Git 43ddd72.
- [S03 · Tres sesiones en LAN](2026-12-21_S03/S03-balance-2026-12-21.md) · [S02 · Copias de Qontrolmed](2026-12-21_S02/S02-balance-2026-12-21.md) · 21/12/2026. Cupo activo. Copia diaria activa. Descarga y restauración en Ubuntu y Windows verificadas.
[S01 · Mantenimiento de Ubuntu](2026-12-20_S01/S01-balance-2026-12-20.md) · 38 paquetes actualizados y arranque de servicios verificado tras intervención en consola. Pendiente definir recuperación tras cortes con Maint.

## 20/12/2026 · VS01 cerrada

[Balance del ensayo](2026-12-20_VS01/VS01-balance-2026-12-20.md) · [40 pasos](2026-12-20_VS01/VS01-seguimiento.md) · [Incidencias y decisiones](2026-12-20_VS01/VS01-incidencias.md) · [Pendientes](2026-12-20_VS01/VS01-pendientes.md) · [Referencia técnica y SHA-256](2026-12-20_VS01/VS01-referencia.md)

39 correctos, 1 aplazado a Android, 0 fallos y 0 bloqueados. Las cuatro incidencias se resolvieron en ensayo. Maxi confirmó las tres modalidades desde la web y la impresión sin recortes. Producción y recuperación integral pendientes.
[Servidor Maint Medical](2026-12-20_VS01/VS01-servidor-Maint.md) · Próxima fase. Paso 24 reservado para Android. Git `e29b703`.

[Cierre de VS01-01](2026-12-20_VS01/VS01-paso15-repeticion.md) · Git documental `0dbd43a7152261fc0b2f3689bdf04e30b41a4d41`.

Git local de desarrollo `cb3d8af` y cierre documental `b7ba9e3c653bd296df5fce18b8ce97c3420bea9c`. Los originales y el progreso recargable se conservan en el proyecto. El archivo de esta fase contiene solo documentación.

[Q03QF · Libro por CECO](2026-12-20_VS01/VS01-Q03QF-cierre.md) · 20/12/2026. Cierre en ensayo. Maxi verificó las dos opciones de ubicación desde la web y confirmó la impresión sin recortes.

## Pendientes de la próxima revisión · 20/12/2026

- [Conservar el CECO histórico al crear cada informe](2026-12-20_VS01/VS01-pendientes.md#Mejoras de versión). Mejora futura para preservar la identificación al reasignar una sala o renombrar un hospital.

- **Auditoría completa.** Ampliar el registro a accesos correctos, intentos fallidos, consultas, errores y demás eventos relevantes. Permitir seleccionar tipos de evento y filtrar por fecha o intervalo. Exportar a CSV el resultado filtrado. Revisar qué operaciones se registran hoy y qué falta, evitando guardar credenciales o contenido sensible en el registro.
- **Gráfica de evolución en el libro Q03QF.** Mostrar la evolución temporal de las mediciones de cada quirófano. Partir de tensión inicial, tensión final y resistencia de disparo. Decidir durante la revisión qué otras medidas numéricas aportan valor y cómo representar unidades distintas y meses sin datos.
- **Q02QF.** Cabecera aprobada y verificada. Si llega una plantilla de Maint Medical, se podrá comparar como referencia futura.

Siguen pendientes la auditoría y la gráfica de evolución. Se conserva el cierre histórico de VS01.

## Mercado y estrategia comercial

[Estudio del mercado español de GMAO y estrategia por módulos](2026-12-19_Mercado/Estudio-mercado-GMAO-Espana-2026-12-19.md) · 19/12/2026. Posibles socios, fuentes, contactos, piloto y alternativas para Quirófanos y Preventivos.

## Historia del proyecto

**19 de diciembre de 2026 · VF01 cerrada con resultado favorable en laboratorio.** El recorrido entre PC y tablet quedó verificado para Quirófanos. En esa fecha quedaba pendiente el ensayo aislado en Ubuntu y MySQL. Preventivos sigue fuera del alcance de esta versión.

| Fecha | Hito | Documento |
|---|---|---|
| 01/12/2026 | Evaluación del paso de escritorio a web | [Alternativas y propuesta inicial](EVALUACION-EVOLUCION-QONTROLMED-HACIA-WEB-2026-12-01.md) |
| 18/12/2026 | Laboratorio de Gestión y Quirófanos, base Git `4fcfce3` | [Referencia técnica al cierre](2026-12-19_VF01/Qontrolmed-V2-referencia.md) |
| 19/12/2026 | Cierre funcional de VF01, etiqueta `vf01` | [Balance y decisiones](2026-12-19_VF01/docs/VF01-balance-2026-12-19.md) |
| 19/12/2026 | Preparación del paquete de ensayo | [Plan y condiciones para avanzar](2026-12-19_VF01/docs/Plan-produccion-V2.md) |
| 20/12/2026 | Cierre del ensayo de servidor VS01 | [Balance y alcance](2026-12-20_VS01/VS01-balance-2026-12-20.md) |

## Consulta rápida de VF01

- **Qué se probó.** El [seguimiento de VF01](2026-12-19_VF01/VF01-seguimiento.md) recoge el trabajo en varias jornadas, conflictos, cierres, auditoría y casos negativos. Se trabajó con cuatro salas. El guion inicial de 45 pasos se conserva como referencia.
- **Cómo repetir las comprobaciones.** [Guion en PDF](2026-12-19_VF01/docs/Guion-verificacion-quirofanos.pdf) y [versión interactiva](2026-12-19_VF01/docs/Guion-verificacion-quirofanos.html). Abrir el HTML en el navegador y mantener la carpeta de recursos junto a la de documentos.
- **Cómo preparar el ensayo.** [Instrucciones incluidas en el ZIP](2026-12-19_VF01/docs/Ensayo-a365d5d2.md) y [dependencias del laboratorio](2026-12-19_VF01/requirements.txt). El plan de producción recoge responsables, condiciones de parada y recuperación. El servidor no se modificó durante VF01.

## Pendientes al cierre de VF01 · Histórico

- Comprobar visualmente el aviso al guardar desde una pestaña abierta antes del cierre. La protección se verificó.
- Revisar la entrada directa al editor, la vuelta al menú en Android, el CECO preferente, la validación de mediciones y la resolución de incidencias en el libro.
- Estudiar más adelante la reserva de informes por sesión y el seguimiento de salas lanzadas cuando cambien los puntos durante el trabajo de campo.
- Antes de ensayar en el servidor, revalidar el entorno y comparar los esquemas en condiciones aisladas. Conservar V1 intacta.

## Procedencia y alcance del archivo

| Referencia | Valor |
|---|---|
| Proyecto | `D:\trabajo\Proyectos\qontrolmed_V2` |
| Versión funcional | `a365d5d2fbff505576a37ed36885b8327de0e219` |
| Revisión documental | `41c13160052e794a351c1daff5d1b9d0cfa406d8` |
| Paquete en la carpeta docs del proyecto | `Qontrolmed-V2-ensayo-a365d5d2.zip` |
| SHA-256 del paquete | `a09b748ea0c6670e2ea1f7e4e3f08fc56e052be2d80f46de8e8b54abf93c323d` |

Las notas son copias de consulta fechadas, con enlaces adaptados y menciones personales sustituidas por el rol. El repositorio conserva los originales. Los enlaces a localhost solo funcionan con el laboratorio en ejecución. Las capturas, salidas de campo, credenciales, bases y paquetes ejecutables quedan fuera de esta carpeta. No hay sincronización automática con Git.

- 19/12/2026 · [Plan conjunto de cierre y puesta en servicio](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Plan-conjunto-cierre-V2.md) · Ensayo V2 accesible. Objetivo de tres sesiones simultáneas entre LAN y remoto, pendiente de implementar. LAN autónoma y opciones de acceso externo sujetas a aceptación separada. No se autoriza el despliegue por esta nota.

- 19/12/2026 · [Auditoría del servidor](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Auditoria-servidor-V2.md) y [guion VS01](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Guion-VS01-servidor.html) · Apto para ensayo ficticio. 40 pasos por ejecutar. Certificado MySQL hasta 03/02/2027 y web hasta 19/03/2027. Pendientes restauración independiente, mantenimiento, arranque, revisión SSH y aceptación de sede. Sin cambios en el servidor.

- 19/12/2026 · [Copias y certificados V2](file:///D:/trabajo/Proyectos/qontrolmed_V2/docs/Copias-y-certificados-V2.md) · Prueba sintética local correcta. Destino independiente por decidir. Renovación MySQL propuesta para enero antes del vencimiento de febrero. Sin tareas activadas ni cambios de servidor durante VS01.


- [Manual de servicio de certificados](../../Servidor_MM/Servidor/08_entrega_cliente/05A-MANUAL-DE-SERVICIO-CERTIFICADOS.md) · 19/12/2026 · Material de certificados preparado en local, sin desplegar. Once pruebas locales y rotación en MySQL 8.4.9 Windows correctas. Faltan Ubuntu, Nginx, alertas externas, custodia, aceptación y activación. Mantener el control manual de los certificados actuales, con prioridad para MySQL antes del 03/02/2027. VS01 sin cambios.
