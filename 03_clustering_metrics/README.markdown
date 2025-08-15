# <center><b>Métricas Para Modelos de Clurterización</b></center>

---

## Descripción:

En problemas de clusterización, el objetivo de un modelo es agrupar observaciones similares entre sí sin usar etiquetas predefinidas. A diferencia de la clasificación o regresión, aquí no tenemos una “verdad” absoluta, sino que buscamos que los grupos formados sean coherentes internamente y distintos entre sí.

Para evaluar la calidad de un clustering, se utilizan métricas específicas que permiten medir:

* **Cohesión interna:** qué tan cercanas están las observaciones dentro de cada cluster.
* **Separación entre clusters:** qué tan distintos son los clusters entre sí.
* **Coincidencia con etiquetas conocidas (si existen):** algunas métricas permiten comparar los clusters generados con etiquetas reales para validar la correspondencia.

Algunas métricas populares incluyen el **Silhouette Score**, que combina cohesión y separación en un solo valor; el **Calinski-Harabasz Index**, que mide la razón entre la dispersión entre clusters y dentro de clusters; y el **Davies-Bouldin Index**, que penaliza clusters muy cercanos o dispersos.

Estas métricas permiten interpretar la calidad de un clustering de manera objetiva y comparativa. Es recomendable usar varias métricas simultáneamente, ya que un único indicador puede no reflejar todos los aspectos del agrupamiento, especialmente en conjuntos de datos complejos o de alta dimensión.

---

## Inertia (Suma de Cuadrados Dentro del Cluster)

### Descripción:

La Inertia mide la compacidad interna de los clústeres generados por un algoritmo como K-Means. En términos simples, representa la suma de las distancias cuadradas entre cada punto de datos y el centroide del clúster al que pertenece. Cuanto menor sea esta métrica, más compactos y homogéneos serán los clústeres, lo cual en principio indica una mejor agrupación.

Objetivo principal: Minimizar esta métrica durante el proceso de entrenamiento del modelo para asegurar que los datos dentro de un mismo clúster estén lo más cerca posible entre sí.

¿Cuándo se debe usar esta métrica?

* Se utiliza principalmente en algoritmos basados en centroides, como K-Means.
* Es útil para elegir el número óptimo de clústeres mediante el método del codo (elbow method).
* No es adecuada para evaluar clústeres de forma no convexa o con diferentes densidades.

Consideraciones importantes:

* La métrica disminuye automáticamente al aumentar el número de clústeres, por lo que no puede utilizarse por sí sola para evaluar el modelo final.
* Está influenciada por la escala de los datos, por lo que es importante normalizar o estandarizar antes de aplicarla.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás organizando una fiesta con varios grupos de amigos. Cada grupo (clúster) se sienta en una mesa redonda, y tú quieres que los amigos en cada mesa se sientan lo más cómodos posible entre ellos (es decir, que se conozcan bien o tengan temas en común). La inertia sería como una medida del malestar de los invitados: cuánto "se aleja" cada persona del centro de afinidad de su grupo.

Si todos están bien ubicados, el “malestar total” será bajo (baja inertia), lo que sugiere que hiciste una buena organización. Si colocas a muchas personas distintas en la misma mesa, ese malestar aumentará (alta inertia), indicando que quizás deberías reorganizar los grupos.

### Formulación:

$$\text{Inertia} = \sum_{i=1}^{k} \sum_{x_j \in C_i} \| x_j - \mu_i \|^2$$

* Donde:

    * $k$: número de clusteres
    * $C_i$: conjunto de puntos en el cluster $i$
    * $\mu_i$: centroide de cluster $i$
    * $||x_j-\mu_i||^2$: distancia euclidiana del cuadrado del punto $x_j$ al centroide

### Interpretación:

| Rango de la métrica      | Interpretación                                                                |
| ------------------------ | ----------------------------------------------------------------------------- |
| Valor alto (>>0)         | Los clústeres son dispersos, con puntos lejanos a su centroide.               |
| Valor moderado           | Los clústeres tienen cierta compacidad, pero aún hay margen de mejora.        |
| Valor bajo (≈ 0)         | Los puntos están muy próximos a sus centroides; buena compactación.           |
| Valor decreciente con k↑ | Natural al aumentar k; se reduce la inercia, pero cuidado con el sobreajuste. |

---

## Distancia Media Intra-Cluster

### Descripción:

La Distancia Media Intra-Cluster es una métrica que evalúa la compacidad de los clústeres generados por un algoritmo de agrupamiento, calculando la distancia promedio entre todos los pares de puntos dentro de cada clúster. Esta métrica nos da una idea de cuán similares (cercanos) son los elementos que pertenecen al mismo clúster.

Objetivo principal: Obtener una medida baja, ya que eso implica que los puntos dentro de cada clúster están cercanos entre sí, lo que generalmente indica una buena calidad de agrupamiento.

¿Cuándo se debe usar esta métrica?

* Es útil para evaluar la cohesión interna de los clústeres.
* Ideal cuando los clústeres pueden tener formas no esféricas o distribuciones dispares (más flexible que Inertia).
* Se puede usar para comparar distintas configuraciones de clustering (por ejemplo, al variar el número de clústeres).

Consideraciones importantes:

* La métrica puede ser sensible a la escala, por lo tanto, se recomienda escalar o normalizar los datos previamente.
* El costo computacional puede ser elevado si se tiene una gran cantidad de puntos por clúster (por el cálculo de distancias entre todos los pares).

Es recomendable complementar esta métrica con otras que evalúen separación entre clústeres.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás organizando varios grupos de trabajo en una oficina. Para saber si el ambiente de cada grupo es cómodo, decides medir cuán lejos están físicamente sentados los miembros de cada grupo entre sí. Si están muy dispersos, el grupo probablemente no se comunique tan bien o no tenga mucha interacción. En cambio, si están bastante cerca, es probable que trabajen en sintonía. La distancia media intra-cluster sería como el promedio de estas distancias dentro de cada grupo: cuanto más baja, mejor la cohesión grupal.

### Formulación:

$$\text{Distancia Media Intra-Cluster} = \frac{1}{k} \sum_{i=1}^{k} \left( \frac{1}{n_i(n_i - 1)} \sum_{j=1}^{n_i} \sum_{l=1, l \ne j}^{n_i} d(x_j, x_l) \right)$$

* Donde:

    * $k$: número de clusteres
    * $n_i$: número de puntos en el cluster $i$
    * $d(x_j,x_i)$: distancia (como la euclidiana) entre los puntos $x_j$ y $x_i$ dentro del cluster $i$

*Nota: Se divide por $n_i(n_i-1)$ para evitar contar dos veces las distancias entre pares únicos.*  

### Interpretación:

| Rango de la métrica | Interpretación                                                           |
| ------------------- | ------------------------------------------------------------------------ |
| 0 a 2               | Excelente cohesión: los puntos dentro de los clústeres están muy juntos. |
| >2 a 5              | Buena cohesión: ligera dispersión, pero los clústeres aún son compactos. |
| >5 a 10             | Cohesión moderada: los clústeres empiezan a mostrar dispersión interna.  |
| >10                 | Baja cohesión: los puntos dentro de los clústeres están muy dispersos.   |

*Nota: Estos rangos pueden variar ligeramente según la escala de los datos, pero son una buena referencia general si tus variables han sido normalizadas o estandarizadas previamente.*

