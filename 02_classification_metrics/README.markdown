# <center><b>Métricas Para Modelos de Clasificación</b></center>

---

## Descripción

En los problemas de clasificación, el objetivo de un modelo es asignar correctamente a cada observación su clase correspondiente. A diferencia de la regresión, donde las salidas son continuas, aquí las predicciones son etiquetas discretas como “positivo/negativo” o “aprobado/desaprobado”. Para evaluar la calidad del modelo existen métricas específicas que analizan su rendimiento desde distintos ángulos: algunas indican qué tan frecuentemente acierta (exactitud), otras miden su capacidad para distinguir entre clases positivas y negativas (precisión, recall, F1-score), y otras evalúan su comportamiento en distintos umbrales (AUC-ROC, AUC-PR). Utilizar varias métricas es crucial porque ningún indicador por sí solo refleja completamente la performance, especialmente en escenarios con clases desbalanceadas. Además, herramientas visuales como la matriz de confusión permiten entender cómo se distribuyen aciertos y errores entre las clases. Mediante ejemplos con datos simulados, podremos explorar la interpretación, ventajas y limitaciones de estas métricas, así como su cálculo en Python, para tomar decisiones más informadas al evaluar modelos de clasificación binaria y multiclase.

---

## Matriz de Confusión

### Descripción:

La Matriz de Confusión es una tabla resumen que se utiliza para evaluar el rendimiento de un modelo de clasificación. Permite ver cómo de bien o mal está clasificando el modelo, separando las predicciones correctas de las incorrectas por clase.

¿Qué representa?
Representa la cantidad de aciertos y errores del modelo, discriminando entre clases positivas y negativas. A diferencia de una métrica única como el Accuracy, la matriz de confusión te dice en qué se está equivocando tu modelo.

Se sueles usar para:

* Evaluar el rendimiento general de un modelo de clasificación.
* Detectar si el modelo tiene sesgos (por ejemplo, muchos falsos negativos en cáncer).
* Visualizar errores comunes para decidir ajustes en el modelo.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supongamos que desarrollas un modelo que detecta si un correo es spam o no spam.
Tu modelo analiza 100 correos, y estos son los resultados:

* 50 eran spam reales. Detectó 45 correctamente (TP) y 5 los consideró erróneamente como no spam (FN).
* 50 eran no spam. Detectó 40 correctamente (TN), pero clasificó erróneamente 10 como spam (FP).

Entonces la matriz de confusión sería:

|                  | Predicho Spam | Predicho No Spam |
| ---------------- | ------------- | ---------------- |
| **Real Spam**    | 45 (**TP**)   | 5 (**FN**)       |
| **Real No Spam** | 10 (**FP**)   | 40 (**TN**)      |

Esto te da una visión completa del rendimiento del modelo, no solo un valor global.

### Formulación:

|                   | Predicho Positivo | Predicho Negativo |
| ----------------- | ----------------- | ----------------- |
| **Real Positivo** | **TP**            | **FN**            |
| **Real Negativo** | **FP**            | **TN**            |

* TP (True Positive): Reales positivos correctamente predichos.
* TN (True Negative): Reales negativos correctamente predichos.
* FP (False Positive): Reales negativos mal clasificados como positivos.
* FN (False Negative): Reales positivos mal clasificados como negativos.

### Interpretación:

No hay un “rango” para la matriz como tal, lo importante es ver qué tan alto es TP y TN y qué tan bajo FP y FN.

* Un buen modelo tendrá TP y TN altos, y FP y FN bajos.
* Un modelo sesgado puede tener FP o FN desproporcionadamente altos, lo que debe corregirse.

---

## Accuracy (Exactitud)

### Descripción:

El Accuracy, o Exactitud, es una métrica que mide la proporción de predicciones correctas realizadas por el modelo con respecto al total de predicciones. Es decir, nos indica qué tan frecuentemente el modelo acierta en sus predicciones sin distinguir entre clases.

¿Qué representa?
El accuracy mide de forma global qué tan bien predice el modelo. Evalúa cuántas veces predijo la clase correcta, en comparación con todas las veces que tuvo que predecir.

Importante: Aunque es útil, puede ser engañosa si las clases están desbalanceadas. Por eso, siempre debe complementarse con otras métricas (como precision, recall o f1-score), especialmente en casos donde una clase ocurre mucho más que otra.

Se usa para:

* Problemas de clasificación balanceada.
* Diagnóstico rápido del rendimiento general de un modelo.
* Modelos de clasificación binaria o multiclase donde todas las clases tienen igual importancia.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que eres un maestro corrigiendo 100 exámenes de verdadero/falso. Si corriges 90 respuestas correctamente, entonces tienes un accuracy del 90%.

O más cotidiano:

Supón que estás identificando manzanas y naranjas en una caja de frutas. Si de 50 frutas clasificaste correctamente 45 (sin importar cuál es manzana o cuál es naranja), tu exactitud fue del 90%. Pero si 90% de las frutas eran manzanas y tú simplemente dijiste "todo es manzana", también tendrías 90% de accuracy, ¡aunque nunca detectaste una naranja! Esto muestra por qué el accuracy puede ser engañoso en casos desbalanceados.

### Formulación:

La matriz de confusión te puede ayudar a visualizarlo mejor:

|                   | **Predicho Positivo**   | **Predicho Negativo**   |
| ----------------- | ----------------------- | ----------------------- |
| **Real Positivo** | Verdadero Positivo (TP) | Falso Negativo (FN)     |
| **Real Negativo** | Falso Positivo (FP)     | Verdadero Negativo (TN) |

$$\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}$$

### Interpretación:

Rango: $[0, 1]$

| Valor de Accuracy | Interpretación                                           |
| ----------------- | -------------------------------------------------------- |
| **1.0 (100%)**    | El modelo acertó en todas las predicciones. Excelente.   |
| **0.9 a 0.99**    | Muy buen desempeño en general.                           |
| **0.7 a 0.89**    | Aceptable, pero depende del problema.                    |
| **0.5 a 0.69**    | Puede ser mejor que el azar, pero no es ideal.           |
| **< 0.5**         | Peor que adivinar aleatoriamente. Muy bajo.              |

---

## Error Rate (Tasa de error)

### Descripción:

La Error Rate, o Tasa de error, mide la proporción de predicciones incorrectas que realiza un modelo respecto al total de predicciones. Es el complemento del Accuracy, lo que significa que mide cuántas veces el modelo se equivoca.

¿Qué representa?
Representa la frecuencia con la que el modelo falla. En lugar de preguntarnos "¿cuántas veces acierta?", nos preguntamos "¿con qué frecuencia se equivoca?".

Si el objetivo del Accuracy es evaluar la cantidad de aciertos, el de Error Rate es evaluar la cantidad de errores.

