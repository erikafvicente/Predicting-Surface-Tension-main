# Introducción
El objetivo de este proyecto es el modelado de la tensión superficial.   
La tensión superficial (TS) es una propiedad física de los líquidos y es la fuerza que hace que la superfície de dicho líquido se comporte como una membrana elástica debido a la atracción entre moléculas. Sus unidades son mN/m, y es una propiedad que depende de la temperatura.  
Es una propiedad importante en la industria química, ya que debe controlarse para aquellos productos que deben interactuar con una superfici, dispersarse, formar una película, generar gotas o penetrar en un sustrato.  
En Lubrizol, tenemos varios productos en el sector de Surface Sciences, que necesitan control de esta propiedad. Entre ellos:  
- Dispersiones, dispersantes, resinas y modificadores de superficie para tintas digitales sobre textiles, films, papel y cerámica.
- Pinturas y coatings.
- Formulaciones de activos cosméticos.

## ¿Qué aporta este proyecto?
Esta propiedad suele medirse usando un tensiómetro y empleando distintos métodos experimentales, pero lo que tienen en común todos ellos es que el producto ya debe estar acabado para que se puedan hacer estas mediciones. Es decir, si queremos ver qué formulación cumpliría con las necesidades de tensión superficial del uso destinado, tendríamos que hacer todas las formulaciones y luego medir la propiedad. Por lo tanto, eso nos limita a probar unas pocas formulaciones que creemos que son mejores candidatos, ya que cada fabricación y medición implica un gasto cuantioso de tiempo y de dinero.  
Si tenemos un modelo de esta propiedad, podemos pasar por él cientos o miles de formulaciones, para encontrar aquellos mejores candidatos para llevarlos a fabricación y validación con el método experimental apropiado.  
Entonces, a efectos de empresa, este proyecto permitiría hacer un screening amplio de formulaciones en minutos, y solo aplicar las pruebas experimentales a aquellas más prometedoras, ayudando así a agilizar la innovación de productos reduciendo el tiempo y el coste.

# Dataset
Para este proyecto, usaremos los datos de una base propietaria, con lo cual no publicaremos los datos en este repositorio, ni tampoco el modelo resultante.  
Los campos que cogemos de la base de datos son:
- ChemID: identificador del compuesto químico.
- Name: nombre del compuesto.
- Formula
- SMILES: código SMILES del compuesto
- Structure: estructura del compuesto
- Family: clasificación de familia a la que pertenece el compuesto
- Std_State: indica el estado de la materia en la que se encuentra el compuesto.
- T: temperatura
- Surface_tension: nuestro target, la tensión superficial.
- TC: temperatura crítica. Es una variable importante de cara a crear un modelo que no incumpla leyes físicas.
- Error: incertidumbre asociada al valor guardado en la base de datos.
- Acceptance: estado de aceptación de los datos por parte del staff.
  - A = Accepted. Datos aceptados por el staff del proyecto.
  - N = Not used (but acceptable). Datos aceptables, pero con una precisión menor o igual a la de los valores aceptados. Dentro del doble de la incertidumbre o no usados debido a tendencias inconsistentes.
  - U = Unevaluated. Datos no evaluados por el staff del proyecto.
  - R = Rejected. Datos rechazados debido a que se desvían más del doble de la incertidumbre o se consideran poco fiables.

## Limpieza y transformaciones
Para simplificar el estudio, solo cogeremos aquellos valores que hayan sido verificados y aceptados por el staff (Acceptance == "A") y los que tengan incertidumbres menores del 25%. Como estamos estudiando una propiedad de los líquidos, solo cogeremos aquellos compuestos cuyo estado de la materia sea líquido (Std_state == "L").  
Al obervar los datos, vemos que tenemos más nombres únicos que códigos SMILE, cosa que no es posible ya que a cada compuesto se le asigna un SMILE. Revisando más a fondo, podemos ver que hay compuestos que, después de una revisión, se han guardado añadiendo a su nombre la coletilla del año de revisión. Eliminaremos esa coletilla y auditaremos los valores para evitar casos como el de la imagen.  
![Revisión del 1,3-Dicloro-2-propanol](images/paste-2.png)
Nos quedaremos con el valor de revisión, cuando este difiera mucho con el anterior. Nos quedaremos con ambos cuando sean muy similares.  
Los códigos SMILES contienen los elementos que componen el compuesto. Gracias a eso, podemos usarlos para detectar cuáles de ellos llevan los elementos más usados en las formulaciones de la empresa: Carbono, Oxígeno, Sulfuro, Fósforo y Nitrógeno.  
Con éstas limpiezas, el dataset que empezó con 52225 registros, pasa a 25649.  
El último cambio que hay que hacer tiene que ver con las unidades de la TS. En la base de datos las unidades son N/m, y como he dicho al inicio, las unidades típicas son mN/m. Así que, realizamos una simple conversión de unidades.  
![Distribución de los datos](images/paste-3.png)
  
