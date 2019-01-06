A continuación se detallan los procedimientos respectivos de la modulación y demodulación digital por cambio de fase o PSK, para efectos prácticos y con el fin de que los resultados sean mas agradables y visibles, en vez de utilizar un audio como señal de entrada, se utiliza un arreglo binario con unos y ceros que representan el estado de la señal en un tiempo determinado, y en base a este se realiza el análisis respectivo.

* Señal Moduladora: [0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1]

* Señales Portadoras: Coseno

* Frecuencia Portadora 2: 1000 [Hz]

* Frecuencia Portadora 1: (Frecuencia Portadora 2 / 2) [Hz]

* Tasa de Bits: 10 bits / segundo

### Modulación

Luego de haber seleccionado la opción de modulación del menú del programa, y luego la opción de modulación FSK, es necesario introducir la amplitud deseada para ambas señales portadoras, que para casos de esta modulación es la misma, sin embargo de acuerdo a los parámetros anteriores, lo que varia para ambas señales sera la frecuencia a la cual oscilan dichas portadoras, donde la primera tendrá la mitad de la frecuencia de la segunda, de acuerdo a los parámetros anteriores, los resultados obtenidos son los siguientes:

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_Sin_Fase_PSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_Desfasada_PSK.png" width="345" /> 

Donde la imagen de la izquierda y derecha corresponden a la primera y segunda señal portadora ambas con la misma amplitud, pero es posible apreciar que cada segmento de la primera onda esta mas separada uno de otro con respecto a la segunda ubicada en la derecha, esto porque tiene el doble de frecuencia. Ahora a través de la modulación, cada valor binario de la señal moduladora es asignado a una de estas dos señales portadoras, donde a la primera se asignan los 0 y a la segunda los 1. La señal modulada se muestra a continuación:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_PSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_Zoom_PSK.png" width="345" /> 

En la primera imagen es posible apreciar como existe una modulación en frecuencia, donde los 1 y 0 están asignados a una portadora distinta, razón por la cual en para ciertos intervalos de tiempo la señal modulada oscila en frecuencia 1000 [Hz] y otras en 500 [Hz], dependiendo del valor binario de la señal moduladora. La segunda imagen corresponde a una ampliación de la primera entre los segundos 0.0020 y 0.0045 , para visualizar con mejor detalle la variación de frecuencias a lo largo de la señal.






### Demodulación