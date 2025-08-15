# <center><b>Métricas Para Modelos de Regresión</b></center>

---

## Descripción

En problemas de regresión, evaluar el desempeño de un modelo va más allá de simplemente observar sus predicciones. Las métricas de evaluación permiten cuantificar la precisión de un modelo al comparar los valores predichos con los observados, proporcionando información esencial sobre su confiabilidad y limitaciones. Métricas como el Error Absoluto Medio (MAE), el Error Cuadrático Medio (MSE) o la Raíz del Error Cuadrático Medio (RMSE) indican, respectivamente, la magnitud promedio de los errores, la penalización de errores grandes y la dispersión de las predicciones respecto a los valores reales. El Coeficiente de Determinación ($R^2$) complementa estas medidas al mostrar la proporción de varianza explicada por el modelo. Usar múltiples métricas es crucial porque cada una resalta diferentes aspectos del desempeño: mientras una puede ser sensible a outliers, otra puede enfocarse en el error promedio general. Esto nos brinda una visión completa del modelo, ayuda a identificar fortalezas y debilidades, y guía decisiones informadas para su mejora o aplicación en escenarios reales.

---

## Error Absoluto Medio (MAE)

### Descripción:

El Error Absoluto Medio (MAE) es una métrica que mide el promedio de los errores absolutos entre las predicciones del modelo y los valores reales.

En otras palabras, cuantifica cuánto se está equivocando en promedio el modelo, sin importar si el error es positivo o negativo (ya que toma el valor absoluto).

Objetivo de la métrica:

MAE busca capturar la magnitud promedio del error, es decir, cuánto se desvía en promedio una predicción del valor verdadero. No penaliza más fuertemente errores grandes, solo los cuenta con su magnitud absoluta.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes un robot que debe predecir la temperatura diaria. Si el valor real es 30°C y el robot predice 28°C, el error es 2. Al siguiente día predice 33°C y el valor real fue 35°C, el error es también 2.

Si sumas todos estos errores absolutos y los promedias, obtienes el MAE.
Es como decir: "en promedio, el robot se equivoca por 2 grados".

### Fórmula:

$$MAE = \frac{1}{n}\sum_{i=1}^{n} |y_i-\hat{y}_i|$$

* Donde:
    - $y_i$ es el valor real.
    - $\hat{y}_i$ es el valor predicho.
    - $n$ es el número total de observaciones.

### Interpretación:

MAE no tiene un máximo fijo. Su interpretación depende de la escala del target.

Si el rango del target es de 0 a 100, entonces:
MAE = 0: predicción perfecta.

* 0 < MAE ≤ 5: error promedio muy bajo → predicciones muy precisas.
* 5 < MAE ≤ 15: error promedio bajo o razonable → predicciones aceptables.
* 15 < MAE ≤ 30: error notable → el modelo comete errores importantes.
* MAE > 30: error alto → el modelo está fallando mucho.

Cuanto más bajo sea el MAE, mejor está funcionando el modelo.
Es una métrica muy intuitiva porque está en las mismas unidades que la variable objetivo.

---

## Error Cuadrático Medio (MSE)

### Descripción:

El Error Cuadrático Medio (MSE) mide el promedio de los errores al cuadrado entre los valores reales y los valores predichos por el modelo.

Objetivo de la métrica:

Captura la magnitud del error, penalizando más fuertemente aquellos errores grandes. Esto lo convierte en una métrica muy sensible a valores atípicos.

Es útil cuando te interesa que los errores grandes se castiguen más, ya que eleva los errores al cuadrado.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás lanzando dardos a un blanco. Si uno cae 1 cm desviado y otro 5 cm, el MSE no solo suma esos errores, sino que eleva su impacto:

1² = 1

5² = 25

El promedio de esos errores es 13, lo que te dice que los errores grandes pesan mucho más en la evaluación.
Así, MSE responde a la pregunta:

¿Qué tan grave (en promedio) es equivocarse, considerando que equivocarse mucho debe castigarse más?

### Formula:

$$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$

* Donde:
    - $y_i$ es el valor real.
    - $\hat{y}_i$ es el valor predicho.
    - $n$ es el número total de observaciones.

### Interpretación:

Como en MAE, no tiene un límite superior fijo: depende de la escala del target.

Si el target está en una escala de 0 a 100:
MSE = 0: predicción perfecta.

* 0 < MSE ≤ 25: error muy bajo → excelente desempeño.
* 25 < MSE ≤ 100: error moderado → aceptable pero mejorable.
* 100 < MSE ≤ 300: error considerable → se cometen errores serios.
* MSE > 300: error alto → el modelo está fallando fuertemente.

Cuanto menor el MSE, mejor, pero recuerda que los errores grandes afectan mucho el resultado.

---

## Raíz del Error Cuadrático Medio (RMSE)

### Descripción:

El RMSE mide la raíz cuadrada del promedio de los errores al cuadrado entre los valores reales y los predichos.
Es la versión ajustada del MSE para que el error resultante esté en la misma unidad del target (por ejemplo, soles, metros, grados, etc.).

Objetivo de la métrica:

Captura la magnitud del error promedio, penalizando errores grandes (como el MSE), pero en la misma escala que la variable objetivo, lo cual la hace más interpretativa.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás construyendo una casa.

Tienes varias columnas que deben medir exactamente 3 metros. Si mides el error promedio de todas ellas y resulta que tienes una RMSE = 0.15 m, quiere decir que en promedio tus columnas tienen un error de 15 cm respecto a lo que deberían medir.

La diferencia con el MAE es que aquí los errores grandes (una columna que mide 4.5 metros) pesan más porque se elevan al cuadrado antes de promediarse.
Y a diferencia del MSE, la RMSE te dice el error directamente en metros, no en metros cuadrados.

Es como decir:
“En promedio, me equivoco esta cantidad, pero le doy más importancia a errores grandes, y quiero saber el error en unidades reales.”

### Fórmula:

$$\text{RMSE} = \sqrt{ \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 }$$

* Donde:
    - $y_i$ es el valor real.
    - $\hat{y}_i$ es el valor predicho.
    - $n$ es el número total de observaciones.

### Interpretación:

RMSE, al igual que MAE y MSE, no tiene tope máximo fijo, depende de la escala del target.

Si el target está en una escala de 0 a 100:
RMSE = 0: predicción perfecta.