---

## Distancia Media Inter-Cluster

### Descripción:

La Distancia Media Inter-Cluster mide la separación promedio entre todos los clústeres generados por un algoritmo de agrupamiento. Se calcula como el promedio de las distancias entre todos los pares de centroides de los clústeres. A diferencia de la métrica intra-cluster (que mide compacidad), esta métrica nos indica qué tan alejados están los clústeres entre sí.

Objetivo principal: Maximizar esta distancia, ya que mayores valores indican que los clústeres están bien separados entre sí, lo cual generalmente sugiere una mejor segmentación.

¿Cuándo se debe usar esta métrica?

* Cuando deseas evaluar la separabilidad entre los clústeres.
* Es especialmente útil en conjunto con una métrica de cohesión (como la distancia media intra-cluster) para tener una visión más completa.
* Aplicable a algoritmos como K-Means, MiniBatchKMeans, o cualquier otro basado en centroides.

Consideraciones importantes:

* Esta métrica solo tiene sentido si se dispone de los centroides de cada clúster.
* Como ocurre con muchas métricas de distancia, los datos deben estar escalados o normalizados.
* No es suficiente por sí sola para evaluar completamente la calidad del agrupamiento.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás organizando varios círculos de discusión en una sala grande. Ya lograste que las personas de cada grupo se sienten cerca entre ellas (eso lo mide la métrica intra-cluster). Ahora quieres asegurarte de que los distintos grupos no estén muy cerca entre sí, para que no se escuchen ni se interrumpan. La distancia media inter-cluster sería como la distancia promedio entre cada par de mesas de trabajo: cuanto más alejadas estén, mejor podrán concentrarse sin distracciones.

### Formulación:

$$\text{Distancia Media Inter-Cluster} = \frac{1}{\binom{k}{2}} \sum_{i=1}^{k} \sum_{j=i+1}^{k} d(\mu_i, \mu_j)$$

* Donde:

    * $k$: número de clústeres
    * $\mu_i,\mu_j$: centroides de los clústeres $i$ y $j$
    * $d(\mu_i,\mu_j)$: distancia entre los centroides (usualmente Euclidiana)
    * $\begin{pmatrix}
k \\
2
\end{pmatrix} = \frac{k(k-1)}{2}$: número de pares únicos de centroides

### Interpretación:

| Rango de la métrica | Interpretación                                                                 |
| ------------------- | ------------------------------------------------------------------------------ |
| 0 a 2               | Muy baja separación: los clústeres están casi solapados.                       |
| >2 a 5              | Separación moderada: hay cierta distancia, pero pueden solaparse parcialmente. |
| >5 a 10             | Buena separación: los clústeres están claramente diferenciados.                |
| >10                 | Excelente separación: los clústeres están bien alejados unos de otros.         |

*Nota: Estos valores son más significativos cuando los datos han sido escalados (por ejemplo, usando StandardScaler o MinMaxScaler).*

---

## Silhouette Score

### Descripción:

El Silhouette Score (o coeficiente de silueta) mide qué tan bien encaja un punto dentro de su clúster comparado con otros clústeres. Esta métrica combina dos conceptos esenciales de los algoritmos de clustering:

* Cohesión: qué tan cerca está un punto de los demás dentro del mismo clúster.
* Separación: qué tan lejos está ese punto del clúster más cercano al suyo.

Se calcula para cada observación y luego se promedia para obtener el valor global. El resultado va de -1 a 1, donde los valores más cercanos a 1 indican un buen agrupamiento.

¿Cuándo se debe usar esta métrica?

* Es muy útil para evaluar y comparar configuraciones de clustering (como distintos valores de k en K-Means).
* Se puede usar para identificar si los clústeres están claramente definidos o si hay solapamientos entre ellos.
* Ideal cuando quieres una única métrica global que resuma tanto la cohesión como la separación.

Consideraciones importantes:

* Requiere que todos los puntos tengan una asignación de clúster.
* Puede ser computacionalmente costosa para datasets muy grandes (ya que requiere calcular distancias entre todos los puntos).
* Es sensible a la escala de los datos, por lo que se recomienda normalizar previamente.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que trabajas en una oficina compartida por varios equipos. Tú te sientes bien trabajando con tu grupo (cohesión), pero también quieres tener suficiente distancia del equipo de al lado para no confundirte ni distraerte (separación). El Silhouette Score sería como un índice que mide qué tan bien encajas en tu equipo comparado con cuánto encajarías en otro equipo. Si el índice es alto, estás en el equipo correcto. Si es bajo (o negativo), probablemente te habrían asignado mejor en otro grupo.

### Formulación:

$$s(i) = \frac{b(i) - a(i)}{\max\{a(i), b(i)\}}$$

* Donde:

    * $a(i)$: distancia promedio entre $i$ y todos los otros puntos del mismo clúster.
    * $b(i)$: distancia promedio entre $i$ y todos los puntos del clúster más cercano distinto al suyo.
    * $s(i)$: valor del coeficiente de silueta para el punto $i$.

El Silhouette Score global se obtiene como el promedio de todos los $s(i)$

### Interpretación:

| Rango de la métrica | Interpretación                                                                         |
| ------------------- | -------------------------------------------------------------------------------------- |
| 0.71 a 1.00         | Agrupamiento fuerte: los clústeres están bien definidos y separados.                   |
| 0.51 a 0.70         | Agrupamiento razonable: hay buena estructura, aunque puede haber algo de solapamiento. |
| 0.26 a 0.50         | Agrupamiento débil: los clústeres se superponen o no están bien definidos.             |
| 0.00 a 0.25         | Agrupamiento muy débil: posible asignación aleatoria o poco informativa.               |
| < 0.00              | Asignación incorrecta: muchos puntos están más cerca de clústeres distintos al suyo.   |

*Mientras más cerca esté de 1, mejor. Un valor negativo indica que el modelo está agrupando mal a esos puntos.*

---

## Silhouette Samples

### Descripción:

silhouette_samples es una función de sklearn.metrics que calcula el coeficiente de silueta para cada punto del dataset, en lugar de devolver una única métrica agregada (como silhouette_score). Esta métrica es muy útil para análisis individuales o visualizaciones detalladas, como el famoso gráfico de silueta.

¿Qué mide?
Para cada punto, se calcula:

* Su cohesión con respecto a su propio clúster.
* Su separación del clúster vecino más cercano.
* Se devuelve un valor entre -1 y 1 que indica qué tan bien está asignado el punto.

¿Cuándo se debe usar esta métrica?

* Cuando quieres detectar observaciones mal agrupadas o outliers dentro de los clústeres.
* Al construir gráficos de silueta, ya que necesitas los valores individuales para cada muestra.
* Cuando deseas comparar la variabilidad interna de los clústeres más allá de un valor promedio.

Consideraciones importantes:

* Como en el caso del Silhouette Score, se recomienda normalizar los datos antes del análisis.
* Un Silhouette Sample bajo en un punto indica que ese punto no está bien representado por su clúster actual.
* Puedes usarlo para revisar visualmente la calidad de cada clúster.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Volvamos a la oficina compartida con equipos de trabajo. Con silhouette_score preguntaste “¿Qué tan bien está funcionando la distribución de grupos en toda la oficina?”.
Con silhouette_samples, en cambio, es como si preguntaras a cada trabajador individual:
“¿Te sientes en el equipo correcto o crees que encajarías mejor con otro grupo?”.
Un puntaje alto significa que la persona está feliz con su equipo actual. Uno bajo o negativo indica que probablemente debería estar en otro grupo.