# Creación de modelos
A modo de exploración, debemos empezar con modelos más sencillos y que sigan los métodos que típicamente usan los técnicos e ingenieros.

## 1. Uso de la ecuación de Yaws

La ecuación de Yaws describe la tensión superficial como: $\sigma = A(1-T_r)^n$ donde $T_r = \frac{T}{T_C}$
Usando esta ecuación, podemos hacer una regresión lineal:
$$
\log\sigma = \log A+n\log(1-T_r)
$$
![Regresión lineal usando los datos de la ecuación de Yaws](images/paste-4.png)

### ¿Qué problema hay con este modelo?
Como usa la Temperatura crítica, nos obligaría a tenerla para todos los nuevos compuestos.

## 2. Generando variables químicas
Como el uso de las variables actuales no nos permite crear un modelo sin data leakage, usamos los SMILES para obtener:
- Contribución de grupos: es un método donde cogemos una molécula, la descomponemos en grupos funcionales, y miramos cómo la suma de dichos grupos contribuye a la propiedad X de dicha molécula. ![](images/paste-5.png) Con esto creamos 29 predictores.
- Descriptores químicos. Escogemos los que tienen mayor relevancia del paquete RDkit:
  - Descriptores de polaridad e interacciones intermoleculares.
    - TPSA (Topological Polar Surface Area)
    - LogP: mide el balance entre el comportamiento hidrofóbico e hidrofílico. Nos da información de la polaridad y la hidrofobicidad.
  - Cargas parciales. Para poder mirar las cargas parciales, debemos calcular las cargas de cada átomo de la molécula, calculando las cargas parciales de Gasteiger para cada átomo. Así, obtendremos los valores que nos darán las cargas máximas y mínimas de cada compuesto.
  - E-State: el estado electrotopológico combina la información topologica molecular y el entorno electrónico.
  - Descriptores de tamaño y dispersión: peso molecular y contaje de átomos pesados.
  - Descriptores de enlaces de hidrógeno: importantes ya que este tipo de enlaces influencian las fuerzas intermoleculares cohesivas en un líquido.
  - LabuteASA: nos da una aproximación de la superficie molecular describiendo lo grande que es la molécula y el tipo de superficie que tiene.
  - SlogP_VSA: nos divide el área de la superficie molecular según la contribución de la superficie de van der Waals al valor de LogP.
  - PEOE_VSA: se refiere a la información que aportan las cargas parciales. Lo que nos mira es cómo los rangos de diferencias entre cargas parciales de los átomos, afecta a la superficie molecular.
  - SMR_VSA: nos dan información de la polarizabilidad y de las características de volumen y dispersión de la molécula.
  - Descriptores estructurales: proporcionan características estructurales básicas.
    - Contaje de anillos, que nos da información de la ciclicidad.
    - Anillos aromáticos, que captura todas aquellas estructuras aromáticas.
    - Enlaces rotables, que nos proporciona una medida de la flexibilidad de la molécula.
- Morgan Fingertips: es una codificación de fragmentos estructurales de las moléculas. Hay 2048 fragmentos. Si el valor para un fingertip es 1, entonces es que este fragmento está presente en la molécula.

## 3. Separación de los datos
Como tenemos un dataset químico y dependiente de la temperatura, tenemos muchas filas que corresponden al mismo compuesto pero a diferentes temperaturas, debemos tener en cuenta dos cosas para dividir los datos:
1. No debe existir la misma molécula tanto en los datos de entreno como en los de test.
2. Los diferentes grupos químicos deben estar representados de manera balanceada entre los distintos dataset, así nos aseguramos de no estar entrenando para una familia química en concreto y probándolo en familias químicas que nunca ha visto.

