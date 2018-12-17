Para este primer análisis utilizaremos los siguientes parametros:

* Nombre Audio (Señal Moduladora): handel

* Señal portadora: Coseno

En primera instancia se realiza la lectura del audio respectivo, en este caso corresponde al audio con el nombre "handel"

### Modulación

Luego realizada la lectura, y de seleccionar la opción correspondiente a la de modulación AM, resultan los siguientes gráficos.

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p float="left">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Grafico_Tiempo_Moduladora_handel.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Grafico_Tiempo_Portadora_handel.png" width="350" /> 

Los gráficos anteriores corresponden a la **Señal Moduladora** y a la **Señal Portadora** respectivamente, en este caso, la primera es la señal de entrada "handel" para un determinado rango de tiempo y su correspondiente amplitud para cada segundo. La segunda es la señal sinusoidal que en este caso es un coseno, la cual a simple vista pareciera ser que no es mas que un rectángulo pintado completamente, esto se debe a que la frecuencia a la cual oscila este coseno es mucho mas alta que la de la señal moduladora que transmite el mensaje.

Al realizar la modulación correspondiente con estas dos señales, el grafico del tiempo de la **Señal Modulada** resultante es la siguiente:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Grafico_Tiempo_Modulada_handel.png" width="400" align="middle"/>

Como se puede observar a simple vista, pareciera que la señal modulada es exactamente igual, o al menos casi idéntica que la señal moduladora, sin embargo existe una variación, para verificar esto realizamos un zoom sobre las la señal moduladora y modulada, esto es lo que se obtiene:

<p float="left">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Moduladora_0.05.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Modulada_0.05.png" width="350" /> 

Donde es posible evidenciar con mejor detalle que existe una diferencia en la amplitud para cada segundo entre la señal moduladora y la modulada, en concreto, la señal moduladora cambia la amplitud de la señal portadora de acuerdo a su propia amplitud en el tiempo. 

* Gráficos Amplitud[dB] v/s Frecuencia[Hz]

<p float="left">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Moduladora_50hz.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Portadora_50hz.png" width="350" /> 


