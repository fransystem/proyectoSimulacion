# Proyecto Final de Simulación — Sucursal bancaria con 3 y 4 cajeros

**Universidad Boliviana de Informática (Sub sede La Paz)**  
**Materia:** Simulación (MOD600) · **Proyecto 17**  
**Estudiante:** Cristhofer Franco Molina  
**Docente:** MSc. Lic. Andrés Grover Albino Chambi

## Pregunta del proyecto

¿Agregar un cuarto cajero reduce de forma importante la cola promedio en una sucursal bancaria durante horas pico?

## Método

- Simulación de eventos discretos en **Python** con **SimPy**, en un notebook de Jupyter (`ProyectoFinal.ipynb`).
- **1.500 clientes sintéticos** por ejecución.
- Tiempos entre llegadas: distribución **exponencial** (media de 2,5 minutos).
- Tiempos de atención: distribución **normal** (media de 7 minutos, desviación estándar de 2 minutos, mínimo de 0,5 minutos).
- **446 réplicas independientes** por escenario (3 y 4 cajeros).

## Validación con Kolmogorov–Smirnov

Con un nivel de significancia α = 0,05, la hipótesis nula (los datos siguen la distribución propuesta) **no se rechaza** en ninguno de los dos casos:

| Variable | Distribución propuesta | D | p-valor | Decisión |
|---|---|---|---|---|
| Tiempos entre llegadas | Exponencial | 0,0124 | 0,9726 | No se rechaza H₀ |
| Tiempos de atención | Normal | 0,0153 | 0,8692 | No se rechaza H₀ |

## Resultados

| Escenario | Espera media en cola | IC 95 % | Utilización |
|---|---|---|---|
| 3 cajeros | **14,21 min** | 13,54 – 14,88 min | 92,77 % |
| 4 cajeros | **1,39 min** | 1,36 – 1,41 min | 69,58 % |

La espera media se reduce aproximadamente un **90,2 %** al pasar de 3 a 4 cajeros, y los intervalos de confianza no se solapan.

## Conclusión

Dentro del modelo, se recomienda **incorporar el cuarto cajero**: la mejora en el tiempo de espera es grande y consistente entre réplicas. Como los datos son sintéticos, antes de aplicar la decisión en una sucursal real conviene validarla con datos operativos reales y considerar el costo de operación.

## Archivos del repositorio

- `ProyectoFinal.ipynb` — notebook con el código, la validación estadística y los resultados.
- `Informe_Molina_Cristhofer.pdf` — informe técnico del proyecto.
- `datos_sucursal.csv` — datos generados de la sucursal.

## Cómo ejecutar

```bash
pip install simpy numpy pandas scipy matplotlib
jupyter notebook ProyectoFinal.ipynb
```

Ejecutar las celdas en orden, de arriba hacia abajo.

## Video de defensa

https://youtu.be/Zl_zGvLtBYg
