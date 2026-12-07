# Agente LINKAPSIS para QGIS

Plugin de QGIS que permite pedir tareas GIS en lenguaje natural, escritas o dictadas, y las ejecuta sobre el proyecto abierto.

<img width="1919" height="1026" alt="Panel del agente en QGIS" src="https://github.com/user-attachments/assets/4be1b32e-aec5-48cc-902e-9c6598dd469b" />

## Qué hace

- Recibe instrucciones por texto o voz (dictado local con Whisper).
- Usa Claude para interpretar la tarea y la resuelve con PyQGIS y Processing.
- Lee el estado del proyecto (capas, campos, selección) mediante un servidor MCP propio.
- Guarda un registro de cada acción para saber qué se hizo y cuándo.

La idea es que el equipo pueda resolver tareas repetitivas sin tener que conocer el algoritmo exacto ni escribir scripts.

## Tecnologías

Python, PyQGIS, QGIS Processing, Claude, MCP, Whisper. Probado en QGIS 3.44 con 42 pruebas automáticas.

El código no es público.

Tito Ruiz Haros
