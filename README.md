# # Simulación Monte Carlo del riesgo de crédito de una cartera de préstamos

Proyecto Final del curso **Simulación Estocástica** (Maestría en Estadística Aplicada).

## Descripción del proyecto

Se estudia el riesgo de incumplimiento y de pérdida de una cartera de 1000 créditos con la base pública
**Statlog (German Credit Data)** (UCI Machine Learning Repository).

- **Variable objetivo (y):** riesgo de crédito (`1` = mal riesgo / incumplimiento, `0` = buen riesgo).
- **Variables predictoras (X):** duración (meses), monto (DM), edad (años), tasa de cuota (1-4), estado de la cuenta corriente, historial crediticio y cuenta de ahorros.
- **Modelo:** regresión logística con componente aleatorio logístico.
- **Simulación:** Monte Carlo (R = 5000 réplicas de carteras de N = 1000 clientes) con marginales lognormales, cópula gaussiana, multinomiales para las variables categóricas e incertidumbre paramétrica.
- **Técnicas adicionales:** Bootstrap (coeficientes y AUC), validación cruzada, análisis de sensibilidad y comparación de escenarios (Base, Conservador, Expansión, Estrés).

## Instrucciones de ejecución

**En Google Colab (recomendado):**

1. Abra `Proyecto_Final_Simulacion_Estocastica.ipynb` en Colab (*Archivo > Abrir cuaderno > GitHub*, pegando la URL de este repositorio).
2. Ejecute *Entorno de ejecución > Ejecutar todo*. El cuaderno descarga los datos automáticamente y no requiere cargar archivos.
3. Tiempo aproximado de ejecución: 1 a 3 minutos.

**En local:**

```bash
pip install -r requirements.txt
jupyter notebook Proyecto_Final_Simulacion_Estocastica.ipynb
```

Si el entorno no tiene acceso a internet, coloque `german_credit.csv` (incluido en este repositorio) en la misma carpeta del cuaderno; el cuaderno lo detecta y lo usa.

## Reproducibilidad

- Semilla aleatoria **42** en todos los procedimientos (`np.random.default_rng(42)`, `random_state=42`).
- El cuaderno corre de principio a fin sin errores y sin archivos locales que no estén en el repositorio.
- Los resultados numéricos pueden diferir ligeramente si se usan versiones distintas de las librerías (los resultados reportados se obtuvieron con las versiones indicadas abajo).

## Dependencias

Python 3.10 o superior y las librerías de `requirements.txt` (todas están preinstaladas en Colab):
`numpy`, `pandas`, `scipy` (≥ 1.7), `statsmodels`, `scikit-learn`, `matplotlib`.

Versiones con las que se obtuvieron los resultados: numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, statsmodels 0.15.0, scikit-learn 1.9.1, matplotlib 3.11.2.

## Archivos del repositorio

| Archivo / carpeta | Contenido |
|---|---|
| `Proyecto_Final_Simulacion_Estocastica.ipynb` | Cuaderno de Google Colab con la formulación, los datos, el código por etapas, los resultados, las interpretaciones y las conclusiones (incluye las salidas de una ejecución completa). |
| `german_credit.csv` | Copia de la base de datos con encabezados (respaldo si no hay internet). |
| `requirements.txt` | Dependencias de Python. |
| `figuras/` | Las 11 figuras generadas por el cuaderno (PNG). |
| `resultados/` | Tablas de resultados generadas por el cuaderno (CSV) y `resumen.json` con las cifras clave. |
| `README.md` | Este archivo. |

## Datos

Hofmann, H. (1994). *Statlog (German Credit Data)* [Data set]. UCI Machine Learning Repository. https://doi.org/10.24432/C5NC77
Licencia CC BY 4.0. El cuaderno descarga el archivo `german.data` desde una copia pública en GitHub (con respaldo en el sitio de UCI).

Nota: la documentación de UCI para la versión corregida (*South German Credit*, https://doi.org/10.24432/C5X89F) advierte errores de codificación en la documentación de la base Statlog; por ello el historial crediticio no se interpreta sustantivamente (ver la discusión del informe).