Lo primero se puede conseguir con un simple GroupShuffleSplit (de scikit-learn), agrupando por el ChemID. Pero, con ese método no resolveríamos lo segundo. Para ese segundo, probamos dos estrategias:
- Separar los datos agrupando por la columna **Family** con StratifiedGroupKFold y n_split=3 (para coger 2 partes como train y 1 como test). 
- Separar siguiendo la estrategia del paper de Aouichaoui et al. (2025).
  1. Usamos los Fingertips de Morgan para comparar si dos moléculas son similares. La forma de compararlos es usando la similaridad de Tanimoto.
  2. Con la similaridad, podemos agrupar las moléculas en clústers usando el algoritmo de Butina.
  3. Agrupamos por esos clústers usando StratifiedGroupKFold.

## 4. Prueba de modelos
Siguiendo el mismo paper antes mencionado, vamos a probar una serie de modelos para poder ver cuál de ellos es mejor:
1. Linear Regression
2. Support Vector Regressor
3. Decision Tree
4. Random Forest
5. Gaussian Process Regressor
6. Gradient Boosting Trees
7. XGBoost
5. Multi-Layer Perceptron (Se prueban dos versiones, la de scikit-learn y la de Pytorch para tener un mayor control del pipeline)

El paper también sugería probar Graph Neural Networks, pero debido a la complejidad, se descarta para esta primera etapa del proyecto.
Las métricas que vamos a evaluar son:
- Mean Squared Error (MSE): Aunque es sensible a los outliers, es una buena métrica para escoger los mejores parámetros para un modelo en RandomizedsearchCV.
- Root Mean Squared Error (RMSE): Es transformar el MSE para que nos de el error en las unidades originales del target, así es más interpretable.
- Mean Absolute Error (MAE): como este error está en las unidades originales y es más robusto a los outliers, es una métrica explicable y que si comparamos con RMSE, nos puede alertar de si hay outliers que nos estén subiendo los errores de MSE y RMSE.
- Desviación standard (sd) del error: nos indica cuán disperso está el error respecto a su media. Es útil para ver si hay sesgos en nuestro modelo.
- Normalized RMSE en porcentaje (NRMSE (%)): Normalizamos los valores de RMSE por la media de nuestro target en test. De esta manera, podemos comparar mejor este error entre ambas separaciones.
- Weighted Absolute Percentage Error (WAPE): Se escoge este en vez del Mean Absolute Percentage Error (MAPE) ya que, al dar más peso a los errores donde el volumen real es mayor, no nos saca valores gigantes cuando los valores tienden a 0.
- $R^2$


> Metrics: **MSE · RMSE · MAE · sd · NRMSE(%) · WAPE(%) · R²**  
> 🟢 Best R² per table · 🔴 Worst R² per table

---

## Descriptors

### BUTINA

| Algorithm | MSE | RMSE | MAE | sd | NRMSE (%) | WAPE (%) | R² |
|---|---:|---:|---:|---:|---:|---:|---:|
| XGBoost | 12.050613 | 3.471399 | 1.925394 | 3.461157 | 15.754963 | 8.738410 | **0.9045** 🟢 |
| SVR | 12.704777 | 3.564376 | 1.961729 | 3.553322 | 16.176938 | 8.903317 | 0.8994 |
| MLP | 12.798040 | 3.577435 | 2.054959 | 3.569213 | 16.236205 | 9.326441 | 0.8986 |
| GradientBoosting | 12.997888 | 3.605258 | 1.983508 | 3.602064 | 16.362483 | 9.002163 | 0.8970 |
| MLP_PyTorch | 14.244253 | 3.774156 | 2.347022 | 3.771377 | 17.129025 | 10.651969 | 0.8872 |
| RandomForest | 14.714321 | 3.835925 | 2.177308 | 3.826032 | 17.409365 | 9.881725 | 0.8834 |
| GaussianProcess | 18.446234 | 4.294908 | 2.350949 | 4.282318 | 19.492461 | 10.669794 | 0.8539 |
| DecisionTree | 24.043317 | 4.903399 | 3.106696 | 4.896032 | 22.254098 | 14.099757 | 0.8096 |
| Ridge | 29.414863 | 5.423547 | 3.761954 | 5.422765 | 24.614795 | 17.073644 | 0.7670 |
| LinearRegression | 29.519215 | 5.433159 | 3.764610 | 5.432598 | 24.658418 | 17.085702 | 0.7662 🔴 |

### FAMILY

