
* Nombre de audio: fsk-snr=10

* Primero procedimos a leer el archivo lo cual nos entregó el siguiente gráfico: 
  * Donde podemos observar que las frecuencias de este audio se encuentra dentro del rango de lo auditivo para nuestro cuerpo que recaen entre [-20000 , 20000] de frecuencia.

* Luego, le aplicamos la transformada de fourier donde  

  1. Frecuencia de filtro paso bajo: 5000
     Orden del polinomio de ajuste: 8

  2. Frecuencia de filtro paso bajo: 7500
     Orden del polinomio de ajuste: 12

  3. Frecuencia de filtro paso bajo: 10000
     Orden del polinomio de ajuste: 14

* Definiendo los parámetros anteriores obtenemos los siguientes graficos: 

  * Gráfico Amplitud[dB] v/s Tiempo [s] 

    [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20fsk-snr%3D10%20original_10000.0_14.0.png]]

      * Este gráfico al analizar corresponde al gráfico que describe las características del audio, por un lado en el eje y la amplitud de la señal, y por el otro lado los tiempos de reproducción del audio para cada amplitud. Independiente de la combinación de parámetros  es el mismo gráfico para los tres conjuntos de parámetros de entrada.

  * Gráfico Amplitud[dB] v/s Frecuencia[Hz]

     [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20fsk-snr%3D10%20aplicando%20T.Fourier_10000.0_14.0.png]]

      * Es posible observar que existen dos picos de amplitud de la señal de la transformada, los cuales se dan alrededor de los 5000 Hz y 7000 Hz, para los demás puntos la señal tiende más bien a ser constante. Este gráfico es el mismo para los distintos filtros definidos

  * Espectrograma Frecuencia [Hz] v/s Tiempo [s]
  
    [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/fsk-snr%3D10-spectrogram7500.0_12.0.png]]

      * A través del espectrograma se puede visualizar de otra forma lo dicho anteriormente, donde se aprecian dos “líneas” amarillas, una más tenue que la otra, las cuales corresponden a las amplitudes de los picos de la señal de la transformada de fourier, y al igual que el caso anterior, los demás valores tienden a ser constantes o para el caso de este gráfico en particular, toman el color verde que representa bajas amplitudes.


  * Gráfico Amplitud [dB] v/s Tiempo (Utilizando Transformada inversa)
  
    [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20fsk-snr%3D10%20aplicando%20TF.%20Inversa_5000.0_8.0.png]]

      * Como se ha mencionado anteriormente para un audio distinto, se verifica que la transformada de fourier está bien, pues tanto este gráfico como el de la transformada coinciden a la perfección y se verifica nuevamente la reversibilidad de esta operación

  * Gráfico Amplitud [dB] v/s Frecuencia [Hz] (Utilizando filtro paso bajo)

    * Tener en cuenta que en esta sección tendremos 3 gráficos distintos correspondientes a cada uno de los casos que se describieron al iniciar la prueba

      * Prueba 1 ( Frecuencia de filtro paso bajo: 5000 -  Orden del polinomio de ajuste: 9 )

             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20fsk-snr%3D10%20aplicando%20T.Fourier%20(Paso%20Bajo)_5000.0_8.0.png]]

      * Prueba 2 ( Frecuencia de filtro paso bajo: 7500 - Orden del polinomio de ajuste: 12 ) 

             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20fsk-snr%3D10%20aplicando%20T.Fourier%20(Paso%20Bajo)_7500.0_12.0.png]]

      * Prueba 3 ( Frecuencia de filtro paso bajo: 10000 - Orden del polinomio de ajuste: 14 )

             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20fsk-snr%3D10%20aplicando%20T.Fourier%20(Paso%20Bajo)_10000.0_14.0.png]]


        * A través de los gráficos anteriores es posible evidenciar lo que sucede cuando aumentamos la frecuencia de corte, en primera instancia para una frecuencia de corte de 5000 Hz sólo es posible visualizar un pico de amplitud ya que el segundo pico de amplitud está sobre la frecuencia de corte, para el segundo gráfico aumentamos el valor de la frecuencia de corte a 7500 Hz lo que está cercano a los valores del segundo pico de amplitud, por lo que es posible visualizar una pequeña parte de ese fragmento de la amplitud total. Finalmente en el tercer gráfico se puede visualizar completamente el segundo pico de amplitud ya que la frecuencia de corte contiene al valor de la frecuencia a la que pertenece el pico de amplitud.

  * Espectrograma Frecuencia [Hz] v/s Tiempo [s] (Utilizando filtro paso bajo)

    * Tener en cuenta que en esta sección tendremos 3 gráficos distintos correspondientes a cada uno de los casos que se describieron al iniciar la prueba

      * Prueba 1 ( Frecuencia de filtro paso bajo: 5000 -  Orden del polinomio de ajuste: 9 )
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20aplicando%20T.Fourier%20(Paso%20Bajo)_2500.0_6.0.png]]

      * Prueba 2 ( Frecuencia de filtro paso bajo: 7500 - Orden del polinomio de ajuste: 12 ) 
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20aplicando%20T.Fourier%20(Paso%20Bajo)_5000.0_10.0.png]]

      * Prueba 3 ( Frecuencia de filtro paso bajo: 10000 - Orden del polinomio de ajuste: 14 )
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20aplicando%20T.Fourier%20(Paso%20Bajo)_10000.0_15.0.png]]

        * Para terminar con el análisis de pruebas, tomamos los espectrogramas aplicados a los datos con el filtro, donde a medida que aumenta la frecuencia de corte es posible visualizar de mejor manera la segunda línea amarilla que corresponde al segundo pico de amplitud para los distintos valores del tiempo.             


