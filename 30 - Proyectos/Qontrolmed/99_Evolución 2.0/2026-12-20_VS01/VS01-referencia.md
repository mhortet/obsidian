---
title: "VS01 · Referencia técnica del cierre"
type: project
status: active
created: 2026-12-20
updated: 2026-12-20
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# VS01 · Referencia técnica del cierre

20/12/2026 · Gestión y Quirófanos · Ubuntu, MySQL y HTTPS en entorno aislado.

| Referencia | Alcance |
|---|---|
| `a365d5d2fbff505576a37ed36885b8327de0e219` | VF01, base del ensayo |
| `1107f008e8aeea2da748a8f7f78dbfee658ef95b` | M01, límites de medición, y M02, copia del certificado en el cierre |
| `c711b4e119f0d87f3202834f6cbad6418f4817ad` | VS01-02, rechazo íntegro del lote modificado |
| `cb3d8afc276aa8aad93cbca2e2b4e36402fd329d` | VS01-03 y VS01-04, código de desarrollo, pruebas y generadores |

El código de desarrollo y la variante Ubuntu difieren en configuración de entorno, TLS, cookies y pruebas. Los parches son incrementales y requieren la base exacta. La última variante pasó 53 pruebas en el paquete y en Ubuntu. La batería local de desarrollo pasó 51. Los cambios de aplicación se limitaron al servicio de ensayo. No repetir M02 sobre la muestra.

[Cierre de Q03QF por CECO](VS01-Q03QF-cierre.md) con las huellas de los dos libros y del paquete de ensayo. El despliegue de VS01-01 fue posterior a VS01-04. [Cierre de VS01-01](VS01-paso15-repeticion.md) con huellas del paquete, respaldo previo y tres PDF. El logotipo de Maint Medical se instaló por separado para Q02QF.

## Huellas contrastadas al cerrar

| Archivo de referencia | SHA-256 |
|---|---|
| `Qontrolmed-V2-ensayo-a365d5d2.zip` | `a09b748ea0c6670e2ea1f7e4e3f08fc56e052be2d80f46de8e8b54abf93c323d` |
| `Qontrolmed-V2-ensayo-M01-M02-1107f008.zip` | `9cba6d55c51a0eac793817072cdf22dcc4a7170b796f79dbe8a308d2582a6364` |
| `Qontrolmed-V2-ensayo-VS01-02-c711b4e.zip` | `6e86b645ceb710fa1a2f7f6c5a5dd18c79e11049258dc19998390680a7a1f1f9` |
| `Qontrolmed-V2-ensayo-VS01-03.zip` | `57aaf2f51a1f946a6ae6c09b6b43203b782812635f783ca9a93103fabfa63ec2` |
| `Qontrolmed-V2-ensayo-VS01-04.zip` | `7e27a81d5dfc3cf192d0491f6c1e68c7b644bec0952be3e502471b660b8428fc` |
| `Guion-VS01-servidor.html` | `0a39160ada60217eb20d4c3a9001d94e7dd20bb86a22c80d3e85488b948bf4f8` |
| `Progreso-Qontrolmed-VS01-2026-12-20.json` | `3a8b032c97b6445c73c8dbddeeb2e77c73912f81d32f85e07542a62b1a65f3f5` |
| `Muestra-VS01-9701-2026-12.zip` | `819e30aac5f1f5692e0b7a2bffed5d7ab6b1a5d3cec14c8db8b4c2ec5d4494bf` |
| `pre-VS0104-20261220-164037.tar.dpapi` | `6896bc8aeddce690933ad8e7488f4f1cb6ebb55f04394fedb0b4ee788b6d644a` |

## Qué conserva cada elemento

- **Guion y progreso.** El HTML define los criterios iniciales. La copia de progreso reconstruye el último resultado con sus notas. Los cambios de criterio se explican en el seguimiento.
- **Muestra.** El ZIP local contiene 21 archivos más el manifiesto. Se comprobó su huella exterior y la de cada entrada del inventario. Contiene identificación, documentos, CSV, catálogo, retornos separados, auditoría y consultas de contraste. Es material restringido y no está cifrado.
- **Respaldo.** El archivo cifrado depende del perfil original de Windows. Es anterior a VS01-04 y ya contiene el cierre, el informe abierto y los eventos de importación. La restauración aislada en MySQL 8.4 sin TCP cotejó 21 tablas. La repetición de la salida y el progreso de cierre son posteriores al respaldo.
- **Límites.** El inventario no incluye una imagen de Ubuntu. Faltan copia independiente de la versión final y recuperación integral. Los detalles operativos y los originales permanecen en el proyecto. El archivo documental no aporta acceso a las bases.

[Balance](VS01-balance-2026-12-20.md) · [Seguimiento](VS01-seguimiento.md) · [Pendientes](VS01-pendientes.md)

