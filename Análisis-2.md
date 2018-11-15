
* Nombre de audio: ook

* Primero procedimos a leer el archivo lo cual nos entregó el siguiente gráfico: 
  * Donde podemos observar que las frecuencias de este audio se encuentra dentro del rango de lo auditivo para nuestro cuerpo que recaen entre [-20000 , 20000] de frecuencia.

* Luego, le aplicamos la transformada de fourier donde  

  1. Frecuencia de filtro paso bajo: 2500
     Orden del polinomio de ajuste: 6

  2. Frecuencia de filtro paso bajo: 5000
     Orden del polinomio de ajuste: 10

  3. Frecuencia de filtro paso bajo: 10000
     Orden del polinomio de ajuste: 15

* Definiendo los parámetros anteriores obtenemos los siguientes graficos: 

  * Gráfico Amplitud[dB] v/s Tiempo [s] 

    [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20original_2500.0_6.0.png]]

      * Este gráfico al analizar corresponde al gráfico que describe las características del audio, por un lado en el eje y la amplitud de la señal, y por el otro lado los tiempos de reproducción del audio para cada amplitud. Independiente de la combinación de parámetros  es el mismo gráfico para los tres conjuntos de parámetros de entrada.

  * Gráfico Amplitud[dB] v/s Frecuencia[Hz] 
   [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20aplicando%20T.Fourier_2500.0_6.0.png]]

      * Cómo es posible apreciar en el gráfico, existe una mayor concentración de la señal en las frecuencias bajas, y a medida que esta aumenta la señal se hace más tenue hasta que prácticamente desaparece

  * Espectrograma Frecuencia [Hz] v/s Tiempo [s]
  
    [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/audio-spectrogram4000.0_10.0.png]]

      * A partir de este gráfico es posible verificar lo dicho anteriormente, los colores amarillos indican una mayor amplitud y frecuencias más significativas en la señal, las cuales se concentran en las bajas frecuencias, se puede apreciar además que existe una caída en la amplitud de las frecuencias entre los 10000 y 12500 Hz aproximadamente, y luego existe un ligero aumento de la amplitud hasta alrededor de los 16000 Hz, el cual es posible visualizar en la gráfica de frecuencias anterior.


  * Gráfico Amplitud [dB] v/s Tiempo (Utilizando Transformada inversa)
  
    [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20audio%20aplicando%20TF.%20Inversa_4000.0_10.0.png]]

      * Como se ha mencionado anteriormente para un audio distinto, se verifica que la transformada de fourier está bien, pues tanto este gráfico como el de la transformada coinciden a la perfección y se verifica nuevamente la reversibilidad de esta operación


  * Gráfico Amplitud [dB] v/s Frecuencia [Hz] (Utilizando filtro paso bajo)

    * Tener en cuenta que en esta sección tendremos 3 gráficos distintos correspondientes a cada uno de los casos que se describieron al iniciar la prueba

      * Prueba 1 ( Frecuencia de filtro paso bajo: 3000 -  Orden del polinomio de ajuste: 9 )
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20aplicando%20T.Fourier%20(Paso%20Bajo)_2500.0_6.0.png]]

      * Prueba 2 ( Frecuencia de filtro paso bajo: 7000 - Orden del polinomio de ajuste: 17 ) 
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20aplicando%20T.Fourier%20(Paso%20Bajo)_5000.0_10.0.png]]

      * Prueba 3 ( Frecuencia de filtro paso bajo: 15000 - Orden del polinomio de ajuste: 10 )
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ook%20aplicando%20T.Fourier%20(Paso%20Bajo)_10000.0_15.0.png]]


        * Al realizar un análisis de cada uno de los gráficos obtenemos que para cada gráfico se aplicó un filtro paso bajo, el cual tiene la principal función de atenuar las frecuencias que están por sobre una determinada frecuencia de corte y cuyo ajuste también depende de un orden determinado. el primer gráfico tiene un corte en la frecuencia 2500 Hz y un orden 6, cómo es posible apreciar y comparando con la gráfica de la transformada anterior, existe un “corte” posterior a la frecuencia 2500, lo que verifica que las frecuencias superiores a ésta si bien no desaparecen del todo, si sufren una atenuación. Para los siguientes dos gráficos se utiliza una frecuencia de corte 5000 Hz y un orden 10, y una frecuencia de corte 10000 Hz y orden 15, como es de esperarse las gráficas deberían aumentar el rango de frecuencias que no son atenuadas por el filtro, con lo que la gráfica debería acercarse más aún a la de la transformada de fourier anterior, lo cual queda en perfecta evidencia, también es posible ver que para el segundo grafico no existe una atenuación completa de las frecuencias superiores a 5000 Hz pues es posible visualizar un aumento en la amplitud de un cierto rango de frecuencias. En definitiva se verifica que el filtro deja pasar en su totalidad las frecuencias inferiores a su corte, y atenuar a la gran mayoría de las frecuencias superiores a esta.

  * Espectrograma Frecuencia [Hz] v/s Tiempo [s] (Utilizando filtro paso bajo)

    * Tener en cuenta que en esta sección tendremos 3 gráficos distintos correspondientes a cada uno de los casos que se describieron al iniciar la prueba

      * Prueba 1 ( Frecuencia de filtro paso bajo: 3000 -  Orden del polinomio de ajuste: 9 )
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/ook-spectrogramFiltrado_2500.0_6.0.png]]

      * Prueba 2 ( Frecuencia de filtro paso bajo: 7000 - Orden del polinomio de ajuste: 17 ) 
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/ook-spectrogramFiltrado_5000.0_10.0.png]]

      * Prueba 3 ( Frecuencia de filtro paso bajo: 15000 - Orden del polinomio de ajuste: 10 )
             [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/ook-spectrogramFiltrado_10000.0_15.0.png]]

        * FInalmente se obtienen los espectrogramas aplicando el filtro paso bajo para los tres casos, aquí se es posible evidenciar que las amplitudes se atenúan para frecuencias superiores a la frecuencia de corte, en concreto tienden a tornarse azules, mientras que las frecuencias inferiores a las de corte mantienen su color normal. A medida que aumentan las frecuencias de corte existe una mayor concentración del color amarillo en los gráficos sobre todo en aquellas cuyo corte es pequeño, pues para este audio la señal se concentra para las bajas frecuencias.              


