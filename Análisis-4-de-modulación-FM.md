* Señal portadora: Coseno | Frecuencia: 100 Hertz

* Filtro paso bajo = 10000 Hetz

* Orden del polinomio = 8

* Valor del K = 100

* Frecuencia de muestreo = 18 * fc , donde fc = 100 Hertz

### Modulación

Con los datos anteriores se realiza la modulación .

* Gráficos Amplitud[dB] v/s Tiempo[s]

![](https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico%20de%20tiempo%20de%20modulacion%20FM%20de%20cosenos.png)

  * Estos gráficos representa el primero se encuentra graficando el coseno con un frecuencia de 7 Hertz, el grafico que sigue es la modulación FM, que se produce al aplicarla la formula que se deja a continuación: 

 ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/d91c1e793095f3daf72a81745b87fb35211cae21)

 * Donde podemos observar que se procede a calcular la señal modulada con una modualción FM (Aplicando las condiciones que se dejan claras al comienzo de la descripción de la pagina). Donde podemos observar con claridad que la modulacion FM, se cumple debido que en frecuencias altas su periodo aumenta, y en las frecuencias bajas el periodo dismunuye.

* Gráficos Amplitud[dB] v/s Frecuencia[Hz]

![](https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico%20de%20frecuencia%20de%20modulacion%20FM%20de%20cosenos.png)

  * Estos gráficos representan cada una de las señales descritas anteriormente pero en cuanto a su frecuencia, donde en primera instacia podemos apreciar la transformada de fourier del coseno de frecuencia 7 Hertz , a continuación tenemos la transformada de fourier del coseno que esta en una frecuencia de 100 Hertz. Por ultimo, tenemos como se aprecia la transformada de fourier de la señal modulada, donde podemos apreciar que se replica la transformada de fourier de la señal a trasmitir en cada posición de la señal portadora, donde podemos afirmar que la función esta bien implementada, debido a que se puede apreciar de forma clara como se cumplen las condiciones vistas en clases. 
