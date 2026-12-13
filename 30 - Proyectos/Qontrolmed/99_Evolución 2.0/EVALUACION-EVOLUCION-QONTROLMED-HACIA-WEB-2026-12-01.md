# Evaluación de opciones para evolucionar Qontrolmed hacia una aplicación web

**Estado:** propuesta de evaluación, sin autorización de implementación  
**Fecha:** 1 de diciembre de 2026  
**Alcance:** análisis de alternativas, ventajas, inconvenientes, riesgos y posible secuencia de decisión  
**Exclusiones:** no modifica la aplicación, la base de datos, el servidor, la red, los paquetes, la RC ni la configuración vigente

---

## 1. Resumen ejecutivo y opciones propuestas

Qontrolmed puede evolucionar hacia un uso desde navegador sin descartar todo el trabajo actual. La base Python, los tres esquemas MySQL, los controles de permisos, la auditoría, la generación de documentos y una parte importante de los servicios pueden seguir aportando valor. Sin embargo, **la interfaz Tkinter no se transforma automáticamente en una interfaz web**: debe sustituirse y, antes de reutilizar con seguridad los servicios actuales, hay que separar mejor la lógica de negocio, el acceso a datos y las dependencias de escritorio.

Las opciones principales, ordenadas desde la menor transformación hasta la mayor, son:

| Opción                                                        | Idea principal                                                            |    Velocidad inicial | Reutilización | Complejidad futura |       Valor como destino final |
| ------------------------------------------------------------- | ------------------------------------------------------------------------- | -------------------: | ------------: | -----------------: | -----------------------------: |
| **A. Publicación remota del escritorio**                      | Ejecutar Qontrolmed en un equipo central y mostrarlo remotamente          |                 Alta |      Muy alta |         Media/alta |                           Baja |
| **B. Web monolítica incremental con Django**                  | Sustituir Tkinter por páginas web, conservando Python y MySQL             |                Media |          Alta |              Media |                       **Alta** |
| **C. Web ligera incremental con FastAPI + plantillas + HTMX** | Backend Python y HTML generado en servidor, con interactividad progresiva |           Media/alta |          Alta |              Media |                       **Alta** |
| **D. API FastAPI + SPA React/Vue**                            | API independiente y frontend moderno separado                             |    Baja al principio |    Media/alta |               Alta |  Alta si habrá varios clientes |
| **E. Reescritura completa**                                   | Nuevo producto web y migración funcional desde cero                       |             Muy baja |          Baja |           Muy alta |                       Incierto |
| **F. Herramientas Python de UI rápida**                       | NiceGUI, Reflex, Streamlit u opciones similares                           | Alta para prototipos |         Media |         Media/alta | Baja para el núcleo productivo |

### Recomendación preliminar

La vía que mejor equilibra riesgo, aprendizaje, coste y continuidad es una **migración incremental tipo “estrangulador”**, manteniendo temporalmente la aplicación Tkinter mientras se construye un núcleo web modular. Para Qontrolmed hay dos candidatos razonables:

1. **Django monolítico modular**, preferido si se quiere priorizar seguridad integrada, administración de maestros, formularios, sesiones y menor cantidad de decisiones propias.
2. **FastAPI + Jinja2 + HTMX**, preferido si se quiere conservar servicios Python con pocas capas, avanzar pantalla a pantalla y preparar una API futura sin asumir desde el inicio el coste de React/Vue.

Para el tamaño comunicado del piloto —cuatro o cinco puestos concurrentes, una empresa y alcance funcional limitado— **no se recomienda comenzar con una SPA separada ni con microservicios**. Añadirían dos aplicaciones, dos cadenas de compilación, más superficie de autenticación y despliegue, y más conocimientos necesarios antes de demostrar valor funcional.

La decisión entre Django y FastAPI no debería tomarse por popularidad. Conviene resolverla mediante un **prototipo técnico desechable y sin datos reales**, sobre un único recorrido representativo: iniciar sesión, comprobar permisos, listar un maestro, editarlo con concurrencia controlada, registrar auditoría y generar o descargar un PDF. Ese ejercicio permitiría medir el encaje real sin comprometer la RC actual.

---

## 2. Qué significa realmente “trabajar desde navegador”

Una aplicación web no es solo la misma pantalla dentro de Chrome o Edge. Cambia la arquitectura y, con ella, varios controles fundamentales.

### Situación de escritorio actual

```text
Puesto Windows
  ├─ Ejecutable Qontrolmed / Tkinter
  ├─ configuración y CA locales
  ├─ lógica de aplicación
  ├─ generación de PDF y ficheros
  └─ conexión MySQL propia ──────────────> MySQL
```

### Arquitectura web centralizada esperable

```text
Navegadores de los puestos
        │
        │ HTTPS
        ▼
Proxy inverso / terminación TLS
        │
        ▼
Aplicación web Qontrolmed
  ├─ autenticación y sesiones
  ├─ autorización en servidor
  ├─ lógica de negocio
  ├─ generación de documentos
  ├─ auditoría
  └─ cuenta runtime única o pool controlado
        │
        │ TLS MySQL en red interna/loopback
        ▼
MySQL + almacenamiento documental protegido
```

El navegador nunca debería conectarse directamente a MySQL. La aplicación web se convierte en el único intermediario autorizado. Esto tiene ventajas claras —menos configuración en puestos, credenciales técnicas fuera de los clientes y actualizaciones centralizadas— pero concentra el servicio: si el servidor web falla, todos los puestos pierden acceso.

También debe distinguirse entre:

