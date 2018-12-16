* Nombre Audio (Señal Moduladora): Coseno | Frecuencia: 7 Hertz

* Señal portadora: Coseno | Frecuencia: 100 Hertz

* Filtro paso bajo = 10000 Hetz

* Orden del polinomio = 8

### Modulación

Con los datos anteriores se realiza la modulación .

* Gráficos Amplitud[dB] v/s Tiempo[s]

![](https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Graficos_Tiempo_Modulacion_AM_Grafico%20de%20tiempo%20de%20se%C3%B1al%20modulada%20de%20Cosenos.png)

  * Estos gráficos representa cada uno de los cosenos con los cuales se esta trabajando en relación al tiempo, en primera instancia se puede apreciar el coseno que contiene una frecuencia de 7 Hertz, debajo de él, podemos encontrar el coseno que contiene una frecuencia de 100 Hertz. Por ultimo tenemos, el grafico que representa la señal modulada, donde se puede apreciar que la señal portadora se adecua a la forma de la señal moduladora, esto nos entrega nuestra nueva señal modulada. Cambien, podemos apreciar que nuestra función esta con una implementación perfecta, debido a que se puede apreciar de forma clara como se produce el efecto de la modulación AM, que es adecuarse a la amplitud de la señal que estamos transmitiendo.

* Gráficos Amplitud[dB] v/s Frecuencia[Hz]

![](https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia%20modulacion%20AM%20Grafico%20de%20Transformada%20de%20se%C3%B1al%20modulada%20de%20Cosenos.png)

  * Estos gráficos representan cada una de las señales descritas anteriormente pero en cuanto a su frecuencia, donde en primera instacia podemos apreciar la transformada de fourier del coseno de frecuencia 7 Hertz , a continuación tenemos la transformada de fourier del coseno que esta en una frecuencia de 100 Hertz. Por ultimo, tenemos como se aprecia la transformada de fourier de la señal modulada, donde podemos apreciar que se replica la transformada de fourier de la señal a trasmitir en cada posición de la señal portadora, donde podemos afirmar que la función esta bien implementada, debido a que se puede apreciar de forma clara como se cumplen las condiciones vistas en clases. 

Luego de terminar la modulación del coseno, podemos pasar a realizar la demodulación, con el fin de poder obtener el audio real nuevamente proveniente de las señales que están en juego. ! Increíble pero posible, se puede apreciar a continuación !

### Demodulación

Vamos apreciar el primer grafico el cual nos va a entregar la señal demodulada, que aparecerá en las siguiente imagen:

* Gráficos Amplitud[dB] v/s Frecuencia[Hz]

![](https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Graficos_Tiempo_Modulacion_AM_Grafico%20de%20tiempo%20de%20Cosenos%20de%20se%C3%B1al%20demodulada.png)

 * Estos graficos nos indican los siguiente, el primer grafico y el segundo fuerond escritos arriba, donde podemos observar la señal moduladora y la señal portadora. Por ultimo, tenemos que en una la tercera posición aparece el grafico de la señal demodulada, donde podemos observar que aun no se parece en su totalidad a la señak moduladora (original), pero procedemos aplicar el filtro paso bajo para poder obtener solamente la señal, ¿Y ustedes se preguntaran como sabemos esto?, bueno lo podemos observar de la siguiente formula, donde se apreciara que al momento de aplicar la demodulación, nos entrega mas que solo la demodualción, por ese motivo es que aplicamos un filtro paso bajo con el fin de solo obtener la señal, dejamos la formula a contunuación: 

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/6eeae3b2f66ab42453e4b995931e944a9f51acb1)

 * Luego de aplicar, el filtro paso bajo y de multiplicar por 2, la señal obtenida para poder recuperar la señakl en su totalidad, obtenemos lo suiguiente que se apreciara en el gafico de acontinuaci+ón: 

![](https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia%20Demodulacion%20AMGrafico%20de%20Transformada%20de%20Cosenos%20de%20se%C3%B1al%20demodulada.png)

 * 


