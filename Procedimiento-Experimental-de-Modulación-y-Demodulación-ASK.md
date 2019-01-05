A continuación se detallan los procedimientos respectivos de la modulación y demodulación digital por amplitud o ASK, para efectos prácticos y con el fin de que los resultados sean mas agradables y visibles, en vez de utilizar un audio como señal de entrada, se utiliza un arreglo binario con unos y ceros que representan el estado de la señal en un tiempo determinado, y en base a este se realiza el análisis respectivo.

* Señal Moduladora: [0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1]

* Señales Portadoras: Coseno | Frecuencia: 1000 Hz

* Tasa de Bits: 10 bits / segundo

### Modulación

Luego de haber seleccionado la opción de modulación del menú del programa, y luego la opción de modulación ASK, es necesario introducir las amplitudes deseadas para ambas señales portadoras, las cuales se sugiere que sean distintas con el fin de poder apreciar con mayor detalle el funcionamiento de esta modulación, para efectos de este procedimiento se escogen las amplitudes 5 y 10 [m] para las señales portadoras 1 y 2 respectivamente, de acuerdo a los parametros anteriores, los resultados obtenidos son los siguientes:

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Tiempo_Moduladora.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Grafico_Tiempo_Portadora_handel.png" width="350" /> 

Donde la imagen de la izquierda y derecha corresponden a la primera y segunda señal portadora, y como es posible apreciar en el eje y, con sus respectivas amplitudes. Ahora a través de la modulación, cada valor binario de la señal moduladora es asignado a una de estas dos señales portadoras, donde a la primera se asignan los 0 y a la segunda los 1. La señal modulada se muestra a continuación:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_ASK.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_Zoom_ASK.png" width="350" /> 






### Demodulación