- **web en LAN**, accesible solo desde la red de la empresa;
- **web mediante acceso remoto privado**, por ejemplo VPN o proxy de acceso con identidad fuerte;
- **web publicada en Internet**, que eleva notablemente la superficie de ataque y las obligaciones operativas.

La evolución a navegador **no obliga a publicar Qontrolmed en Internet**. Para el piloto, la opción prudente es LAN o acceso remoto privado y explícitamente diseñado. No debe inferirse que la existencia actual de Cloudflared autoriza ni recomienda publicar la futura aplicación.

---

## 3. Línea base observada en el repositorio

Esta evaluación se apoya en una inspección estática y de solo lectura del estado actual. No es todavía un inventario funcional exhaustivo pantalla por pantalla.

### 3.1. Magnitud y estructura

- 92 archivos Python bajo `src/`.
- Aproximadamente 25.974 líneas Python bajo `src/`.
- 33 archivos situados en carpetas de interfaz `ui`.
- 31 archivos situados en carpetas de servicios.
- 40 archivos contienen referencias a Tkinter.
- Ningún archivo dentro de las carpetas `services` importa Tkinter directamente según la búsqueda realizada; existe, no obstante, alguna dependencia indirecta de utilidades de interfaz.
- 17 archivos de pruebas automatizadas actuales, concentrados principalmente en TLS, conexión, esquema, migraciones, alcance del piloto, scripts RC y controles de producción.
- Persisten tres dominios/esquemas principales: `gestion`, `preventivos` y `quirofanos`.
- El alcance productivo vigente incluye Gestión mínima, Preventivos y Quirófanos. Compras y analítica ampliada continúan fuera del primer corte.

### 3.2. Elementos potencialmente reutilizables

- Servicios Python de Preventivos y Quirófanos.
- Parte de los servicios de Gestión alojados históricamente bajo `Compras/services`.
- SQL parametrizado y operaciones transaccionales ya presentes en varias rutas.
- Modelo de roles y permisos y su catálogo actual.
- Guard de compatibilidad de esquema y manifiesto de migraciones.
- Configuración TLS de MySQL, con adaptación al proceso servidor.
- Generación de PDF y lógica documental, después de separar rutas locales y contexto de usuario.
- Importaciones y exportaciones JSON para las aplicaciones móviles.
- Scripts y experiencia de build, seguridad, pruebas y recuperación, aunque el empaquetado web será diferente.

### 3.3. Elementos que no son reutilizables directamente

- Ventanas, widgets, menús, diálogos, `Treeview`, `messagebox`, selectores de archivo y gestión de ventanas Tkinter.
- Estado de sesión guardado en un objeto de escritorio o variables de proceso.
- Apertura de carpetas locales desde el proceso de aplicación.
- Rutas que suponen que la aplicación y el usuario comparten el mismo sistema de archivos.
- La distribución como EXE por puesto y su instalador, que dejarían de ser el canal principal para la edición web.

### 3.4. Acoplamientos que deben resolverse antes o durante la migración

1. `src/compartido/db.py` mezcla acceso a datos y mensajes Tkinter.
2. El gestor actual abre tres conexiones al construirse; un servidor web necesita un pool y un ciclo de conexión/transacción seguro por petición o unidad de trabajo.
3. La lógica de autenticación y bloqueo de intentos está parcialmente dentro de `login_ui.py` y usa memoria local del proceso. Con varios workers no sería consistente y se perdería al reiniciar.
4. `tiene_permiso(..., fallback_allow=True)` contiene un comportamiento de compatibilidad que no es aceptable como valor implícito para rutas web: la autorización del servidor debe fallar cerrada.
5. La auditoría actual puede devolver `False` y permitir que la operación continúe. Hay que clasificar qué eventos pueden tolerar ese fallo y cuáles deben impedir una acción sensible.
6. Algunos servicios reciben directamente el objeto de base de datos de la UI y conocen su forma interna.
7. Existen consultas que detectan dinámicamente columnas o tablas históricas. Para web conviene trabajar contra contratos de esquema explícitos y no multiplicar ramificaciones de compatibilidad.
8. Una utilidad de validación de fecha usada por un servicio reside en `ui_helpers`, señal de que todavía quedan límites de capas por limpiar.
9. Hay módulos grandes —por ejemplo, servicios PDF de más de 1.900 y 2.600 líneas y una interfaz de Preventivos de más de 2.300— que elevan el riesgo de una conversión pantalla por pantalla sin caracterización previa.

### 3.5. Consecuencia arquitectónica

El repositorio **sí tiene una separación parcial útil**, pero todavía no un núcleo de dominio independiente listo para atender peticiones concurrentes. Por ello, “poner FastAPI delante” o “pasar las pantallas a HTML” sin un trabajo intermedio trasladaría al servidor web supuestos propios del escritorio y generaría fallos difíciles de reproducir.

---

## 4. Evaluación detallada de las opciones

## 4.1. Opción A — Publicar remotamente la aplicación de escritorio

### Descripción

Qontrolmed seguiría siendo Tkinter. Se ejecutaría en un Windows central, una máquina virtual o sesiones remotas y se accedería mediante Escritorio Remoto, RemoteApp u otra tecnología equivalente. El usuario vería la aplicación a distancia, no una aplicación web nativa.

### Ventajas

- Conserva casi todo el código y comportamiento actual.
- Puede reducir instalaciones dispersas y centralizar la configuración.
- Es la vía más rápida para validar si el trabajo centralizado aporta valor.
- Mantiene los PDF y el acceso a ficheros en un entorno controlable.
- Puede servir como contingencia o puente temporal.

### Inconvenientes