| Algorithm | MSE | RMSE | MAE | sd | NRMSE (%) | WAPE (%) | R² |
|---|---:|---:|---:|---:|---:|---:|---:|
| SVR | 11.238654 | 3.352410 | 1.953017 | 3.352576 | 15.325943 | 8.927286 | **0.9047** 🟢 |
| MLP | 11.613378 | 3.407841 | 2.008038 | 3.403736 | 15.577318 | 9.178787 | 0.9009 |
| XGBoost | 12.058789 | 3.472577 | 1.973739 | 3.458673 | 15.873227 | 9.022005 | 0.8971 |
| RandomForest | 13.138554 | 3.624714 | 2.159050 | 3.620985 | 16.568652 | 9.869067 | 0.8878 |
| MLP_PyTorch | 13.729300 | 3.705307 | 2.190014 | 3.678244 | 16.937043 | 10.010604 | 0.8828 |
| GradientBoosting | 14.077828 | 3.752043 | 2.193316 | 3.741051 | 17.150675 | 10.025699 | 0.8798 |
| GaussianProcess | 15.907978 | 3.988481 | 2.358385 | 3.988682 | 18.231436 | 10.780230 | 0.8642 |
| DecisionTree | 24.213205 | 4.920691 | 3.153427 | 4.920442 | 22.492593 | 14.414387 | 0.7933 |
| Ridge | 32.650807 | 5.714088 | 3.779931 | 5.713979 | 26.119229 | 17.278151 | 0.7213 |
| LinearRegression | 33.283423 | 5.769179 | 3.770143 | 5.768972 | 26.371048 | 17.233410 | 0.7159 🔴 |

---

## Group Contribution

### BUTINA

| Algorithm | MSE | RMSE | MAE | sd | NRMSE (%) | WAPE (%) | R² |
|---|---:|---:|---:|---:|---:|---:|---:|
| MLP_PyTorch | 16.934880 | 4.115201 | 2.492514 | 4.113064 | 18.676860 | 11.312286 | **0.8659** 🟢 |
| RandomForest | 18.318230 | 4.279980 | 2.608197 | 4.269450 | 19.424711 | 11.814622 | 0.8549 |
| MLP | 19.315776 | 4.394972 | 2.480325 | 4.380640 | 19.946600 | 11.256966 | 0.8470 |
| XGBoost | 19.582445 | 4.425206 | 2.564597 | 4.415981 | 20.083317 | 11.639435 | 0.8449 |
| GradientBoosting | 19.744561 | 4.443485 | 2.520338 | 4.434959 | 20.166179 | 11.438566 | 0.8436 |
| SVR | 20.745947 | 4.554772 | 2.843982 | 4.554248 | 20.671855 | 12.907428 | 0.8357 |
| GaussianProcess | 26.334747 | 5.131739 | 3.084014 | 5.122934 | 23.290423 | 13.996814 | 0.7914 |
| DecisionTree | 26.579718 | 5.155552 | 3.211378 | 5.143397 | 23.398498 | 14.574856 | 0.7895 |
| Ridge | 29.891086 | 5.467274 | 3.882589 | 5.467549 | 24.813250 | 17.621151 | 0.7632 |
| LinearRegression | 29.965416 | 5.474068 | 3.888122 | 5.474364 | 24.844082 | 17.646259 | 0.7626 🔴 |

### FAMILY

| Algorithm | MSE | RMSE | MAE | sd | NRMSE (%) | WAPE (%) | R² |
|---|---:|---:|---:|---:|---:|---:|---:|
| MLP_PyTorch | 14.214657 | 3.770233 | 2.372020 | 3.761432 | 17.233821 | 10.842557 | **0.8787** 🟢 |
| MLP | 17.097844 | 4.134954 | 2.587851 | 4.119563 | 18.900969 | 11.829127 | 0.8541 |
| RandomForest | 17.280474 | 4.156979 | 2.648421 | 4.156021 | 19.001646 | 12.105993 | 0.8525 |
| SVR | 18.143919 | 4.259568 | 2.804596 | 4.249481 | 19.470582 | 12.819874 | 0.8451 |
| XGBoost | 18.854605 | 4.342189 | 2.651780 | 4.337257 | 19.848245 | 12.121347 | 0.8391 |
| GradientBoosting | 19.224394 | 4.384563 | 2.673978 | 4.379481 | 20.041938 | 12.222813 | 0.8359 |
| DecisionTree | 23.995172 | 4.898487 | 3.355807 | 4.895129 | 22.391094 | 15.389471 | 0.7952 |
| Ridge | 24.395123 | 4.939142 | 3.548054 | 4.934837 | 22.576930 | 16.218235 | 0.7918 |
| LinearRegression | 24.427226 | 4.942391 | 3.550451 | 4.938179 | 22.591781 | 16.229192 | 0.7915 |
| GaussianProcess | 24.515380 | 4.951301 | 3.082881 | 4.948379 | 22.632509 | 14.091921 | 0.7907 🔴 |

