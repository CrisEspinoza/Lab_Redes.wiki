A continuación se detallan los procedimientos respectivos de la modulación y demodulación digital por cambio de fase o PSK, para efectos prácticos y con el fin de que los resultados sean mas agradables y visibles, en vez de utilizar un audio como señal de entrada, se utiliza un arreglo binario con unos y ceros que representan el estado de la señal en un tiempo determinado, y en base a este se realiza el análisis respectivo.

* Señal Moduladora: [0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1]

* Señales Portadoras: Coseno | Frecuencia: 1000 Hz

* Tasa de Bits: 10 bits / segundo

### Modulación

Luego de haber seleccionado la opción de modulación del menú del programa, y luego la opción de modulación PSK, es necesario introducir la amplitud deseada para ambas señales portadoras, que para casos de esta modulación es la misma, ahora bien, para efectos de esta modulación es necesario que ambas portadoras tengan distinta fase, lo que se hace es solicitar el desfase de una con la otra, así la primera tendrá un desfase 0º, y la segunda presentara el desfase introducido por consola, cabe recalcar que lo que cambia es solo la fase, mientras que la frecuencia de mantiene constante para ambas señales portadoras, los resultados obtenidos, considerando que para esta prueba se introdujo un desfase de 90º, son los siguientes:

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_Sin_Fase_PSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_Desfasada_PSK.png" width="345" /> 

Donde la imagen de la izquierda y derecha corresponden a la primera y segunda señal portadora ambas con la misma amplitud y frecuencias, pero es posible apreciar para el instante t = 0, que la primera al ser un coseno parte desde 0º, mientras que las segunda parte desde el desfase, en este caso los 90º. Ahora a través de la modulación, cada valor binario de la señal moduladora es asignado a una de estas dos señales portadoras, donde a la primera se asignan los 0 y a la segunda los 1. La señal modulada se muestra a continuación:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_PSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_Zoom_PSK.png" width="345" /> 

En la primera imagen es posible apreciar como existe una modulación en frecuencia, donde los 1 y 0 están asignados a una portadora distinta, razón por la cual en para ciertos intervalos de tiempo la señal modulada oscila en frecuencia 1000 [Hz] y otras en 500 [Hz], dependiendo del valor binario de la señal moduladora. La segunda imagen corresponde a una ampliación de la primera entre los segundos 0.0020 y 0.0045 , para visualizar con mejor detalle la variación de frecuencias a lo largo de la señal.






### Demodulación