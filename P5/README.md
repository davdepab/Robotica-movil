# PRÁCTICA 5 - MAPEO LÁSER (OCCUPANCY GRID MAPPING)  

<img width="2720" height="1530" alt="image" src="https://github.com/user-attachments/assets/c4a179ba-505f-48d0-bcb6-d0a7ea166039" />  


El objetivo de esta práctica consiste en implementar un sistema de navegación reactiva y mapeo autónomo para un robot móvil en un entorno de almacén desconocido. Mediante el algoritmo de rejilla de ocupación probabilística (**Occupancy Grid Mapping**) basado en representación **log-odds** y las lecturas de un sensor **LIDAR** de 360°, el robot explora el entorno evitando obstáculos mientras construye y actualiza en tiempo real un mapa bidimensional de ocupación.

## DESARROLLO DE LA PRÁCTICA Y BREVE EXPLICACIÓN DEL CÓDIGO:

En primer lugar, inicializo la matriz bidimensional `log_odds_map` con dimensiones fijas de `970 x 1500` píxeles (`MAP_HEIGHT` x `MAP_WIDTH`) en formato `np.float32`, asignando un valor inicial de `0.0` a todas las celdas para representar incertidumbre total ($p_0 = 0.5$). Asimismo, defino las constantes de ganancia de evidencia para espacio ocupado (`L_OCC`) y espacio libre (`L_FREE`), junto con los umbrales de saturación (`L_MAX` y `L_MIN`).

Dentro del bucle infinito regulado por **Frequency.tick()**, obtengo la pose estimada del robot mediante **HAL.getOdom()** y la transformo a coordenadas de celda en la matriz utilizando **WebGUI.poseToMap()**. A continuación, leo el barrido de distancias del sensor con **HAL.getLaserData()**, filtro los rayos inválidos, calculo los ángulos respecto al frente del vehículo y proyecto cada haz sobre la rejilla mediante interpolación lineal con **np.linspace()** para actualizar las probabilidades de ocupación.

Finalmente, el sistema evalúa las distancias mínimas en los sectores frontal, izquierdo y derecho para comandar las velocidades lineal y angular con **HAL.setV()** y **HAL.setW()**. Cuando el robot avanza en línea recta, convierte la matriz de *log-odds* a probabilidades y la escala a niveles de gris (`0` a `255`) para renderizar el mapa en tiempo real mediante **WebGUI.setUserMap()**.

## MAPEO PROBABILÍSTICO Y EXPLORACIÓN:

<img width="1060" height="869" alt="image" src="https://github.com/user-attachments/assets/971f1d98-e58c-484a-bdb1-d082ecee1500" />  

El sistema divide su funcionamiento en tres bloques principales: actualización bayesiana de la rejilla en espacio logarítmico, trazado discretizado de rayos láser y control reactivo de exploración.

### REJILLA DE OCUPACIÓN Y REPRESENTACIÓN LOG-ODDS:
Para fusionar de forma incremental las sucesivas lecturas del sensor sin problemas de precisión numérica ni bloqueos irreversibles por ruido en la odometría, el mapa almacena el logaritmo de la razón de probabilidades (*log-odds*):
- **Evidencia y saturación (`L_OCC` y `L_FREE`):** Cada impacto confirmado suma `L_OCC = 0.85` (equivalente a una confianza del $70\%$) y cada celda atravesada libremente suma `L_FREE = -0.40` (confianza del $40\%$). Los valores se acotan en el intervalo `[-5.0, 5.0]` (`L_MIN` y `L_MAX`) mediante **np.clip()**, permitiendo corregir falsos obstáculos en pocas iteraciones.
- **Transformación a imagen en escala de grises:** Se recupera la probabilidad $p = \frac{e^l}{1 + e^l}$ y se invierte la escala mediante `255 - prob_map * 255` en formato `uint8`, representando las zonas desconocidas en gris (`127`), el espacio libre en blanco (`255`) y los muros u obstáculos en negro (`0`).