* 0 < RMSE ≤ 5: error muy bajo → modelo excelente.
* 5 < RMSE ≤ 10: error bajo → modelo bastante bueno.
* 10 < RMSE ≤ 20: error moderado → modelo aceptable.
* RMSE > 20: error alto → el modelo necesita mejoras serias.

Siempre que el RMSE esté muy por encima de la desviación estándar del target, puede estar sobreajustado o mal generalizado.

---

## Error Cuadrático Medio Logarítmico (MSLE)

### Descripción:

El MSLE mide la diferencia entre el logaritmo de los valores reales y predichos, elevada al cuadrado y promediada.
A diferencia del MSE, que penaliza los errores absolutos, el MSLE penaliza errores relativos, es decir, cuánto porcentaje se alejan tus predicciones del valor real.

Objetivo de la métrica:

Evaluar modelos donde te importan más las predicciones pequeñas que no se pasen demasiado, y donde el crecimiento relativo es más importante que la magnitud exacta.

Es ideal cuando el target representa tasas, conteos, ingresos o cualquier cosa que crece exponencialmente, y no quieres penalizar demasiado cuando estás un poco por debajo del valor real.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás prediciendo los ingresos mensuales de pequeños negocios.
Uno gana S/ 500, otro S/ 1000, otro S/ 5000. Supón que tu modelo predice:

* Para el de S/ 500 → S/ 1000 (doble error relativo)
* Para el de S/ 5000 → S/ 5500 (pequeño error relativo)

Aunque el segundo se equivocó en S/ 500 (mayor error absoluto), el primero se equivocó más en proporción al valor real.
MSLE captará esto y penalizará más al primero que al segundo, porque su error relativo fue mayor.

Es como decir:
“No me importa tanto equivocarme por una cantidad, me importa más cuánto me alejé proporcionalmente del valor real.”

### Fórmula:

**Nota importante:** MSLE solo se puede usar cuando tanto y_true como y_pred son ≥ 0, ya que el logaritmo de valores negativos o cero no está definido.

$$\text{MSLE} = \frac{1}{n} \sum_{i=1}^{n} \left( \log(1 + y_i) - \log(1 + \hat{y}_i) \right)^2$$

* Donde:
    - $y_i$ es el valor real.
    - $\hat{y}_i$ es el valor predicho.
    - $n$ es el número total de observaciones.

### Interpretación:

MSLE no tiene límite superior, pero cuanto más cercano a 0, mejor:

* MSLE = 0: predicción perfecta.
* 0 < MSLE ≤ 0.01: error logarítmico bajísimo → modelo excelente.
* 0.01 < MSLE ≤ 0.05: error bajo → modelo bueno.
* 0.05 < MSLE ≤ 0.1: error aceptable/moderado.
* MSLE > 0.1: error logarítmico alto → el modelo predice mal proporcionalmente.

Comparar MSLE entre modelos solo tiene sentido si los targets están en la misma escala.

---

## Raíz del Error Cuadrático Medio Logarítmico (RMSLE)

### Descripción:

El RMSLE es la raíz cuadrada del MSLE (Mean Squared Logarithmic Error).
Es decir, mide la diferencia logarítmica relativa promedio entre valores reales y predichos, pero devuelve el resultado en la misma escala logarítmica, lo cual facilita su interpretación.

¿Qué mide esta métrica?

Mide cuánto se desvía, en proporción logarítmica, tu predicción del valor real, tomando en cuenta el crecimiento relativo y no absoluto.

Al igual que el MSLE, penaliza más los errores donde el valor predicho es mucho mayor que el real, y es tolerante con las subestimaciones pequeñas.
Pero como es una raíz cuadrada, el valor final es más fácil de interpretar y más comparable entre modelos.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás construyendo un modelo que predice el número de vistas que tendrán nuevos videos en YouTube. Algunos videos tienen:

* Real: 1,000 vistas → Predicho: 2,000 (doble)
* Real: 10,000 vistas → Predicho: 12,000 (solo 20% más)

Aunque el segundo error es de 2,000 vistas (mayor en términos absolutos), el primero es peor en términos proporcionales.
RMSLE se enfoca en cuán desproporcionada es tu predicción respecto al valor real, lo que lo hace ideal en estos casos.

Es como usar una lupa que evalúa cuánto “te inflaste” o “te achicaste” al predecir, en relación al tamaño original del valor.

### Fórmula:

**Nota importante:** RMSLE solo se puede aplicar cuando todos los valores de y_true y y_pred son mayores o iguales a 0.
Esto se debe a que la función logarítmica no está definida para valores negativos o cero.

$$\text{RMSLE} = \sqrt{ \frac{1}{n} \sum_{i=1}^{n} \left( \log(1 + y_i) - \log(1 + \hat{y}_i) \right)^2 }$$

### Interpretación:

Como es una raíz cuadrada, es más fácil interpretar su valor que el MSLE. Cuanto más cercano a 0, mejor:

* RMSLE = 0: predicción perfecta.
* 0 < RMSLE ≤ 0.1: error muy bajo → modelo excelente.
* 0.1 < RMSLE ≤ 0.25: error bajo → modelo bueno.
* 0.25 < RMSLE ≤ 0.5: error moderado → modelo aceptable.
* RMSLE > 0.5: error alto → modelo se aleja proporcionalmente mucho de los valores reales.

RMSLE es especialmente útil cuando:

* El target tiene una distribución muy sesgada (muchos valores pequeños y pocos grandes).
* El objetivo es evitar penalizar fuertemente las subestimaciones.

---

## Error Porcentual Absoluto Medio (MAPE)

### Descripción:

El MAPE (Mean Absolute Percentage Error) mide el error absoluto promedio entre el valor real y el valor predicho, expresado como porcentaje del valor real.

¿Qué mide esta métrica?

Representa qué tan lejos, en promedio, están las predicciones del valor real en términos porcentuales. Es decir, responde a la pregunta:

“¿En promedio, cuánto me estoy equivocando en porcentaje respecto al valor real?”

Es una métrica intuitiva porque se expresa en porcentaje, lo cual facilita la interpretación y comparación entre modelos y datasets.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás prediciendo el gasto mensual de una familia, y tus predicciones son:

* Real: S/ 500 → Predicho: S/ 550 → Error = 10%
* Real: S/ 1000 → Predicho: S/ 1100 → Error = 10%

