* Nombre Audio (Señal Moduladora): ask-snr=5

* Señal portadora: Coseno

* Formula modulación: 

  ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/d91c1e793095f3daf72a81745b87fb35211cae21)

* Primero se procede a leer el archivo de audio.

* Luego se aplica la modulación FM utilizando como parámetros una frecuencia igual a la de la portadora y un k igual a 2, este valor se calculó en base a prueba y error.

### Modulación

Con los parámetros anteriores definidos se obtienen los siguientes gráficos:

#### Gráficos Amplitud[dB] v/s Tiempo[s]

![](https://raw.githubusercontent.com/CrisEspinoza/Lab_Redes/feature/Advance_2/Salida/Grafico%20de%20tiempo%20de%20modulacion%20FM%20de%20audio%20ask-snr%3D5.png)

* Como se aprecia en la imagen, hay dos gráficos el primero representa la señal moduladora (audio original) en términos del tiempo y su amplitud, y el segundo gráfico representa la señal modulada con las mismas unidades. El segundo gráfico de la señal modulada se ve como un rectángulo azul debido a que la señal esta a una frecuencia muy alta y por lo que no se logra apreciar la onda de la función.

#### Gráficos Amplitud[dB] v/s Tiempo[s]

![](https://raw.githubusercontent.com/CrisEspinoza/Lab_Redes/feature/Advance_2/Salida/Grafico%20de%20tiempo%20de%20modulacion%20FM%20de%20audio%20ask-snr%3D5%20extracto.png)

  * En esta imagen se muestra una pequeña porción de tiempo de cada señal, mostradas en la imagen anterior para que sea mas fácil observar y comparar los gráficos. Y en este caso se logra apreciar de como la señal modulada, que mantiene constante su amplitud, cambia de frecuencia según como cambie la señal portadora, siendo que en las pendientes negativas o en las bajadas de la curva, la frecuencia disminuye y viceversa. Esto quiere decir que en los valles de la función moduladora, la señal modulada muestra una baja frecuencia.

#### Gráficos Amplitud[dB] v/s Frecuencia[Hz]

![](https://raw.githubusercontent.com/CrisEspinoza/Lab_Redes/feature/Advance_2/Salida/Grafico%20de%20frecuencia%20de%20modulacion%20FM%20de%20audio%20ask-snr%3D5.png)

  * Esta imagen muestra los gráficos en el mundo de las frecuencia de ambas señales, la cual muestra como se distribuye la energía, y en este caso la señal modulada tiene una mayor distribución de la energía por lo cual utiliza mas ancho de banda para el transporte del mensaje.