### INTERPRETACIÓN DEL LÁSER Y TRAZADO DE RAYOS (RAYTRACING):
En cada ciclo se recorren los haces del **LIDAR** descartando lecturas `NaN`. Si un rayo devuelve infinito o supera `laser.maxRange`, se marca `impacto = False` y se trunca al alcance máximo para actualizar únicamente el espacio libre sin generar muros fantasma.

Para cada haz válido se calcula su ángulo local $\alpha = \frac{2\pi \cdot i}{N}$ normalizado al rango $[-\pi, \pi]$ con **math.atan2()**, proyectando su extremo al sistema global con la pose de odometría (`odom.x`, `odom.y`, `odom.yaw`) y pasándolo a píxeles con **WebGUI.poseToMap()**. Mediante **np.linspace()** e indexado vectorizado en **NumPy**, se actualizan simultáneamente todas las celdas intermedias entre el robot y el punto final sin dejar huecos. Además, se omite el trazado de rayos durante los giros (`abs(w) > 0.1`) para evitar deformaciones en el mapa provocadas por la deriva angular de la odometría.

### NAVEGACIÓN REACTIVA Y EXPLORACIÓN AUTÓNOMA:
Para recorrer el almacén sin colisionar, el barrido láser se divide en tres conos de visión respecto al frente del robot (`0°`):
- **Cono frontal (`-45°` a `45°`):** Controla la detección de obstáculos cercanos (`min_front`). Mientras la distancia frontal sea mayor o igual a `0.9` metros, el robot avanza a velocidad lineal constante (`v = 0.5`, `w = 0`).
- **Conos laterales (`45°` a `135°` y `-135°` a `-45°`):** Registran la holgura libre a izquierda (`min_left`) y derecha (`min_right`). Cuando `min_front < 0.9`, el robot detiene su avance (`v = 0`), activa el estado `girando` y fija el sentido de rotación (`w_dir = 0.5` o `-0.5`) hacia el lateral más despejado hasta liberar el corredor frontal, evitando oscilaciones en esquinas o pasillos estrechos.

### DEMOSTRACIONES DEL FUNCIONAMIENTO:

Se muestran varios vídeos ejecutando la simulación sobre los distintos escenarios del ejercicio, abarcando los dos entornos de almacén (uno pequeño y otro grande) con diferentes niveles de ruido en la odometría ordenados de menor a mayor (bajo, medio y alto), comprobando cómo el robot explora los pasillos y cómo afecta la deriva acumulada a la reconstrucción del mapa:

### [Almacén Pequeño (Ruido Bajo)](https://youtu.be/nq0durWPmKQ)
### [Almacén Pequeño (Ruido Medio)](https://youtu.be/gspJ8M9bIlE)
### [Almacén Pequeño (Ruido Alto)](https://youtu.be/7bdgKSThSD4)
### [Almacén Grande (Ruido Bajo)](https://youtu.be/JCHTpzTUeVc)

### MAPAS OBTENIDOS:  

Como se aprecia en la comparativa, a medida que aumenta el nivel de ruido en la odometría **(HAL.getOdom())**, la deriva acumulada provoca una progresiva distorsión y desalineación en los muros proyectados, llegando a generar un mapa prácticamente inutilizable para la navegación en el escenario de ruido alto. Este comportamiento evidencia el impacto del error acumulativo de la estimación odométrica frente a la posición real del robot proporcionada por **HAL.getPose3d()**:   
#### Figura 1. Proyección y distorsión del mapa de ocupación (Occupancy Grid) ante diferentes niveles de ruido en la odometría.
<img width="3061" height="1312" alt="image" src="https://github.com/user-attachments/assets/9d59c107-7090-4656-86f9-b550fb1013ab" />  

#### Figura 2. Trazado de trayectorias y deriva odométrica acumulada según el nivel de ruido.  
<img width="3061" height="1312" alt="image" src="https://github.com/user-attachments/assets/68d49f55-0bda-4d50-b569-c25bc840f6c0" />