Aunque el error absoluto es diferente (50 y 100 soles), el error proporcional es el mismo.

Piensa en MAPE como una especie de "termómetro" de precisión: te dice en promedio cuánto te estás desviando en porcentaje del valor que deberías predecir.

**Advertencia**

MAPE no debe usarse cuando hay valores reales cercanos a cero ya que:

* La división por cero o valores muy pequeños puede inflar exageradamente el error.
* No es simétrica: penaliza más las sobreestimaciones que las subestimaciones.

### Fórmula:

$$\text{MAPE} = \frac{100\%}{n} \sum_{i=1}^{n} \left| \frac{y_i - \hat{y}_i}{y_i} \right|$$

### Interpretación:

* MAPE = 0%: predicción perfecta.
* 0% < MAPE ≤ 10%: error muy bajo → excelente modelo.
* 10% < MAPE ≤ 20%: error bajo → buen modelo.
* 20% < MAPE ≤ 50%: error considerable → modelo puede mejorar.
* MAPE > 50%: error muy alto → modelo pobre.

Esta métrica es muy útil en contextos empresariales y financieros donde se requiere comunicar el rendimiento del modelo en términos comprensibles (porcentaje).

---

## Error Porcentual Absoluto Simétrico (sMAPE)

### Descripción:

El sMAPE (Symmetric Mean Absolute Percentage Error) mide el error porcentual entre las predicciones y los valores reales, pero de manera simétrica, evitando algunas de las distorsiones del MAPE.

¿Qué mide esta métrica?

Mide qué tan alejadas están las predicciones respecto a los valores reales en términos porcentuales, pero dividiendo por la media absoluta de ambos. Su objetivo principal es:

Corregir el sesgo del MAPE y hacerlo más estable cuando los valores reales son pequeños o cercanos a cero.

Beneficio clave frente a MAPE

* MAPE puede explotar (valores muy altos) cuando los valores reales son cercanos a cero.
* sMAPE controla eso al considerar tanto la predicción como el valor real en el denominador.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que predices dos ventas:

* Real: 0.01 → Predicho: 0.02
* Con MAPE: 100%
* Con sMAPE: 66.67%

Esto muestra cómo sMAPE modera el impacto de valores pequeños, siendo más realista.

Puedes pensar en sMAPE como una especie de "balanza" que evalúa el error tomando en cuenta ambos valores (predicho y real) de forma justa y simétrica.

### Fórmula:

$$\text{sMAPE} = \frac{100\%}{n} \sum_{i=1}^{n} \frac{2 \cdot |y_i - \hat{y}_i|}{|y_i| + |\hat{y}_i|}$$

### Interpretación:

* Rango: $[0%, 200%]$
* sMAPE = 0%: predicción perfecta.
* 0% < sMAPE ≤ 10%: error extremadamente bajo.
* 10% < sMAPE ≤ 20%: error bajo, modelo preciso.
* 20% < sMAPE ≤ 50%: error moderado, aceptable en casos reales.
* sMAPE > 50%: error alto, modelo a revisar.
* sMAPE ≈ 200%: predicción completamente equivocada (caso extremo).

---

## Coeficiente de Determinación ($R^2$)

### Descripción:

El $R^2$ mide cuánta de la variabilidad total del valor objetivo (target) puede ser explicada por el modelo. Es una métrica centrada en evaluar qué tan bien el modelo replica la variabilidad de los datos reales.

Objetivo de la métrica:

Expresar la proporción de la varianza de la variable dependiente que es explicada por las variables independientes.

En otras palabras, cuanto más cerca esté $R^2$ de 1, mejor el modelo está capturando los patrones reales del conjunto de datos.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Piensa que estás intentando predecir las notas de estudiantes en función de las horas que estudian.

* Si $R^2$ = 1, tus predicciones coinciden perfectamente con las notas reales.
* Si $R^2$ = 0, tu modelo no lo hace mejor que predecir el promedio de todas las notas.
* Si $R^2$ < 0, ¡tu modelo es peor que simplemente adivinar el promedio!

Es como calificar al modelo con una nota entre 0 y 1, donde 1 significa perfecto entendimiento del fenómeno.

### Fórmula:

$$R^2 = 1 - \frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{\sum_{i=1}^{n} (y_i - \bar{y})^2}$$

* Donde:
    - $y_i$ es el valor real.
    - $\hat{y}_i$ es el valor predicho.
    - $\bar{y}$ media de los valores reales.

### Interpretación:

Rango típico: $(-\infty,1]$

* $R^2$ = 1 → predicción perfecta.
* $R^2$ ≈ 0.9 a 1 → modelo excelente, explica casi toda la variabilidad.
* $R^2$ ≈ 0.5 a 0.9 → modelo útil, buena capacidad predictiva.
* $R^2$ ≈ 0 a 0.5 → modelo débil, explica poco la variabilidad.
* $R^2$ < 0 → el modelo es peor que una línea horizontal (es decir, peor que predecir el promedio).

---

## Coeficiente de Determinación Ajustado ($R^2$-adj)

### Descripción:

El $R^2$ ajustado es una versión modificada del $R^2$ que penaliza la inclusión de variables irrelevantes.
Mientras que el $R^2$ tradicional siempre aumenta o se mantiene al añadir más variables, el $R^2$ ajustado solo aumenta si la nueva variable mejora genuinamente el modelo.

Objetivo de la métrica:

Evaluar la proporción de varianza explicada por el modelo, ajustando por el número de predictores.
Esto permite una evaluación más honesta del desempeño del modelo, especialmente cuando se añaden muchas variables.

Es muy útil cuando estás comparando modelos con distinto número de variables predictoras.

Beneficios

* Ajusta automáticamente por complejidad del modelo.
* Ideal para selección de características: penaliza la sobreinclusión de variables.
* Ofrece una evaluación más realista del rendimiento en modelos múltiples.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás tratando de predecir el salario de una persona:

* Tienes variables como edad, años de experiencia, y nivel educativo.
* Si decides incluir la "cantidad de lápices que tiene en casa", el $R^2$ común podría subir un poco (por puro azar), pero el $R^2$ ajustado lo penalizaría porque esta variable no aporta valor real.

Piensa en el $R^2$ ajustado como un guardia de seguridad estadístico: no deja entrar variables que no justifiquen su presencia.

