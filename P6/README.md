# Práctica 6: Autolocalización Probabilística Montecarlo Adaptativo (AMCL)

En esta práctica se implementa un filtro de partículas adaptativo para que un robot móvil equipado con odometría y láser de 180º se autolocalice en un entorno doméstico conocido (`mapgrannyannie.png`). A diferencia de un enfoque reactivo puro, aquí el objetivo es estimar en cada instante la posición y orientación del robot manteniendo y actualizando un conjunto dinámico de hipótesis ponderadas.

<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/eda180b9-e388-4a18-87ff-8efbbddbc78f" />


## Planteamiento e inicialización del entorno

Al arrancar, el script carga el mapa con `WebGUI.getMap()` y construye dos estructuras: una matriz booleana (`free_grid`) para consultar rápidamente si un píxel es transitable y una lista (`free_cells`) con todas las coordenadas libres. Para evitar falsos positivos en zonas negras o transparentes, solo se consideran libres los píxeles cuyos cuatro canales RGBA superan el umbral (`0.8` si la imagen está normalizada o `204` en rango 0–255).

Para que las partículas no nazcan pegadas a los bordes ni crucen obstáculos al desplazarse, se utilizan dos comprobaciones:

- **`es_libre(px, py, margen=8)`**: exige que alrededor de la celda exista un área despejada de seguridad.
- **`camino_libre(x0, y0, x1, y1)`**: muestrea el segmento entre la posición anterior y la nueva de cada partícula cada `0.01 m` para detectar si ha atravesado una pared.

El número de partículas varía dinámicamente entre `N_MIN = 100` y `N_MAX = 500`, comenzando en `N = N_MAX` (`500`). Las partículas iniciales se reparten de forma aleatoria y uniforme por las celdas válidas usando `WebGUI.mapToPose()`, con orientación aleatoria en `[−π, π]` y peso inicial `1 / N`. Para el resto de transformaciones entre el mundo de Gazebo y los píxeles del mapa (en `camino_libre()`, `raycast()` y el cálculo de pesos) se emplea directamente `WebGUI.poseToMap()`, utilizando únicamente la API pública del entorno.

## Ciclo de localización (AMCL)

El bucle principal se ejecuta a `50 Hz`, pero el filtro únicamente se actualiza cuando el robot se ha desplazado lo suficiente (`abs(dist) > 0.05` o `abs(dyaw) > 0.08`) y dispone de lecturas láser válidas. En cada actualización se encadenan cuatro fases:

### Movimiento exploratorio y predicción odométrica

El robot recorre el mapa con una estrategia reactiva sencilla: revisa el sector frontal del láser (`50:130`) y avanza recto (`V = 0.4, W = 0.0`) cuando está despejado, o gira sobre sí mismo (`V = 0.0, W = 0.6`) si detecta un obstáculo a menos de `0.7 m`.

A partir de `HAL.getOdom()` se obtiene el avance incremental (`dist`) y la rotación (`dyaw`) desde la última actualización, descartando valores no finitos. Ese movimiento se replica en todas las partículas añadiendo ruido gaussiano (`sigma = 0.02` en distancia y ángulo) y usando el ángulo medio (`mid_yaw`). Si una partícula atraviesa un obstáculo durante el salto (`camino_libre()` devuelve `False`), su peso se fija a `0.0`.

### Modelo de observación láser (raycasting)

En lugar de evaluar los 180 haces del LiDAR, se muestrean **18 rayos** espaciados entre 5º y 175º. Antes de compararlos, se filtran lecturas negativas o `NaN` y se acotan los valores infinitos al alcance máximo (`10.0 m`).

Desde la pose de cada partícula viva se lanza `raycast()` con paso de `0.02 m`, convirtiendo cada punto a píxeles mediante `WebGUI.poseToMap()` y comprobando `free_grid` hasta encontrar pared, salir del mapa o llegar al máximo alcance. La similitud entre la lectura real y la simulada se calcula a partir del error medio absoluto usando una función gaussiana (`sigma = 0.5`):

```python
media = error_total / len(laser)
p[3] = math.exp(-(media * media) / (2.0 * 0.5 * 0.5))
```

De este modo, las hipótesis coherentes con el mapa concentran casi todo el peso frente a las mal alineadas.

### Normalización, reinicio y estimación de pose

Se descartan las partículas con peso nulo. Si toda la población degenera (`total == 0.0` o no quedan partículas vivas), se restablece `N = N_MAX` y se reinicializan las `500` partículas en posiciones libres aleatorias. En caso contrario, los pesos se normalizan para que sumen `1.0`.

#### Reinicio de partículas debido a degeneración de la población:  
<img width="518" height="404" alt="P6-Relocalizacintrasmoverelrobot-ezgif com-video-to-gif-converter" src="https://github.com/user-attachments/assets/62a79bba-b891-4d06-b4c8-a56f3f0d3d9f" />

Para calcular la pose estimada que se envía a `WebGUI.showPosition()`, se toma la partícula de mayor peso y se promedian únicamente las partículas vivas situadas a menos de `1.0 m` de ella (mediante seno y coseno para el ángulo `yaw`). Esto evita que un modo secundario lejano desvíe la estimación final.

### Población adaptativa y remuestreo por ruleta

Antes de remuestrear, se ajusta `N` en función de la dispersión ponderada de las partículas vivas respecto a la posición estimada (`est_x`, `est_y`): si `dispersion < 0.4`, la población baja a `N_MIN` (`100`) para reducir el coste computacional; si `dispersion > 1.2`, sube a `N_MAX` (`500`); y en el rango intermedio se escala linealmente entre ambos límites.

La nueva generación de `N` partículas se obtiene aplicando muestreo con reemplazo mediante suma acumulada de los pesos normalizados. Cada partícula elegida se copia con sus valores independientes y su peso vuelve a inicializarse a `1 / N`.

Para la visualización, se llama a `WebGUI.showParticles()` tras cada actualización y también cada `0.5 s` como refresco periódico, pasando peso `1.0` únicamente en el dibujo para garantizar que la nube se vea con claridad sobre el mapa.

## Resultados y demostración

Inicialmente la nube de partículas se distribuye por toda la casa. Conforme el robot avanza, gira y acumula nuevas observaciones láser, las hipótesis incompatibles con el entorno se eliminan y la población converge alrededor de la posición real.  
🔴 Robot real  
🟢 Estimación localización  

<img width="526" height="410" alt="Screencastfrom2026-12-2014-22-40-ezgif com-video-to-gif-converter(1)" src="https://github.com/user-attachments/assets/2200d40b-40f5-4f96-815d-10442b8e757f" />


### [Demostración de localización](https://youtube.com/shorts/zceu4shVQ8I?feature=share)
### [Demostración de relocalización tras secuestro](https://youtube.com/shorts/wshIQ-2AEek)
