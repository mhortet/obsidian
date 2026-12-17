---
tags:
  - homeAssistant
  - aprendizaje
Creado: 2026-12-13
Autor:
  - M.Hortet
  - Codex
Relacionado:
---
## Resumen

Programación de bombillas y botón
## Descripción

# Iluminación inteligente del salón

**Fecha:** 13/12/2026  
**Sistema:** Home Assistant + Zigbee2MQTT  
**Estado:** Operativo. Pendiente ajustar iluminación nocturna y control por voz.

## 1. Bombillas y grupo Zigbee

- 2 bombillas Lidl LIVARNO LUX E27 RGB+CCT.
    
- Vinculadas a Zigbee2MQTT mediante tres ciclos de apagado/encendido.
    
- Grupo Zigbee: `Luces Salón`.
    
- Entidad Home Assistant: `light.luces_salon`.
    
- Control conjunto de encendido, intensidad, temperatura de blanco y color.
    

## 2. Escenas Zigbee

Escenas creadas en Zigbee2MQTT:

- Luces Salón Luz Blanca.
    
- Luces Salón Luz Magenta.
    
- Luces Salón Luz Roja.
    

**Procedimiento para guardar escenas:**

1. Encender el grupo desde Home Assistant.
    
2. Ajustar color e intensidad mediante el selector visual.
    
3. Guardar la escena en Zigbee2MQTT con estado `ON`.
    

**Incidencia resuelta:** las primeras escenas se guardaron con las bombillas apagadas. Al activarlas, apagaban las luces porque contenían el estado `OFF`.

## 3. Mando IKEA RODRET E2201

- Mando Zigbee de dos botones.
    
- Firmware registrado: 1.0.57.
    
- Integrado mediante Zigbee2MQTT.
    
- Binding directo no configurado: selector de destino deshabilitado.
    
- Control mediante automatización MQTT de Home Assistant.
    

**Topic de acciones:**

`zigbee2mqtt/Mando 2 botones/action`

|Acción MQTT|Función|
|---|---|
|`on`|Pulsación corta superior|
|`off`|Pulsación corta inferior|
|`brightness_move_up`|Mantener superior|
|`brightness_move_down`|Mantener inferior|
|`brightness_stop`|Soltar botón|

Velocidad de regulación: **83 niveles/segundo**, valor tomado de `action_rate` del propio mando.

## 4. Automatización definitiva

**Nombre:** `Mando IKEA - Luces Salón`

**Entidad:** `light.luces_salon`

|Pulsación|Resultado|
|---|---|
|Superior simple|Encender|
|Inferior simple|Apagar|
|Superior doble|Blanco neutro, 4000 K, 100 %|
|Inferior doble|Blanco cálido, 2700 K, 15 %|
|Superior mantenida|Aumentar intensidad|
|Inferior mantenida|Disminuir intensidad|
|Soltar botón|Detener regulación|

Las dobles pulsaciones aplican directamente los parámetros de iluminación desde Home Assistant; no recuperan las escenas guardadas en Zigbee2MQTT.

**Detección de doble pulsación:**

- Ventana de detección: 400 ms.
    
- Se utiliza `wait_for_trigger` para esperar una segunda pulsación idéntica.
    
- Modo de automatización: `single`.
    
- Configuración: `max_exceeded: silent`.
    

**Comandos MQTT de regulación:**

Topic:

`zigbee2mqtt/Luces Salón/set`

Subir intensidad:

`{"brightness_move_onoff":83}`

Bajar intensidad:

`{"brightness_move_onoff":-83}`

Detener regulación:

`{"brightness_move":"stop"}`

## 5. Incidencias y soluciones

### Error 1. Regulación sin respuesta

**Síntoma:** encendido y apagado correctos, pero la regulación no funcionaba.

**Causa:** diferencia entre el nombre real del grupo y el topic MQTT utilizado.

- Incorrecto: `zigbee2mqtt/Luces Salon/set`
    
- Correcto: `zigbee2mqtt/Luces Salón/set`
    

**Solución:** corregir la tilde en las tres órdenes MQTT.

**Resultado:** regulación de subida y bajada comprobada satisfactoriamente.

### Error 2. Doble pulsación apagaba las bombillas

**Síntoma:** al pulsar dos veces el botón inferior, las bombillas bajaban al 15 % y posteriormente se apagaban.

**Causa:** automatización configurada con `mode: parallel`.

Cada pulsación iniciaba una ejecución independiente. La primera detectaba la doble pulsación y aplicaba la luz tenue, pero la segunda ejecución terminaba interpretándose como una pulsación simple y apagaba las bombillas.

**Solución aplicada:**

- Sustituir `mode: parallel` por `mode: single`.
    
- Mantener la espera de 400 ms mediante `wait_for_trigger`.
    
- Ignorar nuevos disparos mientras se procesa la pulsación inicial.
    
- Utilizar `max_exceeded: silent` para evitar avisos innecesarios.
    

**Resultado:** funcionamiento correcto confirmado por prueba real. La doble pulsación inferior activa la iluminación tenue y la mantiene encendida.

**Observación técnica:** el modo `single` puede ignorar acciones recibidas durante la ventana de espera, por lo que existen limitaciones si se combinan pulsaciones muy rápidas con regulación mantenida.

### Error 3. Escenas Zigbee apagaban las bombillas

**Causa:** escenas creadas con estado `OFF`.

**Solución:** configurar previamente las bombillas encendidas desde HA y guardar las escenas con estado `ON`.

### Observación sobre el binding

No se consiguió configurar vinculación directa Zigbee desde la interfaz del mando. Se optó por automatización MQTT, que permite distinguir pulsaciones simples, dobles y mantenidas.

## 6. Google Home

- Suscripción Home Assistant Link activa.
    
- Integración Google Assistant instalada.
    
- Grupo y tres escenas expuestos a Google.
    
- Control manual desde Google Home comprobado.
    
- Control por voz pendiente de revisar.
    
- Teléfono Pixel 10 con Gemini.
    
- Altavoz inteligente Google en el salón; modelo pendiente de identificar.
    

## 7. Tareas pendientes

- Comprobar esta noche si el 15 % proporciona una iluminación tenue adecuada.
    
- Ajustar intensidad o temperatura de color si es necesario.
    
- Revisar y limpiar las entidades expuestas a Google Home.
    
- Configurar el control por voz desde Gemini y el altavoz inteligente.
    
- Adquirir un pulsador sencillo para la bombilla del despacho.
    

## 8. Conclusión

Sistema de iluminación del salón operativo mediante dos bombillas agrupadas en Zigbee2MQTT y un mando IKEA RODRET.

La automatización permite encendido, apagado, regulación continua y dos configuraciones de iluminación mediante doble pulsación.

**Lección principal:** verificar siempre el topic MQTT exacto, incluidos espacios y tildes, y evitar ejecuciones paralelas cuando una automatización debe interpretar secuencias de pulsaciones.