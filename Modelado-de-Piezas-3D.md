En este apartado se mostraran las piezas que se diseñaron a través de la plataforma de FreeCAD y los pasos que se tomaron para poder diseñarse.

# 1. Diseñado del Chassis
Se decidió realizar el chassis a través de impresión 3D con PLA, en vez de usar MDF y cortar la pieza de la forma deseada; debido que se observó que aún se encontraba disponible una gran cantidad del material y tiempo libre en la impresora por usar. 
## 1.1 Diseño del sketch:
Se utilizó la herramienta **sketch** de FreeCAD para realizar la forma de la pieza que se deseaba en el plano XY.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Chassis/SketchChassis.jpg)

## 1.2 Uso de la extrusión:
Posterior a tener el sketch de la pieza hecha, se procedió a realizar una extrusión de **6mm** de la pieza. Y así, poder tener su representación en el plano 3D y luego poder proceder a la exportación al formato stl, el cual es necesario para las impresoras 3D.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Chassis/ExtrudeChassis.jpg)

## 1.3 Resultado:
Después de abrir el archivo stl en la plataforma de **BCN3D Stratos**, se calculó que la pieza tomaría un total de **4 horas y 27 minutos** y utilizaría **106 gramos** de material. Lo cual resultaría en la siguiente pieza:

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Chassis/ResultadoChassis.jpeg)


# 2. Diseñado de las ruedas
Para la creación de las ruedas, se utilizaron las medidas y el diseño de unas ruedas ya creadas por el profesor.

## 2.1 Diseño del Sketch:
Se dividio en dos partes. Primero fue el sketch de la rueda para luego utilizar la herramienta de revolución de FreeCAD.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Ruedas/Sketch%20Rueda.jpg)

Y luego se preocedió a realizar los agujeros de la rueda con otro sketch y utilizar la herramienta de Corte.
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Ruedas/Sketch%20Holes.jpg)

Para el soporte se creo un cilindro de 4.5mm de radio por 10mm de alto y luego se procedió a realizar el sketch del agujero, se extruyó  y se realizó otro corte.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Ruedas/Sketch%20Soporte.jpg)

## 2.2 Uso de las herramientas
Al imprimirlas y probarlas, se comprobó que no encajaban bien con el motor, por lo que se tenía que realizar algunos cambios en las medidas hasta que encajaran bien.
Para probar, sólo se imprimía el soporte entre la llanta y el motor. Con piezas más pequeñas, el tiempo para imprimirlas era más corto. 

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Ruedas/RuedaCAD.jpg)
![](https://github.com/JuanFernandezEva/Mecatronica-2022-2023/blob/main/project-stuff/imagen-soporte.jpg)

Cuando se obtuvo unas medidas adecuadas y se comprobó que encajaban bien, se procedió a imprimir las llantas completas con las medidas ajustadas.

![](https://github.com/JuanFernandezEva/Mecatronica-2022-2023/blob/main/project-stuff/img-llanta.jpg)

# 2.3 Resultado
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Ruedas/ResultadoRuedas.jpeg)

# 3. Diseñado del Grip
Para este diseño se tuvieron que realizar varios prototipos. Partiendo desde el primer modelo del grip que se planteó y cómo este se fue desarrollando.

## 3.1 Prototipo 1
Se realizó primero el sketch del grip, de la forma que se mostró en clase, utilizando un polinomio de cuadro lados con una base fija y a 150° bajo el ejeX para obtener la parte del agarrador siempre de forma vertical:

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20p1/Sketch%20Grip.jpg)

Posteriormente, se descargó una nueva librería para FreeCad que permitiera ensamblar todos los eslabones creados para tener una imagen clara del modelo. Esta librería es la de la herramienta A2Plus y se puede descargar de la siguiente manera: **Tools >> Addon manager >> A2plus**. Lo cual generó el siguiente resultado:
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20p1/SketchEnsamble1.jpg)

Lamentablemente, al imprimir esta pieza se observaron varios con los márgenes de error con la impresión 3D y además se observó que la pieza terminó siendo de un tamaño muy pequeño. Por lo cual este modelo no fue viable para nuestra aplicación.

