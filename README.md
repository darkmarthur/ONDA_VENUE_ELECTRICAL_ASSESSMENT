# ONDA_VENUE_ELECTRICAL_ASSESSMENT

V2.0 · Árbol interactivo de decisiones para Onda Visual. Aplicación estática HTML/CSS/JS, sin dependencias ni campos de texto.

## Abrir
https://darkmarthur.github.io/ONDA_VENUE_ELECTRICAL_ASSESSMENT/

También se puede abrir index.html localmente sin servidor.

## Flujo
- Seleccionar uno o dos Christie D12HD-H / D12WU-H.
- Confirmar fuente y número de fases, capacidad efectiva y reserva por fase mediante rangos seleccionables y tabla de referencia.
- Evaluar cantidad de circuitos derivados, independencia, cargas, tierra, estado de contactos.
- Si no sirven: evaluar Power Distro monofásico/multifásico, salida industrial protegida o ruta de 220 V autorizada.
- Si no existe salida, el responsable eléctrico puede habilitar una derivación temporal protegida y autorizada. No intervenir acometidas ni terminales expuestas.
- Alternativa: generador rentado Evans o equivalente; dimensionar potencia continua W/VA, calidad de onda, ubicación exterior y salidas compatibles.
- Comprobar voltaje antes y bajo carga, encendido gradual y monitoreo. Ante fallas suspender y reevaluar.

El diagrama conserva el historial de elecciones, permite volver a una decisión, exportar JSON e imprimir PDF. No almacena datos en un servidor.

## Criterios de planificación
12 A por Christie a 127 V, 6 A a 220 V como redondeo de la ficha (12 A a 110 V / 5.5 A a 220 V). Reserva conservadora de 80% de capacidad efectiva menos carga prevista, objetivo 115–135 V a 127 V y caída de tensión de hasta 3%. Para el generador, reserva de 25% sobre W y VA estimados, capacidad por salida y condiciones de operación confirmadas por proveedor. Son criterios internos y no certificación eléctrica.

L5-30 y L14-30 no son intercambiables; verificar compatibilidad real del fabricante, protecciones, tierra y cable. Un Power Distro no aumenta capacidad ni regula tensión/frecuencia por sí mismo. No usar caimanes, adaptadores improvisados ni retroalimentar un tablero con generador.

## Referencias
- [Christie D12HD-H](https://www.christiedigital.com/products/end-of-support/projectors/christie-d12hd-h/)
- [Seguridad de generadores CPSC](https://www.cpsc.gov/Safety-Education/Safety-Guides/Carbon-Monoxide-Home/Generators-and-Engine-Driven-Tools)

Herramienta de planificación preliminar. No sustituye la revisión del responsable eléctrico.