Se usa para:

* Evaluación general del desempeño de modelos de clasificación.
* Interpretación complementaria al Accuracy (cuando se quiere analizar los errores).
* Análisis rápido de desempeño cuando se quiere minimizar errores más que maximizar aciertos.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes un detector de humo. Lo activas 100 veces, y en 90 ocasiones detecta correctamente si hay humo o no. Eso significa que en 10 ocasiones falló, es decir, su tasa de error es del 10%.

O supongamos que un estudiante responde 80 preguntas de un examen de 100 correctamente. Tiene un accuracy del 80%, pero su tasa de error es del 20%, ya que se equivocó en 20 preguntas.

### Formulación:

|                   | **Predicho Positivo**   | **Predicho Negativo**   |
| ----------------- | ----------------------- | ----------------------- |
| **Real Positivo** | Verdadero Positivo (TP) | Falso Negativo (FN)     |
| **Real Negativo** | Falso Positivo (FP)     | Verdadero Negativo (TN) |

$$\text{Error Rate} = 1 - \text{Accuracy}$$

$$\text{Error Rate} = \frac{FP + FN}{TP + TN + FP + FN}$$

### Interpretación:

Rango: $[0, 1]$

| Valor de Error Rate | Interpretación                                        |
| ------------------- | ----------------------------------------------------- |
| **0.0 (0%)**        | El modelo no comete errores. Perfecto.                |
| **0.01 a 0.1**      | Muy buen desempeño. Muy pocos errores.                |
| **0.1 a 0.3**       | Aceptable, aunque hay margen de mejora.               |
| **0.3 a 0.5**       | Bastantes errores. Se recomienda optimizar el modelo. |
| **> 0.5**           | El modelo falla más de lo que acierta. Inaceptable.   |

---

## Precision (Precisión por clase)

### Descripción:

La Precisión mide la calidad de las predicciones positivas de un modelo. Específicamente, de todas las veces que el modelo predijo una clase como positiva, cuántas veces acertó realmente.

¿Qué representa?
Representa la capacidad del modelo para evitar falsos positivos. Es útil cuando el costo de clasificar incorrectamente una instancia como positiva es alto (por ejemplo, diagnosticar erróneamente a alguien con una enfermedad grave).

Enfoque del modelo:

¿Cuántas de mis predicciones positivas fueron correctas?

Se usa para:

* Detección de fraudes: Evitar etiquetar transacciones válidas como fraudes.
* Spam filters: Asegurarse de que los correos clasificados como spam realmente lo sean.
* Diagnóstico médico: En enfermedades raras, no decir que alguien tiene la enfermedad si no está seguro.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tu modelo detecta si un correo es spam o no spam. Detectó 30 correos como spam, pero solo 20 de ellos realmente lo eran. Los otros 10 eran correos importantes que clasificó mal.

Aquí el modelo fue muy confiado en decir “esto es spam”, pero se equivocó 1 de cada 3 veces. Eso indica una precisión baja.

### Formulación:

|                   | **Predicho Positivo**   | **Predicho Negativo**   |
| ----------------- | ----------------------- | ----------------------- |
| **Real Positivo** | Verdadero Positivo (TP) | Falso Negativo (FN)     |
| **Real Negativo** | Falso Positivo (FP)     | Verdadero Negativo (TN) |

$$\text{Precision} = \frac{TP}{TP + FP}$$

### Interpretación:

| Rango de Precisión | Interpretación                                                                   |
| ------------------ | -------------------------------------------------------------------------------- |
| 0.0 - 0.5          | Muchas predicciones positivas fueron incorrectas (muchos FP).                    |
| 0.5 - 0.8          | Moderada: hay errores, pero el modelo aún identifica bien algunos positivos.     |
| 0.8 - 1.0          | Alta precisión: casi todas las predicciones positivas son correctas.             |
| = 1.0              | El modelo **nunca** predice positivo si no está seguro. No hay falsos positivos. |

Ojo: Un modelo puede tener precisión perfecta (1.0) simplemente evitando predecir positivos. Por eso se complementa con Recall.

---

## Recall (Sensibilidad, Tasa de Verdaderos Positivos)

### Descripción:

El Recall mide la capacidad del modelo para encontrar todos los casos positivos reales. Es decir, de todas las instancias que realmente eran positivas, ¿cuántas logró identificar correctamente el modelo?

¿Qué representa?
El recall representa la capacidad del modelo para no pasar por alto positivos reales. Es crucial cuando es más peligroso no detectar un positivo que equivocarse al predecirlo.

Objetivo de la métrica:

¿Cuántos de los verdaderos positivos logré encontrar?

Se usa para:

* Diagnóstico médico: Mejor detectar falsos positivos que dejar enfermos sin tratar.
* Sistemas de seguridad: No pasar por alto amenazas o intrusiones.
* Detección de fraudes: Mejor investigar un falso positivo que dejar pasar un fraude real.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tu modelo detecta si una persona tiene cáncer. De 100 personas enfermas, el modelo solo detecta 70, y no detecta a 30 que sí están enfermas.

Aquí el modelo tiene un recall de 0.70, lo que indica que está dejando pasar casos importantes. En este contexto, eso podría significar vidas en riesgo, por lo que un alto recall es esencial.

### Formulación:

|                   | **Predicho Positivo**   | **Predicho Negativo**   |
| ----------------- | ----------------------- | ----------------------- |
| **Real Positivo** | Verdadero Positivo (TP) | Falso Negativo (FN)     |
| **Real Negativo** | Falso Positivo (FP)     | Verdadero Negativo (TN) |

$$\text{Recall} = \frac{TP}{TP + FN}$$

### Interpretación:

| Rango de Recall | Interpretación                                                                    |
| --------------- | --------------------------------------------------------------------------------- |
| 0.0 - 0.5       | El modelo **ignora muchos positivos reales**. Peligroso en problemas críticos.    |
| 0.5 - 0.8       | El modelo reconoce una parte aceptable de los positivos, pero deja pasar algunos. |
| 0.8 - 1.0       | Muy buen rendimiento: casi todos los positivos reales son detectados.             |
| = 1.0           | El modelo **detecta todos los positivos reales**, sin excepción.                  |

Cuidado: Un modelo puede lograr recall perfecto si predice todo como positivo, pero eso afectaría la Precisión.

---

## F1-Score (Media armónica de Precisión y Recall)

### Descripción:

El F1-Score es una métrica que combina en una sola medida la Precisión y el Recall. Su objetivo es encontrar un equilibrio entre ambos, especialmente útil cuando hay un desbalance de clases o cuando tanto los falsos positivos como los falsos negativos son importantes.

¿Qué representa?
El F1-Score es la media armónica entre la Precisión y el Recall, lo que significa que si uno de los dos es bajo, el F1 también lo será.