### Fórmula:

$$R_{\text{ajustado}}^2 = 1 - \left(1 - R^2\right) \cdot \frac{n - 1}{n - p - 1}$$

* Donde:

    - $R^2$: coeficiente de determinación clásico
    - $n$: número de observaciones
    - $p$: número de predictores (variables independientes)

### Interpretación:

* Rango: $(-\infty,1]$
* $R^2$ ajustado $\approx$ 1 $\to$ el modelo explica casi toda la variabilidad y no está sobreajustado.
* $R^2$ ajustado $\downarrow$ $\to$ al añadir variables sin valor predictivo, el valor disminuye.
* $R^2$ ajustado $\lt$ 0 $\to$ el modelo es peor que una constante.

Comparado con $R^2$:

| Situación                   | R² tradicional     | R² ajustado |
| --------------------------- | ------------------ | ----------- |
| Añades variable útil        | Sube               | Sube        |
| Añades variable irrelevante | Sube o se mantiene | Baja        |

---

## Coeficiente de Correlación de Pearson

### Descripción:

El Coeficiente de Correlación de Pearson mide la fuerza y la dirección de la relación lineal entre dos variables.
En el contexto de evaluación de modelos de regresión, compara qué tan alineados están los valores reales (y_real) con los valores predichos (y_pred), en términos de relación lineal.

Objetivo de la métrica:

Cuantificar cuán bien las predicciones siguen una tendencia lineal respecto a los valores reales.
A diferencia de MAE o RMSE, Pearson no mide error, sino alineación lineal.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tú y un amigo van al gimnasio y cada día anotan cuánto levantan en peso. Si cada vez que tú levantas más, él también, entonces tienen una alta correlación positiva.
Si tú levantas más y él menos, hay una correlación negativa.
Si no hay patrón, entonces la correlación es cercana a 0.

Beneficios

* Permite evaluar si el modelo sigue la tendencia general de los datos reales.
* Útil como métrica complementaria a R², RMSE o MAE.
* Buena herramienta de diagnóstico: valores bajos de r indican falta de alineación lineal, incluso si el error parece bajo.

Aplicado a modelos:

* Si y_pred sube cada vez que y_real sube, y baja cuando y_real baja, hay alta correlación.
* Si no siguen ninguna relación, tu modelo no está captando la tendencia de los datos.

### Fórmula:

$$r = \frac{\sum_{i=1}^{n} (y_i - \bar{y})(\hat{y}_i - \bar{\hat{y}})}{\sqrt{\sum_{i=1}^{n} (y_i - \bar{y})^2} \cdot \sqrt{\sum_{i=1}^{n} (\hat{y}_i - \bar{\hat{y}})^2}}$$

* Donde:
    - $y_i$ es el valor real.
    - $\hat{y}_i$ es el valor predicho.
    - $\bar{y}$ media de los valores reales.
    - $\bar{\hat{y}}$ media de los valores predichos

### Interpretación:

* Rango: $[-1,1]$

| Valor de Pearson (r) | Interpretación                                  |
| -------------------- | ----------------------------------------------- |
| $r \approx 1$        | Fuerte correlación positiva (linealidad alta)   |
| $r \approx 0$        | Sin correlación lineal                          |
| $r \approx -1$       | Fuerte correlación negativa (opuestos lineales) |

Lo ideal es que Pearson r esté cerca de 1 para modelos de regresión.

---

## Coeficiente de Correlación de Spearman

### Descripción:

El Coeficiente de Spearman mide la fuerza y dirección de la relación monótona entre dos variables, es decir, si a medida que una variable aumenta, la otra también tiende a aumentar o disminuir, sin importar la forma exacta de la relación.

Objetivo de la métrica:
Evaluar si hay una relación creciente o decreciente consistente entre los valores reales (y_true) y las predicciones (y_pred), aunque no sea lineal.

Diferencia con Pearson:

* Pearson mide relación lineal (depende de las magnitudes).
* Spearman mide relación monótona (depende solo del orden/rango de los datos).
* Spearman usa los rangos en lugar de los valores reales para el cálculo.

Beneficios

* Útil cuando los datos tienen relaciones no lineales pero crecientes/decrecientes.
* Más robusto a valores atípicos que Pearson.
* Ideal en casos donde importa más el orden que el valor exacto (ej: rankings, preferencias).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supón que estás ordenando estudiantes por notas. Pearson compara las notas reales de cada uno, mientras que Spearman se enfoca en el ranking.

Si las predicciones de tu modelo no aciertan las cifras exactas, pero sí el orden (quién sacó más que quién), entonces Spearman será alto, aunque Pearson no lo sea.

Por ejemplo:

* y_true = $[20, 18, 10]$
* y_pred = $[8, 6, 1]$

Aunque los valores están en diferente escala, el orden es el mismo, así que Spearman $\approx$ 1.

### Fórmula:

$$r_s = 1 - \frac{6 \sum d_i^2}{n(n^2 - 1)}$$

* Donde:
    - $d_i$=diferencia entre los rangos de $y_i$ y $\hat{y}_i$
    - $n$ = número de observaciones

### Interpretación:

Rango: $[-1,1]$

| Valor de Spearman ($r_s$) | Interpretación                       |
| ------------------------- | ------------------------------------ |
| $r_s \approx 1$           | Fuerte relación monótona creciente   |
| $r_s \approx 0$           | Sin relación monótona                |
| $r_s \approx -1$          | Fuerte relación monótona decreciente |

Es normal que Spearman sea alto aunque Pearson no lo sea, si el orden se mantiene pero no la escala.

---

## Error Absoluto Mediano (MedAE)

### Descripción:

El MedAE mide la mediana de los errores absolutos entre los valores reales (y_true) y las predicciones (y_pred).

Objetivo de la métrica:
Evaluar la precisión central del modelo, indicando cuánto se equivocó en el caso típico, ignorando valores extremos.

A diferencia del MAE (que usa el promedio de los errores absolutos), MedAE usa la mediana, lo que lo hace más robusto a valores atípicos. Es decir, si tu modelo se equivocó muchísimo en unos pocos puntos, MedAE no se verá tan afectado como MAE.

Beneficios:

* Muy robusto a valores atípicos.
* Útil cuando nos interesa el error típico del modelo, más que el promedio.
* Fácil de interpretar: “el error más común que comete el modelo”.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que predices los ingresos mensuales de 7 personas, y obtienes los siguientes errores absolutos:

$$errores = [100, 110, 95, 105, 90, 102, 9000]$$

* El MAE se ve afectado por ese error de 9000.
* El MedAE toma el valor del medio (ordenado), que es 102, representando el error típico sin dejarse influenciar por el valor extremo.

Es como preguntar: “¿Cuál es el error más común del modelo?”
En lugar de “¿Cuál es el promedio, aunque se haya equivocado mucho en pocos casos?”

### Fórmula:

$$\text{MedAE} = \text{median} \left( \left| y_i - \hat{y}_i \right| \right)$$

* Donde:
    - $y_i$ valor real
    - $\hat{y}_i$ valor predicho
    - $|y_i-\hat{y}_i|$ error absoluto

### Interpretación:

Rango: $[0,\infty)$

| Valor de MedAE | Interpretación                                              |
| -------------- | ----------------------------------------------------------- |
| ≈ 0            | El modelo predice con alta precisión en la mayoría de casos |
| Bajo           | La mayoría de los errores absolutos son pequeños            |
| Alto           | En general, el modelo se desvía bastante del valor real     |

---

## Percentil 90 del Error Absoluto

### Descripción:

El Percentil 90 del Error Absoluto mide cuánto se equivoca el modelo en los peores casos típicos, más concretamente en el 10% más alto de los errores.

Objetivo de la métrica:

Identificar el nivel de error que el modelo no supera en el 90% de las predicciones.

No mide el error promedio ni el típico (como el MAE o MedAE), sino que responde a la pregunta:

“¿Qué tan grande es el error en los peores casos comunes, dejando fuera los errores más extremos?”

Por eso se utiliza el percentil 90, porque es lo suficientemente alto como para mostrar el rendimiento en escenarios desfavorables, pero sin llegar a ser tan extremo como un máximo absoluto, que puede ser un outlier.

Beneficios

* Ideal para contextos donde el peor rendimiento habitual importa (ej. salud, finanzas).
* Más robusto que usar el máximo error.
* Útil para detectar falta de consistencia en el modelo.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Piensa en llegar tarde al trabajo. Si calculas el promedio de tus retrasos, y un día llegaste 2 horas tarde, eso arruina el promedio.
Pero si quieres saber:

“¿Cuánto me retraso en los peores días normales, sin contar el peor de todos?”

El percentil 90 te responde esa pregunta.
Es decir:

“El 90% de las veces, llego con menos de 15 minutos de retraso.”

### Fórmula:

$$\text{P90 Error} = \text{Percentile}_{\;90} \left( \left| y_i - \hat{y}_i \right| \right)$$

* Donde:
    - $y_i$ valor real
    - $\hat{y}_i$ valor predicho
    - $|y_i-\hat{y}_i|$ error absoluto

### Interpretación:

Rango: $[0,\infty)$

| Valor de P90 | Interpretación                                                                          |
| ------------ | --------------------------------------------------------------------------------------- |
| Bajo         | En el 90% de los casos, el error fue pequeño. Modelo confiable.                         |
| Alto         | El modelo tiene errores grandes incluso entre los "peores comunes". Puede ser riesgoso. |

---

## Log-Verosimilitud

### Descripción:

La log-verosimilitud mide cuán probable es que los errores del modelo provengan de una distribución normal centrada en cero. En otras palabras, cuantifica qué tan bien se ajustan los residuos del modelo (y_true - y_pred) a una distribución normal estándar.

Si los errores son pequeños y se distribuyen como una campana de Gauss (normal), el valor de la log-verosimilitud será más alto (menos negativo).

Si los errores son muy dispersos o no siguen una distribución normal, la log-verosimilitud será muy baja (más negativa).

Objetivo de la métrica:
Maximizar la log-verosimilitud equivale a encontrar los parámetros del modelo que explican mejor los datos observados bajo un supuesto probabilístico.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que eres un meteorólogo y tienes un modelo que predice la temperatura diaria. Luego de una semana, comparas las predicciones con los valores reales y obtienes los errores.

Ahora te preguntas:

“Si asumo que mi modelo comete errores de forma aleatoria y normal, ¿qué tan probable es que estos errores realmente vengan de una distribución normal?”

Eso es lo que calcula la log-verosimilitud: cuán probable es que los errores observados se expliquen bajo una distribución normal ideal.

### Fórmula:

$$\log L = \sum_{i=1}^{n} \log \left( \frac{1}{\sqrt{2\pi\sigma^2}} \exp\left( -\frac{(y_i - \hat{y}_i)^2}{2\sigma^2} \right) \right)$$

* Donde:
    - $y_i$ valor real
    - $\hat{y}_i$ valor predicho
    - $\sigma^2$ es la varianza de los errores (puede ser estimada).

### Interpretación:

Los valores de la log-verosimilitud suelen ser negativos (porque se toma el logaritmo de una probabilidad < 1). Lo que interesa es comparar entre modelos:

* Más cercano a cero (menos negativo): mejor ajuste, los errores parecen normales y pequeños.
* Más negativo: peor ajuste, los errores son grandes o no parecen normales.

| Log-Verosimilitud | Interpretación                          |
| ----------------- | --------------------------------------- |
| -100              | Ajuste aceptable                        |
| -300              | Ajuste mediocre                         |
| -900              | Muy mal ajuste, errores grandes y raros |

---

## Criterio de Información de Akaike (AIC)

### Descripción:

El AIC es una métrica que combina dos cosas:

* Qué tan bien se ajusta el modelo a los datos (usando log-verosimilitud).
* Qué tan complejo es el modelo (cuántos parámetros tiene).

Objetivo de la métrica: Encontrar un modelo que explique bien los datos con la menor complejidad posible.
Es una métrica de compromiso entre ajuste y simplicidad.

Mientras menor sea el AIC, mejor es el modelo según esta métrica.

Se suele usar para:

* Comparar modelos de regresión (lineales, GLM, etc.) para elegir el que mejor se ajusta sin sobreajustar.
* Selección de variables: permite descartar modelos innecesariamente complejos.
* Común en estadística tradicional, modelado probabilístico y contextos donde se trabaja con máxima verosimilitud.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supón que estás armando una mochila para un viaje. Quieres meter todo lo necesario (buen ajuste), pero sin llevar peso de más (complejidad).