- No ofrece experiencia web real ni diseño adaptable a tablet/móvil.
- Las sesiones Windows, perfiles, impresión y transferencia de archivos añaden complejidad operativa.
- Escala peor por usuario que una aplicación web.
- Mantiene el acoplamiento a Tkinter y aplaza la evolución del producto.
- Puede generar confusión sobre dónde se guardan o descargan los documentos.
- La seguridad depende también de la plataforma de acceso remoto y sus licencias.

### Encaje en Qontrolmed

Útil solo como **puente, prueba rápida o plan de continuidad**, no como Qontrolmed 2.0. No cumple plenamente la intención de trabajar “desde navegador”, salvo que se use una pasarela HTML5 de escritorio remoto, que seguiría siendo virtualización de pantalla.

---

## 4.2. Opción B — Monolito modular con Django

### Descripción

Una sola aplicación Python serviría HTML, gestionaría formularios, sesiones, autenticación y acceso a MySQL. Los módulos podrían organizarse como aplicaciones internas: Gestión, Preventivos, Quirófanos, Documentos y Auditoría.

### Ventajas

- Incluye de serie un sistema maduro de autenticación, sesiones, formularios, protección CSRF, middleware, permisos y administración.
- Su panel de administración puede acelerar el mantenimiento de ciertos maestros, siempre que se limite a usuarios administrativos y no se confunda con la interfaz operativa.
- Favorece una estructura modular sin obligar a desplegar microservicios.
- Reduce código de infraestructura creado a medida.
- Tiene controles y lista de comprobación de despliegue bien documentados.
- Es compatible con páginas tradicionales, HTMX y una API futura.
- Para un equipo pequeño, ofrece convenciones que reducen decisiones repetidas.

### Inconvenientes

- Integrar esquemas MySQL existentes y nombres heredados exige modelos no gestionados o una migración controlada; el ORM no debe “adueñarse” accidentalmente del esquema vigente.
- Adoptar el sistema de usuarios de Django plantea una decisión: integrar o migrar las identidades actuales, o mantener temporalmente un backend de autenticación propio.
- Puede sentirse pesado si se usa solo como una capa mínima sobre servicios ya existentes.
- Hay que evitar que `manage.py migrate` ejecute cambios no gobernados en las tablas funcionales de Qontrolmed.
- Requiere aprender sus convenciones: modelos, vistas, formularios, middleware, settings y migraciones.

### Encaje en Qontrolmed

Es la opción con mejor equilibrio si se priorizan **administración funcional, seguridad por defecto y mantenimiento a largo plazo**. Resulta especialmente atractiva para usuarios, roles, permisos, centros, equipos de medida y otros maestros.

### Precaución principal

La primera iteración no debería mapear automáticamente todo el esquema ni sustituir el gobierno actual de migraciones. Puede mantenerse el ledger y los runbooks existentes mientras se decide qué tablas serán gestionadas por Django y cuáles seguirán siendo “legacy” controladas externamente.

---

## 4.3. Opción C — FastAPI + Jinja2 + HTMX

### Descripción

FastAPI atendería rutas HTTP y reutilizaría servicios Python. Jinja2 generaría páginas HTML en el servidor y HTMX permitiría actualizar fragmentos de pantalla sin construir desde el principio una aplicación JavaScript independiente.

### Ventajas

- Transición natural para un proyecto Python con servicios existentes.
- Menos piezas que una SPA: una aplicación, un despliegue y HTML servido desde el backend.
- FastAPI facilita validación tipada, dependencias, documentación OpenAPI y una API futura.
- HTMX permite formularios, búsquedas, tablas y diálogos interactivos sin una gran cadena frontend.
- Es posible avanzar recorrido por recorrido y mantener URLs y formularios funcionales.
- Puede servir a futuras aplicaciones móviles o integraciones si se diseña una capa de casos de uso independiente.

### Inconvenientes

- FastAPI ofrece herramientas de seguridad, pero no entrega un sistema completo de usuarios, sesiones, restablecimiento, panel administrativo y permisos equivalente al de Django; muchas decisiones recaen en el proyecto.
- Existe riesgo de diseñar autenticación o sesiones caseras.
- Los formularios complejos y el panel administrativo requieren más trabajo propio.
- Mezclar endpoints HTML y API sin límites claros puede producir una arquitectura irregular.
- HTMX es sencillo al principio, pero necesita convenciones para fragmentos, historial, validación, errores y pruebas.

### Encaje en Qontrolmed

Muy bueno si se prioriza una **migración incremental y control explícito**, y si el equipo acepta diseñar cuidadosamente sesiones y administración. La reutilización directa de servicios puede ser algo más sencilla que con Django, pero la seguridad integrada requerirá más trabajo.

### Precaución principal

Para usuarios humanos en el navegador, son preferibles sesiones de servidor con cookies `Secure`, `HttpOnly` y `SameSite`, protección CSRF y rotación de sesión. No conviene adoptar JWT en almacenamiento del navegador por inercia. OAuth2/JWT tiene sentido para clientes API concretos, no necesariamente para la primera interfaz web monolítica.

---

## 4.4. Opción D — FastAPI como API + React o Vue como SPA

### Descripción

El backend expone una API JSON independiente. React, Vue u otra tecnología compone toda la interfaz en el navegador y se despliega como un artefacto separado o coordinado.

### Ventajas

- Interfaz muy dinámica y flexible.
- Separación formal entre backend y frontend.
- La misma API puede atender navegador, móviles y futuras integraciones.
- Ecosistema amplio de componentes, pruebas de navegador y diseño.
- Puede escalar organizativamente si en el futuro existen equipos frontend y backend separados.

### Inconvenientes

