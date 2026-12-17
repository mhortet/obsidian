---
title: Control de sobretensiones de vivienda con Shelly EM
created: 2026-12-17
tags:
  - home-assistant
  - energia
  - shelly
  - automatizaciones
status: En pruebas
---

# Control de sobretensiones — Home Assistant

> [!info] Objetivo
> Detectar episodios de tensión elevada en la entrada de la vivienda, avisar al Pixel 10, conservar un aviso pendiente de reconocimiento y registrar inicio, fin, duración y tensión máxima. Los datos del Shelly EM son **orientativos y no certificados** para reclamaciones. El sistema no sustituye protecciones eléctricas homologadas ni garantiza detectar transitorios breves.

## 1. Instalación y criterios

- **Medición:** Shelly EM instalado en la línea de entrada de la vivienda, con lectura continua incluso sin cargar el vehículo.
- **Sensor de tensión:** `sensor.shellyem_c4d8d5003f89_channel_1_tension`.
- **Umbral de inicio:** tensión **superior a 253 V** (estrictamente `>253`). Referencia habitual de +10 % sobre 230 V; no equivale a protección instantánea.
- **Umbral de cierre:** tensión **inferior a 252 V** durante 10 segundos. Histéresis intencionada.
- **Advertencia:** si la lectura queda entre 252 y 253 V, el episodio permanece abierto; si se queda exactamente en 252 V tampoco se cierra. Los cambios de estado `unknown`/`unavailable` requieren tratamiento adicional.

## 2. Entidades y ayudantes

| Función | Entidad | Tipo |
|---|---|---|
| Medida de tensión | `sensor.shellyem_c4d8d5003f89_channel_1_tension` | Sensor Shelly |
| Aviso pendiente | `input_boolean.gestion_sobretension_pendiente` | Interruptor |
| Máximo del episodio | `input_number.gestion_tension_maxima_episodio` | Número, 0–300 V, paso 0,1 V |
| Inicio del episodio | `input_datetime.gestion_inicio_episodio_sobretension` | Fecha y hora |
| Aviso al móvil | `notify.mobile_app_pixel_10a` | Acción de notificación |

El ayudante de aviso permanece activado hasta que el usuario lo apaga manualmente. El ayudante de máximo se pone a cero al finalizar el episodio.

## 3. Automatización 1: Alarma sobretensión vivienda

Detecta el cruce del umbral, inicializa fecha y máximo, activa el aviso, escribe un evento y envía una notificación. Esta es la configuración resultante de las modificaciones realizadas:

```yaml
alias: "Alarma sobretensión vivienda"
description: "Detecta tensión superior a 253 V y mantiene aviso pendiente"
triggers:
  - trigger: numeric_state
    entity_id: sensor.shellyem_c4d8d5003f89_channel_1_tension
    above: 253
actions:
  - action: input_datetime.set_datetime
    target:
      entity_id: input_datetime.gestion_inicio_episodio_sobretension
    data:
      timestamp: "{{ now().timestamp() }}"
  - action: input_number.set_value
    target:
      entity_id: input_number.gestion_tension_maxima_episodio
    data:
      value: "{{ states('sensor.shellyem_c4d8d5003f89_channel_1_tension') | float(0) }}"
  - action: input_boolean.turn_on
    target:
      entity_id: input_boolean.gestion_sobretension_pendiente
  - action: logbook.log
    data:
      name: "Sobretensión vivienda"
      message: >-
        Detectados {{ states('sensor.shellyem_c4d8d5003f89_channel_1_tension') }} V
  - action: notify.mobile_app_pixel_10a
    data:
      title: "⚡ ALERTA DE SOBRETENSIÓN"
      message: >-
        Detectados {{ states('sensor.shellyem_c4d8d5003f89_channel_1_tension') }} V
        en la vivienda.
        Fecha: {{ now().strftime('%d/%m/%Y %H:%M:%S') }}
mode: single
```

**Limitación:** el disparador `numeric_state` actúa cuando se cruza el umbral, no en cada lectura por encima de él. Un reinicio o recarga de automatizaciones durante un episodio requiere tratamiento específico. El instante registrado es el de detección por Home Assistant, no necesariamente el instante físico de inicio.

