# <center><b>Métricas Para Modelos de Dimensionalidad</b></center>

---

## Descripción:

Al reducir la dimensionalidad de un conjunto de datos, el objetivo principal es representar la información original en un espacio de menor dimensión **preservando al máximo las relaciones entre los puntos**. Las métricas de evaluación en este contexto nos permiten medir cuán bien se conservan estas relaciones, ya sean de vecindad local o de estructura global.

Entre las métricas más utilizadas se encuentran:

* **Trustworthiness**: Evalúa si los vecinos en el espacio reducido provienen de vecinos reales en el espacio original. Penaliza vecinos “falsos” que aparecen solo después de la reducción.
* **Continuity**: Complementaria a Trustworthiness, mide qué proporción de vecinos originales sigue siendo vecina en el espacio reducido.
* **Mean Relative Rank Error (MRRE)**: Analiza los cambios de rango de los vecinos entre el espacio original y el reducido, dando una idea de la distorsión global.
* **Mandel Index / Mantel Test**: Compara matrices de distancias entre el espacio original y el reducido, midiendo la preservación general de distancias.

Estas métricas son fundamentales para:

* Comparar distintas técnicas de reducción de dimensionalidad (PCA, t-SNE, UMAP, Isomap, etc.).
* Seleccionar la cantidad de dimensiones óptimas para minimizar la pérdida de información.
* Entender si el espacio reducido mantiene la estructura original de los datos, ya sea para visualización, clustering o preprocesamiento para modelos de machine learning.

---

## Error de Reconstrucción (Reconstruction Error)

### Descripción:

El Error de Reconstrucción mide cuánto pierde un modelo de reducción de dimensionalidad al proyectar los datos originales en un subespacio de menor dimensión y luego reconstruirlos. Cuantifica la diferencia entre los datos originales y su aproximación reconstruida.

Es especialmente útil para métodos como:

* PCA (Análisis de Componentes Principales),
* Autoencoders,
* t-SNE o UMAP si se usa un decodificador.

¿Qué mide?

* El grado de fidelidad con que el modelo puede representar los datos originales a partir de su versión comprimida.
* A menor error, mejor preservación de la estructura original.

¿Cuándo usarla?

* Cuando trabajas con modelos que permiten la reconstrucción de los datos (PCA, Autoencoders).
* Para elegir el número óptimo de componentes.
* Para comparar distintos modelos de reducción de dimensionalidad en cuanto a su precisión de reconstrucción.

Ventajas:

* Métrica directa y fácil de interpretar.
* Permite entender la pérdida de información.
* Útil para visualización comparativa entre distintas reducciones.

Limitaciones:

* No todos los métodos permiten reconstrucción (ej. t-SNE).
* No considera si las variables reconstruidas son relevantes, solo si son similares.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Piensa en una fotocopiadora que solo puede escanear imágenes en blanco y negro (dimensión reducida) de una fotografía a color (datos originales). El Error de Reconstrucción mide qué tan distinta es la imagen reconstruida en color desde la copia en blanco y negro comparada con la original.

* Si la copia reconstruida es muy similar → bajo error → buena reducción.
* Si la reconstrucción no se parece a la original → alto error → mala reducción.

### Formulación:

* Donde:

    * $X$: matriz original de datos.
    * $\hat{X}$: matriz reconstruida a partir del espacio reducido.
    * $||\cdot||^2$: norma euclidiana cuadrada (suma de los cuadrados de las diferencias).

### Interpretación:

| Rango de la métrica | Interpretación                                                              |
| ------------------- | --------------------------------------------------------------------------- |
| 0 – 100             | Excelente reconstrucción: casi no hay pérdida de información.               |
| 100 – 500           | Buena reconstrucción: la estructura general se preserva.                    |
| 500 – 1000          | Reconstrucción aceptable: puede haber pérdida de detalles importantes.      |
| 1000 – 2000         | Reconstrucción pobre: la reducción está perdiendo mucha información.        |
| > 2000              | Muy mala reconstrucción: el modelo no representa bien los datos originales. |

*El rango depende del tamaño y escala de los datos. Lo importante es comparar entre modelos o configuraciones (nº de componentes). Un valor más bajo es mejor.*

---

## Correlación X vs X_reconstruido

### Descripción:

La Correlación entre X y X_reconstruido mide el grado de asociación lineal entre los datos originales y los datos reconstruidos tras aplicar un modelo de reducción de dimensionalidad. Se utiliza típicamente la correlación de Pearson, y su valor indica qué tan bien se preservan las relaciones lineales entre las variables después de la reducción y posterior reconstrucción.

¿Qué mide?

* La alineación lineal entre los valores originales y reconstruidos.
* Si los datos reconstruidos conservan la forma y la tendencia de los datos originales.

¿Cuándo usarla?