* Si llevas pocos objetos pero no cubres tus necesidades: mal.
* Si llevas muchas cosas pero innecesarias: también mal.
* Si llevas lo justo y necesario: perfecto.

El AIC actúa igual. Penaliza los modelos que se ajustan muy bien pero usan demasiados parámetros, y también los que no se ajustan bien.

### Fórmula:

$$\text{AIC} = 2k - 2 \log L$$

* Donde:
    - $k$: número de parámetros del modelo
    - $log L$: log-verosimilitud del modelo

### Interpretación:

No existe un rango fijo de interpretación como en otras métricas (no va de 0 a 1). AIC solo tiene sentido al compararlo entre modelos entrenados sobre los mismos datos.

| Modelo   | AIC  | Interpretación                 |
| -------- | ---- | ------------------------------ |
| Modelo A | 1420 | Mejor (más bajo que los demás) |
| Modelo B | 1530 | Peor                           |
| Modelo C | 1475 | Intermedio                     |

Un AIC más bajo indica un mejor equilibrio entre ajuste y simplicidad.

---

## Criterio de Información Bayesiano (BIC)

### Descripción:

El BIC es una métrica usada para seleccionar modelos estadísticos basada en:

* Qué tan bien se ajusta el modelo a los datos (log-verosimilitud).
* Qué tan complejo es el modelo, pero con una penalización más fuerte que la del AIC.

Objetivo de la métrica: Encontrar un modelo que explique los datos de manera efectiva sin sobreajustarse, privilegiando modelos más simples si el ajuste es comparable.

En comparación con AIC, el BIC penaliza más la complejidad, sobre todo cuando el tamaño de la muestra es grande.

Se suele usar en situaciones como:

* Selección de modelos de regresión, especialmente con muchas variables.
* Comparación entre modelos de distinta complejidad.
* Contextos donde se prioriza la parsimonia (modelo simple pero explicativo), como en estadística clásica o bayesiana.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supón que estás evaluando currículums para un puesto:

* AIC es como un reclutador que valora un buen CV, aunque venga con mucha experiencia redundante.
* BIC es como un reclutador más estricto: valora lo relevante y penaliza el exceso de información innecesaria, especialmente si tiene muchos candidatos para revisar (tamaño de muestra grande).

Así, el BIC prefiere un CV conciso y efectivo: ajuste bueno con menos “ruido” (parámetros).

### Fórmula:

$$\text{BIC} = \ln(n) \cdot k - 2 \log L$$

* Donde:
    - $n$: número de observaciones (tamaño de muestra).
    - $k$: número de parámetros del modelo.
    - $log L$: log-verosimilitud del modelo.

### Interpretación:

Igual que con AIC, no se interpreta de forma absoluta. Se usa para comparar modelos sobre los mismos datos:

| Modelo   | BIC | Interpretación      |
| -------- | --- | ------------------- |
| Modelo A | 930 | Mejor (el más bajo) |
| Modelo B | 980 | Peor                |
| Modelo C | 960 | Intermedio          |

Un BIC más bajo indica mejor modelo, considerando simplicidad y buen ajuste.

---

## Coeficiente de Theil’s U

### Descripción:

El coeficiente de Theil’s U mide la precisión de un modelo de predicción comparándolo con un modelo ingenuo o de referencia, generalmente aquel que predice que el siguiente valor será igual al anterior.

Objetivo de la métrica:
Evaluar qué tan bueno es tu modelo en comparación con una estrategia simple como el modelo ingenuo. Ideal en series de tiempo.

Se suele usar cuando:

* Modelos de predicción de series temporales.
* Evaluar si un modelo avanzado realmente mejora frente a predicciones simples.
* Comparar el valor añadido de modelos complejos vs estrategias de bajo esfuerzo.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás haciendo pronósticos del precio de un producto. Tienes dos formas de hacerlo:

* Tu modelo avanzado (por ejemplo, un Random Forest o una Red Neuronal).
* Un vecino que simplemente dice: “Mañana costará igual que hoy”.

El coeficiente de Theil’s U compara tu modelo con el vecino.

* Si el valor es menor que 1, tu modelo lo hace mejor que el vecino.
* Si es igual a 1, tu modelo es igual de bueno que el vecino.
* Si es mayor que 1, el vecino (modelo ingenuo) es mejor.

### Fórmula:

$$U = \frac{\sqrt{ \frac{1}{n} \sum_{t=1}^{n} (y_t - \hat{y}_t)^2 }}{\sqrt{ \frac{1}{n} \sum_{t=1}^{n} (y_t - y_{t-1})^2 }}$$

* Donde:
    - $y_t$: valor real en el tiempo $t$.
    - $\hat{y}_t$: valor predicho por el modelo.
    - $y_{t-1}$: valor anterior (modelo ingenuo).
    - $n$: número de observaciones.

### Interpretación:

| Theil’s U | Interpretación                                             |
| --------- | ---------------------------------------------------------- |
| < 1       | El modelo predice **mejor que el ingenuo**                 |
| = 1       | El modelo tiene **el mismo rendimiento** que el ingenuo    |
| > 1       | El modelo predice **peor que el ingenuo**                  |

Mientras más se acerque a 0, mejor el modelo. El ideal es que sea mucho menor que 1.

---

## Error Relativo Cuadrático Medio (RRMSE)

### Descripción:

El RRMSE mide qué tan grande es el error cuadrático medio (RMSE) en relación con la magnitud de los valores reales observados.
Es una forma escalada del RMSE que facilita comparar modelos entre datasets con diferentes escalas.

Objetivo de la métrica:
Comparar el rendimiento de modelos entre datasets o variables con distintas magnitudes, eliminando el sesgo por escala.
Nos dice qué tan grande es el error, en proporción al valor medio de la variable real.

Se usa cuando:

* Comparar modelos entrenados en datasets con diferentes escalas.
* Evaluar el rendimiento de un modelo cuando el valor de la variable objetivo tiene un orden de magnitud elevado o variable.
* Reportar resultados con una métrica entendible en términos relativos.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supongamos que estás prediciendo el ingreso mensual de personas.
Tu modelo tiene un RMSE de 1000. Pero…

* Si el ingreso promedio es 2000, un error de 1000 es mucho (50% del valor medio).
* Si el ingreso promedio es 10,000, un error de 1000 es poco (10% del valor medio).

