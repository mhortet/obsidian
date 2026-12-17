---
tags:
  - WIFI
  - ingenieria
  - instalacion
  - red
Creado: 2026-12-14
Autor:
  - M.Hortet
Relacionado:
---
## Resumen

## Descripción

# Chuleta técnica WiFi para domótica

**Aplicación:** Shelly, ESP32, Home Assistant y redes IoT  
**Caso práctico:** Shelly EM con RSSI de aproximadamente **−75 dBm** y desconexiones intermitentes.

## 1. RSSI: potencia recibida

Se expresa normalmente en **dBm** (referencia: 1 mW). Cuanto **menos negativo**, más potencia recibida.

| RSSI | Interpretación orientativa |
|---|---|
| −30 dBm | Excelente |
| −50 dBm | Muy buena |
| −60 dBm | Buena |
| −70 dBm | Regular |
| −80 dBm | Débil |
| −90 dBm | Cerca del límite de recepción |

**Escala logarítmica:** +3 dB ≈ doble potencia; +10 dB = 10 veces; +20 dB = 100 veces. Ejemplo: pasar de −75 a −65 dBm equivale a recibir 10 veces más potencia, **no** a multiplicar por diez la velocidad.

## 2. SNR: relación señal/ruido

**SNR (dB) = señal (dBm) − ruido (dBm)**. Ejemplo: −75 − (−95) = **20 dB**.

| SNR | Interpretación orientativa |
|---|---|
| >30 dB | Excelente |
| 20–30 dB | Buena |
| 10–20 dB | Limitada |
| <10 dB | Problemática |

Una señal potente puede rendir mal si el ruido también es elevado.

## 3. Noise floor: suelo de ruido

Potencia del ruido de fondo percibido por el receptor. Referencias **muy aproximadas** para 20 MHz:

| Ruido | Interpretación |
|---|---|
| −100 dBm | Muy bajo |
| −95 dBm | Bajo |
| −85 dBm | Elevado |
| −75 dBm | Muy elevado |

Depende del receptor y del ancho de canal; no todos los dispositivos lo muestran.

## 4. Retransmisiones, pérdidas y tiempos

| Parámetro | Qué mide |
|---|---|
| **Retry rate** | Tramas WiFi que deben retransmitirse |
| **Packet loss** | Paquetes que no llegan a destino |
| **Latencia** | Tiempo de ida y vuelta, habitualmente medido con ping |
| **Jitter** | Variación de la latencia |

Una pérdida sostenida de paquetes **>1 %** en la red local merece investigación. Un ping perfecto **no descarta** retransmisiones WiFi: pueden resolverse en la capa de enlace.

## 5. Frecuencias y canales

- **2,4 GHz:** habitual en Shelly y ESP32; mayor alcance, pero banda frecuentemente congestionada.
- **5 GHz:** mayor capacidad y más canales; muchos equipos IoT no la admiten.
- **20 MHz:** ancho de canal generalmente preferible en 2,4 GHz para IoT; evita ocupar innecesariamente más espectro.
- **Canales 1, 6 y 11:** planificación habitual de canales de 20 MHz sin solapamiento significativo entre ellos.

## 6. Channel utilization: ocupación del canal

Porcentaje del tiempo en que el canal está ocupado. **No equivale a porcentaje de velocidad consumida.**

| Ocupación | Orientación |
|---|---|
| <30 % | Holgada |
| 30–60 % | Moderada |
| >60 % | Conviene investigar |

Importa distinguir tráfico propio, redes vecinas e interferencias no WiFi. Estos umbrales son orientativos, no límites universales.

## 7. PHY rate: velocidad física negociada

Velocidad del enlace de radio, **no** rendimiento útil real. El equipo puede reducir modulación y velocidad cuando empeora la calidad de la señal. Para IoT importa más la **estabilidad** que alcanzar muchos Mbps.

## 8. Diagnóstico práctico del Shelly EM

**Dato conocido:** RSSI cercano a **−75 dBm**; hay cortes de comunicación con Home Assistant tanto de día como de noche.

1. Registrar el **RSSI** y la hora exacta de cada corte.
2. Durante el fallo, comprobar si responde la **IP local** del Shelly y si el punto de acceso lo muestra asociado.
3. Revisar **ocupación del canal**, retransmisiones y registros del punto de acceso, si están disponibles.
4. Comparar señal con el coche dentro y fuera; comprobar si cambia realmente.
5. Diferenciar pérdida de WiFi, fallo de integración HA y ausencia de nuevas medidas.
6. No fiarse de un valor de potencia **congelado** para el balanceo del cargador.
7. Solo después, valorar cambiar ubicación, mejorar antena si el modelo lo permite o usar un medidor con Ethernet.

**Idea clave:** RSSI describe potencia, SNR describe margen frente al ruido, las retransmisiones revelan dificultades de radio y las pérdidas muestran fallos de entrega. Ningún parámetro por sí solo explica toda la conexión.

---
*Chuleta de consulta · Diciembre de 2026*