### Formulación:

Para cada punto $i$, el coeficiente de silueta es:

$$s(i) = \frac{b(i) - a(i)}{\max\{a(i), b(i)\}}$$

* Donde:

    * $a(i)$: distancia promedio del punto $i$ con los puntos de su mismo cluster
    * $b(i)$: distancia promedio del punto $i$ con los puntos del clúster más cercano (distinto al suyo).
    * $s(i) \in [-1,1]$: valor del coeficiente de silueta para el punto $i$

### Interpretación:

| Rango de la métrica | Interpretación individual del punto                                       |
| ------------------- | ------------------------------------------------------------------------- |
| 0.71 a 1.00         | Excelente: el punto está perfectamente ubicado en su clúster.             |
| 0.51 a 0.70         | Buena: el punto está bien ubicado, aunque no perfectamente.               |
| 0.26 a 0.50         | Regular: puede haber ambigüedad en su pertenencia al clúster.             |
| 0.00 a 0.25         | Débil: probablemente está cerca de otro clúster y no claramente definido. |
| < 0.00              | Mal asignado: el punto estaría mejor en otro clúster.                     |

*Estos valores individuales son ideales para crear gráficos de silueta que revelen la calidad estructural de cada clúster.*

---

## Calinski-Harabasz Index

### Descripción:

El Calinski-Harabasz Index (también conocido como Variance Ratio Criterion) mide la relación entre la dispersión entre clústeres y la dispersión dentro de los clústeres. En otras palabras:

* Evalúa qué tan separados están los clústeres entre sí (buena separación).
* Evalúa qué tan compactos son los clústeres internamente (alta cohesión).

Un valor alto del índice indica que los clústeres están bien definidos: lejos entre ellos y compactos internamente.

¿Cuándo se debe usar esta métrica?

* Al comparar diferentes números de clústeres para elegir el más adecuado.
* Cuando buscas una métrica rápida, ya que es computacionalmente muy eficiente.
* Es adecuada para clustering no supervisado, especialmente con métodos como K-Means, Agglomerative, etc.

Consideraciones importantes:

* Asume que los clústeres tienen forma esférica (como K-Means), por lo que puede no ser ideal en formas arbitrarias.
* No está acotado en un rango fijo como el Silhouette, lo que puede dificultar su interpretación absoluta (pero sí relativa).
* Es sensible a la escala de los datos → normaliza antes de usar.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina una ciudad con varios barrios. Cada barrio agrupa a personas con costumbres y estilos similares (cohesión interna), y además cada barrio está físicamente lejos de los otros (separación externa). El índice de Calinski-Harabasz sería como una métrica urbana que dice:
“Mientras más similares sean las personas dentro de su barrio, y más distintos sean entre barrios, mejor está organizada la ciudad”.

### Formulación:

$$CH = \frac{ \text{Tr}(B_k) / (k - 1) }{ \text{Tr}(W_k) / (n - k) }$$

* Donde:

    * $Tr(B_k)$: traza de la matriz de dispersión entre clusteres
    * $Tr(W_k)$: traza de la mtriz de dispersión dentro de los clusteres
    * $k$ número de clusteres
    * $n$: número total de muestras

*Esta fórmula compara la varianza intergrupal contra la intragrupal. Se maximiza cuando los clústeres son densos y están bien separados.*

### Interpretación:

| Rango de la métrica | Interpretación                                                                |
| ------------------- | ----------------------------------------------------------------------------- |
| > 500               | Muy buen clustering: grupos bien definidos, alta cohesión y separación clara. |
| 100 – 500           | Buen clustering: los grupos son razonablemente compactos y distintos.         |
| 10 – 100            | Clustering débil: los clústeres podrían estar mezclados o poco definidos.     |
| < 10                | Clustering muy pobre: los datos probablemente no tienen estructura clara.     |

*Cuanto más alto, mejor. El valor absoluto no importa tanto como la comparación relativa entre configuraciones con diferente número de clústeres.*

---

## Davies-Bouldin Index

### Descripción:

El Davies-Bouldin Index (DBI) mide el promedio de la similaridad entre cada clúster y el clúster más similar a él. Esta similaridad se define como la razón entre la dispersión interna y la distancia entre centroides.

En otras palabras, para cada par de clústeres, se calcula:

* Cuánto se "superponen" en términos de proximidad y variabilidad interna.
* Luego se promedia la peor de estas relaciones para todos los clústeres.

¿Qué busca esta métrica?

* Penalizar los clústeres poco compactos o muy cercanos entre sí.
* Premiar agrupamientos donde cada clúster sea compacto y esté bien separado de los demás.

¿Cuándo se debe usar esta métrica?

* Cuando deseas evaluar el clustering desde una perspectiva de separación relativa y compacidad.
* Para comparar configuraciones con diferente número de clústeres.
* Particularmente útil en métodos como K-Means, Agglomerative, etc.

Consideraciones importantes:

* Como es una métrica de error, mientras más bajo el valor, mejor.
* No es acotada inferiormente por 0 (puede haber valores negativos en implementaciones personalizadas, pero en sklearn no).
* Sensible a la escala y a los outliers, por lo que normaliza antes de usarla.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás organizando equipos de trabajo para un hackatón. Cada equipo debe:

* Tener miembros que trabajen bien entre ellos (compactos).
* Ser suficientemente diferente de otros equipos (separación).

El índice Davies-Bouldin es como un evaluador que te dice:
“Tus equipos están demasiado parecidos entre sí” o “tienen demasiada variedad interna”.
Si todos los equipos son únicos y sus miembros trabajan armónicamente, el evaluador te da una nota baja (¡lo cual es bueno!). Si están todos revueltos, te da una nota alta (mala señal).

### Formulación:

$$DBI = \frac{1}{k} \sum_{i=1}^{k} \max_{j \neq i} \left( \frac{S_i + S_j}{M_{i,j}} \right)$$

* Donde:

    * $k$: número de cluster
    * $S_i$: dispersión del cluster $i$ (promedio de distancias de los puntos al centroide del clúster).
    * $M_{ij}$: distancia entre los centroides de los clusteres $i$ y $j$.
    * Para cada cluster $i$, se busca el cluster $j\neq i$ con el que tiene mayor razón entre dispersión y separación.

*El índice promedia esos "peores casos" de cada clúster, dando una medida global de calidad.*

### Interpretación:

| Rango de la métrica | Interpretación                                                         |
| ------------------- | ---------------------------------------------------------------------- |
| 0.0 – 0.5           | Excelente clustering: clústeres bien compactos y claramente separados. |
| 0.5 – 1.0           | Buen clustering: separación aceptable entre clústeres.                 |
| 1.0 – 2.0           | Clustering débil: posible superposición entre clústeres.               |
| > 2.0               | Clustering pobre: clústeres mal definidos o mezclados.                 |

*Aquí, valores más bajos son mejores. Idealmente, deberías buscar el número de clústeres que minimice el DBI.*

---

## <center><b>**Las métricas a continuiación son aplicables si se tiene información de los cluster reales**</b></center>