Objetivo de la métrica:

Obtener una única medida que equilibre la precisión (exactitud al predecir positivos) y el recall (capacidad de encontrar todos los positivos).

Se usa para:

* Clasificación con clases desbalanceadas, como detección de enfermedades raras o fraudes.
* Tareas donde se castigan tanto los falsos positivos como los falsos negativos.
* Evaluación general en competiciones de ML, cuando no se quiere priorizar una sola métrica.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás buscando gente que hable japonés para un proyecto.

* Si invitas a muchas personas y solo pocas realmente hablan japonés → Alta Recall, baja Precisión.
* Si invitas a muy pocas personas, pero todas son japonesas → Alta Precisión, baja Recall.

El F1-Score te ayuda a equilibrar ambas estrategias: no solo buscar a todos, sino también acertar en a quién llamas.

### Formulación:

|                   | **Predicho Positivo**   | **Predicho Negativo**   |
| ----------------- | ----------------------- | ----------------------- |
| **Real Positivo** | Verdadero Positivo (TP) | Falso Negativo (FN)     |
| **Real Negativo** | Falso Positivo (FP)     | Verdadero Negativo (TN) |

$$\text{F1} = 2 \cdot \frac{\text{Precisión} \cdot \text{Recall}}{\text{Precisión} + \text{Recall}}$$

O usando componentes de la matriz de confusión directamente:

$$\text{F1} = \frac{2TP}{2TP + FP + FN}$$


### Interpretación:

| Rango de F1-Score | Interpretación                                                    |
| ----------------- | ----------------------------------------------------------------- |
| 0.0 - 0.4         | Muy bajo equilibrio entre precisión y recall.                     |
| 0.4 - 0.6         | Aceptable si el problema es muy complejo o hay fuerte desbalance. |
| 0.6 - 0.8         | Buen desempeño general del modelo.                                |
| 0.8 - 1.0         | Excelente: alta precisión y alto recall a la vez.                 |
| = 1.0             | Modelo perfecto en positivos (muy raro).                          |

Un F1 alto solo es útil si ambas métricas (precision y recall) también lo son. Si una es muy baja, el F1 caerá.

---

## Specificity (Tasa de Verdaderos Negativos)

### Descripción:

La Specificity, también conocida como Tasa de Verdaderos Negativos (TNR), mide cuán bien el modelo reconoce correctamente a las instancias negativas. En otras palabras, indica la capacidad del modelo para evitar falsos positivos.

¿Qué representa?

Mide la proporción de verdaderos negativos entre todas las observaciones realmente negativas.

Objetivo de la métrica:

Evaluar la capacidad del modelo para detectar correctamente los “no casos” (clase negativa), es decir, identificar correctamente a quienes no tienen la característica que estamos prediciendo.

Es especialmente útil en problemas de clasificación binaria desbalanceada, donde identificar correctamente a los negativos es tan importante como encontrar los positivos.

Se usa para:

* Medicina: evitar diagnosticar erróneamente a pacientes sanos.
* Detección de fraudes: asegurar que transacciones normales no sean marcadas como fraudulentas.
* Clasificadores de spam: evitar que correos legítimos se marquen como spam.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás creando un sistema para detectar si una persona tiene una enfermedad rara. Lo negativo es “no tiene la enfermedad”.

* Si tu modelo da falsos positivos, estarás diciendo que personas sanas están enfermas → eso puede causar preocupación, costos, pruebas innecesarias.

* Una alta specificity significa que el modelo acierta bien en decir quién está sano, es decir, no se equivoca al asignar falsos positivos.

### Formulación:

|                   | **Predicho Positivo**   | **Predicho Negativo**   |
| ----------------- | ----------------------- | ----------------------- |
| **Real Positivo** | Verdadero Positivo (TP) | Falso Negativo (FN)     |
| **Real Negativo** | Falso Positivo (FP)     | Verdadero Negativo (TN) |

$$\text{Specificity} = \frac{TN}{TN + FP}$$

### Interpretación:

| Rango de Specificity | Interpretación                                                                 |
| -------------------- | ------------------------------------------------------------------------------ |
| 0.0 - 0.4            | El modelo comete muchos falsos positivos, poco confiable para descartar casos. |
| 0.4 - 0.7            | Nivel moderado de aciertos en negativos, mejorable.                            |
| 0.7 - 0.9            | Buen desempeño en identificar correctamente los negativos.                     |
| 0.9 - 1.0            | Excelente en evitar falsos positivos (casi perfecto).                          |
| = 1.0                | Detecta todos los negativos sin error. Muy poco común.                         |

Importante: La Specificity es complementaria al Recall (que mide los positivos). Un modelo equilibrado necesita optimizar ambos.

---

## Área bajo la curva ROC (AUC-ROC)

### Descripción:

El ROC AUC mide la capacidad del modelo para distinguir entre clases positivas y negativas. Específicamente, evalúa qué tan bien el modelo clasifica correctamente los positivos frente a los negativos en diferentes umbrales de decisión, reflejando la relación entre la Tasa de Verdaderos Positivos (Recall) y la Tasa de Falsos Positivos.

El objetivo principal es cuantificar la habilidad del modelo para separar las clases:

* Un valor cercano a 1 indica que el modelo clasifica muy bien, discriminando claramente positivos y negativos.
* Un valor cercano a 0.5 significa que el modelo no discrimina mejor que el azar.
* Un valor menor que 0.5 sugiere que el modelo clasifica peor que el azar, lo que es una señal para revisar o invertir las predicciones.

Esta métrica es muy útil cuando las clases están desbalanceadas, pues evalúa rendimiento global en vez de un único umbral.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes un detector de incendios que da una probabilidad de fuego en una fábrica. La curva ROC evalúa qué tan bien el detector logra diferenciar entre casos reales de incendio y falsas alarmas, probando distintas configuraciones (umbrales) de sensibilidad:

Si subes la sensibilidad, detectas más incendios reales, pero también podrías tener más falsas alarmas.

Si bajas la sensibilidad, reduces falsas alarmas, pero puedes perder incendios reales.
El área bajo la curva ROC te indica qué tan efectivo es el detector para manejar ese equilibrio en general, no solo en un punto específico.

### Formulación:

$$\text{ROC AUC} = \int_0^1 TPR(t) \, dFPR(t)$$

* Donde:

    - $TPR(t)$ es la Tasa de Verdaderos Positivos para un umbral $t$
    - $FPR(t)$ es la Tasa de Falsos Positivos para un umbral $t$

### Interpretación:

| Rango de la métrica | Interpretación                                      |
| ------------------- | --------------------------------------------------- |
| 0.9 a 1.0           | Excelente discriminación                            |
| 0.8 a 0.9           | Buena discriminación                                |
| 0.7 a 0.8           | Aceptable                                           |
| 0.5 a 0.7           | Pobre, cerca al azar                                |
| 0.5                 | No mejor que adivinar                               |
| < 0.5               | Peor que adivinar (posiblemente invertir etiquetas) |

---

## Log Loss (Pérdida Logarítmica)

### Descripción:

Log Loss, también conocida como Logarithmic Loss o Cross-Entropy Loss, es una métrica que mide el rendimiento de un modelo de clasificación cuando la salida es una probabilidad entre 0 y 1.

El objetivo del Log Loss es evaluar qué tan buenas son las probabilidades predichas por el modelo. Penaliza fuertemente cuando el modelo está muy seguro de una predicción incorrecta (por ejemplo, predecir 99% de probabilidad para la clase incorrecta).

Lo que mide:

Qué tan bien el modelo ajusta las probabilidades a los resultados reales. Busca que la predicción más probable coincida con la clase real.

Objetivo:

Minimizar la pérdida. Un valor más bajo indica mejor rendimiento del modelo. El valor mínimo es 0 (predicción perfecta).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que eres un meteorólogo y debes decir la probabilidad de que llueva mañana.

* Si dices 99% de probabilidad de que NO llueva, pero al día siguiente llueve, cometiste un error muy grave: estabas muy seguro y fallaste.
* Pero si dijiste 60% de probabilidad de que NO llueva, y llueve, el error es menor porque admitiste cierta incertidumbre.

Así funciona Log Loss: castiga más fuertemente los errores cuando el modelo está muy confiado en algo que no sucede.

### Formulación:

$$\text{Log Loss} = -\frac{1}{N} \sum_{i=1}^{N} \sum_{j=1}^{M} y_{ij} \log(p_{ij})$$

* Donde:
    - $N$: número total de muestras
    - $M$: número de clases
    - $y_{ij}$ : valor real binario (1 si la clase correcta es $j$, 0 si no)
    - $p_{ij}$ : probabilidad predicha para la clase $j$ en la muestra $i$

### Interpretación:

| Rango de la métrica | Interpretación                                                    |
| ------------------- | ----------------------------------------------------------------- |
| 0                   | Predicción perfecta                                               |
| 0.0 – 0.2           | Predicciones muy confiables y correctas                           |
| 0.2 – 0.5           | Buenas predicciones, pero con algo de incertidumbre               |
| 0.5 – 1.0           | Predicciones poco fiables, el modelo no está seguro o se equivoca |
| > 1.0               | Predicciones malas y/o sobreconfiadas en decisiones equivocadas   |

---

## Brier Score (Para probabilidades calibradas)

### Descripción:

El Brier Score mide la precisión de las probabilidades predichas en tareas de clasificación binaria.
Evalúa qué tan cerca están las probabilidades asignadas por el modelo a la clase positiva (por ejemplo, 0.8) con respecto a la realidad (0 o 1).

Objetivo de la métrica:

Evaluar la calibración y exactitud de las predicciones probabilísticas.
Es decir, no basta con decir que algo es clase 1, sino qué tan seguro estás al decirlo.

Se penalizan las predicciones incorrectas, especialmente aquellas con alta confianza en el error.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que un meteorólogo predice todos los días la probabilidad de que llueva. Si dice “80% de probabilidad de lluvia” pero no llueve (y esto pasa muchas veces), entonces está mal calibrado.
Aunque acierte algunos días, su promedio de error será alto si es demasiado confiado cuando no debería serlo.

Eso mide el Brier Score:

¿Cuánto se equivocan las probabilidades, en promedio?

### Formulación:

$$\text{Brier Score} = \frac{1}{n} \sum_{i=1}^n (\hat{p}_i - y_i)^2$$

* Donde:
    - $n$: número total de observaciones
    - $\hat{p}_i$: probabilidad predicha de que la observación i sea clase positiva
    - $y_i$: valor real 0 o 1

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                        |
| ----------------------- | --------------------------------------------------------- |
| 0.0                     | Perfecta calibración y predicción probabilística.         |
| 0.0 – 0.25              | Buena calibración (cuanto más bajo, mejor).               |
| 0.25 – 0.5              | Calibración pobre, el modelo está inseguro o errático.    |
| > 0.5                   | Malas predicciones, incluso peor que un modelo aleatorio. |

Nota: En clasificación binaria con clases balanceadas, una predicción aleatoria da un Brier Score ≈ 0.25.

---

## Precisión Media (AP)

### Descripción:

La Average Precision (AP) mide la calidad del modelo al predecir probabilidades para la clase positiva, especialmente en problemas desequilibrados.
Combina precisión y recall en todos los posibles umbrales, y luego calcula el área bajo esa curva.

Objetivo de la métrica:

Medir la capacidad del modelo para identificar correctamente los casos positivos, teniendo en cuenta la confianza (probabilidad) de sus predicciones.

Se interpreta como un promedio ponderado de la precisión obtenida en cada umbral, donde el peso es el incremento de recall en ese umbral.

Esta métrica es especialmente útil en clasificación binaria con clases desbalanceadas, como detección de fraudes, enfermedades raras, etc.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás buscando correos importantes en una bandeja llena de spam. Si revisas los correos que el modelo te sugiere como "muy probables de ser importantes", querrás que:

* Los primeros sean realmente importantes (alta precisión),
* Y que el modelo no se olvide de muchos importantes (alto recall).

La Average Precision mide qué tan bien hace eso a través de todos los umbrales de decisión posibles.

### Formulación:

$$\text{AP} = \sum_n (R_n - R_{n-1}) P_n$$

* Donde:
    - $P_n$: precisión en el punto $n$
    - $R_n$: recall en el punto $n$
    - Se calcula sobre todos los umbrales posibles donde cambia la predicción

Nota: Esta es una forma de calcular el área bajo la curva precisión - recall (PR)

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                                           |
| ----------------------- | ---------------------------------------------------------------------------- |
| 1.0                     | Predicciones perfectas: todas las instancias positivas están bien ordenadas. |
| 0.8 – 1.0               | Muy buena identificación de positivos.                                       |
| 0.5 – 0.8               | Aceptable, depende del dominio y el desbalance de clases.                    |
| < 0.5                   | Pobre capacidad para identificar positivos importantes.                      |
| ≈ proporción positivos  | El modelo es tan bueno como adivinar según la proporción de clase.           |

---

## Índice de Jaccard

### Descripción:

El Índice de Jaccard mide la similitud entre las predicciones del modelo y los valores verdaderos. Se define como la proporción entre la intersección y la unión de los conjuntos de etiquetas predichas y reales.

Objetivo de la métrica:

Cuantificar cuán similares son las predicciones del modelo respecto a los valores reales, considerando cuántos aciertos hubo sobre el total de elementos relevantes (positivos predichos o reales).

Es especialmente útil en tareas de:

* Clasificación binaria y multiclase,
* Segmentación de imágenes,
* Sistemas de recomendación,
* Problemas con clases múltiples o multilabel.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes dos listas:

* Una con las frutas que compraste (reales): ['manzana', 'plátano', 'kiwi']
* Otra con las frutas que tu asistente virtual predijo que comprarías: ['manzana', 'naranja', 'kiwi']

La intersección es ['manzana', 'kiwi'], y la unión es ['manzana', 'plátano', 'kiwi', 'naranja'].

Entonces, el Índice de Jaccard es:
2 coincidencias / 4 frutas en total = 0.5

### Formulación:

$$\text{Jaccard Index} = \frac{TP}{TP + FP + FN}$$

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                          |
| ----------------------- | ----------------------------------------------------------- |
| 1.0                     | Predicción perfecta: todo lo predicho coincide con lo real. |
| 0.5 – 1.0               | Buena similitud entre predicción y realidad.                |
| 0.3 – 0.5               | Similitud aceptable, pero con margen de mejora.             |
| 0.0 – 0.3               | Baja similitud, muchas diferencias entre predicho y real.   |
| 0.0                     | Ninguna coincidencia entre predicción y realidad.           |

---

## Matthews Correlation Coefficient (MCC)

### Descripción:

El MCC evalúa la calidad de las predicciones de un clasificador considerando todos los valores de la matriz de confusión: verdaderos positivos, verdaderos negativos, falsos positivos y falsos negativos.

Objetivo de la métrica:

Medir la correlación entre las clases verdaderas y las clases predichas, sin importar si las clases están desbalanceadas o no. Es una de las métricas más balanceadas y justas.

A diferencia de la precisión o el recall, que pueden dar valores altos aunque el modelo falle en clases minoritarias, el MCC penaliza los errores desbalanceados, por lo que es especialmente útil en datasets desbalanceados.

Ventajas clave del MCC:

* Funciona muy bien con clases desbalanceadas.
* Resume en un solo valor toda la matriz de confusión.
* Ideal para comparar modelos cuando no puedes confiar solo en accuracy o precision.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina un maestro que está calificando exámenes con verdadero (1) o falso (0).
Tienes 100 preguntas, de las cuales solo 10 son verdaderas y el resto falsas.

Un estudiante podría contestar todo como falso y aún tener un 90% de "precisión".
Pero el MCC, al ver que ignoró completamente los casos verdaderos, daría un valor mucho más bajo, reflejando la mala correlación entre lo real y lo predicho.

### Formulación:

$$\text{MCC} = \frac{TP \cdot TN - FP \cdot FN}{\sqrt{(TP + FP)(TP + FN)(TN + FP)(TN + FN)}}$$

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                                   |
| ----------------------- | -------------------------------------------------------------------- |
| 1.0                     | Predicción perfecta (correlación total entre lo real y lo predicho). |
| 0.5 – 1.0               | Buena correlación, predicciones razonablemente correctas.            |
| 0.0                     | Sin correlación (modelo equivalente a predecir al azar).             |
| -1.0 – 0.0              | Correlación inversa: el modelo predice exactamente lo opuesto.       |

---

## Cohen’s Kappa

### Descripción:

Cohen’s Kappa mide el grado de acuerdo entre dos clasificadores, ajustado por el acuerdo esperado por azar.
En clasificación, se usa para comparar el acuerdo entre las etiquetas reales y las predichas por el modelo, descontando el acuerdo que podría haberse dado simplemente por casualidad.

Objetivo de la métrica:

Evaluar la calidad de un clasificador tomando en cuenta el acuerdo que ocurriría por azar. Se enfoca especialmente en situaciones de clasificación multiclase o desbalanceada.

Es particularmente útil cuando las clases están desequilibradas y cuando un modelo podría parecer bueno solo por predecir siempre la clase mayoritaria.

Ventajas clave:

* Corrige por aciertos debido al azar (algo que accuracy no hace).
* Es especialmente útil en problemas multiclase o datasets desbalanceados.
* Proporciona una visión más honesta del rendimiento del modelo.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que dos médicos están diagnosticando a pacientes como "Enfermo" o "Sano".
Ambos coinciden en el 80% de los casos. Pero si el 80% de los pacientes están sanos, ¿eso significa que los médicos son buenos?
Quizás no, porque podrían estar acertando solo por decir "Sano" a todos.

Cohen’s Kappa ajusta este acuerdo quitando el que se esperaría por puro azar, revelando cuánto acuerdo real existe entre lo que predice tu modelo y lo que en realidad ocurre.

### Formulación:

$$\kappa = \frac{p_o - p_e}{1 - p_e}$$

$$p_o = \frac{TP + TN}{TP + FP + FN + TN}$$

$$p_e = \frac{(TP + FN)(TP + FP) + (FP + TN)(FN + TN)}{(TP + FP + FN + TN)^2}$$

* Donde:
    - $p_o$: Proporciónde veces que el modelo acertó (acuerdo observado)
    - $p_e$: Proporción de veces que el modelo habría acertado por azar (acuerdo esperado)

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                |
| ----------------------- | ------------------------------------------------- |
| 1.0                     | Acuerdo perfecto entre predicción y realidad      |
| 0.8 – 1.0               | Acuerdo casi perfecto                             |
| 0.6 – 0.8               | Acuerdo sustancial                                |
| 0.4 – 0.6               | Acuerdo moderado                                  |
| 0.2 – 0.4               | Acuerdo débil                                     |
| 0.0 – 0.2               | Acuerdo apenas mejor que el azar                  |
| 0.0                     | Ningún acuerdo (lo mismo que predecir al azar)    |
| < 0.0                   | Acuerdo peor que el azar (predicciones muy malas) |

---

## Fowlkes-Mallows Index

### Descripción:

El Fowlkes-Mallows Index (FMI) mide la similitud entre dos agrupaciones o clasificaciones, evaluando el grado en que los pares de elementos asignados a la misma clase en una agrupación (como la predicción del modelo) también están en la misma clase en la agrupación real.

Se basa en la idea de comparar pares de observaciones, por lo que es comúnmente usada en problemas de clustering y clasificación multiclase.

En el contexto de clasificación, cuantifica el balance entre la precisión y el recall, tomando la raíz cuadrada del producto entre ambos. Se comporta como una medida de correlación binaria.

¿Qué mide?
Mide el balance entre la precisión y la sensibilidad (recall) de una clasificación.
Su objetivo es evaluar la calidad de la agrupación o clasificación del modelo respecto a la verdad.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes dos amigos, Ana y Luis, clasificando frutas en dos canastas: "dulces" y "ácidas". Ana lo hace basándose en el sabor real, y Luis según su intuición.

