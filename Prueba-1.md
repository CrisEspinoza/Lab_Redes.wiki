* Parametros de entrada fueron colocados los siguientes:
   Nombre de audio: audio4.wav
   Frecuencia de filtro paso bajo: 4000
   Orden del polinomio de ajuste: 10

* Dado los parámetros anteriores se obtienen los siguientes gráficos
   * Gráfico Amplitud[dB] v/s Tiempo [s]
      [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20audio%20original.png]] | [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20audio%20original.png]]
      [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20audio%20original.png]]
   
      * Este gráfico muestra el audio original en términos del tiempo y su amplitud, mostrando cómo la señal va cambiando en el tiempo.

   * Gráfico Amplitud[dB] v/s Frecuencia[Hz] 
      [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20audio%20aplicando%20T.Fourier.png]]
      * Para la realización de este gráfico fue necesario realizar la transformada de Fourier la cual realiza un cambio de dominio del tiempo al de las frecuencias del sonido original, además por el tipo de gráfico, se puede determinar que la energía de las señales están concentradas en las bajas frecuencias.

   * Espectrograma Frecuencia [Hz] v/s Tiempo [s] v/s Amplitud
      [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/audio-spectrogram.png]]
      
      * Este gráfico muestra cómo varían las frecuencias en el tiempo y a su vez muestra mediante los colores la amplitud, siendo en este caso los colores amarillos una representación de las altas amplitudes, lo que significa que en esos puntos están concentradas las frecuencias más significativas y los colores azules una representación de las bajas amplitudes.

   * Gráfico Amplitud [dB] v/s Tiempo (Utilizando Transformada inversa)
      [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20audio%20aplicando%20TF.%20Inversa.png]]

      * Para la realización de este gráfico se utilizó la información obtenida por la transformada de Fourier y se le aplicó la anti transformada para así obtener los datos originales del audio, sin que haya ninguna pérdida y tal como se muestra en este gráfico se obtuvo el mismo que del sonido original, lo cual indica dos cosas, la primera es que la transformada de Fourier está implementada bien y lo segundo, es que la transformación es totalmente reversible. 

   * Gráfico Amplitud [dB] v/s Frecuencia [Hz] (Utilizando filtro paso bajo)
      [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20audio%20aplicando%20T.Fourier%20(Paso%20Bajo).png]]

      * En el gráfico representado acá al igual que el gráfico de este mismo tipo, se utilizó la transformada de Fourier, y además solo se muestra la parte de frecuencias positivas, pero también en este caso se le aplicó un filtro de paso bajo, esto quiere decir que se especifica una parámetro de corte de frecuencia,  por la cual todas las frecuencias que estén por debajo de este parámetro pasaran, mientras  que las frecuencias que estén sobre el parámetro de corte se atenuarán o disminuyeran hasta cero, y el grado de atenuación depende depende del orden del polinomio de ajuste, mientras más grande es este número mayor será la atenuación, pero sacrificando tiempo de procesamiento. Al comparar con el gráfico original se puede notar que entre los 5000 [Hz] las amplitudes se empiezan a achicar hasta desaparecer, indicando que el filtro paso bajo sí funcionó. 

   * Espectrograma Frecuencia [Hz] v/s Tiempo [s] v/s Amplitud (Utilizando filtro pasa bajo)
      [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/audio-spectrogramFiltrado.png]]

      * En este espectrograma se le aplicó el filtro pasa bajo y se ven cambios con respecto al espectrograma original sobre todo en que las zonas con mayores frecuencias ya que se atenúan, se ven más suaves y más homogéneas que tienden a los colores más azulados. En si no hay muchos cambios debido principalmente que el filtro usado dejó pasar las frecuencias donde se concentraba toda la energía de la señal, que es en las bajas frecuencias. Los filtros pueden ser muy útiles ya que por ejemplo hay señales con infinitas frecuencias, pero la mayor cantidad de energía solo se concentra en ciertas zonas, entonces con los filtros se puede solo mandar las señales con las frecuencias que resultan ser útiles.