---

## Rand Index (RI)

### Descripción:

El Rand Index mide el grado de acuerdo entre dos asignaciones de clústeres:

* Una es la agrupación predicha por el algoritmo.
* La otra es la etiqueta real (ground truth).

Se basa en contar todas las pares de puntos posibles y evaluar cuántos están acorde o en desacuerdo entre ambas agrupaciones. Es decir:

* Cuenta como aciertos los pares que:
    * Están en el mismo clúster tanto en la predicción como en la verdad.
    * Están en diferentes clústeres tanto en la predicción como en la verdad.
* Divide esos aciertos por el número total de pares posibles.

¿Cuándo se debe usar esta métrica?

* Cuando se dispone de etiquetas reales y se quiere evaluar qué tan bien el clustering recupera esa estructura.
* Ideal para benchmarking o cuando se conoce la verdad del problema (datasets sintéticos o con clases reales).

Consideraciones importantes:

* No penaliza el azar, es decir, puede otorgar una puntuación alta a agrupaciones aleatorias si los grupos están desbalanceados.
* Para eso, se suele preferir el Adjusted Rand Index (ARI), que corrige esto.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que tú y un amigo clasifican los mismos sobres de cartas según su contenido. Luego, comparan cuántas veces ambos:

* Pusieron las mismas cartas juntas, o
* Separaron las mismas cartas en grupos distintos.

El Rand Index sería la proporción de acuerdos sobre todas las combinaciones posibles de pares de cartas.
Si ambos organizaron casi igual las cartas, el índice será cercano a 1. Si lo hicieron completamente diferente, se acercará a 0.

### Formulación:

$$RI = \frac{TP + TN}{TP + FP + FN + TN}$$

* Donde:

    * $TP$: número de pares de puntos que están en el mismo clúster en ambas asignaciones.
    * $TN$: número de pares que están en diferentes clústeres en ambas asignaciones.
    * $FP$: pares en el mismo clúster en predicción, pero no en la verdad.
    * $FN$: pares en clústeres distintos en predicción, pero iguales en la verdad.

### Interpretación:

| Rango de la métrica | Interpretación                                                             |
| ------------------- | -------------------------------------------------------------------------- |
| 0.90 – 1.00         | Excelente concordancia: la agrupación predicha se parece mucho a la real.  |
| 0.70 – 0.90         | Buena concordancia: los grupos predichos capturan bien la estructura real. |
| 0.50 – 0.70         | Aceptable: hay acuerdo parcial, pero muchos errores.                       |
| < 0.50              | Mala concordancia: la agrupación no representa bien las verdaderas clases. |

*Valores más altos indican mayor similitud entre las etiquetas predichas y las reales.*

---

## Adjusted Rand Index (ARI)

### Descripción:

El Adjusted Rand Index (ARI) mide el grado de concordancia entre dos asignaciones de clústeres (predicha y real), corrigiendo por la similitud esperada al azar. A diferencia del Rand Index simple, el ARI:

* Da un valor 0 si el acuerdo es igual al que se obtendría al azar.
* Puede incluso tomar valores negativos si hay menos acuerdo que el esperado al azar.

Este ajuste hace que sea mucho más confiable cuando:

* El número de clústeres es muy diferente al número de clases reales.
* Hay clústeres desbalanceados.
* Hay ruido o aleatoriedad en las etiquetas.

¿Cuándo usar esta métrica?

* Cuando se quiere una evaluación robusta entre etiquetas reales y predichas.
* Ideal en comparación de múltiples algoritmos o configuraciones, especialmente si el número de clústeres varía.

Consideraciones importantes:

* Se requiere conocer las etiquetas verdaderas.
* Corrige las puntuaciones que podrían ser infladas artificialmente en datasets desbalanceados.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagínate que tú y otra persona intentan clasificar un grupo de frutas, pero sin ponerse de acuerdo previamente. Luego comparan las clasificaciones.

El Rand Index simple te dirá cuántas veces coincidieron en poner juntas (o separadas) las mismas frutas.
Pero el Adjusted Rand Index dice:
“Ok, coincidieron en tantas frutas, pero… ¿cuántas habrían coincidido por pura suerte?”.
Y ajusta la puntuación en base a eso. ¡Así es mucho más justo!

### Formulación:

$$ARI = \frac{RI - \mathbb{E}[RI]}{\max(RI) - \mathbb{E}[RI]}$$

* Donde:

    * $RI$: Rand Index observado.
    * $\mathbb{E}[RI]$: Valor esperado del Rand Index bajo agrupaciones aleatorias.

*ARI normaliza el RI para que 0 sea equivalente al azar y 1 sea la concordancia perfecta.*

### Interpretación:

| Rango de la métrica | Interpretación                                                              |
| ------------------- | --------------------------------------------------------------------------- |
| 0.90 – 1.00         | Agrupamiento casi perfecto, altísima concordancia con la verdad.            |
| 0.60 – 0.90         | Buena concordancia, el clustering refleja bastante bien la estructura real. |
| 0.20 – 0.60         | Aceptable, pero el modelo puede mejorar.                                    |
| 0.00 – 0.20         | Poca concordancia, resultado muy cercano al azar.                           |
| < 0.00              | Peor que el azar: el clustering contradice la estructura real.              |

*Cuanto más cercano a 1, mejor. Cero indica agrupación aleatoria. Valores negativos son malas señales.*

---

## Mutual Information Score (MI Score)

### Descripción:

El Mutual Information Score (MI Score) mide la cantidad de información compartida entre dos variables categóricas, en este caso:

* Las etiquetas verdaderas.
* Las etiquetas predichas por un algoritmo de clustering.

En otras palabras, responde a la pregunta:

“¿Cuánto saber la clase predicha me dice sobre la verdadera, y viceversa?”

Cuanto mayor sea la información compartida, mayor será la puntuación, lo que indica una mejor coincidencia entre clústeres y clases reales.

¿Cuándo se debe usar esta métrica?

* Cuando se desea cuantificar la dependencia entre agrupaciones sin importar los nombres o el orden de las etiquetas.
* Útil para comparar resultados de clustering vs. ground truth.

Consideraciones importantes:

* La métrica no está normalizada: su valor depende del número de clústeres y de muestras.
* Para comparaciones más justas, se recomienda su versión normalizada: Normalized Mutual Information (NMI).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina dos amigos que intentan clasificar películas:

* Uno usa géneros: comedia, drama, terror.
* El otro usa colores de carátula: azul, rojo, negro.

Si resulta que todas las películas de terror tienen carátula negra, entonces hay información compartida entre ambas clasificaciones. Saber el color te da pistas sobre el género, y viceversa.

El MI Score mide cuánta información se comparte entre esos dos esquemas de clasificación.

### Formulación:

$$MI(U, V) = \sum_{i=1}^{|U|} \sum_{j=1}^{|V|} P(i, j) \cdot \log\left( \frac{P(i, j)}{P(i) \cdot P(j)} \right)$$

* Donde:

    * $U$: etiquetas reales.
    * $V$: etiquetas predichas.
    * $P(i,j)$: probabilidad conjunta de estar en clase $i$ en $U$ y  clase $j$ en $V$
    * $P(i),P(j)$: probabilidades marginales.

### Interpretación:

| Rango de la métrica         | Interpretación                                                                    |
| --------------------------- | --------------------------------------------------------------------------------- |
| > 3.0 (en datasets grandes) | Alta dependencia entre las etiquetas, muy buen clustering.                        |
| 1.0 – 3.0                   | Buena dependencia, hay correspondencia entre clases y clústeres.                  |
| 0.1 – 1.0                   | Baja dependencia, la coincidencia entre etiquetas reales y predichas es limitada. |
| \~ 0.0                      | No hay información compartida, el clustering es aleatorio respecto a la verdad.   |

*Nota: el valor no tiene un máximo fijo. Depende del número de categorías y muestras. Para comparar modelos entre distintos datasets, usa NMI.*

---

## Adjusted Mutual Information (AMI)

### Descripción:

El Adjusted Mutual Information (AMI) es una versión mejorada del Mutual Information Score (MI Score) que ajusta el resultado para corregir la similitud esperada por azar, al igual que hace el Adjusted Rand Index.

Esto lo hace más justo y robusto cuando:

* El número de clústeres o clases es muy alto.
* Los tamaños de los grupos son desiguales.
* Existe ruido o desbalance en el dataset.

¿Qué mide realmente?
La cantidad de información compartida entre las etiquetas verdaderas y las predichas, descontando la cantidad de coincidencias que se esperaría por puro azar.

¿Cuándo usar esta métrica?

* Cuando se tiene una etiqueta real con la que comparar el resultado de clustering.
* Ideal para evaluar clustering cuando el número de clústeres puede variar.
* Es especialmente útil en benchmarking competitivo, ya que sus valores están normalizados y ajustados por azar.

Consideraciones importantes:

* Está acotada entre 0 y 1, lo cual facilita la comparación entre diferentes experimentos.
* A diferencia del MI Score, esta métrica no se ve inflada por un gran número de clústeres o puntos.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supón que tú y otra persona están clasificando las mismas fotos sin ponerse de acuerdo. Algunas veces coinciden por suerte, otras no.

Imagina que tú decides medir cuánta información comparten sus clasificaciones. Pero te detienes y dices:

*“Espera… ¿qué pasaría si estas coincidencias fueran simplemente por azar?”*

Eso es lo que hace el Adjusted Mutual Information: remueve el “factor suerte” y solo cuenta la verdadera correspondencia significativa entre los grupos.

### Formulación:

$$AMI(U, V) = \frac{MI(U, V) - \mathbb{E}[MI(U, V)]}{\max\left(H(U), H(V)\right) - \mathbb{E}[MI(U, V)]}$$

* Donde:

    * $MI(U,V)$: Mutual Information entre las etiquetas reales $U$ y predichas $V$
    * $\mathbb{E}[MI(U,V)]$: Valor esperado del $MI$ bajo asignaciones aleatorias
    * $H(U), H(V)$: Entropías de las etiquetas reales y predichas.

*Este ajuste hace que AMI = 0 si la similitud se debe solo al azar, y AMI = 1 si hay concordancia perfecta.*

### Interpretación:

| Rango de la métrica | Interpretación                                                                     |
| ------------------- | ---------------------------------------------------------------------------------- |
| 0.90 – 1.00         | Concordancia casi perfecta, el clustering replica la estructura verdadera.         |
| 0.60 – 0.90         | Buena correspondencia, hay una estructura similar entre clases y clústeres.        |
| 0.30 – 0.60         | Aceptable, pero hay espacio para mejorar la segmentación.                          |
| 0.00 – 0.30         | Similitud baja, lo obtenido puede deberse al azar.                                 |
| < 0.00              | Peor que el azar, el clustering contradice la estructura de las clases verdaderas. |

*A diferencia del MI Score, AMI es más confiable y comparable entre diferentes escenarios.*

---

## Normalized Mutual Information (NMI)

### Descripción:

La Normalized Mutual Information (NMI) es una versión normalizada de la métrica de información mutua (MI Score), lo que significa que sus valores están acotados entre 0 y 1, permitiendo una comparación justa entre diferentes modelos, datasets o configuraciones.

¿Qué mide realmente?
La NMI evalúa cuánta información comparten las etiquetas verdaderas y las predichas, escalando el resultado para que:

* 0 signifique ninguna información compartida.
* 1 signifique coincidencia perfecta.

¿Cuándo se debe usar esta métrica?

* Cuando se desea medir la calidad de un clustering teniendo etiquetas verdaderas de referencia.
* Ideal para comparar diferentes resultados de clustering, incluso con diferente número de clústeres.

Ventajas principales:

* Independiente del tamaño del dataset.
* Robusta frente a cambios en el número de clústeres.
* Puede usarse para comparar modelos de manera objetiva.

Consideraciones importantes:

* La NMI puede sobrevalorar estructuras artificiales si hay muchos clústeres pequeños.
* No tiene en cuenta el azar (para eso está AMI).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supongamos que dos personas organizan una biblioteca:

* Persona A ordena por género (ficción, no ficción, ciencia).
* Persona B lo hace por color de portada.

Luego comparas ambas clasificaciones y te preguntas:

*“¿Cuánta información comparten sus formas de clasificar los libros?”*

La MI te lo diría… pero sería difícil de interpretar porque no está acotada.
La NMI, en cambio, normaliza esa cantidad de información compartida y te da un valor entre 0 y 1 que puedes interpretar fácilmente y comparar con otros casos.

### Formulación:

$$NMI(U, V) = \frac{MI(U, V)}{\sqrt{H(U) \cdot H(V)}}$$

* Donde:

    * $MI(U,V)$: Información mutua entre las etiquetas reales $U$ y predichas $V$
    * $H(U),H(V)$: Entropías de las etiquetas reales y predichas.

*También existen variantes que normalizan por el máximo o el promedio de las entropías.*

### Interpretación:

| Rango de la métrica | Interpretación                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------ |
| 0.90 – 1.00         | Clasificación casi perfecta, los clústeres replican muy bien la estructura real.           |
| 0.70 – 0.90         | Buena correspondencia, bastante alineación entre clases y clústeres.                       |
| 0.40 – 0.70         | Regular, el clustering detecta parcialmente la estructura del dataset.                     |
| 0.10 – 0.40         | Baja similitud, lo obtenido no refleja bien las clases verdaderas.                         |
| 0.00 – 0.10         | No hay relación entre etiquetas verdaderas y clústeres, es casi como clustering aleatorio. |

*NMI es una excelente opción para comparar resultados entre diferentes modelos o configuraciones de clústeres.*

---

## Homogeneity Score

### Descripción:

El Homogeneity Score mide qué tan puros son los clústeres generados por un modelo de clustering en relación con las clases verdaderas.
Se dice que un clustering es homogéneo si cada clúster contiene solo puntos de una misma clase verdadera.

¿Qué mide realmente?
La homogeneidad evalúa si dentro de cada clúster solo hay elementos que pertenecen a una misma clase, sin importar cuán mezcladas estén esas clases entre los distintos clústeres.

¿Cuándo usar esta métrica?

* Cuando se tiene acceso a las etiquetas verdaderas (ground truth).
* Cuando se desea verificar que el algoritmo no mezcla clases diferentes en un mismo clúster.
* Ideal para verificar la "pureza interna" de los grupos formados.

Ventajas principales:

* Útil cuando la prioridad es evitar mezclar clases en un mismo grupo.
* Interpretable (valor entre 0 y 1).
* Combinable con otras métricas como completitud y V-measure.