- Duplica modelos de validación, manejo de errores y contratos entre dos proyectos.
- Añade Node, gestor de paquetes, bundler, tipado TypeScript y una segunda cadena de dependencias y vulnerabilidades.
- Autenticación, CORS, CSRF, cookies o tokens y refresco de sesión requieren decisiones rigurosas.
- Más esfuerzo de accesibilidad y consistencia visual.
- Las transacciones y permisos deben seguir protegiéndose siempre en backend; ocultar botones en React no autoriza nada.
- Mayor coste de pruebas integrales y despliegue.

### Encaje en Qontrolmed

Es una buena arquitectura si se confirma una evolución hacia **varios tipos de cliente, experiencia muy interactiva o producto comercial amplio**. Para el piloto actual es probablemente prematura. Puede ser una segunda etapa después de estabilizar casos de uso y contratos API.

---

## 4.5. Opción E — Reescritura completa desde cero

### Descripción

Se diseña un producto nuevo, posiblemente con un nuevo modelo de datos, y se migra funcionalidad y datos al final.

### Ventajas

- Libertad para corregir nombres, límites de módulos, modelo de datos y experiencia de usuario.
- Evita arrastrar decisiones históricas si están claramente invalidadas.
- Permite diseñar desde el inicio para concurrencia, accesibilidad y despliegue web.

### Inconvenientes

- Riesgo muy alto de perder reglas implícitas que hoy solo viven en código o en el uso real.
- Periodo largo sin valor operativo nuevo.
- Duplicación temporal de mantenimiento.
- La migración de datos y equivalencia funcional se convierten en proyectos propios.
- Es frecuente infravalorar informes, PDFs, importaciones, permisos y casos excepcionales.
- Dificulta comparar qué comportamiento es un defecto heredado y cuál es una regla necesaria.

### Encaje en Qontrolmed

No se justifica con la evidencia actual. Hay suficiente lógica reutilizable y suficiente inversión en seguridad, migraciones y documentación como para preferir evolución incremental. Solo debería reconsiderarse si una caracterización funcional demuestra que el modelo de datos o los flujos principales son inviables.

---

## 4.6. Opción F — NiceGUI, Reflex, Streamlit u otras interfaces Python rápidas

### Descripción

Frameworks que permiten construir una interfaz accesible desde navegador principalmente con Python y poca programación frontend.

### Ventajas

- Prototipos y demostraciones rápidas.
- Curva inicial cómoda para un desarrollador Python.
- Útiles para paneles internos, herramientas de administración o visualizaciones.

### Inconvenientes

- El patrón de ejecución, el estado de sesión y la escalabilidad varían mucho por herramienta.
- Menor control sobre HTML, accesibilidad y flujos complejos.
- Ecosistema, ciclos de versión y prácticas productivas generalmente menos consolidados que Django/FastAPI.
- Riesgo de recrear un “escritorio dentro del navegador” y mantener fuerte acoplamiento entre UI y lógica.
- Las necesidades de formularios, permisos, auditoría, documentos y concurrencia de Qontrolmed exceden un panel de datos sencillo.

### Encaje en Qontrolmed

Adecuadas para un prototipo, una consola interna o una visualización aislada. No se recomiendan como base del núcleo operativo sin una prueba técnica y una justificación fuerte.

---

## 5. Comparación ponderada para el contexto actual

Escala: 1 = desfavorable; 5 = muy favorable. Los valores son una evaluación razonada, no una medición contractual.

| Criterio | Peso | A. Remoto | B. Django | C. FastAPI + HTMX | D. API + SPA | E. Reescritura | F. UI rápida |
|---|---:|---:|---:|---:|---:|---:|---:|
| Reutilización segura de Python | 15 % | 5 | 4 | 4 | 3 | 1 | 3 |
| Seguridad integrada | 20 % | 3 | 5 | 3 | 3 | 3 | 2 |
| Coste inicial | 15 % | 5 | 3 | 4 | 2 | 1 | 5 |
| Mantenibilidad a 5 años | 15 % | 2 | 5 | 4 | 4 | 3 | 2 |
| Facilidad para equipo pequeño | 15 % | 3 | 4 | 4 | 2 | 1 | 4 |
| Evolución hacia otros clientes | 10 % | 1 | 4 | 5 | 5 | 4 | 2 |
| Encaje con piloto de 4–5 puestos | 10 % | 4 | 5 | 5 | 3 | 1 | 3 |
| **Puntuación orientativa / 5** | **100 %** | **3,45** | **4,35** | **4,05** | **2,90** | **1,85** | **3,05** |

La puntuación sitúa a Django en primer lugar por el peso otorgado a seguridad y operación con un equipo pequeño. FastAPI + HTMX queda muy cerca y puede ser superior si la prioridad pasa a ser una API reutilizable o si el prototipo demuestra una integración mucho más limpia con los servicios actuales.

---

## 6. Recomendación de arquitectura objetivo

### 6.1. Principios

1. **Monolito modular antes que microservicios.** Un solo despliegue puede contener módulos bien separados sin distribuirlos por red.
2. **Backend como punto único de autorización.** Cada lectura, escritura, descarga y acción sensible comprueba el permiso en servidor.
3. **Casos de uso independientes de la interfaz.** Tkinter, HTML o una API invocan la misma lógica, pero esa lógica no muestra diálogos ni conoce widgets.
4. **Persistencia detrás de repositorios o gateways claros.** Las transacciones pertenecen a la unidad de trabajo, no a cada botón.
5. **MySQL se conserva inicialmente.** Cambiar simultáneamente interfaz, framework y motor de datos multiplicaría el riesgo.
6. **Migraciones administrativas explícitas.** La aplicación web tampoco debe modificar esquemas al arrancar.
7. **Ficheros como recurso gestionado.** Los documentos se descargan, suben o consultan mediante rutas autorizadas; no se exponen carpetas del servidor.
8. **Despliegue central y reproducible.** Código, dependencias, configuración, secretos, logs y datos deben estar separados.

