# Práctica individual SMED · ABB MTY 1.0

Práctica autocalificable de 30 minutos para la **Certificación Lean Tools** de ABB Planta MTY 1.0. El participante usa un simulador de cambio de herramental en una prensa dobladora CNC (Computer Numerical Control), responde reactivos organizados por la taxonomía de Bloom y obtiene su calificación y una constancia con código de verificación.

- **Práctica:** https://jvazquezh79-svg.github.io/smed-abb-practica/
- **Instrucciones con QR (para proyectar o imprimir):** https://jvazquezh79-svg.github.io/smed-abb-practica/instrucciones.html
- **Simulador completo (demostración en clase):** https://jvazquezh79-svg.github.io/smed-abb-practica/simulador.html

Datos sintéticos con fines didácticos; no representan resultados reales de ABB.

## Estructura (100 puntos, 30 minutos)

| Nivel de Bloom | Reactivos | Puntos | Min |
|---|---|---:|---:|
| 1. Recordar | Definición de tarea interna; orden de las etapas de Shingo | 10 | 3 |
| 2. Comprender | Cómo se mide el cambio; por qué una tarea es externa; qué significa el paro en la restricción | 15 | 4 |
| 3. Aplicar | Tiempo de cambio total; horas perdidas por semana; piezas perdidas por semana | 20 | 6 |
| 4. Analizar | Clasificación interna/externa de 10 operaciones; tarea interna más larga; % de trabajo externo | 20 | 6 |
| 5. Evaluar | Afirmación sobre eliminar la FAI (First Article Inspection); lote grande vs. SMED; contramedida con más minutos ahorrados por cada $10,000 | 15 | 4 |
| 6. Crear | Rediseño del cambio con presupuesto de $330,000 MXN y meta ≤ 10 min | 20 | 7 |

Calificación aprobatoria: **70 puntos** (constante `MIN_APR` en `index.html`).

## Caso único por participante

El número de empleado alimenta un generador pseudoaleatorio determinista. Cada participante recibe los mismos 10 pasos con tiempos distintos (cambios por semana entre 8 y 14; takt entre 60 y 120 s). El generador garantiza que cada caso:

- tiene una sola tarea interna más larga y una sola contramedida con mejor razón minutos/$;
- admite al menos un diseño que cumple la meta dentro del presupuesto.

El mismo número genera siempre el mismo caso, por lo que el facilitador puede reconstruir la clave de respuestas.

## Rúbrica del nivel Crear (20 puntos, autocalificable)

| Criterio | Puntos |
|---|---:|
| Ubicación correcta de las 5 operaciones externas (1, 2, 5 y 8 antes del paro; 4 después), 2 pts c/u | 10 |
| Paro ≤ 10 min (6 pts) o ≤ 13 min (3 pts), dentro del presupuesto | 6 |
| Inversión dentro del presupuesto (con al menos una contramedida) | 2 |
| Sin decisiones contrarias a SMED o a calidad (eliminar la FAI, duplicar el lote), con al menos una contramedida | 2 |

Las tareas internas no pueden salir del paro: si el participante las mueve, se siguen contando dentro. Si elimina la FAI, su efecto no cuenta para la meta. Un diseño sin cambios obtiene 0 puntos.

## Modo facilitador

Abre `…/smed-abb-practica/#facilitador` (enlace «Facilitador» al pie de la página) e ingresa el PIN que se comparte por separado. Permite:

1. **Generar la clave de respuestas** de cualquier número de empleado.
2. **Verificar una constancia** con número de empleado, calificación, fecha y hora, y código.

La protección es ligera (todo corre en el navegador); es adecuada para una práctica formativa, no para un examen de alto impacto.

## Funcionamiento

- Un solo archivo HTML, sin servidor ni base de datos. Las respuestas y el tiempo se guardan en el navegador del participante (`localStorage`).
- A los 30 minutos la práctica se califica automáticamente.
- «Guardar constancia en PDF» usa la impresión del navegador (Imprimir → Guardar como PDF).

## Referencias

Braglia, M., Di Paco, F., Frosolini, M., & Marrazzini, L. (2023). Quick changeover design: A new Lean methodology to support the design of machines in terms of rapid changeover capability. *Journal of Manufacturing Technology Management, 34*(9), 84–114. https://doi.org/10.1108/JMTM-12-2022-0430

Krathwohl, D. R. (2002). A revision of Bloom's taxonomy: An overview. *Theory Into Practice, 41*(4), 212–218. https://doi.org/10.1207/s15430421tip4104_2

Shingo, S. (1985). *A revolution in manufacturing: The SMED system*. Productivity Press.

---

Práctica y simulador desarrollados por Jesús Vázquez Hernández, Ph.D. (2026).
© Copyright 2026 Jesús Vázquez Hernández, Ph.D. Confidential and Proprietary · [linkedin.com/in/jvazquezh79](https://www.linkedin.com/in/jvazquezh79)