Limitaciones:

* No penaliza el hecho de que una misma clase esté distribuida en múltiples clústeres (para eso está la completitud).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que en una escuela se deben formar grupos de estudiantes por grado (1ro, 2do, 3ro). Tú haces un clustering basado en alguna métrica como altura o edad.

El director quiere saber:

“¿En cada grupo que armaste, todos los estudiantes pertenecen al mismo grado?”

Eso es exactamente lo que mide la Homogeneity Score:
* Si agrupaste juntos solo estudiantes del mismo grado → homogeneidad alta.
* Si mezclaste estudiantes de diferentes grados en un mismo grupo → homogeneidad baja.

### Formulación:

$$h = 1 - \frac{H(C|K)}{H(C)}$$

* Donde:

    * $H(C)$: Entropía de las clases reales.
    * $H(C|K)$: Entropía condicional de las clases dado el clustering.

*La fórmula asegura que $h=1$ cuando cada clúster contiene elementos de solo una clase.*

### Interpretación:

| Rango de la métrica | Interpretación                                                                            |
| ------------------- | ----------------------------------------------------------------------------------------- |
| 0.90 – 1.00         | Muy alta homogeneidad, los clústeres son internamente puros (una sola clase por clúster). |
| 0.70 – 0.90         | Alta homogeneidad, los clústeres están bastante bien separados por clase.                 |
| 0.40 – 0.70         | Regular, hay mezcla de clases dentro de algunos clústeres.                                |
| 0.10 – 0.40         | Poca homogeneidad, los clústeres agrupan múltiples clases.                                |
| 0.00 – 0.10         | Sin homogeneidad, los clústeres no guardan ninguna relación con las clases verdaderas.    |

*Recuerda: la homogeneidad no garantiza que los miembros de una clase estén todos juntos. Solo mide si los miembros de cada clúster pertenecen a una sola clase.*

---

## Completeness Score

### Descripción:

La Completeness Score mide qué tan bien los elementos de una misma clase verdadera han sido asignados al mismo clúster. Es decir, si una clase está completamente contenida dentro de un solo clúster, la métrica tendrá un valor alto.

¿Qué mide realmente?
Evalúa la integridad del agrupamiento de las clases reales, sin importar cuán mezclados estén los clústeres internamente.

¿Cuándo se debe usar esta métrica?

* Cuando dispones de las etiquetas verdaderas y quieres verificar que cada clase está representada por un solo clúster.
* Cuando te interesa saber si el modelo no ha dividido una clase real en varios clústeres distintos.
* Ideal para evaluar el comportamiento de clustering en tareas de segmentación o clasificación no supervisada con ground truth.

Ventajas:

* Intuitiva y fácil de interpretar.
* Funciona bien como complemento de la homogeneidad.

Limitaciones:

* No se fija en la pureza interna del clúster. Solo se preocupa de no dividir clases verdaderas.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que un maestro quiere organizar a los alumnos por clases (grado escolar). Tú haces los grupos usando un criterio como edad o nivel de conocimiento.

El maestro te pregunta:

*“¿Todos mis alumnos de 2do grado están juntos en un solo grupo o los dispersaste?”*

Eso es completitud:

* Si los alumnos de una misma clase están todos juntos → alta completitud.
* Si los dividiste en varios grupos → baja completitud.

### Formulación: 

$$c = 1 - \frac{H(K|C)}{H(K)}$$

* Donde:

    * $H(K)$: Entropía del clustering.
    * $H(K|C)$: Entropía condicional del clustering dado las clases reales.

*La completitud será 1 cuando cada clase verdadera esté contenida en un único clúster.*

### Interpretación:

| Rango de la métrica | Interpretación                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------- |
| 0.90 – 1.00         | Muy alta completitud, las clases están completamente contenidas dentro de clústeres únicos. |
| 0.70 – 0.90         | Alta completitud, la mayoría de las clases están agrupadas correctamente.                   |
| 0.40 – 0.70         | Regular, hay clases divididas en más de un clúster.                                         |
| 0.10 – 0.40         | Poca completitud, muchas clases están fragmentadas entre clústeres.                         |
| 0.00 – 0.10         | Sin completitud, las clases reales están muy dispersas entre varios clústeres.              |

*Esta métrica no evalúa si los clústeres son puros, solo si una misma clase no ha sido fragmentada.*

---

## V-Measure (Media armónica de homogeneidad y completitud)

### Descripción:

El V-Measure es la media armónica entre la homogeneidad y la completitud. Es decir, mide qué tan bien un algoritmo de clustering logra:

* Que cada clúster contenga elementos de una misma clase (homogeneidad).
* Que todos los elementos de una misma clase estén en un solo clúster (completitud).

Al usar la media armónica, penaliza los casos en los que una de las dos métricas sea muy baja. Así, la V-Measure actúa como un balance justo entre ambos criterios.

¿Cuándo usar esta métrica?

* Cuando se tienen etiquetas reales (ground truth).
* Cuando se desea evaluar globalmente la calidad de un clustering, considerando tanto la pureza como la cohesión.
* En tareas de evaluación de agrupamientos en segmentación de clientes, clasificación no supervisada, análisis de texto, etc.

Ventajas:

* Combina dos métricas complementarias en una sola.
* Escalable y fácil de interpretar.
* Robusta ante cambios en el número de clústeres si el agrupamiento sigue siendo estructuralmente bueno.

Limitaciones:

* Requiere acceso a etiquetas verdaderas.
* Si homogeneidad o completitud son cercanas a cero, la V-Measure también lo será.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Supón que organizas a los empleados de una empresa por departamentos usando alguna lógica (por ejemplo, tiempo de experiencia).

* Homogeneidad pregunta:
    *¿Cada grupo que hiciste contiene empleados solo del mismo departamento?*

* Completitud pregunta:
    *¿Todos los empleados del mismo departamento están juntos en un solo grupo?*

* V-Measure pregunta:
    *¿Tus grupos son puros y completos al mismo tiempo?*

Si fallas en cualquiera de las dos (mezclas personas o separas a las del mismo grupo), tu V-Measure bajará. Solo cuando ambas sean buenas, tendrás una puntuación alta.

### Formulación:

$$V = 2 \cdot \frac{h \cdot c}{h + c}$$

* Donde:

    * $h$: homogeneidad
    * $c$: completitud

*También se puede ajustar con un parámetro $\beta$ para ponderar más uno de los dos factores, aunque por defecto $\beta = 1$*

### Interpretación:

| Rango de la métrica | Interpretación                                                                                |
| ------------------- | --------------------------------------------------------------------------------------------- |
| 0.90 – 1.00         | Excelente clustering: grupos puros y completos.                                               |
| 0.70 – 0.90         | Buen clustering: las clases están bien representadas y los clústeres son relativamente puros. |
| 0.40 – 0.70         | Clustering aceptable: hay mezcla o fragmentación moderada.                                    |
| 0.10 – 0.40         | Clustering pobre: fuerte mezcla de clases o dispersión de grupos.                             |
| 0.00 – 0.10         | Agrupamiento sin relación clara con las clases verdaderas.                                    |

*Ideal cuando se quiere una evaluación equilibrada y objetiva del rendimiento del clustering.*

---

## Fowlkes-Mallows Index (FMI)