### 6.2. Capas propuestas

```text
qontrolmed_web/
  presentacion_web/       rutas, formularios, plantillas, respuestas
  aplicacion/             casos de uso y coordinación de transacciones
  dominio/                reglas y tipos independientes del framework
  infraestructura/
    persistencia_mysql/   consultas, repositorios y pool
    documentos/           PDF, almacenamiento y descargas
    auditoria/            eventos y trazabilidad
  modulos/
    gestion/
    preventivos/
    quirofanos/
```

No es obligatorio crear exactamente estos directorios. La idea relevante es que el código reutilizado deje de depender del ciclo de vida de una ventana y pase a depender de interfaces pequeñas y probables.

### 6.3. Despliegue inicial razonable

- Navegadores actualizados en los puestos.
- HTTPS incluso en LAN, con nombre DNS estable y certificado confiable.
- Proxy inverso limitado a los orígenes y redes aprobados.
- Aplicación Django o FastAPI ejecutada como servicio no privilegiado.
- Uno o pocos workers definidos tras pruebas; las sesiones y bloqueos no dependen de memoria local.
- Pool MySQL con cuenta runtime de mínimo privilegio y origen limitado al servidor de aplicaciones.
- MySQL sin exposición a los puestos ni a Internet.
- Directorio documental fuera del código, con ACL, copia y restauración.
- Logs estructurados sin secretos ni contenido sensible.
- Copia independiente y restauración probada de base de datos, documentos y configuración.

Contenedores pueden aportar reproducibilidad, pero **Docker no es un requisito funcional**. Debe decidirse según capacidad operativa del servidor y del mantenedor, no por moda. Un servicio Python bien empaquetado sobre Ubuntu también es válido.

---

## 7. Seguridad y protección de datos que cambian al pasar a web

Aunque el piloto excluye datos clínicos y de pacientes, Qontrolmed contiene datos personales mínimos de usuarios y técnicos, además de información operativa. La migración web debe conservar proporcionalidad sin rebajar controles.

### 7.1. Autenticación y sesiones

- Sustituir el bloqueo en memoria por un control compartido y auditable.
- Usar el sistema de contraseñas del framework o un backend claramente integrado; planificar la actualización gradual de hashes.
- Regenerar el identificador de sesión al autenticar y al elevar privilegios.
- Cookies `Secure`, `HttpOnly`, `SameSite` y sin identificadores en URL.
- Tiempo de inactividad y duración máxima definidos.
- Invalidación al cerrar sesión, desactivar usuario o cambiar credenciales.
- Evitar sesiones o tokens persistentes en `localStorage` para la primera web monolítica.
- MFA para administración remota si el servicio puede alcanzarse fuera de la LAN de confianza.

### 7.2. Autorización

- Denegación por defecto si falta el modelo de permisos, el usuario o el contexto.
- Comprobación en cada endpoint y caso de uso, no solo en el menú.
- Separar permisos de consulta, alta, modificación, cierre, reapertura, exportación y administración.
- Evitar referencias directas inseguras: validar que cada identificador solicitado pertenece al ámbito permitido.
- Probar aceptación y denegación para cada rol representativo.

### 7.3. Riesgos web nuevos

- CSRF en formularios y acciones con cookies.
- XSS en observaciones, nombres, campos importados y contenido mostrado en informes.
- Carga de ficheros maliciosos, nombres peligrosos, bombas ZIP/PDF y tamaño excesivo.
- Clickjacking, cabeceras de seguridad y política de contenido.
- Enumeración de usuarios y filtración de detalles en mensajes de error.
- Abuso de login o endpoints costosos: límites de tasa y demoras controladas.
- Caché del navegador o proxy de páginas y documentos sensibles.
- Acceso concurrente, doble envío de formularios y actualizaciones perdidas.

### 7.4. Auditoría

Cada evento relevante debería recoger, como mínimo:

- identidad funcional;
- acción y permiso aplicado;
- entidad e identificador;
- resultado;
- fecha/hora del servidor;
- identificador de correlación de la petición;
- origen depurado cuando sea legítimo conservarlo;
- detalle limitado, sin contraseñas, cookies, tokens ni documentos completos.

Debe decidirse qué ocurre si la auditoría no puede registrar. Un fallo de auditoría en una consulta ordinaria puede tratarse de forma distinta a un cierre, cambio de permisos, exportación o acción administrativa.

### 7.5. Referencia de verificación

La matriz de seguridad web debería apoyarse en OWASP ASVS, adaptada al riesgo del piloto. ASVS ofrece requisitos para diseñar y verificar autenticación, sesiones, control de acceso, validación, ficheros, comunicaciones y registro; no obliga a convertir el piloto en un producto comercial ni sustituye el análisis de riesgos propio.

---

## 8. Datos, concurrencia y transacciones

El cambio a web permite que varios usuarios actúen simultáneamente con más facilidad. Aunque solo haya cuatro o cinco puestos, deben resolverse explícitamente:

- dos técnicos editando el mismo informe;
- doble pulsación o reenvío del navegador;
- cierre mientras otro usuario guarda resultados;
- pérdida de conexión después de enviar una operación;
- generación repetida de PDF;
- importación del mismo JSON más de una vez;
- caducidad de sesión durante una edición larga.

### Controles recomendables

