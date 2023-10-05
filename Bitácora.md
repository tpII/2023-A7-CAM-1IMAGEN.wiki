# 24/08 Elección del proyecto
Ya con el grupo armado se eligio el proyecto A7.

# 31/08 Inicio de plan de proyecto
Se realizo una primer reunion para organizar las semanas proximas.

# 03/09 Investigación para plan de proyecto
Durante el dia investigamos  que librerias se podrian utilizar, se definio utilizar principalmente opencv y aruco.

# 09/09 Pruebas la detección de objetos
Durante la investigación y confección de plan de proyecto, luego de analizar alternativas, decidimos que lo primero a realizar es lograr detectar un objeto con una cámara para luego poder calcular la distancia al mismo. Para esto utilizaremos openCV y numpy. Se tratan de dos librerías de python3, de las cuales utilizaremos un modelo pre entrenado que utiliza el algoritmo YOLO (Your only look ones), se trata de un algoritmo que se utiliza mucho en vehículos autónomos, lo cual implica procesar las imágenes en tiempo real. 

YOLO utiliza deep learning y CNN para detectar objetos con "ver" la imagen una sola vez, lo que le permite ser el más rápido de todos (aunque sacrifica un poco de exactitud). Esta rapidez le permite fácilmente detectar objetos en tiempo real en videos (hasta 30 FPS).

Para llevar a cabo la detección primero divide la imagen en una cuadrícula de SxS (Figura 1). En cada una de las celdas predice N posibles “bounding boxes” y calcula el nivel de certidumbre (o probabilidad) de cada una de ellas (Figura 2), es decir, se calculan SxSxN diferentes cajas, la gran mayoría de ellas con un nivel de certidumbre muy bajo. Después de obtener estas predicciones se procede a eliminar las cajas que estén por debajo de un límite. A las cajas restantes se les aplica un paso de “non-max suppression” que sirve para eliminar posibles objetos que fueron detectados por duplicado y así dejar únicamente el mas exacto de ellos (Figura 3).

### _![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/99ced693-9694-40bd-8ce6-367c4e8a7d0c)_
_Figura 1_
### _![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/48c52063-1b8f-4b27-9302-811097ee0f6a)_
_Figura 2_
### _![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/601bba2c-a174-49d0-b82c-26fa222d8923)_
 _Figura 3_

# 26/09 Investigacion sobre entrenamiento de redes neuronales y arucos.
Se implementaron los codigos de calibracion.py y realidad_3d.py para probar la camara y librerias.

# 28/09 Prueba de algoritmos de calibracion de camara
Las pruebas de los algoritmos de calibracion fallaron, por lo que no pudimos continuar.

# 05/10 Informe de avance