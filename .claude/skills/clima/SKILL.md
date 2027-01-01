---
name: clima
description: Reporta la temperatura actual en la Ciudad de Panamá (Open-Meteo). Úsala cuando el usuario pida el clima, la temperatura o cómo está el tiempo en Panamá, o cuando se invoque /clima. Pensada para correr en bucle con `/loop 1m /clima`.
---

# Clima — Ciudad de Panamá

Consulta y reporta la temperatura actual en la Ciudad de Panamá.

## Paso 1: consultar la API

Open-Meteo es gratuita y no necesita API key. Coordenadas de la Ciudad de Panamá: `8.9824, -79.5199`.

```bash
curl -s "https://api.open-meteo.com/v1/forecast?latitude=8.9824&longitude=-79.5199&current=temperature_2m,apparent_temperature,relative_humidity_2m,wind_speed_10m,weather_code&timezone=America/Panama"
```

Si `curl` falla (sin red, bloqueo), reintenta **una** vez; si vuelve a fallar, dilo en una línea y no inventes datos.

## Paso 2: reportar

Una sola línea, en español, con la hora local de Panamá que devuelve el campo `current.time`:

```
🌡️ Ciudad de Panamá — 25.9 °C (sensación 28.7 °C) · humedad 81% · cielo despejado · 07:30 hora local
```

Nada más: sin preámbulo, sin resumen, sin repetir el JSON.

### Códigos WMO (`weather_code`) → texto

| Código | Texto |
|---|---|
| 0 | cielo despejado |
| 1, 2, 3 | mayormente despejado / parcialmente nublado / nublado |
| 45, 48 | niebla |
| 51, 53, 55 | llovizna |
| 61, 63, 65 | lluvia ligera / moderada / fuerte |
| 80, 81, 82 | chubascos |
| 95, 96, 99 | tormenta eléctrica |

Cualquier otro código: reporta el número tal cual.

## Repetición cada minuto

Esta skill reporta **una** lectura por invocación. Para que llegue cada minuto, el usuario debe lanzar el bucle:

```
/loop 1m /clima
```

Se detiene con `/loop stop` o interrumpiendo la sesión. Nota: Open-Meteo actualiza la observación cada ~15 minutos (`current.interval` = 900 s), así que varias lecturas seguidas darán el mismo valor; si eso molesta, `/loop 15m /clima` es la cadencia real del dato.