- Transacciones explícitas por caso de uso.
- Claves de idempotencia o identificadores de importación donde proceda.
- Bloqueo optimista mediante versión o marca temporal para ediciones concurrentes.
- Restricciones únicas y claves foráneas como defensa final.
- Patrón POST/Redirect/GET o respuestas HTMX equivalentes para evitar reenvíos accidentales.
- Estados de negocio válidos y transiciones controladas en servidor.
- Pruebas concurrentes reales contra MySQL, no solo mocks.

No se recomienda introducir operaciones asíncronas o una cola desde el primer día salvo que las mediciones lo exijan. Generación masiva de PDF, importaciones grandes o tareas programadas pueden justificar una cola más adelante.

---

## 9. Documentos, PDF, importaciones y aplicaciones móviles

### 9.1. Documentos y descargas

En escritorio, seleccionar una carpeta y abrirla es natural. En web hay que redefinir la experiencia:

- descargar un PDF al puesto;
- conservar una copia canónica en servidor;
- regenerar un documento existente;
- adjuntar o importar un fichero;
- controlar quién puede descargarlo;
- distinguir borrado lógico, sustitución y nueva versión.

Debe fijarse cuál es la fuente de verdad: base de datos, PDF generado, fichero original o combinación versionada. Los ficheros no deberían servirse mediante una URL pública predecible ni almacenarse dentro del árbol de código.

### 9.2. Generación PDF

La lógica actual es valiosa pero extensa. Antes de portarla conviene:

- crear pruebas de caracterización con datos sintéticos;
- separar consultas, composición del documento y escritura física;
- devolver bytes o un recurso almacenado, no abrir carpetas;
- establecer límites de tiempo y tamaño;
- controlar fuentes, imágenes y recursos incluidos;
- decidir si la generación es sincrónica o una tarea en segundo plano.

### 9.3. Integración móvil

Los intercambios JSON actuales pueden mantenerse en una primera etapa. A medio plazo, una API autenticada podría sustituir el intercambio manual, pero no debe hacerse simultáneamente con la primera migración web si no existe una necesidad demostrada. Sería un bloque propio con identidad de dispositivo, sincronización, conflictos, revocación y trabajo sin conexión.

---

## 10. Estrategia incremental recomendada

La siguiente secuencia es una **propuesta de estudio**, no un plan autorizado de implementación.

### Etapa 0 — Descubrimiento funcional y arquitectura de decisión

Objetivo: conocer qué hay que preservar antes de elegir tecnología.

Entregables posibles:

1. Catálogo de pantallas y recorridos por rol.
2. Mapa de cada pantalla hacia servicios, tablas, permisos, ficheros e informes.
3. Inventario de reglas implícitas y compatibilidades históricas.
4. Clasificación de servicios: reutilizable, adaptable o reescribible.
5. Contratos de casos de uso prioritarios.
6. Decisión sobre LAN, acceso remoto y disponibilidad.
7. Requisitos de navegador, impresión, descarga, escáner y tablet.

### Etapa 1 — Prototipo técnico desechable

Objetivo: comparar Django y FastAPI + HTMX con evidencia.

Recorrido recomendado:

1. Login con usuario sintético.
2. Sesión segura y cierre.
3. Lista paginada de un maestro sencillo.
4. Alta/edición con validación y permiso.
5. Conflicto de edición entre dos navegadores.
6. Evento de auditoría.
7. Generación o descarga de un PDF sintético pequeño.
8. Prueba de error de base de datos y recuperación.

El prototipo debe utilizar esquema y datos ficticios aislados, no la base del piloto. Su código puede descartarse; su objetivo es medir.

### Etapa 2 — Extracción del núcleo reutilizable

Objetivo: que los servicios dejen de depender de Tkinter y de conexiones de larga vida.

Trabajos previsibles:

- excepciones de dominio en lugar de `messagebox`;
- validadores independientes de UI;
- repositorios y unidad de trabajo;
- transacciones completas;
- contexto explícito de usuario;
- permisos con denegación por defecto;
- auditoría clasificada;
- pruebas de caracterización;
- pool de conexiones y ciclo por petición.

Esta etapa puede beneficiar también a la edición de escritorio si se realiza sin romper sus contratos.

### Etapa 3 — Primer módulo web vertical

Objetivo: entregar un recorrido de extremo a extremo con valor limitado.

El primer módulo no debería ser el más grande. Candidatos:

- administración de usuarios/roles y un maestro sencillo, si se elige Django;
- consulta del histórico de Quirófanos o Preventivos, si se desea comenzar con lectura;
- gestión de equipos de medida, si ofrece un CRUD representativo sin demasiada generación documental.

No se recomienda empezar por la pantalla de informes preventivos ni por el servicio PDF más grande.

### Etapa 4 — Convivencia controlada

Objetivo: operar escritorio y web durante la transición sin escrituras contradictorias.

Reglas necesarias:

- fuente de verdad única en MySQL;
- matriz explícita de qué operaciones se habilitan en cada interfaz;
- ninguna doble escritura entre bases;
- compatibilidad de esquema definida;
- auditoría con identificación del canal;
- reversión del módulo web sin revertir datos válidos;
- periodo limitado de convivencia.

La coexistencia indefinida duplicaría pruebas y soporte. Debe tener criterio de salida.

### Etapa 5 — Migración de módulos críticos

Orden orientativo:

1. Gestión mínima e identidades.
2. Maestros compartidos.
3. Consultas e históricos.
4. Flujo de Quirófanos.
5. Flujo de Preventivos.
6. PDF, importaciones y exportaciones complejas.
7. Integración móvil si se decide.

### Etapa 6 — Retirada de escritorio

Solo después de:

