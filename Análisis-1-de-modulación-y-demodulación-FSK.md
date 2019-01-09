Los parámetros del primer análisis FSK son los siguientes:

* Señal Moduladora (Audio): handel

* Señales Portadoras: Coseno

* Frecuencia Portadora 2: 500000 [Hz]

* Frecuencia Portadora 1: (Frecuencia Portadora 2 / 4) [Hz]

* Tasa de Bits: 10000 bits / segundo

### Modulacion

Al modular la señal anterior, es posible obtener un arreglo binario generado con las señal de entrada, similar al arreglo utilizado en el procedimiento experimental, el arreglo binario que se obtiene es el siguiente:

> [0, 0, 1, 1, 1, 0, 0, 1, 0, 0, 1, 1, 0, 0, 0, 0]

En base a esto se obtienen los siguientes graficos:

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_1_handel.png" width="900" title="Señal Portadora 1"/>
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_2_handel.png" width="900" title="Señal Portadora 2"/> 
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_handel.png" width="900" title="Señal Modulada"/> 

Desde arriba hacia abajo se tiene la primera y segunda señal portadora con amplitudes de 10, y por ultimo la señal modulada, donde se puede apreciar que su frecuencia se ve modificada para ciertos valores del tiempo, y que concuerdan con el arreglo binario, esto si le asigamos a la señal portadora de mas alta frecuencia el valor 0, y a la de mas baja frecuencia el valor 1.

### Demodulacion