### Descripción:

El Fowlkes-Mallows Index (FMI) mide la similaridad entre dos agrupaciones (clusters predichos vs. etiquetas verdaderas) considerando pares de muestras. Evalúa cuántos pares de puntos que están en el mismo clúster en la predicción también están en el mismo grupo en la verdad.

En términos simples, responde a:

*“¿Los pares que agrupo juntos realmente pertenecen a la misma clase?”*

¿Cuándo usar esta métrica?

* Cuando tienes las etiquetas verdaderas.
* Cuando deseas evaluar el acuerdo entre el clustering y la clasificación real usando pares de muestras.
* Útil en aplicaciones como segmentación de imágenes, documentos o clientes, donde se busca consistencia entre agrupamientos.

Ventajas:

* Intuitiva y fácil de interpretar (varía entre 0 y 1).
* Robusta ante variaciones en el número de clústeres.
* No necesita que los números de clústeres coincidan exactamente con las clases verdaderas.

Limitaciones:

* No capta aspectos estructurales del clustering más allá del emparejamiento.
* No penaliza el número incorrecto de clústeres como lo haría el ARI.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás organizando una fiesta y agrupaste a los invitados por intereses. Luego comparas tus grupos con los amigos reales de cada persona (la verdad).

* Si agrupaste a dos personas que son realmente amigas → bien hecho.
* Si las agrupaste pero no son amigas → error.
* Si eran amigas pero las separaste → también error.

El FMI evalúa qué tan buenas fueron tus decisiones al juntar pares de personas comparado con la realidad. Si agrupaste bien a los "amigos", tu FMI será alto.

### Formulación:

$$\text{FMI} = \frac{TP}{\sqrt{(TP + FP)(TP + FN)}}$$

* Donde:

    * $TP$: número de pares colocados en el mismo clúster y que pertenecen a la misma clase (verdaderos positivos),
    * $FP$: número de pares colocados en el mismo clúster pero que pertenecen a clases diferentes (falsos positivos),
    * $FN$: número de pares colocados en diferentes clústeres pero que pertenecen a la misma clase (falsos negativos).

*Es la media geométrica entre la precisión y el recall para pares.*

### Interpretación:

| Rango de la métrica | Interpretación                                                                   |
| ------------------- | -------------------------------------------------------------------------------- |
| 0.90 – 1.00         | Muy alta concordancia entre clústeres y clases reales (excelente agrupamiento).  |
| 0.70 – 0.90         | Buena concordancia, la mayoría de los pares fueron correctamente agrupados.      |
| 0.40 – 0.70         | Concordancia moderada, hay errores en los pares pero algunos patrones correctos. |
| 0.10 – 0.40         | Baja concordancia, agrupamiento poco relacionado con las clases verdaderas.      |
| 0.00 – 0.10         | Agrupamiento sin relación con la verdad; prácticamente aleatorio.                |

*Un FMI de 1 indica agrupamiento perfecto; 0 indica total desacuerdo.*

---

## DBCV (Density-Based Clustering Validation)

### Descripción:

El DBCV es una métrica diseñada específicamente para evaluar agrupamientos basados en densidad, como DBSCAN y HDBSCAN. A diferencia de métricas como Silhouette o Calinski-Harabasz, DBCV no asume formas esféricas ni separación por distancia entre clústeres, sino que considera:

* La densidad interna de cada clúster: qué tan densamente conectados están los puntos dentro del clúster.
* La separación entre clústeres: qué tan disímiles o desconectados están entre sí.

La métrica busca maximizar la densidad interna y minimizar la similitud de densidad entre clústeres distintos.

¿Cuándo usar esta métrica?

* En evaluaciones de modelos como DBSCAN, HDBSCAN o algoritmos similares.
* Cuando los clústeres pueden tener formas irregulares o distintas densidades.
* En tareas como análisis de imágenes, segmentación geográfica, detección de anomalías, etc.

Ventajas:

* No requiere etiquetas verdaderas.
* Funciona bien con clústeres de formas arbitrarias.
* Toma en cuenta la estructura interna de los clústeres.

Limitaciones:

* No es adecuada para k-means u otros modelos que no se basen en densidad.
* Requiere parámetros adecuados en el algoritmo base (por ejemplo, min_samples en DBSCAN).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás viendo un mapa con varias zonas urbanas. Cada zona (clúster) tiene una densidad diferente: algunas son muy pobladas, otras son más dispersas.

* Un buen agrupamiento según DBCV sería como tener barrios bien definidos, donde:

    * La gente vive cerca unos de otros dentro del mismo barrio (alta densidad interna).
    * Los barrios están bien separados unos de otros (baja conectividad entre clústeres).

* Si mezclas personas de distintos barrios o creas barrios muy dispersos, el DBCV te penaliza.

### Formulación:

$$\text{DBCV} = \frac{\sum_{i=1}^{k} \text{Separación}_{i} - \text{Conectividad}_{i}}{k}$$

* Donde:

    * $Separación_i$: qué tan distinto es el clúster $i$ respecto a los demás (menor densidad compartida).
    * $Conectividad_i$: qué tan cohesivo es el clúster internamente (mayor densidad propia).

*Internamente se usa el concepto de core distances y mutual reachability distance, comunes en clustering basado en densidad.*

### Interpretación:

| Rango de la métrica | Interpretación                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------- |
| 0.75 – 1.00         | Excelente: clústeres bien definidos, densos y separados.                                          |
| 0.50 – 0.75         | Bueno: clústeres razonablemente estructurados.                                                    |
| 0.25 – 0.50         | Aceptable: algunos clústeres no tan densos o con cierta mezcla.                                   |
| 0.00 – 0.25         | Débil: clústeres poco definidos, mucha mezcla o baja cohesión.                                    |
| < 0.00              | Pobre: los agrupamientos no tienen estructura de densidad clara; mejor reevaluar el modelo usado. |

*DBCV puede ser negativo, lo que indica un agrupamiento peor que aleatorio desde el punto de vista de densidad.*

---

## Coeficiente de Separabilidad de Dunn

### Descripción:

El Índice de Dunn mide la calidad de un agrupamiento buscando maximizar la distancia mínima entre clústeres (buena separación) y minimizar la dispersión máxima dentro de un clúster (alta compacidad). Su propósito es simple pero poderoso:

*"Un buen clustering debe tener clústeres bien separados y bien compactos."*

El índice de Dunn evalúa la peor combinación de separación vs. compacidad, lo cual lo hace conservador, pero muy útil para detectar agrupamientos pobres.

¿Cuándo usar esta métrica?

* Cuando el objetivo es evaluar la separación general entre clústeres.
* En métodos como KMeans, DBSCAN o clustering jerárquico.
* Ideal para comparar diferentes configuraciones de número de clústeres $k$.

Ventajas:

* Fácil de interpretar.
* Abarca tanto la distancia entre clústeres como la compacidad interna.
* No requiere etiquetas verdaderas.

Limitaciones:

* Sensible a outliers o a clústeres con formas irregulares.
* Escala mal con datasets muy grandes (debido al cálculo de distancias).

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás organizando mesas en una boda:

* Idealmente, cada grupo de personas (clúster) está muy cerca entre sí (conversan bien)
* Y muy alejado de otras mesas (no hay ruido o interrupciones).