* Después de aplicar técnicas de reducción como PCA o autoencoders que permiten reconstrucción.
* Cuando el objetivo es reducir dimensiones manteniendo relaciones lineales en los datos.
* Para complementar otras métricas como el Error de Reconstrucción.

Ventajas:

* Es una métrica fácil de interpretar y ampliamente conocida.
* Complementa el error cuadrático al medir relación en vez de solo magnitud.
* Ideal para análisis visuales o de comportamiento de patrones.

Limitaciones:

* Solo detecta relaciones lineales.
* No capta distorsiones no lineales entre X y X_reconstruido.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes una lista con las notas reales de un grupo de estudiantes y otra lista con las notas predichas por un profesor que los recuerda de memoria. Si la correlación es alta, significa que el profesor recordó bien el orden relativo (los que sacaron más siguen arriba, los que menos siguen abajo), aunque las notas específicas puedan variar.

Así, si X y X_reconstruido tienen una alta correlación, significa que el modelo mantuvo la estructura relativa de los datos, aunque no sean exactamente iguales.

### Formulación:

$$r = \frac{\sum_{i=1}^{n} (x_i - \bar{x})(\hat{x}_i - \bar{\hat{x}})}{\sqrt{\sum_{i=1}^{n}(x_i - \bar{x})^2} \sqrt{\sum_{i=1}^{n}(\hat{x}_i - \bar{\hat{x}})^2}}$$

* Donde:

    * $x_i$: datos originales.
    * $\hat{x}_i$: datos reconstruidos.
    * $\bar{x}, \bar{\hat{x}}$: medias de los datos originales y reconstruidos, respectivamente.
    * $r$: coeficiente de correlación de Pearson.

### Interpretación:

| Rango de la métrica | Interpretación                                                                |
| ------------------- | ----------------------------------------------------------------------------- |
| 0.90 – 1.00         | Excelente preservación de estructura lineal.                                  |
| 0.75 – 0.90         | Buena preservación de tendencias generales.                                   |
| 0.50 – 0.75         | Aceptable: puede haber distorsiones, pero la forma general aún se conserva.   |
| 0.25 – 0.50         | Pobre: la estructura lineal se empieza a perder.                              |
| 0.00 – 0.25         | Muy baja correlación: la reducción distorsionó significativamente la señal.   |
| < 0.00              | Inversión total o anomalía en reconstrucción (modelo falló estrepitosamente). |

*Al igual que con otras métricas, se recomienda comparar valores entre distintos modelos o configuraciones (por ejemplo, número de componentes).*

---

## Distorsión de la Distancia Euclidiana

### Descripción:

La Distorsión de la Distancia Euclidiana mide el grado de alteración que sufre la matriz de distancias entre los puntos al pasar de su espacio original al espacio reducido. Es decir, cuánto se deforman las relaciones espaciales entre las observaciones tras aplicar un algoritmo de reducción de dimensionalidad.

Esta métrica se calcula como la norma de la diferencia entre las matrices de distancias originales y reducidas. Cuanto menor sea esta distorsión, mejor ha preservado el modelo la estructura geométrica de los datos.

¿Qué mide exactamente?

* La cantidad total de distorsión en las distancias euclidianas entre pares de puntos.
* La fidelidad geométrica del modelo de reducción.

¿Cuándo se debe usar?

* Ideal para modelos como PCA, Isomap, TSNE, UMAP, etc.
* Cuando te interesa preservar la forma y distribución relativa de los datos (por ejemplo, en visualización o clustering).
* Como criterio cuantitativo para comparar distintas técnicas de reducción.

Ventajas:

* Proporciona una medida global del error geométrico.
* Fácil de implementar y compatible con cualquier técnica de reducción.

Desventajas:

* No distingue entre errores en regiones importantes o irrelevantes.
* A mayor tamaño de datos, la matriz de distancias crece cuadráticamente → alto costo computacional.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes un mapa de una ciudad con todas las distancias correctas entre los edificios. Luego, haces una versión en miniatura de ese mapa, pero por error algunos edificios quedaron más lejos o más cerca de lo que deberían.

La Distorsión de la Distancia Euclidiana sería como sumar todas las diferencias entre las distancias reales y las distancias mal dibujadas en el nuevo mapa. Si la suma es pequeña, el mapa reducido sigue representando bien la ciudad original.

### Formulación:

$$\text{Distorsión} = \left\| D_{\text{original}} - D_{\text{reducido}} \right\|_F$$

* Donde:

    * $D_{original}$: matriz de distancias euclidianas en el espacio original.
    * $D_{reducido}$: matriz de distancias en el espacio reducido.
    * $||\cdot||_F$: norma de Frobenius (equivalente a raíz cuadrada de la suma de los cuadrados de las diferencias).

### Interpretación:

