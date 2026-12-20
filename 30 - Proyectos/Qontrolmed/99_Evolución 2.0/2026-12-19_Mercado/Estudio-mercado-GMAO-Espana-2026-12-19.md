---
title: "Qontrolmed · Mercado español y estrategia por módulos"
type: analysis
status: active
created: 2026-12-19
updated: 2026-12-19
sources: []
tags: [qontrolmed]
---

[Volver al índice de Qontrolmed V2](../00_Indice-Qontrolmed-V2.md)

> [!summary] Conclusión tras revisar el estudio
> Quirófanos puede comercializarse por separado y distribuirse a través de fabricantes de GMAO sin esperar a una integración automática. Para Preventivos, la relación con el inventario del cliente es mucho más importante. El apartado 7 recoge esta matización y las alternativas para el piloto.

# Qontrolmed Quirófanos · Mercado español y posibles socios de integración

19 de diciembre de 2026 · Estudio exploratorio para decisión comercial · Uso interno

## Recomendación

Mantener el piloto independiente con la empresa colaboradora y abrir conversaciones con tres fabricantes antes de desarrollar un conector. La primera pregunta a la empresa piloto es qué GMAO y versión utiliza cada cliente y quién decide cómo se adjunta el informe a la orden de trabajo. Una implantación real compartida vale más que una lista larga de socios potenciales.

**Primera ronda propuesta** — TEST JG para contrastar la necesidad técnica, Rosmiman para explorar una integración comercial y Fracttal/TCMAN para comprobar el canal de distribución. Si la empresa piloto ya trabaja con otro fabricante, darle preferencia.

## 1. Dimensión y evidencia de demanda