El FMI evalúa cuántos pares de frutas fueron clasificadas en la misma canasta por ambos, y cuántos fueron mal agrupados (por ejemplo, una dulce con una ácida).
Un FMI alto indica que Luis clasificó de forma muy parecida a Ana, mientras que un FMI bajo indica desacuerdo.

### Formulación:

$$\text{FMI} = \sqrt{\frac{TP}{TP + FP} \cdot \frac{TP}{TP + FN}}$$

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                  |
| ----------------------- | --------------------------------------------------- |
| **0.0**                 | No hay similitud entre la clasificación y la verdad |
| **0.0 – 0.5**           | Clasificación pobre o aleatoria                     |
| **0.5 – 0.8**           | Clasificación moderadamente buena                   |
| **0.8 – 1.0**           | Alta similitud, clasificación excelente             |
| **1.0**                 | Clasificación idéntica a la real (perfecta)         |

---

## Hamming Loss

### Descripción:

Hamming Loss mide la frecuencia de etiquetas incorrectas en problemas de clasificación multiclase o multietiqueta.
A diferencia de otras métricas que evalúan por muestra completa, esta lo hace etiqueta por etiqueta.

En otras palabras, mide la proporción de etiquetas que fueron mal clasificadas (ya sea por predicción incorrecta o falta de predicción).

Es especialmente útil en problemas multilabel, donde una instancia puede pertenecer a más de una clase al mismo tiempo, y queremos penalizar los errores por cada etiqueta en lugar de por instancia completa.

¿Qué mide?
Mide la proporción de etiquetas incorrectamente clasificadas respecto al total de etiquetas.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que un sistema recomienda géneros de películas que podrían gustarte, y tú puedes tener más de un género preferido (acción, comedia, drama...).

Si el sistema predice mal uno de esos géneros (por ejemplo, te asigna terror en lugar de comedia), Hamming Loss mide cuántas etiquetas fueron incorrectas respecto al total que debería haber acertado.

Si tienes 3 etiquetas verdaderas y el sistema predice mal una, el Hamming Loss sería 1/3 = 0.33.

### Formulación:

$$\text{Hamming Loss} = \frac{1}{n \times L} \sum_{i=1}^{n} \sum_{j=1}^{L} \mathbf{1}[y_{ij} \ne \hat{y}_{ij}]$$

* Donde:
    - $n$: número de muestras
    - $L$: número de etiquetas por muestra
    - $y_{ij}$: valor real de la etiqueta $j$ en la muestra $i$
    - $\hat{y}_{ij}$: valor predicho de la etiqueta $j$ en la muestra $i$
    - $1[.]$: función indicadora (1 si es verdadero y 0 si es falso)

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                  |
| ----------------------- | --------------------------------------------------- |
| **0.0**                 | Predicción perfecta (todas las etiquetas correctas) |
| **0.0 – 0.2**           | Muy buena predicción (pocos errores por etiqueta)   |
| **0.2 – 0.5**           | Moderada cantidad de errores                        |
| **0.5 – 1.0**           | Muchos errores por etiqueta                         |
| **1.0**                 | Todas las etiquetas fueron mal clasificadas         |

---

## Balanced Accuracy (Exactitud balanceada)

### Descripción:

Balanced Accuracy (Exactitud Balanceada) es una métrica que ajusta el cálculo del accuracy clásico para ser más justo en situaciones con clases desbalanceadas.
Mide el promedio de sensibilidad (recall por clase) para todas las clases, tratando por igual a todas las clases, sin importar su frecuencia.

Es decir, en lugar de simplemente contar qué proporción de muestras totales fueron clasificadas correctamente (como en el accuracy tradicional), Balanced Accuracy se asegura de que cada clase aporte por igual al resultado, sin que una clase mayoritaria domine la métrica.

¿Qué mide?
Promedio del Recall (Sensibilidad) por clase.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que eres un profesor que enseña a dos alumnos: uno que participa mucho (clase mayoritaria) y uno que participa poco (clase minoritaria).

Si solo te fijas en la cantidad total de respuestas correctas (como el accuracy clásico), podrías ignorar fácilmente si el segundo alumno (la clase minoritaria) entendió el tema o no.

Balanced Accuracy se asegura de evaluar por igual a ambos alumnos, sin que uno opaque al otro, y promedia el desempeño de cada uno.

### Formulación:

$$\text{Balanced Accuracy} = \frac{1}{C} \sum_{i=1}^{C} \frac{TP_i}{TP_i + FN_i}$$

* Donde:
    - $C$: número de clases
    - $TP_i$: verdaderos positivos para la clase $i$
    - $FN_i$: falsos negativos para la clase $i$

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                        |
| ----------------------- | --------------------------------------------------------- |
| **0.0 – 0.5**           | Desempeño muy bajo, peor que el azar para algunas clases  |
| **0.5**                 | Equivalente al azar (en clasificación binaria balanceada) |
| **0.5 – 0.7**           | Bajo, el modelo no trata bien a todas las clases          |
| **0.7 – 0.9**           | Moderadamente bueno                                       |
| **0.9 – 1.0**           | Excelente desempeño equilibrado en todas las clases       |
| **1.0**                 | Predicción perfecta para todas las clases                 |

---

## G-Mean (Geometric Mean Score)

### Descripción:

G-Mean (Media Geométrica de la Precisión por clase) es una métrica que busca equilibrar la capacidad del modelo para clasificar correctamente todas las clases —tanto la mayoría como la minoría—.

Esta métrica se calcula como la raíz geométrica del producto de los recalls (sensibilidades) de cada clase.
Su objetivo es penalizar fuertemente al modelo si falla en una sola clase, aunque lo haga bien en otras.

G-Mean mide qué tan bien el modelo balancea su rendimiento entre todas las clases. A diferencia del accuracy clásico, G-Mean es muy sensible al mal desempeño en clases minoritarias, lo cual lo hace ideal para clasificación con desbalance de clases.

¿Qué mide?
La media geométrica de la sensibilidad (recall) por clase.

¿Cuándo usar G-Mean?

* Cuando tienes clases desbalanceadas.
* Cuando quieres asegurarte de que tu modelo no ignore las clases minoritarias.
* En problemas críticos donde fallar en una clase específica es muy costoso (por ejemplo, detección de enfermedades).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás cuidando tres tipos de plantas: cactus, orquídeas y bonsáis. Cada tipo requiere una cantidad distinta de agua. Si riegas perfectamente el cactus y el bonsái, pero olvidas regar las orquídeas, la planta muere.