## Pasos 01 y 06

**01 · Dispositivo.** Maxi confirmó el 20/12/2026 que realizó ambas revisiones con el mismo móvil. Android 17, compilación `CP4A.261205.008.B4`. Las referencias anteriores a la tablet corresponden a ese dispositivo. La versión de la aplicación no se ha comunicado.

**06 · Duplicado.** El 20/12/2026 a las 22:35 CET se ejecutó la ruta de alta de la aplicación instalada en srv-mm-01 mediante FastAPI TestClient contra MySQL de ensayo con TLS. Se empleó una transacción reversible y un usuario administrativo temporal. La prueba se ejecutó dentro del servidor, sin pasar por el navegador ni por nginx.

El alta del CECO temporal 901294 devolvió HTTP 303. El reenvío exacto y el intento de cambiar nombre y estado mediante otra alta devolvieron HTTP 409 con el aviso «Ese CECO ya existe. Comprueba los centros inactivos». Tras cada intento se verificó una sola fila con todos los campos originales. Relectura HTTP 200. Otra conexión confirmó la retirada del centro y del usuario al revertir, y la integridad del CECO 9701.

Evidencia local `evidencias/VS01/PC/paso06-901294.json`. SHA-256 `79cba6272245b1da7491b0e7235b70f16522e99ac9a7621d0047615eb02f22f5`.

## Pasos 16 y 18

**16 · 20/12/2026, 22:40, hora peninsular.** Tres instancias simultáneas de Edge con perfiles temporales independientes accedieron al ensayo por HTTPS. Se contrastaron visualmente identidad, menús y permisos. Mi cuenta cargó en 171, 182 y 170 ms respectivamente en la comprobación final. Administración accedió a Usuarios (200). Técnico y consulta no tenían esa opción y obtuvieron 403. Técnico disponía de Nuevo informe y Plantillas. Consulta podía acceder al histórico y al libro. El cliente auxiliar de Node no reconoció el certificado local. La comprobación se completó desde Edge con su validación TLS normal. Esta prueba no evalúa el límite de sesiones S03.

**18 · 22:41.** La secuencia original de A ya había avanzado a PC-A-2. Para repetir la primera lectura se creó el CECO ficticio 9718, Bloque de prueba 18, sala TEST-18, informe #4 abierto de diciembre. Técnico registró PC-A-1. Consulta verificó cinco puntos en modo de solo lectura, conmutación correcta, tensiones 24,9 V y 24,6 V, resistencia 55 kΩ y una incidencia MAL en pulsadores con su observación. El historial mostró una creación y una edición. El servidor rechazó tanto abrir el editor como enviar cambios desde consulta (403). La ficha y la versión 55 permanecieron intactas. Las tres sesiones se cerraron y volvieron a exigir acceso.

El borrador queda en ensayo, separado de las salas A y B. Las evidencias locales se conservan en `evidencias/VS01/PC/prueba16-18/`. No se copian las capturas a la bóveda.

| Evidencia | SHA-256 |
|---|---|
| actividad.png | `1ac41b109081712f635fe8cdfd6831745b42e470cbaa41bf6b9389093bf7b3d2` |
| consulta.png | `073cbd803c0b2c190b0c499216a7a24ce344bc2b3811819e66ae842bd55bb9b2` |
| lectura.json | `b1ff36c1e7467328f7f8360d334c73b0570371fe1dfed618a966e3e55450e1d9` |
| salidas.json | `2ef8dc1c69a27d84b5fa7fbae571c18d583e33339d7d4a1d13b8aef2a7091179` |
| sesion0.png | `2307640221f6f76aef1fec50317fa551fa2872566a5fd271a94f9ea760a0e52f` |
| sesion1.png | `7d0fcbba54e670829d21ab513efaae1ccc721a935040ef83f0e038151e95ac45` |
| sesion2.png | `5bd9739471340613cb8ce00c7af9275b7307b9b33861041c8ff90e29e02d8441` |
| sesiones.json | `37ddeb272f38bea762da15c9690697c83738230aee1c52cd368ebe1746bc47bb` |
| tres.png | `7f611695016b6b7cf18bfdf61f7995f9061b8f9537885324e234796154724704` |

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Archivo de VS01 · 20/12/2026

Fuente del proyecto en `docs/VS01-referencia.md` · Git `0dbd43a7152261fc0b2f3689bdf04e30b41a4d41`.

Cierre Q03QF · Fuente `docs/VS01-referencia.md` · Git documental `c8f3ee931fd0ca8f96510a652d3bd942ab9443a7`.

Pasos 01 y 06 · Git documental `089cd83ab488e1ef9909a7c387292c727f939605`.

Pasos 16 y 18 · Git documental `adaecf1fa6778329561662d885ce14a5609afad8`.