El [Ministerio de Sanidad, SIAE 2024, tabla 2.4](https://www.sanidad.gob.es/estadEstudios/sistInfSanit/atHospitalaria/siae/Informes/docs/INFORME_SIAE_IH_EVOLUTIVO_2024.pdf#page=30) contabiliza **4.917 quirófanos**, de los cuales 3.530 corresponden al SNS y 1.387 al grupo de privados según la clasificación del informe. Los 770 propios de cirugía mayor ambulatoria son un subconjunto. No sumarlos de nuevo. La [tabla 2.8](https://www.sanidad.gob.es/estadEstudios/sistInfSanit/atHospitalaria/siae/Informes/docs/INFORME_SIAE_IH_EVOLUTIVO_2024.pdf#page=34) recoge 110 en Asturias, 86 del grupo público-SNS.

Es una medida de instalaciones, no una estimación de licencias. Una sola empresa mantenedora puede atender múltiples hospitales. Para valorar el mercado accesible hay que saber quién ejecuta las revisiones, quién consolida el libro, con qué software y quién dispone del presupuesto.

- **Necesidad documental.** La [ITC-BT-38, apartado 2.4.3 del REBT](https://www.boe.es/buscar/act.php?id=BOE-A-2002-18099) prevé un libro por quirófano o sala de intervención con resultados, fechas, firma del técnico y detalle de anomalías. No prescribe la compra de una GMAO concreta. Antes de ofrecer conformidad, contrastar cada documento y la firma con el procedimiento del cliente.
- **Trabajo técnico contratado.** Un [pliego de Osakidetza, página 9, apartado 6.1.1.1](https://www.contratacion.euskadi.eus/webkpe00-kpeperfi/es/contenidos/anuncio_contratacion/exposakidetza30444/es_doc/adjuntos/pliego_bases_tecnicas1.pdf#page=9) incluye mediciones mensuales, protecciones, monitor de aislamiento y coordinación de correcciones. Es un ejemplo de contrato, no una periodicidad universal aplicable a todo control.
- **Convivencia de libro y GMAO.** El [pliego de Sierrallana, apartados 7.4 y 7.5](https://contrataciondelestado.es/wps/wcm/connect/aa5666ca-350d-47b7-a5bb-d492872d8230/DOC2019051612162302%2BPTEC%2BMANTENIMIENTO.pdf?MOD=AJPERES#page=19) solicita el libro de quirófanos y la gestión con la aplicación de la gerencia. Referencia histórica consultada mediante el texto indexado. El portal no permitió reabrir el PDF. Verificar el original antes de citarlo en una oferta.
- **Software impuesto por el centro.** Los pliegos del [Institut Català d’Oncologia, página 11](https://contractaciopublica.cat/portal-api/descarrega-document/302033486/BDDFFEBE03D84CEEC42997AC91B58C64#page=11) y del [Hospital Can Misses, página 7](https://contrataciondelestado.es/wps/wcm/connect/PLACE_es/Site/area/docAccCmpnt?DocumentIdParam=426a65a8-b601-4477-a1c8-392317cb25e7&cmpntname=GetDocumentsById&source=library&srv=cmpnt#page=7) identifican MantTest y GIM 11 respectivamente en contratos de mantenimiento. Demuestran implantación en esos ámbitos en la fecha del pliego. No prueban que esas aplicaciones generen el libro eléctrico.

## 2. Qué se ha comparado

El punto de referencia es el [balance de VF01](../2026-12-19_VF01/docs/VF01-balance-2026-12-19.md). La comparación abarca instalaciones eléctricas por sala, configuración de puntos, mediciones sin conexión, retorno parcial, conciliación de informes, identificación del instrumento, cierre, PDF archivado y libro. Se excluyen agenda quirúrgica, historia clínica e integración audiovisual del bloque.

La revisión combina catálogos de fabricantes, documentación de interfaces, programas de socios, contratos públicos y servicios de inspección. No hubo entrevistas, acceso a módulos privados, pruebas comerciales ni solicitudes de precio. **No se ha podido confirmar públicamente el circuito completo de VF01 en una sola GMAO de la muestra.** Puede estar disponible mediante configuración, desarrollo a medida o módulos no publicados. La misma cautela se aplica al interés comercial de cada candidato.

## 3. Fabricantes y canales

La prioridad pondera tres preguntas. ¿Hay un cliente hospitalario español identificable o un producto específico de salud? ¿Existe una vía técnica pública? ¿Hay indicios de que trabajen con terceros? El orden es una recomendación comercial, no una valoración de calidad del producto.

### 1 · TEST JG — MantTest

- **Evidencia.** [MantTest](https://www.testjg.es/manttest/) cubre protocolos de mantenimiento, alertas, incidencias, informes configurables y personalización. El fabricante documenta [API públicas](https://www.testjg.es/en/general-3/desbloqueando-el-potencial-la-importancia-de-los-sistemas-de-software-abiertos/). El pliego del ICO citado arriba identifica la herramienta.
- **Propuesta.** Recibir las salas de una orden, ejecutar revisiones en varias jornadas y devolver el documento cerrado con sus incidencias. Pedir al responsable de producto una comparación con sus propios protocolos.
- **Objeción probable.** Pueden resolverlo mediante configuración interna. Pedir una demostración que incluya la segunda importación y la regeneración del libro mensual, además de la captura de datos.
- **Entrada.** [Contacto oficial](https://www.testjg.es/contacto/) · infotestjg@jgingenieros.es · solicitar producto MantTest o consultoría hospitalaria.

### 2 · Rosmiman — Healthcare

- **Evidencia.** [Healthcare](https://rosmiman.com/soluciones/rosmiman-healthcare/) gestiona activos biomédicos, contratas, documentos e inspecciones. El [caso histórico del ICO](https://rosmiman.com/noticias/institut-catala-de-oncologia-ico-tecnologia-en-la-nube-para-la-gestion-estrategica-de-infraestructuras-hospitalarias/) acredita un portal de contratistas. Su [documentación tecnológica](https://rosmiman.com/en/services/technologies/) menciona API, servicios web y XML. Existe un [acuerdo de integración con Movertis](https://rosmiman.com/noticias/rosmiman-firma-acuerdo-de-partnership-con-movertis-para-una-gestion-mas-eficiente-de-flotas-de-vehiculos/) en flotas, un precedente de colaboración en otro sector.
- **Propuesta.** Conectar el trabajo de la mantenedora con el historial de la sala del hospital. Proponer un piloto acotado a una ubicación y un contratista.
- **Precaución.** El caso del ICO y el pliego que menciona MantTest tienen fechas y alcances diferentes. No asumir simultaneidad ni sustitución entre ambos productos.
- **Entrada.** [Solicitudes comerciales](https://rosmiman.com/contacto/) · producto Healthcare y alianzas tecnológicas.

### 3 · Fracttal y TCMAN — GIM 11 y Fracttal One

- **Evidencia.** [Fracttal adquirió TCMAN](https://www.fracttal.com/es/blog/fracttal-adquiere-tcman). [GIM](https://www.tcman.com/gim-v11/) documenta integración bidireccional y gamas de mantenimiento técnico-legal BEDEC. [Vithas](https://tcman.com/vithas-implanta-gim-en-sus-19-hospitales/) fue una referencia de 19 hospitales publicada en 2019. Can Misses aporta otra referencia de GIM 11.
- **Solapamiento.** [Fracttal One](https://www.fracttal.com/es-es/fracttal-one) ya permite registrar lecturas y ejecutar órdenes sin conexión. Sus [API avanzadas](https://help.fracttal.com/hc/es-es/articles/25054645108877-API-s-avanzadas) incluyen operaciones sobre órdenes y tareas. No atribuir esas API a GIM sin comprobarlo.
- **Propuesta.** Diferenciar el libro por sala, las discrepancias en las mediciones y la conservación del cierre. Preguntar qué producto recomiendan para una nueva integración hospitalaria española y qué plan da acceso a sus interfaces.
- **Entrada.** [Partner tecnológico, Software e integraciones](https://www.fracttal.com/es/partners). Una conversación de grupo, con evaluación técnica separada por producto.

### Segunda ronda

| Empresa | Evidencia y encaje | Interlocutor y pregunta |
|---|---|---|
| Nunsys Group | [GMAO Hospitalario](https://nunsysgroup.com/productos/gmao-hospitalario/) y [servicios de electromedicina](https://nunsysgroup.com/circulos/servicios-mantenimiento-gestion-electromedicina/). Une la perspectiva de plataforma y de prestador. | Soluciones de Salud. ¿Qué revisiones eléctricas de instalaciones se resuelven fuera del sistema y quién decide integrar? |
| CARL Berger-Levrault | [CARL Source Healthcare](https://www.carl-software.es/sectores-de-actividad/gmao-para-establecimientos-medicos-y-hospitalarios/carl-source-healthcare/) incluye gestión técnica y biomédica e informes reglamentarios. Publica [conectores REST](https://www.carl-software.es/faq-gmao/la-aplicacion-de-gmao-carl-source/). | [Equipo de España](https://www.carl-software.es/contacto/). ¿Es posible vincular una revisión de sala con una orden, sus anomalías y un PDF externo? |
| DimoMaint | [Oferta sanitaria](https://www.dimomaint.com/es/industria/salud/) y [programa de socios](https://www.dimomaint.com/es/convertirse-en-socio/) abierto a soluciones integrables. No se ha identificado en esta revisión una implantación española equivalente a las anteriores. | Alianzas. Solicitar una referencia hospitalaria en España y condiciones de canal antes de invertir en la integración. |

## 4. Alternativas que compiten por el mismo trabajo

| Empresa | Actividad publicada | Cómo utilizar la referencia |
|---|---|---|
| [TÜV SÜD España](https://www.tuvsud.com/es-es/servicios/inspecciones/inspecciones-certificaciones-voluntarias/inspecciones-electricas-voluntarias/revisiones-quirofanos) | Integra el informe en el libro que se actualiza tras las visitas. | Competidor en el resultado entregado al hospital. No hay evidencia aquí de que licencie esa herramienta a terceros. |
| [Fariña Electromedicina](https://www.farinaelectromedicina.com/mantenimiento-de-quirofanos-farina/) | Revisiones de quirófanos e informes generados mediante software. | Preguntar qué tareas quedan fuera de su herramienta. No presumir que necesitan sustituirla. |
| [PIC](https://www.picweb.es/servicios-de-prevencio-individual-y-colectiva/revision-electrica-en-areas-criticas/) | Revisión eléctrica de áreas críticas, incluidos quirófanos. | Posible entrevista de descubrimiento sobre la relación entre el técnico, el centro y la GMAO. |
| [Metrel](https://www.metrel.es/es/shop/software/pc-software/sw-1201-metrel-electrical-safety-manager.html) | MESM genera informes de mediciones. La compañía ofrece [instrumentación para salas médicas](https://www.metrel.es/es/shop/EIS/single-functional-testers/mi-3110.html). | Evaluar importación de lecturas si los pilotos utilizan equipos compatibles. Confirmar modelos, licencias y formatos. |

La alternativa más importante a contrastar es la GMAO ya contratada, combinada con un instrumento, una hoja de cálculo y una plantilla de informe. Preguntar cuánto trabajo manual queda antes de plantear un cambio.

## 5. Qué vender y qué medir

**Propuesta para una mantenedora.** Preparar la revisión por sala, recoger medidas sin conexión y entregar el informe y el libro sin volver a transcribir innecesariamente los datos.

**Propuesta para una GMAO.** Integrar una revisión eléctrica especializada conservando en la plataforma del cliente la planificación, las órdenes y la gestión de incidencias. Qontrolmed asumiría la captura y la conciliación técnica y devolvería referencias, estado y documento cerrado.

**Estado real.** VF01 verificó intercambio JSON entre V2 y la tablet. La conexión con una GMAO externa es una propuesta. Antes de desarrollar, acordar identificadores de centro, sala, orden y periodo, tratamiento de duplicados, autoridad de cierre, acceso al PDF, permisos, costes de API y responsabilidad sobre cambios posteriores.

### Demostración de diez minutos con datos ficticios

1. **Minutos 0–2.** Mostrar la orden de ejemplo y preparar cuatro salas. Explicar qué se conecta hoy y qué sería parte del piloto.
2. **Minutos 2–5.** Revisar una sala sin conexión y continuar otro día. Reimportar sin duplicar, mostrando una decisión entre borrador local y mediciones de campo.
3. **Minutos 5–7.** Intentar sustituir un cerrado y presentar Q3 con 76 de 77 resultados. Enseñar la protección y la revisión del lote.
4. **Minutos 7–9.** Descargar el informe archivado, abrir el libro y localizar el evento de auditoría.
5. **Minuto 10.** Preguntar qué parte ya hace el fabricante, cuánto les cuesta resolver lo demás y qué cliente participaría en un piloto.

### Piloto y decisión de inversión

Medir una ronda con el método habitual y otra comparable con Qontrolmed. Registrar sala, número de puntos, minutos de preparación, medición, transcripción, correcciones y entrega. Contabilizar por separado el tiempo de montaje inicial. Comparar rechazos, duplicados, rectificaciones y tiempo hasta disponer del libro. No publicar casos ni logos sin permiso.

**Ahorro anual orientativo** = salas × rondas al año × minutos netos ahorrados por sala ÷ 60 × coste horario. Por ejemplo, 20 salas, 12 rondas, 20 minutos y 35 €/hora implicarían 2.800 €/año de tiempo recuperado, antes de integración, soporte y licencias. Escenario hipotético, sin medición del piloto ni tarifa de mercado.

- **Continuar con integración** si se identifica un cliente compartido, un problema repetible que la GMAO no resuelve económicamente y una vía soportada de intercambio. Concretar quién financia la prueba y quién mantiene el conector.
- **Seguir con venta directa** si los técnicos valoran el flujo, pero el hospital solo admite adjuntar el PDF o no concede acceso a su API.
- **Aplazar el conector** si la configuración estándar ya cubre la necesidad o ningún interlocutor acepta aportar un caso real. No desarrollar conectores especulativos para seis proveedores.

## 6. Primera toma de contacto

**Asunto sugerido · Integración de revisiones eléctricas de quirófanos con [GMAO]**

> Estamos preparando un piloto de Qontrolmed para empresas que revisan las instalaciones eléctricas de quirófanos. Hemos probado en laboratorio la recogida de medidas sin conexión, el retorno en varias jornadas, la protección de informes cerrados y la generación del libro por sala.
>
> Nos gustaría contrastar cómo resuelven hoy vuestros clientes este proceso, especialmente cuando una empresa externa realiza las mediciones. ¿Podríamos dedicar 20 minutos a revisar un ejemplo de cuatro salas con alguien de producto o de ingeniería hospitalaria y valorar si una integración aportaría algo?

**Material comercial.** Según el promotor, el registro de marca está solicitado y los dominios .es y .com y el alojamiento están contratados. Recomiendo una página en el .es con dos recorridos, uno para mantenedoras y otro para fabricantes, una demostración con datos ficticios y una vía de contacto. Reservar el .com como acceso alternativo. Evitar presentar la marca como concedida o la aplicación como certificada, desplegada en producción o ya integrada con las GMAO citadas.

## 7. Estrategia por módulos tras la conversación del 19 de diciembre

**Criterio del promotor.** En Quirófanos la unidad de trabajo es la sala. Con centros, salas, puntos de control, técnicos y equipos de medida configurados, la empresa puede realizar las revisiones de forma autónoma. En Preventivos, cada intervención depende de la identificación y ubicación de un equipo del inventario. Mantener dos inventarios obligaría a conciliar altas, bajas, traslados y cambios de datos.

| Aspecto | Quirófanos | Preventivos |
|---|---|---|
| Fuente de información | Configuración de sala y puntos | Inventario de equipos y protocolos |
| Dependencia de la GMAO | Baja para las revisiones | Alta cuando el cliente ya mantiene el inventario allí |
| Intercambio propuesto | Documentación y resultados por intervención | Identificadores estables, inventario, órdenes y resultados |
| Canal comercial a explorar | Venta directa y distribución complementaria | Integración con GMAO o solución autónoma según el cliente |

### Tres formas de ofrecer Quirófanos

1. **Independiente.** La mantenedora trabaja con Qontrolmed y entrega informes y libros. Es el recorrido funcional ensayado en laboratorio.
2. **Integración documental.** La GMAO origina la orden y el técnico adjunta manualmente el PDF cerrado. Estudiar una referencia externa opcional de orden de trabajo. Validar este circuito con el cliente antes de modificar el producto.
3. **Integración automática.** Acordar cómo se reciben órdenes, se identifican centros y salas y se devuelven estado, incidencias, resultados y documentos. Desarrollar el conector cuando exista un caso compartido y una interfaz soportada.

Un fabricante podría distribuir el producto independiente junto con su GMAO. Conviene preguntar primero si aceptaría esa fórmula, quién prestaría soporte y qué margen o licencia haría viable la colaboración.

### Piloto y condiciones comerciales por acordar

Se plantea limitar la instalación gratuita de la empresa colaboradora a Quirófanos, la gestión necesaria y Android. Acordar por escrito el alcance del uso interno, la puesta en marcha, formación y soporte inicial. Reservar Preventivos, personalizaciones, mantenimiento posterior y futuros módulos para negociaciones independientes. Son propuestas, no condiciones ya pactadas.

Recoger tiempos, problemas y sugerencias de los técnicos. Solicitar autorización antes de utilizar el nombre del cliente o sus datos como referencia comercial. Explorar licencia anual por empresa, centro o salas, distribución con reparto de ingresos y licencia de marca blanca. No hay tarifas ni acuerdos cerrados.

**Próximo paso comercial.** Preguntar a la mantenedora cómo entrega hoy el libro y qué GMAO exige cada cliente. Si admite el PDF, medir primero el ahorro del circuito independiente. Si necesita intercambio automático, identificar el primer socio con un caso de uso común.

[Plan de ensayo del servidor](../2026-12-19_VF01/docs/Plan-produccion-V2.md) · [Balance de VF01](../2026-12-19_VF01/docs/VF01-balance-2026-12-19.md)