El G-Mean es como medir el éxito en el cuidado de todas las plantas de forma equitativa. Si fallas en una, tu puntaje global cae drásticamente, aunque las otras estén bien. Así funciona G-Mean: no tolera negligencia con una clase, por más que te desempeñes bien con otras.

### Formulación:

$$\text{G-Mean} = \left( \prod_{i=1}^{C} \frac{TP_i}{TP_i + FN_i} \right)^{\frac{1}{C}}$$

* Donde:
    - $C$: número total de clases
    - $TP_i$: verdaderos positivos de la clase $i$
    - $FN_i$: falsos negativos  de la clase $i$

En binaria se reduce a :

$$\text{G-Mean} = \sqrt{\text{Sensitivity} \times \text{Specificity}}$$

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                   |
| ----------------------- | ---------------------------------------------------- |
| **0.0 – 0.5**           | Desempeño deficiente; una o más clases están muy mal |
| **0.5 – 0.7**           | Bajo, con fallas significativas en alguna clase      |
| **0.7 – 0.9**           | Bueno, aunque puede haber ligera descompensación     |
| **0.9 – 1.0**           | Excelente desempeño equilibrado entre clases         |
| **1.0**                 | Clasificación perfecta en todas las clases           |

---

## AUC – PR (Área Bajo la Curva Precision-Recall)

### Descripción:

AUC – PR mide la calidad de un modelo de clasificación evaluando la relación entre **precisión** y **recall** a través de distintos umbrales de decisión.  
Esta métrica es especialmente útil cuando las clases están desbalanceadas, ya que se enfoca en el desempeño sobre la clase positiva (minoritaria) y no se ve “diluida” por la abundancia de la clase negativa, como puede ocurrir con el accuracy o incluso con el AUC-ROC en escenarios muy desbalanceados.

AUC – PR se interpreta como el área bajo la curva que se obtiene al graficar **precisión** (eje Y) contra **recall** (eje X) para diferentes umbrales del modelo. Un valor más alto indica un mejor balance entre capturar positivos reales y minimizar falsos positivos.

¿Qué mide?  
La capacidad del modelo para identificar correctamente las instancias positivas sin generar demasiados falsos positivos, considerando distintos umbrales de decisión.

¿Cuándo usar AUC – PR?

* Cuando las clases están desbalanceadas y la clase positiva es crítica.  
* Para evaluar modelos de detección de fraudes, enfermedades raras o eventos poco frecuentes.  
* Cuando quieres una métrica que combine sensibilidad (recall) y precisión en un solo valor resumido.

**Analogía:**  
Imagina que eres un guardia que debe detectar intrusos en un edificio. Si alertas a todos (muchos falsos positivos), el recall es alto pero la precisión baja; si solo alertas algunos (solo los obvios), la precisión sube pero el recall baja. AUC – PR mide tu desempeño considerando ambos aspectos en todos los posibles umbrales: cuánto logras detectar sin “gritar” demasiado.

### Formulación:

Conceptualmente:

$$\text{AUC-PR} = \int_0^1 \text{Precision}(r) \, d(\text{Recall}(r))$$

* Donde:
    - $\text{Precision}(r)$: precisión al umbral $r$  
    - $\text{Recall}(r)$: recall al umbral $r$

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                |
| ----------------------- | ------------------------------------------------- |
| **0.0 – 0.5**           | Desempeño deficiente; muchas predicciones incorrectas |
| **0.5 – 0.7**           | Bajo, captura algunos positivos correctamente     |
| **0.7 – 0.9**           | Bueno, equilibrio razonable entre precisión y recall |
| **0.9 – 1.0**           | Excelente, el modelo captura la mayoría de positivos con pocos falsos positivos |
| **1.0**                 | Modelo perfecto, todos los positivos detectados sin falsos positivos |

---

## GINI (Gini Coefficient)

### Descripción:

El **GINI** es una métrica derivada del AUC-ROC que cuantifica la capacidad discriminativa de un modelo de clasificación.  
Mientras AUC-ROC mide la probabilidad de que un positivo tenga un puntaje mayor que un negativo, GINI lo reescala para un rango más intuitivo, donde 0 indica que el modelo no discrimina y 1 indica discriminación perfecta.

El GINI se calcula como:

$$\text{GINI} = 2 \times \text{AUC-ROC} - 1$$

Esta métrica es ampliamente utilizada en scoring crediticio y riesgo, donde se busca evaluar cuán bien el modelo separa a clientes buenos de los malos.

¿Qué mide?  
La capacidad del modelo para distinguir correctamente entre las clases positivas y negativas.

¿Cuándo usar GINI?

* En modelos de riesgo crediticio, fraude o cualquier escenario donde la discriminación entre clases sea crítica.  
* Cuando deseas un valor resumido que indique la fuerza predictiva del modelo.  
* Para comparar modelos entre sí: un GINI más alto indica mejor poder discriminativo.

**Analogía:**  
Imagina que tienes un detector de humo que debe separar humo real de vapor de agua. Si siempre lo detecta correctamente, el GINI será cercano a 1. Si detecta humo al azar, el GINI será cercano a 0. Así, GINI mide cuán efectivo es tu modelo discriminando correctamente entre “riesgo” y “no riesgo”.

### Interpretación:

| **Rango de la métrica** | **Interpretación**                               |
| ----------------------- | ------------------------------------------------ |
| **0.0 – 0.2**           | Muy bajo, el modelo apenas discrimina           |
| **0.2 – 0.4**           | Bajo, discriminación limitada                   |
| **0.4 – 0.6**           | Medio, desempeño aceptable                      |
| **0.6 – 0.8**           | Bueno, buen poder discriminativo                |
| **0.8 – 1.0**           | Excelente, discriminación casi perfecta         |
| **1.0**                 | Modelo perfecto, separa completamente las clases |

---

## Coverage Error (Exclusivo para multiclase)

### Descripción:

La Coverage Error es una métrica que mide cuántas etiquetas, en promedio, se deben considerar para cubrir todas las etiquetas verdaderas de una muestra.
Específicamente, evalúa cuántas predicciones de mayor probabilidad se deben revisar hasta incluir al menos una o todas las etiquetas verdaderas de una muestra (según el problema).

Objetivo de la métrica:
Mide qué tan "profundo" en la lista de etiquetas ordenadas por probabilidad se debe ir para cubrir todas las etiquetas verdaderas.
Es útil para saber si el modelo "coloca arriba" las etiquetas correctas.

Importante:
Esta métrica no es aplicable a clasificación binaria o clasificación multiclase clásica (una sola etiqueta por muestra).
Está diseñada para multietiqueta (multilabel), donde una muestra puede tener varias etiquetas verdaderas a la vez.

¿Cuándo usar Coverage Error?

