# ONDA_VENUE_ELECTRICAL_ASSESSMENT

Wizard de evaluación preliminar de alimentación para Onda Visual, en español. HTML/CSS/JavaScript estático, sin dependencias ni servidor.

## Ejecutar
Abre `index.html` en un navegador. Los datos de evaluación no se envían a ningún servidor. El reporte se descarga como JSON o se imprime como PDF.

## GitHub Pages
1. Crea un repositorio llamado `ONDA_VENUE_ELECTRICAL_ASSESSMENT`.
2. Sube `index.html`, `README.md` y `.nojekyll` a la raíz de `main`.
3. En Settings > Pages > Build and deployment, selecciona Deploy from a branch, `main`, `/ (root)` y Save.
4. GitHub mostrará la URL del sitio cuando termine su despliegue.

## Criterios de planificación
- 12 A por Christie a 127 V (referencia de placa a 110 V); para 220 V, 6 A por equipo como redondeo conservador de 5.5 A nominal.
- Presupuesto de corriente: 80% de capacidad efectiva verificada menos carga existente prevista. Política conservadora, no cálculo normativo integral.
- Circuitos de 20 A preferidos; fase y breaker identificados, tierra y estado confirmados.
- Generador: 1180 W y 12 A x 127 V por proyector; reserva de 25%, potencia auxiliar ajustable; clase preliminar 2.5 / 5 kW-kVA, confirmar capacidad continua W y VA por salida, altitud y arranque con proveedor.
- No conectar a acometidas ni terminales expuestas. El resultado nunca constituye certificación eléctrica.

Fuentes: [Christie D12WU-H](https://www.christiedigital.com/en-gb/products/end-of-support/projectors/christie-d12wu-h/), [seguridad de generadores CPSC](https://www.cpsc.gov/Safety-Education/Safety-Guides/Carbon-Monoxide-Home/Generators-and-Engine-Driven-Tools).