## 3.2 Prototipo 2
Después de observar los errores cometidos en el primer prototipo, se optó por volver a realizar la pieza, con un tamaño adecuado y aumentando el márgen de error para la impresión. Por lo que se procedió a realizar los mismos sketches y ensambles que en el primer prototipo, los cuales quedaron de la siguiente manera:

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20p2/Sketch%20Grip2.jpg)

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20p2/Ensamble2.jpg)

Al igual que con el prototipo anterior, se observaron ciertos errores posteriores a su impresión, loc cuales fueron un error con la colocación del Servomotor, ya que obstruía el paso con los tornillos de los otros ensambles y la parte del agarrador no se encontraba siempre de forma vertical.

## 3.3 Resultado Final
Por lo que se volvió a realizar un tercer diseño, buscando resolver estos últimos detalles y obtener la pieza deseada. Lo cual se logró y se decidió colocar cada uno de sus eslabones hasta este punto.

### 3.3.1 Base
Primero se realizó la base a la que se atornillarían los eslabones y el Servomotor. La cual consistió de un sketch de una trapezio con 4 agujeros, pero con uno más grande que los demás para poder encajar de manera correcta el espacio del motor. También se hizo otro sketch de un cuadrado que se pudiera unir a la base para que en este pudiera encajar el servomotor a forma de presión y así evitar el uso de tornillos para su implementación:
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/BaseF1.jpg)

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/BaseF2.jpg)

Posterior a esto, se procedió hacer su extrusión a las medidas seleccionadas y a utilizar la herramienta de Fillet en las dos esquinas inferiores del trapezio con un radio de 15mm y luego se unieron ambos sketches. Pero, antes de concluir con la pieza se observó que hacía falta un agujero más que se encontrara a la derecha del circulo grande del trapezio para que el Servomotor pudiera encajar perfectamente en la pieza.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Fillet%20A%C3%B1adido.jpg)
 
Lo cual termino en el diseño de la siguiente pieza:

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/BaseF.jpg)

### 3.3.2 Eslabón 1
Luego se procedió a realizar el sketch eslabón sencillo del grip que solo se ensamblaría a la base a través de tornillos y a la parte del agarrador. Y después de esto se usaría la herramienta de extrusión para obtner la pieza en el plano 3D.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Sketch%20Eslabon1.jpg)
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Eslabon1.jpg)

### 3.3.3 Eslabón 2a
Posterior a ello, se realizó uno de los eslabones que permitiría unir una de las partes del grip con la otra, utilizando el Eslabon 1 y agregándole un engranaje de 18 dientes, para luego utilizar la herramienta de unión. Para poder utilizar los engranajes, debe agregarse la librería **Gear** de la siguiente manera: **Tools >> Addon manager >> Gear**. Pero previo a su resultado final, se realizó un sketch de un agujero de 1.94 mm radio en el centro del engranaje y así poder completar esta pieza.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Eslabon2.1.jpg)

### 3.3.4 Eslabón 2b
Al tener el primer eslabón, el siguiente sería muy fácil de modificar. Ya que sólamente habría que rotar 15% el engranaje para que este logre encajar con el otro de forma correcta y cambiar el agujero para que este puede anclarse de manera correcta con una pieza que se coloca junto al servomotor. Por lo que se agregó un sketch más para que luego pudiera utilizarse la herramienta de corte en el eslabon con el engranaje.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Hole%20Eslabon%202.jpg)
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Eslabon2.jpg)

### 3.3.5 Eslabon 3
Por último, se realizó un eslabón que cumpliría la función de agarrador de piezas de un grip y que estaría ensamblado a los eslabones 1 y 2(2.1). Por lo que se procedió a realizar primero el sketch de la forma de la pieza y luego se harían dos sketches más para luego poder utilizar la herramienta de corte en ella.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Sketch%20Eslabon%203.jpg)
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Eslabon3.jpg)

### 3.3.6 Ensamblaje Final
Ya después de diseñar todas las piezas, se utilizó la herramienta de A2place para unificar todas el ensamble y de esta manera tener una mejor perspectiva visual y se procedió a imprimir las piezas.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Ensamble3.jpg)
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Dise%C3%B1os3D/Grip/Grip%20FINAL/Foto%20de%20Piezas/Resultado%20E3.jpeg)

Concluyendo así con los modelados 3D de la práctica. 