* En problemas multietiqueta, como clasificación de textos donde un documento puede pertenecer a varios temas.
* Para sistemas de recomendación donde cada ítem puede tener múltiples etiquetas (géneros, categorías).
* Cuando te interesa que el modelo priorice correctamente las etiquetas verdaderas en su lista ordenada.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que un sistema de recomendación predice una lista ordenada de géneros de películas para ti:
["Acción", "Comedia", "Drama", "Terror", "Romance"].

Tus géneros reales favoritos son: ["Terror", "Comedia"].
Para encontrar ambos, el sistema tuvo que ir hasta el 4.º elemento ("Terror") y el 2.º ("Comedia").
La cobertura en este caso sería 4, porque el más profundo que se necesitó fue el cuarto.

La Coverage Error mide qué tan largo tiene que ser el "top-N" recomendado para cubrir todas las etiquetas correctas.

### Formulación:

$$\text{CoverageError} = \frac{1}{N} \sum_{i=1}^{N} \left( \max_{j \in Y_i} \text{rank}_{i, j} \right)$$

* Donde:
    - $N$: número de muestras
    - $Y_i$: conjunto de etiquetas verdaderas de la muestra $i$
    - $rank_{i,j}$: posición (ranking) predicha de la etiqueta $j$ para la muestra $i$ (empezando desde 1)

### Interpretación:

| **Rango de la métrica**       | **Interpretación**                                                 |
| ----------------------------- | ------------------------------------------------------------------ |
| **1 (ó el mínimo posible)**   | Excelente: las etiquetas verdaderas están al inicio del ranking    |
| **Bajo (≤ número de clases)** | Mejor desempeño: las etiquetas verdaderas están entre las primeras |
| **Alto**                      | Peor desempeño: hay que revisar muchas predicciones                |

El valor mínimo teórico es 1 (cuando siempre se predice primero la etiqueta verdadera).
El valor máximo depende del número de etiquetas/clases.

---

## Label Ranking Average Precision (LRAP - Exclusivo para multiclase)

### Descripción:

La Label Ranking Average Precision (LRAP) mide la calidad del ranking que el modelo genera para las etiquetas en tareas de clasificación multietiqueta.

Objetivo de la métrica:
Evaluar si las etiquetas verdaderas están bien posicionadas (alto ranking) respecto a las etiquetas incorrectas.

En lugar de predecir solo si una etiqueta está presente o no, los modelos multietiqueta suelen asignar una probabilidad a cada etiqueta.
La LRAP recompensa que las verdaderas etiquetas estén en los primeros lugares del ranking, y penaliza si aparecen abajo.

Importante:
Esta métrica es exclusiva para problemas multietiqueta, donde una misma muestra puede tener múltiples etiquetas verdaderas a la vez.
No debe usarse en problemas binarios ni multiclase clásica.

¿Cuándo usar esta métrica?

* En clasificación multietiqueta, donde importa el orden de las etiquetas predichas.
* Para tareas como:
    * Recomendadores de productos o contenidos
    * Etiquetado automático de imágenes, documentos o correos
    * Diagnóstico médico multietiqueta (enfermedades concurrentes)
* Cuando deseas evaluar si las etiquetas relevantes están en los primeros lugares de la predicción.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que eres un DJ que arma playlists personalizadas para tus amigos, con una lista ordenada de géneros que crees que les gustarán más.

A tu amigo le gustan: Rock y Jazz.
Tu modelo de recomendación predice: ["Pop", "Rock", "Reggaetón", "Jazz", "Metal"].

Las verdaderas etiquetas (Rock y Jazz) están en el segundo y cuarto lugar. Eso es bastante bueno, pero no perfecto.
La métrica calculará qué tan bien posicionadas estuvieron estas etiquetas respecto a todas las demás.

### Formulación:

$$\text{LRAP} = \frac{1}{N} \sum_{i=1}^{N} \frac{1}{|Y_i|} \sum_{j \in Y_i} \frac{|\{k : \hat{f}_{i,k} \geq \hat{f}_{i,j},\ k \in Y_i\}|}{\text{rank}_{i,j}}$$

* Donde:
    - $N$: número de muestras
    - $Y_i$: conjunto de etiquetas verdaderas para la muestra $i$
    - $\hat{f}_{i,j}$: puntuación predicha para la etiqueta $j$ de la muestra $i$
    - $rank_{i,j}$: número de etiquetas (verdaderos o no) con puntuación mayor o igual a $\hat{f}_{i,j}$

Se calcula un promedio de precisión sobre el ranking de cada etiqueta verdadera, y luego se promedia sobre todas las muestras.

### Interpretación:

| **Rango de la métrica** | **Interpretación**                                                    |
| ----------------------- | --------------------------------------------------------------------- |
| **1.0**                 | Perfecto: todas las etiquetas verdaderas están rankeadas arriba       |
| **\[0.5 – 1.0)**        | Buen rendimiento: las etiquetas verdaderas están en buen ranking      |
| **\[0.0 – 0.5)**        | Mal rendimiento: el modelo no posiciona bien las etiquetas verdaderas |
| **0.0**                 | Terrible: las etiquetas verdaderas están al final del ranking         |

---

## Uso de "macro", "micro", "weighted" y "samples"

### Descripción:

* micro
    * Calcula la métrica globalmente, es decir, suma todos los verdaderos positivos, falsos positivos y falsos negativos y luego calcula la métrica.
    * Ventaja: útil cuando las clases están desequilibradas.
    * Sensibilidad a desequilibrio: Sí (porque da más peso a las clases más frecuentes).

* macro
    * Calcula la métrica para cada clase por separado, y luego hace el promedio simple.
    * Ventaja: trata por igual a todas las clases.
    * Sensibilidad a desequilibrio: No (puede ser engañoso si hay clases poco representadas).

* weighted
    * Igual que macro, pero hace un promedio ponderado por el número de muestras en cada clase.
    * Ventaja: como un punto intermedio: tiene en cuenta el balance de clases.

* samples (solo para multilabel)
    * Calcula la métrica para cada muestra individualmente y luego hace el promedio.
    * Específico para problemas multilabel, no multiclase.

### Comparación rápida:

| Estrategia | Promedia por | Pondera por tamaño | Sensible a clases desbalanceadas |
| ---------- | ------------ | ------------------ | -------------------------------- |
| `micro`    | Global       | Sí                 | Sí                               |
| `macro`    | Por clase    | No                 | No                               |
| `weighted` | Por clase    | Sí                 | Sí                               |
| `samples`  | Por muestra  | No                 | — (solo multilabel)              |

### Uso:

* Si te importa el desempeño general (todas las predicciones juntas): usa micro.
* Si te interesa evaluar por igual todas las clases: usa macro.
* Si las clases están desbalanceadas y aún quieres un promedio razonable: usa weighted.
* Si es un problema multilabel: considera samples o micro.

---