---

## Morgan Fingerprints

### BUTINA

| Algorithm | MSE | RMSE | MAE | sd | NRMSE (%) | WAPE (%) | R² |
|---|---:|---:|---:|---:|---:|---:|---:|
| GradientBoosting | 20.156636 | 4.488961 | 2.853351 | 4.488873 | 20.376136 | 12.949946 | **0.8403** 🟢 |
| XGBoost | 20.593396 | 4.537995 | 2.910394 | 4.538010 | 20.595711 | 13.208839 | 0.8369 |
| SVR | 22.161183 | 4.707567 | 3.067740 | 4.704303 | 21.365314 | 13.922954 | 0.8245 |
| MLP_PyTorch | 23.343282 | 4.831489 | 3.060053 | 4.830994 | 21.927734 | 13.888066 | 0.8151 |
| MLP | 23.465973 | 4.844169 | 3.055016 | 4.838056 | 21.985284 | 13.865207 | 0.8141 |
| GaussianProcess | 23.983365 | 4.897281 | 3.208992 | 4.879249 | 22.226336 | 14.564028 | 0.8100 |
| RandomForest | 24.809263 | 4.980890 | 3.453917 | 4.979720 | 22.605793 | 15.675620 | 0.8035 |
| Ridge | 29.085403 | 5.393088 | 3.697649 | 5.393400 | 24.476558 | 16.781798 | 0.7696 |
| LinearRegression | 29.860616 | 5.464487 | 3.738423 | 5.464805 | 24.800600 | 16.966851 | 0.7635 |
| DecisionTree | 31.870042 | 5.645356 | 3.726618 | 5.643873 | 25.621475 | 16.913275 | 0.7476 🔴 |

### FAMILY

| Algorithm | MSE | RMSE | MAE | sd | NRMSE (%) | WAPE (%) | R² |
|---|---:|---:|---:|---:|---:|---:|---:|
| XGBoost | 17.318294 | 4.161525 | 2.830936 | 4.161314 | 19.022428 | 12.940272 | **0.8522** 🟢 |
| GradientBoosting | 17.488526 | 4.181929 | 2.767141 | 4.174621 | 19.115691 | 12.648663 | 0.8507 |
| SVR | 17.983322 | 4.240675 | 2.998868 | 4.239809 | 19.384221 | 13.707896 | 0.8465 |
| MLP_PyTorch | 19.117319 | 4.372336 | 3.015211 | 4.371078 | 19.986046 | 13.782597 | 0.8368 |
| GaussianProcess | 21.618252 | 4.649543 | 3.309174 | 4.647003 | 21.253168 | 15.126308 | 0.8155 |
| RandomForest | 21.829858 | 4.672243 | 3.313598 | 4.670294 | 21.356931 | 15.146532 | 0.8137 |
| MLP | 22.266570 | 4.718065 | 3.161448 | 4.721124 | 21.579184 | 14.451049 | 0.8098 |
| Ridge | 25.015929 | 5.001593 | 3.578641 | 5.001122 | 22.862394 | 16.358051 | 0.7865 |
| LinearRegression | 25.457868 | 5.045579 | 3.613468 | 5.044376 | 23.063457 | 16.517247 | 0.7827 |
| DecisionTree | 26.489601 | 5.146805 | 3.603412 | 5.142758 | 23.526163 | 16.471280 | 0.7739 🔴 |

Viendo estos resultados, podemos ver que el mejor modelo en el caso de la Contribución de Grupos es el de MLP (Multi Linear Perceptron) tanto en el caso de usar todos los atributos como cuando hacemos feature selection, lo que nos demuestra que, para obtener buenas predicciones con ese método clásico, tendremos que irnos a modelos más complejos.
En cambio, tanto para el caso de los descriptores como el de los Fingertips de Morgan, obtenemos buenos resultados con métodos como SVR, XGBoost o GradientBoosting, siempre que hayamos hecho una selección previa de los atributos, pues en el caso de usarlos todos, vemos peores resultados que se podrían deber al exceso de atributos.

