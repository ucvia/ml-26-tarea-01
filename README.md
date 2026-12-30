# Tarea 1: Aprendizaje supervisado

Tarea 1 del curso de Aprendizaje Automático de la UCV, semestre II-2026.

La tarea tiene dos secciones:

1. **Regresión**: La Caja Fuerte de Totti.
2. **Regresión Logística**: El Policlínico de Roma.

El enunciado completo está en [ML26_Tarea1.pdf](ML26_Tarea1.pdf). La fecha y la forma de entrega están en la [página de la tarea](https://docencia.ucv.ai/ml-26/assignments/tarea1/).

## Qué hay en este repositorio

| Archivo | Qué es |
|---|---|
| `ML26_Tarea1.pdf` | El enunciado de la tarea. |
| `matrices/regression_data_{CEDULA}.csv` | Tus datos de regresión: las filas que Totti te deja ver. |
| `matrices/nonna_data_{CEDULA}.csv` | Las filas que guardó la *nonna*. No las abras hasta la Parte 3. |

Cada estudiante tiene sus propios datos. `{CEDULA}` es tu cédula, solo con los dígitos.

## Cómo leer tus datos

No hace falta clonar el repositorio. Los archivos se leen desde Internet con tu cédula:

```python
import numpy as np
import pandas as pd

CEDULA = 12345678   # solo los dígitos
rng = np.random.default_rng(CEDULA)

BASE = "https://raw.githubusercontent.com/ucvia/ml-26-tarea-01/main/matrices/"
datos = pd.read_csv(BASE + f"regression_data_{CEDULA}.csv").to_numpy()
X, y = datos[:, :-1], datos[:, -1]
```

Cada archivo tiene una primera fila con los nombres de las columnas (`X1`, ..., `Xp`, `y`) y después una fila por muestra. La última columna es la respuesta.

Si no hay un archivo con tu cédula, avisa al grupo docente.

Los datos de la sección de regresión logística vienen con scikit-learn (`load_breast_cancer`), como indica el enunciado.

## La caja fuerte

Cuando tengas los tres números de tu combinación, abre la caja en <https://docencia.ucv.ai/ml-26/caja-fuerte>.