El índice de Dunn verifica cuál es la mesa más dispersa internamente (intra-clúster) y cuál es la mesa más cercana a otra (inter-clúster más pequeño). Luego calcula la razón entre esas dos.

* Si esa razón es alta → tienes buena organización.
* Si es baja → hay mesas que están muy juntas o mal agrupadas internamente.

### Formulación:

$$\text{Dunn Index} = \frac{\min_{i \neq j} d(C_i, C_j)}{\max_k \delta(C_k)}$$

* Donde:

    * $d(C_i,C_j)$: distancia entre los centroides (o puntos más cercanos) de los clústeres $i$ y $j$ → Separación mínima entre clústeres.
    * $\delta(C_k)$: diámetro del clúster $k$ → Máxima distancia entre puntos dentro de un mismo clúster.

### Interpretación:

| Rango de la métrica | Interpretación                                                                       |
| ------------------- | ------------------------------------------------------------------------------------ |
| > 3.0               | Agrupamiento excelente: muy buena separación y alta compacidad.                      |
| 2.0 – 3.0           | Muy buen agrupamiento, con clústeres bien definidos.                                 |
| 1.0 – 2.0           | Agrupamiento decente, pero puede haber clústeres algo dispersos o cercanos entre sí. |
| 0.5 – 1.0           | Agrupamiento pobre: los clústeres están cerca o son poco compactos.                  |
| < 0.5               | Agrupamiento deficiente o aleatorio.                                                 |

*A mayor valor del índice de Dunn, mejor es el agrupamiento.*

---

## Cohesion Score

### Descripción:

El Cohesion Score evalúa la compacidad interna de un conjunto de clústeres midiendo la suma total de distancias entre cada punto y su respectivo centroide. Cuanto más cercanos estén los puntos a su centro, mayor cohesión tendrá el clúster.

Es una métrica interna, basada exclusivamente en los datos y los resultados del clustering, sin necesidad de etiquetas verdaderas.

¿Qué busca medir?

* Qué tan compactos son los clústeres formados.
* Si los puntos asignados a un clúster realmente están agrupados cercanamente.

¿Cuándo se debe usar?

* Al evaluar modelos como K-Means, MiniBatchKMeans, o cualquier algoritmo con centroides definidos.
* Para comparar diferentes configuraciones de $k$ (número de clústeres).
* Para detectar clústeres demasiado dispersos o con asignaciones forzadas.

Ventajas:

* Sencilla de calcular e interpretar.
* Funciona bien con cualquier métrica de distancia (aunque lo más común es usar Euclidiana).
* No requiere etiquetas verdaderas.

Limitaciones:

* No considera la separación entre clústeres, por lo que un clustering puede tener alta cohesión pero baja separación.
* Sensible a outliers, que pueden inflar artificialmente el score.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que estás organizando escritorios en una oficina. Cada grupo de empleados trabaja alrededor de un líder (el centroide). Un buen equipo sería uno en el que todos estén sentados cerca de su líder, sin dispersarse por toda la oficina.

* Si los empleados están muy cerca del líder → el equipo tiene alta cohesión.
* Si algunos están muy lejos → el equipo está mal distribuido, baja cohesión.

El Cohesion Score suma todas las distancias al líder de cada equipo: entre menor el total, más compacto y eficiente es el diseño.

### Formulación:

$$\text{Cohesion Score} = \sum_{k=1}^{K} \sum_{x_i \in C_k} \text{dist}(x_i, \mu_k)$$

* Donde:

    * $K$: número de clústeres.
    * $x_i$: un punto de datos.
    * $\mu_k$: centroide del clúster $C_k$
    * $dist(x_i,\mu_k)$: distancia entre el punto y su centroide (normalmente euclidiana).

### Interpretación:

| Rango de la métrica | Interpretación                                                                                |
| ------------------- | --------------------------------------------------------------------------------------------- |
| 0 – 500             | Excelente: clústeres muy compactos.                                                           |
| 500 – 1000          | Bueno: ligera dispersión, pero clústeres bien formados.                                       |
| 1000 – 2000         | Aceptable: dispersión moderada, revisar algunos clústeres.                                    |
| 2000 – 4000         | Baja cohesión: clústeres dispersos, posiblemente mal definidos.                               |
| > 4000              | Muy baja cohesión: revisa la asignación de clústeres o la cantidad de clústeres usados ($k$). |

*A diferencia de otras métricas, en Cohesion un valor más bajo indica mejor resultado.*

---

## Separation Score

### Descripción:

El Separation Score mide la separación total entre clústeres, calculando la suma de distancias entre todos los pares de centroides. Es una métrica interna que refleja cuánto espacio hay entre los grupos formados.

En pocas palabras, si los centroides de los clústeres están bien distantes entre sí, el modelo de clustering tendrá alta separación, lo que generalmente es deseable.

¿Qué busca medir?

* Qué tan bien separados están los clústeres formados.
* Si hay suficiente espacio entre los grupos para considerar que están bien definidos.

¿Cuándo se debe usar?

* Cuando deseas analizar si los clústeres generados están claramente diferenciados.
* En combinación con la Cohesión para evaluar el trade-off entre compacidad y separación.
* Útil para validar KMeans, DBSCAN, o modelos con centroides definidos.

Ventajas:

* Sencilla de interpretar.
* Proporciona una perspectiva clara sobre la distancia entre grupos.
* Permite comparar configuraciones distintas de clustering.

Limitaciones:

* No considera la distribución interna de los puntos (compacidad).
* Un alto Separation Score no implica necesariamente buen clustering si la cohesión es mala.
* Aumenta naturalmente con el número de clústeres, por lo que no es normalizado.

**¿No te quedó claro? No te preocupes, aquí va una analogía...**

Imagina que en un parque estás organizando grupos de picnic. Cada grupo tiene su propia mesa (el centroide). Para que cada grupo tenga privacidad y comodidad, es ideal que las mesas estén lo más alejadas posible unas de otras.

* Si las mesas están bien separadas → cada grupo tiene su espacio → alta separación.
* Si están muy juntas → hay ruido, confusión y falta de delimitación → baja separación.

El Separation Score mide la suma total de distancias entre todas las mesas. Más distancia, mejor separación.

### Formulación:

$$\text{Separation Score} = \frac{1}{2} \sum_{i=1}^{K} \sum_{j=1}^{K} \text{dist}(\mu_i, \mu_j)$$

* Donde:

    * $K$: número de clústeres.
    * $\mu_i,\mu_j$: centroides de los clústeres $i$ y $j$
    * $dist(\mu_i,\mu_j)$: distancia entre los centroides.
    * Se divide entre 2 para no contar pares simétricos dos veces.

### Interpretación:

| Rango de la métrica | Interpretación                                                                 |
| ------------------- | ------------------------------------------------------------------------------ |
| > 2000              | Separación excelente: los clústeres están muy bien distribuidos en el espacio. |
| 1000 – 2000         | Buena separación: grupos bien diferenciados.                                   |
| 500 – 1000          | Separación moderada: podrían haber clústeres cercanos o superpuestos.          |
| 200 – 500           | Baja separación: puede haber confusión entre grupos vecinos.                   |
| < 200               | Muy baja separación: posible mezcla o mal agrupamiento de los datos.           |

*En esta métrica, un valor más alto es mejor. Idealmente debe ir acompañada de baja cohesión.*

---