También vemos que es mejor usar la clasificación de Family de la base de datos. Pero antes de ir a mirar el por qué nos están produciendo NRMSE(%) tan altos, vamos a comprobar si  las predicciones hechas cumplen una ley física que dice que: la tensión superficial en la temperatura crítica debe ir a 0.
Esta comprobación nos permite ver que esa ley es violada por todos los modelos en varias ocasiones.

## 5. Physics-Informed ML
Por lo tanto, si solo aplicamos los algoritmos de ML, no coseguiremos una consistencia física. Necesitamos añadir constraints físicos.
Usaremos los modelos que han obtenido mejores resultados: Descriptors - XGboost para separación Butina y SVR para separación Family. Cogeremos también solo las configuraciones que salieron como mejor para cada algoritmo en vez de usar RandomSearchCV. Así veremos el efecto de la parte física únicamente.
Lo que vamos a cambiar:
- Forzaremos que con el aumento de Temperatura, la tensión superficial siempre debe disminuir.
- Nos aseguraremos de que los modelos respeten el punto crítico añadiendo en el training puntos que se acerquen a la temperatura crítica.
- La TS es una propiedad que siempre es positiva, excepto en casos que no son estudiados en este proyecto. Así que, también añadimos la limitación de que los valores no deben ser negativos.

Para hacer esos cambios, lo que tendremos que hacer será:
1. Activar funciones de monotonicidad en esos algoritmos en los cuales esa función existe, o cambiar de función como en el caso de GradientBoostingRegressor a HistGradientBoostingRegressor, o crear estrategias para forzar ese descenso con la temperatura.
2. Añadir puntos con los valores de TC o muy cercanos a este (Tr = 0.99), y poner que el valor de ST es 0 en esos casos. No es real, pero ayuda al programa a entender la tónica.
3. Añadir un mínimo de 0 para las predicciones, para evitar así que salgan valores negativos.

### ¿Qué vemos al aplicar esas restricciones en los algoritmos de ML?
Lo primero es que, si usamos las mejores configuraciones, vemos que en el caso de XGBoost para la separación de Butina, no solo hay una reducción de R2, sino que hay un considerable aumento del error.
En el caso de SVR del split de Family, el aumento del error es moderado y la dismiución de r2 es casi negligible.

Lo más importante está en la disminución de las violaciones de la TC. Para valores de temperatura cuya Tr es prácticamente 1, no hay ninguna violación de la TC, y para valores de Tr de 0,95 o 0.90, las violaciones son mucho más bajas. Debemos tener en cuenta que no las podemos eliminar ya que no sabemos el valor real de nuestra TS para cada compuesto en su TC, simplemente hemos hecho una aproximación a 0.

### El modelo final
Para escoger el modelo final, lo que haremos es usar el RandomizedSerarchCV con ambos modelos para ver las mejoras, y luego escogeremos el que tenga mejores métricas y usaremos SHAP para poder explicar los resultados a los stakeholders.

El mejor modelo por sus métricas es el de SVR para el split de Family. Los errores se mantienen similares a su versión sin constraints físicos:
- RMSE = 3.46
- MAE = 2.31
- NRMSE = 15.81%
- WAPE = 10.55%
- $R^2$ = 0.90

Si miramos más a fondo este modelo, vemos que hay ciertas familias químicas, donde el modelo está prediciendo valores mucho más altos de los esperados.
Miramos qué compuestos tienen más error, y comprobamos si tienen TC (ya que algunos carecen de ella en la base de datos), qué rangos de Tr abarcan y si hay suficientes datos para cada grupo.
Después de descartar esas posibilidades, nuestra conclusión es que necesitamos una mejor forma de agrupar los diferentes compuestos químicos. Este modelo es suficientemente bueno como prueba de concepto y demostración de que necesitamos entrar más en los modelos physics informed, y no solo intentar poner restricciones a los modelos de machine learning tradicionales. Se necesita investigar más métodos como los Graph Neural Networks, donde se crearían crafos para describir mejor el entorno químico.

## 6. El modelo en producción



# Conclusión
Aunque este modelo es un buen inicio y ya nos aporta más posibilidades que lo que solía usar el personal de laboratorio, sigue siendo un modelo que no es suficientemente fiel a la química.

Trabajos futuros deberán llevarnos a rutas mucho más dirigidas a la parte científica y no a la de datos, para conseguir crear modelos más fieles.