## 4. Automatización 2: Gestión máximo sobretensión

Actualiza el máximo solo cuando una nueva lectura superior a 253 V supera el máximo guardado.

```yaml
alias: "Gestión máximo sobretensión"
description: "Actualiza el máximo durante un episodio de sobretensión"
triggers:
  - trigger: state
    entity_id: sensor.shellyem_c4d8d5003f89_channel_1_tension
conditions:
  - condition: numeric_state
    entity_id: sensor.shellyem_c4d8d5003f89_channel_1_tension
    above: 253
  - condition: template
    value_template: >-
      {{ states('sensor.shellyem_c4d8d5003f89_channel_1_tension') | float(0) >
         states('input_number.gestion_tension_maxima_episodio') | float(0) }}
actions:
  - action: input_number.set_value
    target:
      entity_id: input_number.gestion_tension_maxima_episodio
    data:
      value: >-
        {{ states('sensor.shellyem_c4d8d5003f89_channel_1_tension') | float(0) }}
mode: queued
```

**Pendiente:** añadir condición explícita de «episodio abierto» para evitar que lecturas aisladas alteren un máximo fuera de un episodio.

## 5. Automatización 3: Gestión fin sobretensión

Cierra el episodio tras 10 segundos por debajo de 252 V; escribe un resumen en el Libro de registro y reinicia el máximo.

```yaml
alias: "Gestión fin sobretensión"
description: "Registra el final, duración y máximo del episodio"
triggers:
  - trigger: numeric_state
    entity_id: sensor.shellyem_c4d8d5003f89_channel_1_tension
    below: 252
    for:
      seconds: 10
conditions:
  - condition: template
    value_template: >-
      {{ states('input_datetime.gestion_inicio_episodio_sobretension')
         not in ['unknown', 'unavailable', ''] }}
  - condition: template
    value_template: >-
      {{ states('input_number.gestion_tension_maxima_episodio') | float(0) > 253 }}
actions:
  - variables:
      inicio: >-
        {{ as_timestamp(states('input_datetime.gestion_inicio_episodio_sobretension')) }}
      duracion: >-
        {{ (as_timestamp(now()) -
            as_timestamp(states('input_datetime.gestion_inicio_episodio_sobretension'))) | int }}
      maxima: >-
        {{ states('input_number.gestion_tension_maxima_episodio') }}
  - action: logbook.log
    data:
      name: "⚡ Episodio de sobretensión"
      entity_id: input_number.gestion_tension_maxima_episodio
      message: >-
        Inicio: {{ inicio | timestamp_custom('%d/%m/%Y %H:%M:%S') }}.
        Fin: {{ now().strftime('%d/%m/%Y %H:%M:%S') }}.
        Duración: {{ duracion }} segundos.
        Tensión máxima: {{ maxima }} V.
  - action: input_number.set_value
    target:
      entity_id: input_number.gestion_tension_maxima_episodio
    data:
      value: 0
mode: single
```

> [!warning] Estado de la última modificación
> La línea `entity_id` dentro de `logbook.log` fue **propuesta al final de la sesión** para facilitar la localización del evento, pero **no está confirmado que se guardara ni se probara**. El YAML anterior la incorpora como cambio **pendiente de verificación**. La prueba previa sí demostró que `logbook.log` se ejecutó en la traza, aunque el evento no se encontró en la vista del Libro de registro.

## 6. Aviso persistente en Inicio

La tarjeta `custom:auto-entities` del dashboard Inicio ya contiene los avisos de batería del coche, batería del Pixel y desconexión del Shelly. Se añadió este filtro:

```yaml
    - entity_id: input_boolean.gestion_sobretension_pendiente
      state: "on"
      options:
        name: "🚨 Sobretensión detectada - pendiente de revisar"
        icon: mdi:flash-alert
```

Al encender manualmente el ayudante, el aviso apareció; al apagarlo, desapareció. **Reconocer el aviso no borra el registro del episodio** (aunque el almacenamiento histórico aún no está resuelto).

La tarjeta permanente de tensión puede mostrar el sensor mediante:

```yaml
type: tile
entity: sensor.shellyem_c4d8d5003f89_channel_1_tension
name: Tensión de red
icon: mdi:flash
color: green
```

Este color es fijo en la configuración mostrada; **no constituye por sí mismo un indicador dinámico de sobretensión**.

## 7. Prueba realizada — 17/12/2026

Prueba simulada, **sin elevar la tensión física**:

1. Desde Herramientas para desarrolladores → Acciones se estableció `input_datetime.gestion_inicio_episodio_sobretension` con `timestamp: "{{ now().timestamp() }}"`.
2. Se estableció `input_number.gestion_tension_maxima_episodio` en **260 V**.
3. Se ejecutaron manualmente las acciones de `Gestión fin sobretensión` (no su disparador).
4. Resultado en traza: **inicio 13:43:34; fin 13:45:31; duración 117 s; máximo simulado 260 V**.
5. El máximo regresó a **0 V**, confirmado en el historial del ayudante.
6. La traza mostró la acción `logbook.log` ejecutada con los datos esperados, pero el resumen **no se localizó en la interfaz del Libro de registro**.
7. La notificación al Pixel se probó previamente mediante «Ejecutar acciones» de la automatización inicial: **llegó**, con cierto retraso.
8. La aparición y desaparición del aviso persistente también se comprobó manualmente.

**No verificado aún:** detección física de un cruce real >253 V, seguimiento automático del máximo, cierre automático tras 10 s <252 V, ni persistencia del histórico a largo plazo.

## 8. Pendientes y mejoras recomendadas

- [ ] Verificar en la configuración guardada del cierre si se añadió `entity_id` a `logbook.log`; repetir prueba y comprobar que el evento se ve.
- [ ] Implementar una variable/ayudante de **episodio activo** independiente del aviso pendiente de reconocimiento. El `input_boolean` actual no sirve como indicador inequívoco de episodio abierto porque permanece encendido hasta reconocimiento.
- [ ] Bloquear reinicios accidentales del inicio de episodio; evitar que se sobrescriban fecha y máximo.
- [ ] Manejar reinicios de Home Assistant, cortes de WiFi y valores `unavailable` durante un episodio. El `for: 10 segundos` no conserva su temporizador tras reinicios o recargas de automatizaciones.
- [ ] Evitar que una lectura por encima de 253 V después de cerrar un episodio y antes de un nuevo cruce deje el máximo inconsistente.
- [ ] Revisar el límite de 300 V del ayudante: lecturas mayores pueden no guardarse correctamente.
- [ ] Definir almacenamiento **duradero de cada episodio** (por ejemplo, una base de datos o fichero de eventos con copia de seguridad), separado de la retención del `recorder` y del Libro de registro.
- [ ] Valorar Grafana para el histórico de tensión y un panel/tabla de episodios; no asumir que `logbook.log` por sí solo conserva un histórico permanente.
- [ ] Decidir si se quiere guardar también el mínimo durante el episodio, la causa del cierre, calidad de lectura y pérdidas de datos.
- [ ] Evitar pruebas con tensión real; usar ayudantes/sensores de simulación para pruebas integrales de disparadores.

## 9. Interpretación y límites

- Las medidas y los tiempos dependen de la frecuencia de actualización del Shelly y de Home Assistant. Los picos de muy corta duración pueden no registrarse.
- El máximo es el **máximo observado por el sistema**, no necesariamente el máximo eléctrico real.
- El evento registrado por `logbook.log` no equivale a un registro probatorio certificado.
- La referencia de 253 V corresponde a +10 % sobre 230 V; su interpretación normativa exige considerar intervalos de medida y condiciones de suministro, no solo muestras instantáneas.
- Ante un daño real, conservar capturas, histórico disponible, documentación del equipo y fecha/hora de la incidencia para facilitar la investigación o comunicación al seguro.

## 10. Próximo punto de reanudación

**Retomar por la verificación del evento `logbook.log` con `entity_id` y una prueba de cierre**, después diseñar un almacenamiento permanente de episodios y robustecer el manejo de estado activo y reinicios. No modificar simultáneamente varias automatizaciones antes de verificar cada paso.