Entonces el RRMSE permite saber cuánto representa ese error respecto al promedio de lo que estás prediciendo.

### Fórmula:

$$\text{RRMSE} = \frac{ \sqrt{ \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 } }{ \bar{y} }$$

* Donde:
    - $y_i$: valor real
    - $\hat{y}_i$: valor predicho
    - $\bar{y}$: media de los valores reales
    - $n$: número de observaciones

### Interpretación:

| RRMSE     | Interpretación                                               |
| --------- | ------------------------------------------------------------ |
| 0         | Predicción perfecta                                          |
| 0 – 0.1   | Muy buen modelo (bajo error relativo)                        |
| 0.1 – 0.2 | Modelo aceptable                                             |
| 0.2 – 0.5 | Error moderado (el modelo se puede mejorar)                  |
| > 0.5     | Error alto respecto al valor medio (modelo poco confiable)   |

Cuanto más bajo sea el RRMSE, mejor es el modelo. Idealmente menor a 0.2.

---

## Índice de Concordancia (d de Willmott):

### Descripción:

El índice de concordancia de Willmott (d) evalúa qué tan bien predice un modelo al compararse con la media de los valores reales.

Objetivo de la métrica:
Medir cuánto se asemejan las predicciones a los valores reales, teniendo en cuenta tanto el error como la variabilidad de los datos.
A diferencia del $R^2$, no asume linealidad y no penaliza tanto los errores extremos. Por eso se considera una métrica más robusta y flexible.

Suele usarse cuando:

* Modelos de regresión en meteorología, hidrología, y ciencias ambientales (donde esta métrica se originó).
* Comparación de modelos con distribución no necesariamente normal o lineal.
* Evaluación cuando hay valores extremos y no queremos penalizarlos tanto como el MSE.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás prediciendo las notas finales de un grupo de estudiantes.
Supón que el promedio real es 12 (en una escala de 0 a 20). Ahora:

* Si tu modelo predice todo en 12, acierta el promedio, pero no detecta la variación individual.
* El índice d de Willmott va más allá: mide qué tan bien el modelo reproduce los valores individuales, en comparación con solo usar la media.

Por eso, valores cercanos a 1 indican que el modelo reproduce bien tanto la media como la dispersión de los datos.

### Fórmula:

$$d = 1 - \frac{ \sum_{i=1}^{n} (y_i - \hat{y}_i)^2 }{ \sum_{i=1}^{n} \left( | \hat{y}_i - \bar{y} | + | y_i - \bar{y} | \right)^2 }$$

* Donde:
    - $y_i$: valor real
    - $\hat{y}_i$: valor predicho
    - $\bar{y}$: media de los valores reales
    - $n$: número de observaciones

### Interpretación:

| d de Willmott | Interpretación                                               |
| ------------- | ------------------------------------------------------------ |
| 1             | Predicción perfecta                                          |
| 0.8 – 1       | Alta concordancia (modelo muy bueno)                         |
| 0.6 – 0.8     | Concordancia aceptable (modelo usable)                       |
| 0.4 – 0.6     | Baja concordancia                                            |
| 0 – 0.4       | El modelo no reproduce bien los datos reales                 |
| < 0           | El modelo es peor que usar la media de los valores reales    |

A diferencia del $R^2$, el índice d no puede ser negativo, a menos que se modifique para obtener la versión $d_1$ ajustada.

---

## Desviación Estándar del Error (SDE)

### Descripción:

La Desviación Estándar del Error (SDE) mide la variabilidad de los errores de predicción de un modelo.
En otras palabras, nos dice qué tan dispersos están los errores respecto a su media (que muchas veces es cero si el modelo no tiene sesgo sistemático).

Objetivo de la métrica:

Capturar cuánto varían los errores individuales del modelo, más allá del promedio. Mientras el MAE o el MSE nos hablan del error medio, el SDE nos habla de la consistencia del modelo:

* Si todos los errores son similares → SDE será baja.
* Si hay mucha variación entre errores → SDE será alta.

Se usa cuando:

* Evaluar la consistencia del modelo, no solo su precisión.
* Comparar modelos con igual MAE o MSE pero diferente comportamiento en los errores.
* Analizar si un modelo produce errores impredecibles (ruidosos).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes dos estudiantes que predicen temperaturas:

* Estudiante A siempre se equivoca por 2 grados, ya sea por exceso o por defecto.
* Estudiante B a veces acierta, a veces se equivoca por 5 grados, otras veces por 1 grado.

Ambos podrían tener el mismo MAE (error medio), pero el Estudiante A tiene menor SDE, porque sus errores son más consistentes.

### Fórmula:

$$\text{SDE} = \sqrt{ \frac{1}{n} \sum_{i=1}^{n} \left( (y_i - \hat{y}_i) - \overline{e} \right)^2 }$$

* Donde:
    - $y_i$: valor real
    - $\hat{y}_i$: valor predicho
    - $\hat{e}$: media de los errores $e_i = y_i - \hat{y}_i$
    - $n$: número de observaciones

### Interpretación:

| SDE                  | Interpretación                                      |
| -------------------- | --------------------------------------------------- |
| Casi 0               | Modelo muy consistente (errores casi idénticos)     |
| Baja (p. ej. < 1)    | Errores estables, poca variabilidad                 |
| Media (1–3, depende) | Variabilidad moderada en los errores                |
| Alta (> 3, depende)  | Modelo inconsistente, errores con alta dispersión   |

No hay rangos "universales", ya que depende de la escala de la variable objetivo. Por eso se interpreta en relación al contexto del problema.

---

## Bias del Modelo (Sesgo Promedio)

### Descripción:

El Bias del modelo mide el promedio de los errores de predicción. Es decir, calcula la diferencia media entre lo que predice el modelo y los valores reales.
Es una métrica que no se enfoca en la magnitud del error, sino en su dirección:

* Si el valor es positivo, el modelo suele subestimar (predice valores más bajos que los reales).
* Si el valor es negativo, el modelo tiende a sobreestimar (predice valores más altos que los reales).
* Si el valor está cerca de cero, el modelo no tiene un sesgo sistemático.

Objetivo de la métrica:
Detectar si el modelo tiene un sesgo consistente en sus predicciones.

Se suele usar cuando:

* Diagnosticar si el modelo tiende a equivocarse hacia un lado.
* Verificar si es necesario aplicar una corrección de sesgo (por ejemplo, ajustar la predicción sumando o restando un valor constante).
* Complementar métricas como MAE y RMSE, que no revelan la dirección del error.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina a un meteorólogo que predice la temperatura cada día durante una semana. Si todos los días predice 2°C menos que la temperatura real, su error promedio (bias) será -2°C.

Aunque su error absoluto puede ser constante, el sesgo muestra que tiene una tendencia a subestimar siempre, lo cual es importante corregir.

### Fórmula:

$$\text{Bias} = \frac{1}{n} \sum_{i=1}^{n} ( \hat{y}_i - y_i )$$

* Donde:
    - $y_i$: valor real
    - $\hat{y}_i$: valor predicho
    - $n$: número de observaciones

### Interpretación:

| Bias                                 | Interpretación                                        |
| ------------------------------------ | ----------------------------------------------------- |
| Cercano a 0 (p.ej. entre -0.1 y 0.1) | El modelo no tiene sesgo sistemático                  |
| Positivo                             | El modelo tiende a **subestimar**                     |
| Negativo                             | El modelo tiende a **sobreestimar**                   |
| Alto en valor absoluto               | Fuerte sesgo → el modelo tiene un error sistemático   |

La magnitud del bias debe ser interpretada según la escala de la variable objetivo. Un bias de 5 puede ser grande o pequeño dependiendo del contexto.

---

## Varianza Explicada

### Descripción:

La Varianza Explicada mide qué proporción de la variabilidad de los valores reales puede ser explicada por el modelo.
En otras palabras, evalúa cuán bien las predicciones del modelo reflejan la variabilidad de la variable objetivo.

Objetivo de la métrica:
Capturar la capacidad del modelo para explicar la dispersión de los datos reales. Si la variabilidad del target es muy bien representada por las predicciones, la varianza explicada será alta.

A diferencia del $R^2$, esta métrica no penaliza el sesgo del modelo, sino que se centra en la forma y variabilidad de las predicciones.

Se suele usar para:

* Evaluar modelos de regresión cuando se quiere saber cuánto del comportamiento del target está siendo modelado.
* Útil cuando el modelo puede tener cierto sesgo, pero se desea ver si al menos "sigue la forma de los datos".
* Se usa mucho en problemas donde lo importante es detectar variaciones, tendencias o patrones más que los valores exactos.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás viendo cómo varía la cantidad de lluvia durante todo un año en una ciudad.

* Si tu modelo logra predecir correctamente los días de lluvia fuerte y los de poca lluvia (es decir, sigue bien la forma de los datos), aunque tenga un pequeño sesgo, su varianza explicada será alta.
* Si el modelo predice valores muy similares todo el tiempo (no capta los picos ni los valles), su varianza explicada será baja.

Así, la varianza explicada te dice si el modelo entiende la dinámica general del fenómeno.

### Fórmula:

$$\text{Explained Variance} = 1 - \frac{\operatorname{Var}(y - \hat{y})}{\operatorname{Var}(y)}$$

* Donde:
    - $Var(y-\hat{y})$: varianza del error
    - $Var(y)$: varianza real de los valores verdaderos

### Interpretación:

| Valor de la métrica | Interpretación                                                        |
| ------------------- | --------------------------------------------------------------------- |
| 1.0                 | El modelo explica perfectamente toda la variabilidad.                 |
| Entre 0.9 y 1.0     | Excelente explicación de la variabilidad.                             |
| Entre 0.7 y 0.9     | Buena capacidad para capturar la variación.                           |
| Entre 0.4 y 0.7     | Aceptable, pero podría mejorar.                                       |
| Entre 0.0 y 0.4     | Pobre explicación: el modelo no está capturando bien la variabilidad. |
| Menor a 0           | Peor que usar la media como predicción constante.                     |

---

## Índice de Nash-Sutcliffe (NSE)

### Descripción:

El Índice de Nash-Sutcliffe (NSE) mide cuán bien las predicciones de un modelo replican los valores observados.
Evalúa la eficiencia del modelo comparándolo con un modelo base que simplemente predice la media de los valores reales.

Objetivo de la métrica:
Determinar si el modelo mejora sobre una simple predicción constante (la media). Si no lo hace, el NSE será bajo o negativo.

Es ampliamente usado en contextos donde se modelan series temporales continuas (como caudales de ríos, temperatura diaria, consumo energético, etc.), pero también es útil para cualquier tarea de regresión donde se quiera capturar la dinámica general del fenómeno.

Se suele usar para:

* Evaluar modelos de regresión que intentan predecir valores continuos en el tiempo o espacio.
* Muy común en hidrología, meteorología, agricultura, energía, etc.
* Ideal cuando se desea medir mejora con respecto a una base ingenua como la media.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que quieres predecir la cantidad de agua que pasa por un río cada día. Podrías usar un modelo complejo... o simplemente usar la media histórica del caudal como predicción constante.

El NSE compara tu modelo contra esa idea simple:

* Si tu modelo predice mejor que esa media, el NSE será positivo.
* Si predice igual de mal o peor, el NSE será 0 o incluso negativo.

Por eso, NSE es una buena manera de saber si tu modelo realmente está aprendiendo algo útil o solo “adivinando”.

### Fórmula:

$$\text{NSE} = 1 - \frac{\sum_{i=1}^{n}(y_i - \hat{y}_i)^2}{\sum_{i=1}^{n}(y_i - \bar{y})^2}$$

* Donde:
    - $y_i$: valor real
    - $\hat{y}_i$: valor predicho
    - $\bar{y}$: media de los valores reales

La fracción es el cociente entre el error del modelo y el error al usar la media como predicción.

### Interpretación:

| Valor de NSE   | Interpretación                                                         |
| -------------- | ---------------------------------------------------------------------- |
| **1.0**        | Predicción perfecta. El modelo replica exactamente los datos reales.   |
| **0.75 a 1.0** | Excelente modelo. Mejora mucho sobre la media.                         |
| **0.5 a 0.75** | Buen modelo. Explica gran parte de la variabilidad.                    |
| **0 a 0.5**    | Aceptable. Mejor que usar la media, pero limitado.                     |
| **0**          | El modelo es igual de malo que usar la media como predicción.          |
| **< 0**        | El modelo es peor que simplemente usar la media como predicción.       |

---
