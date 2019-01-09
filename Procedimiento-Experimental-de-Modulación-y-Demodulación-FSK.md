A continuación se detallan los procedimientos respectivos de la modulación y demodulación digital por frecuencia o FSK, para efectos prácticos y con el fin de que los resultados sean mas agradables y visibles, en vez de utilizar un audio como señal de entrada, se utiliza un arreglo binario con unos y ceros que representan el estado de la señal en un tiempo determinado, y en base a este se realiza el análisis respectivo.

* Señal Moduladora: [0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1, 0, 1, 0, 0, 1]

* Señales Portadoras: Coseno

* Frecuencia Portadora 2: 500000 [Hz]

* Frecuencia Portadora 1: (Frecuencia Portadora 2 / 4) [Hz]

* Tasa de Bits: 10000 bits / segundo

### Modulación

Luego de haber seleccionado la opción de modulación del menú del programa, y luego la opción de modulación FSK, es necesario introducir la amplitud deseada para ambas señales portadoras, que para casos de esta modulación es la misma, sin embargo de acuerdo a los parámetros anteriores, lo que varia para ambas señales sera la frecuencia a la cual oscilan dichas portadoras, donde la primera tendrá un cuarto de la frecuencia de la segunda, de acuerdo a los parámetros anteriores, los resultados obtenidos son los siguientes:

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_1_FSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_2_FSK.png" width="345" /> 

Donde la imagen de la izquierda y derecha corresponden a la primera y segunda señal portadora ambas con la misma amplitud, pero es posible apreciar que cada segmento de la primera onda esta mas separada uno de otro con respecto a la segunda ubicada en la derecha, esto porque tiene cuatro vece la frecuencia de la primera. Ahora a través de la modulación, cada valor binario de la señal moduladora es asignado a una de estas dos señales portadoras, donde a la primera se asignan los 0 y a la segunda los 1. La señal modulada se muestra a continuación:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_FSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_Zoom_FSK.png" width="345" /> 

En la primera imagen es posible apreciar como existe una modulación en frecuencia, donde los 1 y 0 están asignados a una portadora distinta, razón por la cual en para ciertos intervalos de tiempo la señal modulada oscila en frecuencia 500000 [Hz] y otras en 250000 [Hz], dependiendo del valor binario de la señal moduladora. La segunda imagen corresponde a una ampliación de la primera entre los segundos 0.0020 y 0.0045 , para visualizar con mejor detalle la variación de frecuencias a lo largo de la señal.

### Demodulación

Solo posterior a realizar la modulación anterior, es posible realizar la demodulación de la misma, para acercar este procedimiento mucho mas a como se produce en la realidad, a la señal modulada se la aplica un "ruido", simulando a las distintas señales que se acoplan a la señal modulada que no son deseadas, tales como el ruido térmico, imperfecciones del canal de comunicaciones, etc. Esto se realiza simplemente utilizando la definición de **Ruido Blanco Gaussiano Aditivo**, por lo que simplemente se genera una señal aleatoria de una determinada amplitud y frecuencia, y se le suma a la señal modulada, al ser una modulación en amplitud, este ruido distorsiona la amplitud de esta. A partir de esto se generan los siguientes gráficos

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Ruido_FSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Ruido_Zoom_FSK.png" width="350" /> 

Los graficos anteriores corresponden a la señal correspondiente al ruido blanco gaussiano aditivo, el cual se genera de manera aleatoria, para una mejor visualización se aplica un zoom a este gráfico, correspondiente a la imagen de la derecha. Luego, aplicando este ruido a la señal modulada en el punto anterior, se obtienen los siguientes gráficos

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Se%C3%B1al_Ruido_FSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Se%C3%B1al_Ruido_Zoom_FSK.png" width="350" /> 

Lo anterior corresponde al resultado de la suma de la señal modulada con el ruido blanco gaussiano aditivo, donde es posible verificar que, por un lado el ruido afecta directamente a la amplitud de la señal modulada, la cual se verifica que se distorsiona, y segundo el carácter aditivo del ruido blanco, observándose que las nuevas amplitudes de la señal toman valores aproximadamente de 20 y 15 [m], que resulta de la suma de las amplitudes de las dos señales portadoras moduladas 5 y 10, respectivamente, con la amplitud de la señal de ruido, 10 en este caso.

Ahora para poder recuperar la señal original, es necesario utilizar correlacionadores para discernir a que segmento de la señal con ruido le corresponde cada valor binario 1 y 0, esto para que coincida con la señal digital de entrada. Estos correlacionadores se muestran a continuación:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Correlacionador_0_FSK.png" width="340" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Correlacionador_1_FSK.png" width="340" /> 

Finalmente al aplicar los correlaciones anteriores a la señal modulada, se obtiene el arreglo de bits original.

