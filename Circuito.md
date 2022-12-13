# Circuito
Nuestro robot esta conformado por 2 módulos, el primero siendo un arduino UNO al que se le montó un controlador de motores L293D y el segundo siendo la FPGA Alhambra II.

## 1. Arduino y controlador de motores L293D
Este módulo es el encargado del movimiento del robot y el gripper. Cuenta con 5 botones, 4 de ellos para el movimiento y 1 para el gripper. Los botones nos permieten moverse hacia adelante, moverse hacia atrás, giro a la izquierda, giro a la derecha y alternar el estado del gripper. Este módulo también se encarga de mandar la señal al FPGA para activar el buzzer al moverse hacia atrás.

![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Circuito/circuito_bb.png)

## 2. FPGA
La FPGA se encarga de las funciones con el buzzer.

![](https://github.com/JuanFernandezEva/Mecatronica-2022-2023/blob/main/project-stuff/imagen_fpga.jpg)

El buzzer se activa siempre con una frecuencia de mil hercios, que controla cómo de agudo o grave el sonido del buzzer es cuando se activa de dos maneras. La primera se suponía que era pulsando un botón conectado a SW1, pero debido a que no habían más botones se optó por utilizar uno de los botones de la FPGA, la otra manera es al mandar corriente al pin DD5 (el cual está conectado al Arduino), no se puede activar las dos maneras a la vez, la puerta XOR se asegura de que no se encienda el buzzer si se activan ambas.

Cuando se pulsa el botón de la FPGA, el sonido es continuo, pero cuando se activa mediante el pin DD5, el sonido es intermitente, suena durante 0.5 segundos y para otros 0.5, y se repite esta secuencia mientras pase corriente por DD5. Esto se realiza conectando con una puerta AND la entrada DD5 y el generador de la señal. La frecuencia que queremos es de 2Hz, se sabe que la frecuencia del sistema es 12Mhz. Dividiendo y restando uno tenemos el valor máximo del contador que se utilizará para generar la señal, que es 5999999. Se crea una variable con este valor y se conecta al contador. Se escoge un contador de 23 bits, pues el número de bits necesarios para almacenar el valor máximo es 22 bits. Por último, el contador se conecta a un biestable para que cambie de estado cada vez que pasen 0.5 segundos.

# Pruebas
## Primeras pruebas del circuito!
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Circuito/prueba_circuito.gif)

## Probando el chasis con un motor!
![](https://github.com/WalterHumphrey/Mecatronica-Proyecto/blob/main/Circuito/prueba_circuito_montado.gif)