- equivalencia funcional aceptada;
- pruebas de roles y concurrencia;
- restauración verificada;
- documentación y formación;
- operación estable durante el periodo acordado;
- plan para documentos locales pendientes;
- reversión y cierre de credenciales MySQL de puestos.

---

## 11. Cómo decidir entre Django y FastAPI + HTMX

| Pregunta | Favorece Django | Favorece FastAPI + HTMX |
|---|---|---|
| ¿Se necesita pronto administración de usuarios y maestros? | Sí | Menos |
| ¿Se quiere máxima convención y controles integrados? | Sí | Menos |
| ¿Se busca exponer API a móviles pronto? | Posible, con DRF u otra capa | Sí |
| ¿Se quiere reutilizar servicios sin adoptar ORM al inicio? | Posible, pero menos natural | Sí |
| ¿El equipo prefiere formularios y sesiones resueltos por framework? | Sí | No totalmente |
| ¿Se acepta construir más infraestructura de seguridad propia? | No | Sí, con disciplina |
| ¿Se prevé una SPA separada más adelante? | Posible | Transición muy natural |
| ¿Se quiere panel admin inmediato? | Sí | No |

### Criterios de la prueba comparativa

- líneas y complejidad necesarias para el mismo recorrido;
- facilidad para adaptar usuarios y permisos actuales;
- control de transacción y pool MySQL;
- pruebas unitarias e integrales;
- comportamiento con dos workers;
- CSRF, sesiones, cabeceras y logs;
- generación y descarga segura de documentos;
- curva de aprendizaje y depuración;
- despliegue y actualización;
- facilidad para evitar migraciones automáticas no autorizadas.

### Posición preliminar

**Django debería ser la opción de referencia** contra la que comparar. FastAPI + HTMX debe ganar si el prototipo demuestra una reducción clara de complejidad sin crear un subsistema propio de sesiones, administración y permisos difícil de mantener.

---

## 12. Estimación relativa de esfuerzo

Estas cifras son órdenes de magnitud para comparar caminos. No son presupuesto ni calendario; dependen de la equivalencia funcional exigida, disponibilidad del propietario, pruebas, infraestructura y calidad del inventario.

| Bloque | Rango orientativo de esfuerzo técnico de una persona |
|---|---:|
| Descubrimiento detallado y mapa funcional | 2–4 semanas |
| Prototipos comparativos y decisión | 1–3 semanas |
| Extracción de núcleo y base web segura | 4–8 semanas |
| Primer módulo vertical apto para piloto | 4–8 semanas adicionales |
| Gestión + Quirófanos + Preventivos con documentos | 3–6 meses adicionales |
| Estabilización, concurrencia, operación y retirada parcial | 1–3 meses solapables |

Una reescritura completa o una SPA desde el inicio puede elevar sustancialmente esos rangos. La disponibilidad parcial de un solo desarrollador alarga el calendario, aunque el esfuerzo técnico sea el mismo.

Conviene gestionar el avance por **recorridos aceptados**, no por porcentaje de pantallas convertidas.

---

## 13. Costes y cambios operativos que deben anticiparse

### Costes que disminuyen

- Instalación y actualización por cada puesto.
- Custodia de credenciales MySQL en clientes.
- Diferencias de versión entre estaciones.
- Dependencia de rutas y recursos locales del EXE.

### Costes que aumentan

- Disponibilidad del servidor de aplicaciones.
- Certificados HTTPS y nombre DNS interno/privado.
- Monitorización del proceso web y proxy.
- Gestión de sesiones y seguridad HTTP.
- Copias de documentos centralizados.
- Pruebas con varios navegadores y usuarios concurrentes.
- Actualización frecuente de dependencias web y frontend si se adopta una SPA.
- Necesidad de un entorno de preproducción representativo.

### Alta disponibilidad

Para cuatro o cinco puestos, una arquitectura activa-activa sería probablemente desproporcionada. Es más valioso disponer de:

- servicio reiniciable automáticamente;
- copia y restauración probadas;
- repuesto o procedimiento de recuperación;
- monitorización básica;
- SAI y recuperación física conocidas;
- RPO/RTO medidos.

---

## 14. Pruebas mínimas de la futura edición web

### Funcionales

- recorridos por rol;
- validación de formularios;
- estados y transiciones de informes;
- PDF e importaciones con datos sintéticos;
- paginación, búsqueda y filtros;
- compatibilidad con navegadores aprobados.

### Seguridad

- autenticación, bloqueo, cierre y caducidad;
- CSRF, XSS y cabeceras;
- permisos positivos y negativos;
- acceso directo a URL sin permiso;
- manipulación de identificadores;
- cargas de archivo inválidas o excesivas;
- ausencia de secretos en logs y respuestas;
- TLS del navegador y TLS hacia MySQL.

### Concurrencia y resiliencia

- dos usuarios editando el mismo registro;
- doble envío;
- reinicio de worker;
- caída y recuperación de MySQL;
- pérdida de red en una escritura;
- pool agotado;
- generación simultánea de documentos;
- sesión compartida entre varios workers.

### Operación

- instalación desde cero;
- actualización y rollback;
- migración explícita;
- copia/restauración de DB y documentos;
- rotación de secretos y certificados;
- logs, métricas y alertas;
- limpieza de sesiones y temporales.

---

## 15. Decisiones que el propietario deberá tomar antes de un plan de implementación

