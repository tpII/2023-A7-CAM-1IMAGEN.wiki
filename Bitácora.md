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
Se implementaron los códigos de calibracion.py y Realidad_3D.py para probar la cámara y librerías.

# 28/09 Prueba de algoritmos de calibración de cámara
La calibración se realiza con un grafico impreso tipo tablero de ajedrez. El algoritmo calibracion.py detecta las esquinas internas de los recuadros blancos y negros y devuelve valores de distorsión que luego son utilizados en el algoritmo Realidad_3D.py: junto con la deteccion de un ArUco en la camara dibuja ejes coordenados x, y, z sobre los cuales se puede a su vez dibujar la figura que se desee en tiempo real. 
### _![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/45057146/7d9da26b-1453-4283-a3d2-c25437889035)_
_Figura 4_


# 05/10 Informe de avance

# 26/10 Pagina web para visualizar la cámara y datos.
Se eligió ruby on rails para diseñar la base datos junto con el front de la pagina ya que tenemos conocimientos por otra materia anterior.
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/113049795/86d421e9-296d-43f7-85cf-09ad4cc00752)

# 30/10 Detección de arucos.
# 31/10 Mejora en la página web 
###![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/113049795/72580812-2162-4e67-af7d-b453dae29284)
# 2/11 Integracion de codigos (aruco y yolo)
###![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/7de879ce-072f-4162-a63d-286ec7924a41)
# 8/11 Revision de informe de avance 2
# 8/11 Streaming de video con RSTP como protocolo.
# 10/11 Estimacion de distancia entre centro de aruco y centro de objeto
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/73176649-794d-4e9f-9f3e-4199859afdf0)
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/bd6bed3e-c3cf-4156-b1d8-40faf0e7d3cc)
# 11/11 Estimacion de distancia entre centro de aruco y centro de objeto
En esta ocacion se logro obtener una aproximacion a la distancia entre centro y centro muy buena, en las siguientes imagenes se puede observar que la distancia calculada es de 45,6cm y la distancia real es muy proxima (46cm aprox)
###![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/28f1b0b9-585c-4a18-9461-71a7d57bfd77)
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/92b50913-8e67-4203-b68e-0ec5920f1616)

Igualmente la idea es solo tomar la distancia en el eje X ya que es la que nos sirve para evitar colisiones.
# 25/11 Reunion para decidir cambios en el calculo de la distancia
# 26/11 Cambio por yolov8
Mejora la presicion de las detecciones, son mas estables y es mas facil obtener las coordenadas de los objetos. Se integra con Ultralytics.
Documentación: https://docs.ultralytics.com/
# 27/11 Redifinicion de metodos de calculo de escala y distancia
Buscamos esquinas de los arucos (coordenadas XY en tuplas de las esquinas del aruco). Las esquinas se ordenan en el arreglo desde la primera hasta la ultima en sentido horario, el aruco debe estar posicionado de forma correcta para que funcionen los calculos, es decir, la esquina 1 debe esta arriba a la derecha (se marca con un cuadradito rojo esa esquina)
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/b23484c7-195f-495b-9129-c5f668dc1c39)
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/95dea886-6643-4413-b47d-ecd21137c1e7)

Calculamos el largo del aruco en pixeles para la escala cm/pixeles
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/de0a8503-fb50-4133-b098-4e927ccb703f)

Error en la obtencion del centro del objeto dentro de la funcion del aruco. Era un error al pasar mal un parametro.
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/5fd9b892-9d74-408f-8cc2-98607cdbc0f4)
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/79bcc645-5949-49b6-b0ff-e75f6f424a0d)


Calculo de la distancia desde arriba de forma muy precisa
![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/577c71e8-53e2-4de6-81db-4dca5264bce5)

Aca se ve que la regla es de 15cm como lo marca en la imagen del calculo de distancia

![image](https://github.com/tpII/2023-A7-CAM-1IMAGEN/assets/89621309/2fed5a2d-3cd5-42d5-9d98-51df4d16e057)



