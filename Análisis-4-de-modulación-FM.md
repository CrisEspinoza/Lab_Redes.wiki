* Nombre Audio (Señal Moduladora): handel (hallelujah)

* Señal portadora: Coseno

* Formula modulación: 

  ![](https://wikimedia.org/api/rest_v1/media/math/render/svg/d91c1e793095f3daf72a81745b87fb35211cae21)

* Primero se procede a leer el archivo de audio.

* Luego se aplica la modulación FM utilizando como parámetros una frecuencia igual a la de la portadora y un k igual a 2, este valor se calculó en base a prueba y error.

### Modulación
Con los datos anteriores se realiza la modulación y se obtienen los siguientes gráficos:

#### Gráficos Amplitud[dB] v/s Tiempo[s]

![](https://raw.githubusercontent.com/CrisEspinoza/Lab_Redes/feature/Advance_2/Salida/Grafico%20de%20tiempo%20de%20modulacion%20FM%20de%20audio%20handel.png)

  * Como se aprecia en la imagen, hay dos gráficos el primero representa la señal moduladora (audio original) en términos del tiempo y su amplitud, y el segundo gráfico representa la señal modulada con las mismas unidades. En primera instancia no se logra diferenciar nada en el gráfico de la señal modulada, solo se aprecia un rectángulo azul, esto se debe principalmente a que la señal modulada esta a muy altas frecuencias y la amplitud es constante.

#### Gráficos Amplitud[dB] v/s Tiempo[s]

![](https://raw.githubusercontent.com/CrisEspinoza/Lab_Redes/feature/Advance_2/Salida/Grafico%20de%20tiempo%20de%20modulacion%20FM%20de%20audio%20handel%20extracto.png)

  * Estos gráficos representan los mismos datos que los anteriores solo que en esta oportunidad se tomo una muestra pequeña para que se pueda apreciar de mejor forma como funciona la modulación FM. Como se aprecia en la imagen la señal modulada solo varia la frecuencia y esto en base a la señal moduladora, esto quiere decir que cada vez que la amplitud de la señal moduladora pasa a los valores negativos o mejor dicho cuando la pendiente de la curva se torna negativa, la frecuencia de la señal modulada disminuye y sigue la misma lógica en viceversa y esto se ve claramente en la imagen al comparar los dos gráficos, ya que en los valles de la función moduladora, representa bajas frecuencia en la función modulada.

#### Gráficos Amplitud[dB] v/s Frecuencia[Hz]

![](https://raw.githubusercontent.com/CrisEspinoza/Lab_Redes/feature/Advance_2/Salida/Grafico%20de%20frecuencia%20de%20modulacion%20FM%20de%20audio%20handel.png)

  * Estos gráficos representan los espectros de las señales en términos de la frecuencia y su amplitud y para esto se le aplicó la transformada de Fourier. Este gráfico sirve para mostrar como la modulación FM afecta el ancho de banda y como se distribuye la energía y en este caso se ve claramente que ambos gráficos son distintos y esto implica que hay una variación en la distribución de la energía, además generalmente la modulación FM requiere mas ancho de banda por dicha distribución.


