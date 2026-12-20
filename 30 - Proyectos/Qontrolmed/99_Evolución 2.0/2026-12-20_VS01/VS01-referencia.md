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

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md) · Archivo de VS01 · 20/12/2026

Fuente del proyecto en `docs/VS01-referencia.md` · Git `b7ba9e3c653bd296df5fce18b8ce97c3420bea9c`.
