---
title: "Q03QF · Cierre del libro por CECO"
type: project
status: active
created: 2026-12-20
updated: 2026-12-20
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# Q03QF · Cierre del libro por CECO

**Aceptado en ensayo el 20/12/2026.** Maxi generó el libro desde la web con todas las ubicaciones del CECO y con una ubicación concreta. Confirmó que la impresión en papel fue correcta, sin recortes.

Cada libro corresponde a un único CECO. La portada identifica el hospital y el CECO bajo el logotipo de Maint Medical. El paso 35 ya era correcto. La nueva comprobación mantiene el balance de 35 pasos correctos, 5 pendientes y ningún fallo.

## Evidencia técnica

Las 56 pruebas pasaron en desarrollo y Ubuntu. El ensayo identificó dos centros con cierres y ningún registro excluido. Para el CECO 9701, tanto «Todas las ubicaciones» como «Bloque VS01» produjeron siete páginas con la sala A y su certificado. La sala B permaneció abierta. Las dos opciones incluyen la misma sala porque es la única con informe cerrado en ese centro.

Las huellas corresponden a los archivos de la verificación técnica. La confirmación posterior desde la web y en papel procede de Maxi.

| Archivo | SHA-256 |
|---|---|
| Qontrolmed-V2-ensayo-Q03-ceco.zip | `6916f536379a9bb458cf5d33596caa93f4db60b8c6327e3131aa54d601bd1434` |
| todas.pdf | `823331f90595431829b6e2441322151c60ccf4dc4d6086c7e62b2b493e07b0af` |
| bloque.pdf | `e077d404be36474dee4353d28ded9eaf77f104fa7449f54f5c1d6fba76330ef7` |

Evidencias locales en `evidencias/VS01/Q03ceco/pre-Q03CECO-20261220-222545/`. Los PDF y el paquete se conservan fuera de Obsidian.

## Próximas versiones

Queda pendiente [guardar el CECO histórico](VS01-pendientes.md#mejoras-de-versión) al crear el informe. La prueba adicional del resumen con incidencias y la futura gráfica de evolución quedan fuera de este cierre.

[Balance](VS01-balance-2026-12-20.md) · [Paso 35](VS01-seguimiento.md) · [Referencia técnica](VS01-referencia.md)

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md)

Cierre Q03QF · Fuente `docs/VS01-Q03QF-cierre.md` · Git documental `c8f3ee931fd0ca8f96510a652d3bd942ab9443a7`.