1. ¿La web será solo LAN, acceso remoto privado o publicación en Internet?
2. ¿Se mantiene el servidor actual como host de MySQL y aplicación o se separan servicios/VM?
3. ¿Qué navegadores y dispositivos deben soportarse?
4. ¿Debe funcionar en tablet y con qué operaciones?
5. ¿Qué recorrido aporta valor suficiente para ser el primer vertical?
6. ¿Se necesita uso sin conexión? Una web normal no sustituye automáticamente la operación offline.
7. ¿Dónde quedarán los PDF y documentos canónicos?
8. ¿Cómo se imprimen, descargan o firman documentos?
9. ¿Se mantiene la identidad actual o se integra directorio/SSO en el futuro?
10. ¿Durante cuánto tiempo convivirán escritorio y web?
11. ¿Qué criterio permitirá retirar el EXE?
12. ¿Se busca solo el piloto privado o una base para posible producto comercial?

La respuesta a la última pregunta no debe introducir ahora requisitos comerciales diferidos, pero sí influye en cuánto valor tiene una API independiente o una SPA.

---

## 16. Caminos que no se recomiendan en la primera fase

- Convertir automáticamente Tkinter a HTML mediante herramientas de traducción.
- Exponer MySQL directamente a los navegadores o conservar una cuenta técnica por puesto para la edición web.
- Publicar la aplicación en Internet solo porque sea técnicamente posible.
- Empezar por microservicios.
- Cambiar simultáneamente interfaz, framework, motor de datos, autenticación e infraestructura.
- Copiar servicios actuales dentro de endpoints sin separar transacciones y estado.
- Usar el panel de administración de Django como sustituto indiscriminado de todos los flujos operativos.
- Elegir React/Vue solo por apariencia moderna sin necesidad funcional.
- Diseñar autenticación, cookies o criptografía propias cuando el framework ofrece mecanismos consolidados.
- Mantener dos aplicaciones completas escribiendo indefinidamente sobre las mismas tablas sin matriz de compatibilidad.

---

## 17. Próximo paso recomendado, todavía sin tocar la aplicación

Si se decide continuar la evaluación, el siguiente bloque debería seguir siendo **documental y de solo lectura**:

1. inventariar pantallas y recorridos reales de Gestión, Quirófanos y Preventivos;
2. trazar cada recorrido a servicios, tablas, permisos, ficheros y PDF;
3. seleccionar un vertical representativo y acotado;
4. redactar criterios comparativos Django frente a FastAPI + HTMX;
5. definir un prototipo sintético desechable, aislado de la aplicación y del servidor real;
6. estimar el esfuerzo con el inventario terminado;
7. preparar después, y solo si se aprueba, un plan independiente de prototipo con alcance, pruebas y reversión.

No se recomienda crear todavía dependencias, ramas de implementación, contenedores, servicios, cambios de esquema ni recursos de infraestructura.

---

## 18. Conclusión

La evolución web de Qontrolmed es técnicamente viable y puede aportar actualización centralizada, menor exposición de MySQL a los puestos, acceso multiplataforma y una base más flexible para el futuro. No es, sin embargo, un simple cambio de interfaz: desplaza la confianza desde cada puesto hacia un servicio central y obliga a reforzar sesiones, autorización, concurrencia, ficheros, auditoría y operación.

El camino más prudente es **incremental, modular y medido por recorridos funcionales**. La recomendación inicial es comparar Django y FastAPI + HTMX mediante un prototipo aislado. Django parte con ventaja para el contexto actual por sus controles integrados y administración; FastAPI + HTMX puede ser preferible si se confirma que una API futura y la reutilización directa de servicios pesan más que la infraestructura adicional de autenticación y administración.

La aplicación de escritorio debe seguir siendo la referencia funcional durante el descubrimiento. Su retirada solo tendría sentido cuando la edición web haya demostrado equivalencia, seguridad, recuperación y aceptación de usuario.

---

## 19. Fuentes consultadas

### Fuentes internas

- `README.md`.
- `AGENTS.md`.
- `CONTINUAR-SIGUIENTE-SESION.md`.
- `docs/04_guias_didacticas/GUIA-DIDACTICA-DE-SESIONES-Y-COMANDOS.md`.
- `docs/02_planes_y_arquitectura/AUDITORIA-Y-PLAN-PRODUCCION-MAXGESTH-2026-11-10.md`.
- Código y pruebas bajo `src/` y `tests/`, inspeccionados de forma estática.
- Instrucciones y relevo vigentes de `Servidor_MM`, consultados en solo lectura por la implicación futura sobre despliegue.

### Fuentes técnicas externas oficiales

- [Documentación de Django 5.2](https://docs.djangoproject.com/en/5.2/): autenticación, sesiones, formularios, administración, seguridad, pruebas y despliegue.
- [Lista de comprobación de despliegue de Django](https://docs.djangoproject.com/en/5.1/howto/deployment/checklist/): HTTPS, secretos, hosts, base de datos, ficheros, logs y servidor productivo.
- [Plantillas con FastAPI y Jinja2](https://fastapi.tiangolo.com/advanced/templates/).
- [Herramientas de seguridad de FastAPI](https://fastapi.tiangolo.com/tutorial/security/).
- [Documentación oficial de HTMX](https://htmx.org/docs/): peticiones desde HTML, fragmentos y mejora progresiva.
- [OWASP Application Security Verification Standard](https://asvs.owasp.org/): catálogo de requisitos verificables para aplicaciones y servicios web.

### Límites de la evaluación

- No se ha ejecutado Qontrolmed ni se ha conectado a MySQL.
- No se han medido tiempos, concurrencia o uso real en sede.
- No se ha realizado una auditoría línea por línea de todos los servicios.
- No se ha comprobado aún la equivalencia entre cada pantalla y sus reglas de negocio.
- Las estimaciones deberán revisarse después del inventario funcional y del prototipo.