| Rango de la métrica | Interpretación                                                                |
| ------------------- | ----------------------------------------------------------------------------- |
| 0 – 5               | Excelente preservación geométrica.                                            |
| 5 – 20              | Buena preservación, con ligeras distorsiones aceptables.                      |
| 20 – 50             | Moderada distorsión: puede afectar la interpretación de estructuras internas. |
| 50 – 100            | Alta distorsión: riesgo de perder relaciones espaciales importantes.          |
| > 100               | Muy alta distorsión: el modelo no conserva la forma original de los datos.    |

*Esta escala puede variar según el tamaño del dataset, por lo que lo ideal es comparar entre modelos bajo los mismos datos.*

---

## Índice de Sammon (Sammon’s Stress)

### Descripción:

El Índice de Sammon, también conocido como Sammon's Stress, es una métrica que evalúa cuánto se distorsionan las distancias entre puntos al proyectar datos desde un espacio de alta dimensión a un espacio de menor dimensión.

A diferencia de otras métricas, Sammon da más peso a las distancias cortas, lo que lo convierte en un excelente indicador para técnicas de reducción donde la estructura local de los datos es crítica (como en visualizaciones, clustering o representaciones topológicas).

¿Qué mide exactamente?

* La diferencia proporcional entre las distancias en el espacio original y las distancias en el espacio reducido.
* Evalúa cuánto cambia la geometría de los datos, en especial la local.

¿Cuándo se debe usar?

* Es ideal cuando usas modelos como MDS, t-SNE, Isomap, UMAP, etc.
* Cuando te interesa preservar relaciones locales o vecindarios en tu proyección.
* Cuando buscas una métrica de comparación entre distintas técnicas de reducción.

Ventajas:

* Da mayor importancia a relaciones locales.
* Interpretable como una función de error.
* Es usada internamente por algoritmos como el clásico Sammon Mapping.

Desventajas:

* Tiende a no escalar bien con datasets grandes (costo computacional).
* No siempre refleja errores en grandes distancias (relaciones globales).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes una ciudad y quieres hacer una maqueta en miniatura que conserve las distancias entre las casas. El Índice de Sammon se encarga de verificar si las casas más cercanas entre sí siguen estando igual de cerca en la maqueta.

Si en la maqueta dos casas que antes estaban juntas ahora parecen lejanas, el índice marcará un stress alto. Si las casas mantienen bien sus distancias relativas (aunque sean todas más pequeñas), el stress será bajo.

### Formulación:

$$E = \frac{1}{\sum_{i<j} d_{ij}} \sum_{i<j} \frac{(d'_{ij} - d_{ij})^2}{d_{ij}}$$

* Donde:

    * $d_{ij}$: distancia euclidiana entre los puntos $i$ y $j$ en el espacio original.
    * $d'_{ij}$: distancia euclidiana entre los puntos $i$ y $j$ en el espacio reducido.
    * La suma se hace sobre todos los pares $i<j$.

### Interpretación:

| Rango de la métrica | Interpretación                                                                |
| ------------------- | ----------------------------------------------------------------------------- |
| 0 – 0.05            | Excelente preservación de distancias. Muy baja distorsión.                    |
| 0.05 – 0.1          | Buena representación. Algo de distorsión local, pero aceptable.               |
| 0.1 – 0.2           | Representación regular. Puede afectar análisis sensibles a vecindarios.       |
| 0.2 – 0.5           | Alta distorsión. Cuidado con interpretaciones visuales o de estructura local. |
| > 0.5               | Muy mala preservación de distancias. La reducción no es confiable.            |

*Nota: Algunos paquetes devuelven el "stress" sin normalizar o sin dividir entre la suma de distancias, lo que puede hacer variar la escala. Asegúrate de comparar bajo el mismo método.*

---

## K-Nearest Neighbors Consistency

### Descripción:

El K-Nearest Neighbors Consistency (KNN Consistency) mide qué tan bien se conservan los vecindarios después de aplicar una técnica de reducción de dimensionalidad. Es decir, verifica cuántos de los $k$ vecinos más cercanos de cada punto siguen siendo los mismos en el espacio reducido.

¿Qué mide?

* Mide la consistencia en la vecindad local entre el espacio original y el reducido.
* Se calcula como el promedio de la proporción de vecinos comunes entre ambos espacios para cada punto.

¿Cuándo se debe usar?

* Es ideal cuando lo que te interesa es mantener relaciones locales (por ejemplo, en técnicas como t-SNE, UMAP, Isomap).
* Muy útil en análisis exploratorio, clustering, o cuando los datos representan estructuras complejas (como grafos o manifolds).

Ventajas:

* Interpretable (varía de 0 a 1).
* Resalta la preservación de relaciones locales, fundamentales en muchos modelos.

Desventajas:

* Depende del valor de $k$.
* No informa sobre preservación global de la estructura.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes un grupo de amigos con los que sueles juntarte en la universidad. Luego, todos se van a trabajar en distintas empresas, y tú quieres saber cuántos de tus amigos sigues viendo regularmente en tu nuevo entorno.

El KNN Consistency te dice qué tan fiel se mantiene tu grupo de amigos (vecinos cercanos) tras ese cambio de entorno (reducción de dimensionalidad). Si ves a los mismos 5 amigos de antes, el valor es alto. Si ves a otros totalmente distintos, el valor será bajo.

### Formulación:

$$\text{KNN Consistency} = \frac{1}{n} \sum_{i=1}^n \frac{|N_k^{\text{orig}}(i) \cap N_k^{\text{red}}(i)|}{k}$$

* Donde:

    * $N_{k}^{orig}(i)$: conjunto de los $k$ vecinos más cercanos del punto $i$ en el espacio original.
    * $N_{k}^{red}(i)$: conjunto de los $k$ vecinos más cercanos del punto $i$ en el espacio reducido.
    * $n$: número total de puntos

### Interpretación:

| Rango de la métrica | Interpretación                                                           |
| ------------------- | ------------------------------------------------------------------------ |
| 0.90 – 1.00         | Excelente preservación local. Vecindarios casi intactos.                 |
| 0.75 – 0.90         | Buena preservación local. Alteraciones mínimas.                          |
| 0.50 – 0.75         | Moderada. Puede haber pérdidas significativas en vecinos importantes.    |
| 0.25 – 0.50         | Poca consistencia. La reducción distorsiona la estructura local.         |
| 0.00 – 0.25         | Muy mala. Casi todos los vecindarios se alteraron drásticamente.         |

---

## Trustworthiness Score

### Descripción:

Trustworthiness mide qué tan fielmente se han preservado los vecinos más cercanos del espacio reducido respecto al original. Evalúa si los puntos que aparecen como vecinos cercanos en el espacio reducido realmente lo eran también en el espacio original.

En términos sencillos: ¿puedes confiar en que los vecinos que ves en el espacio reducido no son "falsos vecinos"?

¿Qué mide?

* Penaliza a los intrusos: puntos que están cerca en el espacio reducido pero no lo estaban en el original.
* Cuantifica cuánto se ha introducido de forma incorrecta en la vecindad de cada punto.

¿Cuándo se debe usar?

* Siempre que la preservación local es importante.
* Muy usado con algoritmos como t-SNE, UMAP, Isomap, LLE.
* Útil en exploración de datos, visualización 2D/3D y clustering.

Ventajas:

* Escalable.
* Interpretable (varía entre 0 y 1).
* Comparaciones justas entre técnicas.

Desventajas:

* Solo mide distorsión desde la perspectiva del espacio reducido → no es simétrico (¡para eso existe Continuity!).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás armando una fiesta y decides invitar a tus amigos más cercanos. Ahora, imagina que tu invitación se mezcla con otras, y en tu fiesta aparecen personas que no eran tan cercanas a ti. El Trustworthiness te dice qué tan "confiables" fueron las personas que terminaron en tu fiesta. Si llegaron solo tus verdaderos amigos, puntaje alto. Si llegaron desconocidos, puntaje bajo.

### Formulación:

$$\text{Trustworthiness}(k) = 1 - \frac{2}{n k (2n - 3k - 1)} \sum_{i=1}^{n} \sum_{j \in U_k(i)} (r(i, j) - k)$$

* Donde:

    * $U_k(i)$: conjunto de puntos que están entre los $k$ vecinos más cercanos de $i$ en el espacio reducido pero no en el original.
    * $r(i,j)$: el rango (posición) del punto $j$ con respecto a $i$ en el espacio original.
    * $n$: número total de puntos.
    * $k$: número de vecinos considerados.

### Interpretación:

| Rango de la métrica | Interpretación                                                          |
| ------------------- | ------------------------------------------------------------------------|
| 0.95 – 1.00         |  Excelente. La estructura local está altamente preservada.              |
| 0.85 – 0.95         |  Muy buena preservación local. Vecindarios confiables.                  |
| 0.70 – 0.85         |  Moderada. Algunas distorsiones, pero aceptable según el caso.          |
| 0.50 – 0.70         |  Baja confiabilidad. Vecindarios no muy representativos.                |
| < 0.50              |  Muy pobre. El espacio reducido genera vecinos artificiales o irreales. |

---

## Procrustes Analysis

### Descripción:

El análisis de Procrustes mide cuán similares son dos configuraciones espaciales de puntos, después de haber eliminado las diferencias por traslación, escala y rotación. En el contexto de reducción de dimensionalidad, se aplica para comparar:

* El conjunto original de datos $X$ y
* Su reconstrucción $\hat{X}$, como por ejemplo a través de una inversión de PCA.

¿Qué mide?

* La disparidad geométrica entre ambos conjuntos de puntos tras alinearlos lo mejor posible.
* Errores estructurales residuales que no se explican solo por rotación o escala.

¿Cuándo se debe usar?

* Cuando es importante comparar la forma global de los datos originales vs los reconstruidos.
* Útil en PCA, autoencoders y otras técnicas que permiten una reconstrucción del espacio original.

Ventajas:

* Permite una comparación justa (ignora traslación, escala, rotación).
* Ideal para evaluación estructural cuando el orden relativo de los puntos importa.

Desventajas:

* No es intuitiva en su interpretación directa.
* No se recomienda para análisis puramente local.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes dos figuras hechas con piezas LEGO: una está sobre una mesa, la otra sobre el suelo, ligeramente girada y escalada. El análisis de Procrustes alinea ambas figuras (rotación, traslación y escala) y luego compara cómo de diferentes siguen siendo. Si ambas figuras coinciden al alinearse, la disparidad será cercana a 0.

### Formulación:

$$\text{Disparidad} = \frac{\sum_{i=1}^{n} \| X_i' - \hat{X}_i' \|^2}{\sum_{i=1}^{n} \| X_i' \|^2}$$

* Donde:

    * $X'$ y $\hat{X}'$: matrices centradas, escaladas y alineadas de $X$ y $\hat{X}$
    * $||\cdot||$: norma Euclidiana (distancia).

### Interpretación:

| Rango de la métrica | Interpretación                                                         |
| ------------------- | ---------------------------------------------------------------------- |
| 0.000 – 0.050       |  Excelente similitud estructural. Reconstrucción muy fiel.            |
| 0.051 – 0.150       |  Buena similitud. Diferencias menores en la forma global.            |
| 0.151 – 0.300       |  Similitud aceptable, aunque con distorsiones perceptibles.          |
| 0.301 – 0.500       |  Disparidad notable. Estructura general comprometida.                |
| > 0.500             |  Alta disparidad. La reconstrucción no refleja la forma del original. |

---

## Separability Index

### Descripción:

El Separability Index evalúa cómo cambió la separación promedio entre puntos al reducir las dimensiones de los datos. Se calcula como el cociente entre la distancia media entre todos los puntos en el espacio reducido y en el espacio original:

$$ \text{Separability Index} = \frac{\bar{d}_{reducido}}{\bar{d}_{original}}$$

¿Qué mide?

* Si el modelo de reducción compactó demasiado los datos (índice < 1) o los expandió (índice > 1).
* Preservación de las relaciones espaciales globales entre todos los puntos.

¿Cuándo se debe usar?

* Siempre que se quiera validar si una reducción respeta la densidad y separación global de los datos.
* En modelos como PCA, t-SNE, UMAP, Isomap, etc., para verificar si los datos están demasiado aplastados o estirados.

Ventajas:

* Muy simple de calcular e interpretar.
* Da una pista directa sobre la preservación de la escala relativa del dataset.

Desventajas:

* No evalúa relaciones locales (vecinos cercanos).
* Puede ser engañosa si hay outliers.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes una constelación de estrellas en el cielo. Ahora proyectas esa constelación en una hoja de papel. El Separability Index compara la distancia promedio entre las estrellas en el cielo y en tu dibujo. Si las estrellas están mucho más juntas o más separadas en el papel que en el cielo, tu índice cambiará, indicando que la representación cambió en escala.

### Formulación:

$$\text{Separability Index} = \frac{ \displaystyle \frac{1}{\binom{n}{2}} \sum_{i<j} d_{ij}^{(\text{reducido})} }{ \displaystyle \frac{1}{\binom{n}{2}} \sum_{i<j} d_{ij}^{(\text{original})} }$$

* Donde $d_{ij}$ es la distancia euclidiana entre los puntos $i$ y $j$.

### Interpretación:

| Rango de la métrica | Interpretación                                                                  |
| ------------------- | ------------------------------------------------------------------------------- |
| 0.90 – 1.10         |  Excelente. La separación global fue bien preservada.                          |
| 0.70 – 0.89         |  Ligeramente comprimido. Hay pérdida de separabilidad.                        |
| 1.11 – 1.30         |  Ligeramente expandido. Puede haber pérdida de resolución en regiones densas. |
| < 0.70              |  Excesiva compresión. Los puntos se agruparon demasiado.                       |
| > 1.30              |  Excesiva expansión. Se distorsionó la estructura global.                      |

---

## Índice de Stress de Kruskal

### Descripción:

El Índice de Stress de Kruskal mide cuánto se distorsionan las distancias entre pares de puntos cuando se proyectan de un espacio de alta dimensión a uno de menor dimensión. Se basa en la diferencia entre las distancias originales y las distancias reducidas en una forma procrusteana, es decir, después de aplicar una transformación (rotación, escalamiento y traslación) que minimice esas diferencias.

Este índice es especialmente útil para:

* Evaluar si una proyección preserva la geometría original del espacio.
* Comparar diferentes técnicas de reducción de dimensionalidad como PCA, MDS, t-SNE, Isomap, etc.

¿Cuándo se debe usar?

* Cuando quieres asegurarte de que las relaciones de distancia entre pares de puntos no se hayan deformado severamente tras la reducción.
* Cuando te interesa validar la calidad de una visualización en 2D/3D respecto al espacio original.

Ventajas:

* Se enfoca directamente en las distancias relativas entre todos los puntos.
* Es muy utilizado en métodos clásicos como MDS.

Desventajas:

* No distingue entre errores locales y globales.
* Puede ser sensible a outliers.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tomas una foto panorámica de una ciudad y luego la imprimes en una hoja. Si en la impresión las distancias entre edificios están muy alteradas respecto a la realidad, entonces la imagen no representa bien la ciudad. El Índice de Stress de Kruskal mide ese "error de impresión" entre la imagen real (espacio original) y la hoja (espacio reducido).

### Formulación:

$$\text{Stress} = \sqrt{ \frac{ \sum_{i<j} (d_{ij}^{(H)} - d_{ij}^{(L)})^2 }{ \sum_{i<j} (d_{ij}^{(H)})^2 } }$$

* Donde:

    * $d_{ij}^{(H)}$: distancia entre puntos $i$ y $j$ en el espacio original (alta dimensión)
    * $d_{ij}^{(L)}$: distancia entre puntos $i$ y $j$ en el espacio reducido

### Interpretación:

| Rango de la métrica | Interpretación                                                  |
| ------------------- | --------------------------------------------------------------- |
| 0.00 – 0.05         |  Excelente. Casi sin distorsión.                               |
| 0.05 – 0.10         |  Buena representación, distorsión mínima.                     |
| 0.10 – 0.20         |  Aceptable. Algunas distancias cambiaron significativamente.  |
| 0.20 – 0.30         |  Poca fidelidad. Se perdió bastante de la estructura original. |
| > 0.30              |  Muy mala proyección. No se conserva la geometría original.   |

---

## Índice de Shepard-Kruskal

### Descripción:

El Índice de Shepard-Kruskal mide la correlación monotónica entre las distancias de los datos originales y las distancias obtenidas tras la reducción de dimensionalidad. Utiliza el coeficiente de correlación de Spearman, lo que significa que no se preocupa tanto por los valores exactos de las distancias, sino por el orden relativo entre ellas.

Esta métrica es valiosa cuando deseas saber si el modelo ha conservado las relaciones relativas entre los puntos, es decir, si los pares que estaban más cerca antes, siguen siéndolo tras la reducción.

¿Cuándo se debe usar?

* Cuando tu objetivo es preservar el orden de proximidad entre instancias (por ejemplo, en visualización).
* Es útil con métodos no lineales como t-SNE o Isomap, donde se prioriza la topología local.

Ventajas:

* Tolerante a escalamiento o deformaciones suaves.
* Captura fidelidad en términos de estructura general (más flexible que las métricas basadas en distancias absolutas).

Desventajas:

* No penaliza errores en la magnitud de las distancias.
* Puede ocultar ciertas distorsiones si el orden relativo se mantiene.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes una lista de tus restaurantes favoritos ordenados por cercanía a tu casa. Luego alguien te da una nueva lista basada en un mapa reducido. El Índice de Shepard-Kruskal verifica qué tan similar es ese nuevo orden al original. Aunque las distancias no coincidan exactamente, si el orden se mantiene, el índice será alto.

### Formulación:

$$\text{Shepard-Kruskal Index} = \rho_{Spearman}(D^{(H)}, D^{(L)})$$

* Donde:

    * $\rho_{Spearman}$: coeficiente de correlación de Spearman
    * $D^{(H)}$: vector de distancias en el espacio original
    * $D^{(L)}$: vector de distancias en el espacio reducido

### Interpretación:

| Rango de la métrica | Interpretación                                                                   |
| ------------------- | -------------------------------------------------------------------------------- |
| 0.90 – 1.00         |  Excelente preservación del orden de distancias.                                |
| 0.70 – 0.90         |  Buena preservación, estructura conservada en su mayoría.                      |
| 0.50 – 0.70         |  Moderada, algunas relaciones se perdieron.                                    |
| 0.30 – 0.50         |  Baja correlación, la topología está distorsionada.                             |
| < 0.30              |  Muy baja fidelidad, las relaciones entre puntos han cambiado sustancialmente. |

---

## Índice de Distancia de Mantel

### Descripción:

El Índice de Mantel es una métrica que compara dos matrices de distancia entre pares de puntos, evaluando qué tan similares son en términos de estructura general. A diferencia de otras métricas que usan correlaciones directas sobre vectores, Mantel realiza un test estadístico sobre la correlación de Pearson entre las entradas correspondientes de ambas matrices de distancia.

En el contexto de reducción de dimensionalidad, esta métrica se utiliza para verificar si las distancias entre puntos en el espacio reducido reflejan fielmente las del espacio original.

¿Cuándo se debe usar?

* Cuando necesitas una comparación estructural completa entre matrices de distancia.
* Muy útil en ecología, bioinformática, o análisis geográfico, pero adaptable a machine learning dimensional.
* Complementa métricas como el estrés de Kruskal o la distorsión de distancia euclidiana.

Ventajas:

* Evalúa similitud global entre configuraciones espaciales.
* Puede incorporar pruebas estadísticas (valor p).

Desventajas:

* Menos intuitivo que otras métricas como el Trustworthiness.
* Computacionalmente más costoso.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes dos mapas: uno real y otro reducido. Tomas la regla y mides las distancias entre todas las ciudades en ambos mapas. Luego comparas esas dos matrices de distancias. El Índice de Mantel te dice qué tan parecidas son esas matrices en conjunto, no solo si algunas ciudades quedaron cerca o lejos.

### Formulación:

$$\text{Mantel Index} = \frac{\sum_{i < j}(D^{(H)}_{ij} - \bar{D}^{(H)})(D^{(L)}_{ij} - \bar{D}^{(L)})}{\sqrt{\sum_{i < j}(D^{(H)}_{ij} - \bar{D}^{(H)})^2 \sum_{i < j}(D^{(L)}_{ij} - \bar{D}^{(L)})^2}}$$

* Donde:

    * $D_{ij}^{(H)}$: distancia entre puntos $i$ y $j$ en el espacio original
    * $D_{ij}^{(L)}$: distancia entre puntos $i$ y $j$ en el espacio reducido
    * $\bar{D}$: media de las distancias

### Interpretación:

| Rango de la métrica | Interpretación                                                                    |
| ------------------- | --------------------------------------------------------------------------------- |
| 0.90 – 1.00         |  Las distancias del espacio reducido reflejan con alta fidelidad las originales. |
| 0.70 – 0.90         |  Buena correspondencia estructural.                                             |
| 0.50 – 0.70         |  Moderada correspondencia, cuidado en aplicaciones críticas.                    |
| 0.30 – 0.50         |  Baja correspondencia, hay distorsiones relevantes.                              |
| < 0.30              |  Muy baja similitud, la reducción ha alterado la estructura general.            |

---

## Divergencia de Kullback-Leibler (KL-Divergence)

### Descripción:

La Divergencia de Kullback-Leibler (KL Divergence) mide la discrepancia entre dos distribuciones de probabilidad. En el contexto de reducción de dimensionalidad, esta métrica se emplea para cuantificar cuánto difiere la distribución de distancias del espacio original respecto a la del espacio reducido.

En otras palabras, KL te dice qué tan “sorpresiva” es la reducción: si los patrones de cercanía entre puntos cambian mucho al reducir la dimensión, la KL será alta. Si las relaciones se preservan, será baja.

¿Cuándo usarla?

* Cuando quieres evaluar la fidelidad global en la forma de la distribución de distancias.
* Particularmente útil en técnicas probabilísticas como t-SNE, donde las relaciones entre puntos se expresan como probabilidades.

Consideraciones importantes:

* KL no es simétrica: $KL(P||Q)\neq KL(Q||P)$
* Ambas distribuciones deben estar normalizadas (sumar 1).
* Requiere valores positivos, por lo que puede necesitar ajuste numérico.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes dos bolsas con caramelos de distintos colores. En la bolsa original hay 60% rojos, 30% verdes y 10% azules. En la bolsa reducida, hay 40% rojos, 40% verdes y 20% azules. La KL Divergence te dice cuánto te sorprenderías si asumieras que estás sacando caramelos como en la original, pero en realidad sacas de la reducida.

### Formulación:

$$D_{\text{KL}}(P || Q) = \sum_{i} P(i) \log \left( \frac{P(i)}{Q(i)} \right)$$

* Donde:

    * $P$: distribución de distancias del espacio original.
    * $Q$: distribución de distancias del espacio reducido.

Ambas distribuciones deben estar normalizadas para que $\sum_{i}P(i)=\sum_{i}Q(i)=1$

### Interpretación:

| Rango de la métrica | Interpretación                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------ |
| 0.00 – 0.10         |  Distribuciones muy similares, mínima pérdida de estructura.                              |
| 0.10 – 0.30         |  Pequeña desviación, la reducción es bastante fiel.                                      |
| 0.30 – 0.70         |  Desviación moderada, evaluar impacto en el análisis.                                    |
| 0.70 – 1.50         |  Alta divergencia, la estructura de distancias cambió considerablemente.                  |
| > 1.50              |  Muy alta divergencia, la reducción alteró seriamente la geometría original del espacio. |

---

## Entropía de Información Mutua (Mutual Information)

### Descripción:

La Entropía de Información Mutua (Mutual Information, MI) mide la cantidad de información compartida entre dos variables o conjuntos de datos. En el contexto de reducción de dimensionalidad, esta métrica evalúa cuánta información del conjunto original (espacio de alta dimensión) se mantiene en el conjunto reducido (espacio de menor dimensión o reconstruido).

A diferencia de otras métricas como la correlación de Pearson, la MI no se limita a relaciones lineales y puede capturar patrones no lineales entre los datos originales y los transformados. Por esta razón, es particularmente útil cuando se trabaja con técnicas no lineales de reducción como t-SNE, UMAP o autoencoders.

Cuándo usarla:

* Cuando te interesa saber si el modelo de reducción conserva la información estructural original.
* Cuando sospechas que la relación entre los datos originales y reducidos puede ser no lineal.
* Para comparar distintos algoritmos de reducción de dimensionalidad en términos de retención de información.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tienes un libro original (los datos de alta dimensión) y haces un resumen (los datos reducidos). La información mutua mide cuánto contenido clave del libro original está en el resumen. Si el resumen incluye muchos de los puntos importantes del texto original, la MI será alta. Si omite muchos, la MI será baja.

### Formulación:

$$MI(X, Y) = \sum_{x \in X} \sum_{y \in Y} p(x, y) \cdot \log \left( \frac{p(x, y)}{p(x)\,p(y)} \right)$$

* Donde:

    * $p(x,y)$: es la probabilidad conjunta de $X$ e $Y$
    * $p(x),p(y)$: son las probabilidades marginales.

### Interpretación:

| Rango de la métrica | Interpretación                                                                |
| ------------------- | ----------------------------------------------------------------------------- |
| 0.00 – 0.10         |  Casi no se retuvo información — el espacio reducido es muy diferente.      |
| 0.10 – 0.30         |  Retención baja de patrones informativos.                                   |
| 0.30 – 0.60         |  Nivel moderado de preservación de estructura e información.                |
| 0.60 – 0.90         |  Buena retención de la información — reducción fiel a los datos originales. |
| 0.90 – 1.00+        |  Excelente conservación informativa — casi idéntico al original.             |

---

## Continuity Score

### Descripción:

El **Continuity Score** evalúa cuán bien se preservan las relaciones de **vecindad local** al reducir la dimensionalidad de un conjunto de datos. En otras palabras, mide si los vecinos de un punto en el espacio original $X$ siguen siendo vecinos en el espacio reducido.

**¿Qué mide?**

* La fidelidad local: si los puntos que estaban cerca en el espacio original $X$ permanecen cerca en la proyección $\hat{X}$.
* La capacidad de la reducción de dimensionalidad de mantener la estructura de vecindad.

**¿Cuándo se debe usar?**

* Cuando interesa conservar la estructura local más que la global.
* Útil en técnicas como t-SNE, UMAP o PCA aplicado con fines de visualización.

**Ventajas:**

* Focalizado en la preservación de vecindades locales.
* Interpretación directa: 1 significa que todos los vecinos se mantienen, 0 que ninguno.

**Desventajas:**

* No refleja la preservación global de la estructura.
* Puede ser sensible al parámetro $k$ (número de vecinos considerado).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**  

Imagina que tienes un grupo de amigos organizados en círculo (espacio original) y quieres que sigan estando juntos en otra sala (espacio reducido). Si todos tus amigos siguen cerca de ti, el Continuity Score será alto; si se dispersan, el score será bajo.

### Formulación:

Sea $V_i^k(X)$ el conjunto de los $k$ vecinos más cercanos del punto $i$ en el espacio original $X$, y $V_i^k(\hat{X})$ su conjunto de vecinos en el espacio reducido $\hat{X}$. Entonces:

$$
\text{Continuity} = 1 - \frac{2}{nk(2n - 3k - 1)} \sum_{i=1}^{n} \sum_{j \in V_i^k(X)} \big[ r_{i,j} - k \big]_+
$$

* Donde:  
  * $r_{i,j}$: rango del vecino $j$ de $i$ en $\hat{X}$ (si $j$ está entre los $k$ vecinos de $i$ en $X$).  
  * $[x]_+ = \max(0, x)$: penaliza los vecinos que se pierden.  
  * $n$: número de puntos.  
  * $k$: número de vecinos considerado.

### Interpretación:

| Rango de la métrica | Interpretación                                                       |
| ------------------- | -------------------------------------------------------------------- |
| 0.90 – 1.00         | Excelente preservación local. Vecinos originales conservados casi todos. |
| 0.75 – 0.89         | Buena preservación local. Algunas pérdidas de vecindad.             |
| 0.50 – 0.74         | Preservación moderada. Distorsiones locales evidentes.              |
| 0.25 – 0.49         | Baja preservación local. Muchos vecinos perdidos.                   |
| < 0.25              | Muy baja preservación local. La reducción destruye la vecindad original. |

---