---
title: "VS01-01 · Repetición del paso 15"
type: project
status: active
created: 2026-12-20
updated: 2026-12-20
sources: []
tags: [qontrolmed, documentacion]
review_after:
---

# VS01-01 · Repetición del paso 15 · 20/12/2026

**Cerrada · Paso 15 correcto.** El 20/12/2026 Maxi confirmó que generó Plantilla, Listado de puntos y Todo desde la web de ensayo y que la impresión en papel fue correcta, sin recortes. La confirmación corresponde a la nueva cabecera.

En la comprobación técnica previa en srv-mm-01 se ejecutaron alcance y plantillas del código instalado contra las bases de ensayo, sin recorrer el formulario web. La vista de acceso devolvió HTTP 200 desde el PC. Servicio, MySQL y nginx activos. Las 54 pruebas pasaron en Windows y Ubuntu.

Las cuatro páginas de Plantilla, Listado y Todo identifican Clínica Ficticia Álamo VS01, CECO 9701, VS01-A, Sala Alfa y Bloque VS01. Logotipo de Maint Medical y sin recortes visibles. Los dos listados coinciden al renderizar y contienen Conmutación, V_inicial, V_final, Pulsadores y R_disparo.

Las huellas corresponden a los PDF de la comprobación técnica. El primer intento omitía centro y CECO. Se conservan sus originales y el registro inicial.

[Balance](VS01-balance-2026-12-20.md) · [Seguimiento](VS01-seguimiento.md) · [Incidencias](VS01-incidencias.md)

Evidencias locales en `evidencias/VS01/paso15/pre-VS0101-20261220-215447/`. Se preservaron Q1, A #2 cerrada y B #3 abierta en versión 33. Se verificaron los PDF archivados de Q1 y A. Sin migración. Dos centros, tres salas y tres informes antes del cambio. Copia previa cifrada y restauración temporal contrastada en 21 tablas.

| Archivo | SHA-256 |
|---|---|
| Qontrolmed-V2-ensayo-VS01-01.zip | 5a0f606e2fb2ee75cc36131b3de5c7bb0bd6ec8298698055ad44f6c4e5eec891 |
| pre-VS0101-20261220-215447.tar.dpapi | 5032626105163e0b3aa1944bd229d80582f068622079aaf6aec392d0fd9d5305 |
| Q02QF-A-plantilla.pdf | f4696d60165b7b079cfabddc245106b2adca2ff70a1a7beefc10b0e872fa25ec |
| Q02QF-A-listado.pdf | 78b0ac1ed8d2415199b59c6876124bb5935bf442cd8e0ba7d6a849574f8ce766 |
| Q02QF-A-todo.pdf | 77708f817c4f7a385da132304096814a69f6d19c9ea8096f4740a0abe784a8d1 |

[Índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md)

Fuente del proyecto en `docs/VS01-paso15-repeticion.md` · Git `0dbd43a7152261fc0b2f3689bdf04e30b41a4d41`.
