# Calculadora de Prevalencia de Enfermedades (Python)

## Descripción General
Este proyecto implementa una función en Python para calcular la prevalencia de una enfermedad utilizando datos tabulares.  
La función calcula la proporción de casos respecto al tamaño total de la población y agrega el resultado como una nueva columna dentro del conjunto de datos.

Este tipo de cálculo es común en análisis epidemiológico, salud pública y proyectos de análisis de datos.

---

## Descripción de la Función

La función `calc_prevalence()` calcula la prevalencia dividiendo el número de casos entre la población total para cada observación del dataset.

El resultado se guarda en una nueva columna llamada **`prevalence`**.

---

## Entrada (Input)

La función espera:

- **texto**: un DataFrame de pandas que contenga al menos las siguientes columnas:
  - `cases` → número de casos observados
  - `population` → tamaño total de la población

---

## Salida (Output)

Retorna un nuevo DataFrame que incluye todas las columnas originales más:

- `prevalence`: valor calculado como casos / población.

---

## Implementación

```python
import pandas as pd

def calc_prevalence(texto):
    H = texto.copy()
    H['prevalence'] = H.apply(
        lambda x: x["cases"] / x["population"],
        axis=1
    )
    return H


data = pd.DataFrame({
    "cases": [50, 30, 20],
    "population": [1000, 800, 500]
})

resultado = calc_prevalence(data)
print(resultado)
