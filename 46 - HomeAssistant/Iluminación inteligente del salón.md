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
**Estado:** Operativo en HA y con mando Zigbee. Control por voz pendiente de revisar.

## 1. Bombillas y grupo Zigbee

- 2 bombillas Lidl LIVARNO LUX E27, regulables en intensidad, temperatura de blanco y color RGB.
    
- Vinculadas a Zigbee2MQTT mediante tres ciclos de apagado/encendido.
    
- Grupo creado en Zigbee2MQTT: `Luces Salón`.
    
- Entidad en Home Assistant: `light.luces_salon`.
    
- Ambas bombillas funcionan conjuntamente.
    

## 2. Escenas Zigbee

Tres escenas creadas en Zigbee2MQTT:

- Luces Salón Luz Blanca.
    
- Luces Salón Luz Magenta.
    
- Luces Salón Luz Roja.
    

**Procedimiento para crear escenas:**

1. Encender el grupo desde HA.
    
2. Ajustar color e intensidad mediante el selector visual.
    
3. Guardar la escena en Zigbee2MQTT con estado `ON`.
    

**Incidencia resuelta:** las primeras escenas se crearon con las bombillas apagadas y guardaban `OFF`, por lo que al activarlas apagaban las luces.

## 3. Mando IKEA RODRET E2201

- Modelo: E2201, dos botones.
    
- Firmware: 1.0.57.
    
- Integrado mediante Zigbee2MQTT.
    
- Binding directo no configurado: selector de destino deshabilitado.
    
- Control realizado mediante automatización MQTT de Home Assistant.
    

**Topic de acciones:**

`zigbee2mqtt/Mando 2 botones/action`

|Acción|Función|
|---|---|
|`on`|Encender grupo|
|`off`|Apagar grupo|
|`brightness_move_up`|Aumentar intensidad|
|`brightness_move_down`|Disminuir intensidad|
|`brightness_stop`|Detener regulación|

Velocidad de regulación: **83 niveles/segundo**, tomada del valor `action_rate` comunicado por el mando.

**Importante:** el topic del grupo lleva tilde:

`zigbee2mqtt/Luces Salón/set`

El uso de `Luces Salon` sin tilde provocó que la regulación no funcionase.

## 4. Automatización Home Assistant

Nombre: `Mando IKEA - Luces Salón`

Controla encendido y apagado mediante servicios `light.turn_on` y `light.turn_off`.

La regulación utiliza comandos MQTT enviados al grupo Zigbee.

Comandos utilizados:

- Subir: `{"brightness_move_onoff":83}`
    
- Bajar: `{"brightness_move_onoff":-83}`
    
- Detener: `{"brightness_move":"stop"}`
    

**Pruebas realizadas:** encendido, apagado y regulación de intensidad funcionando.

El mando estaba anteriormente asociado a la bombilla del despacho. Las automatizaciones antiguas deben permanecer desactivadas para evitar interferencias.

## 5. Google Home

- Suscripción Home Assistant Link activa.
    
- Integración Google Assistant instalada.
    
- Grupo y tres escenas expuestos a Google.
    
- Grupo visible y controlable manualmente desde Google Home.
    
- Control por voz pendiente de verificar.
    
- Teléfono Google Pixel 10 con Gemini como asistente.
    
- Altavoz inteligente Google disponible en el salón; modelo pendiente de identificar.
    

## 6. Pendientes

- Revisar y limpiar las entidades expuestas a Google Home.
    
- Configurar y comprobar el control por voz mediante Gemini y el altavoz.
    
- Decidir si se incorporan las escenas al control del mando.
    
- Comprar un pulsador sencillo para la bombilla del despacho.