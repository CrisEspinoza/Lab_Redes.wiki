Para este primer análisis utilizaremos los siguientes parametros:

* Nombre Audio (Señal Moduladora): handel
<!DOCTYPE html>
<html >
  <head>
    <meta charset="UTF-8">
    <title>Audio player HTML5</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">

    <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
    <link rel="stylesheet" href="css/AudioPlayer.css">
    <style>

    #player{
        position: relative;
        max-width: 700px;
        height: 500px;
        border: solid 1px gray;
    }
    </style>
  </head>

  <body>
      <!-- Audio player container-->
     <div id='player'></div>

    <!-- Audio player js begin-->
    <script src="js/AudioPlayer.js"></script>

    <script>
        // test image for web notifications
        var iconImage = null;

        AP.init({
            container:'#player',//a string containing one CSS selector
            volume   : 0.7,
            autoPlay : true,
            notification: false,
            playList: [
                {'icon': iconImage, 'title': 'Try Everything', 'file': 'mp3/try-everything.mp3'},
                {'icon': iconImage, 'title': 'Let It Go', 'file': 'http://blog.tianqi.at/html5-audio-player/mp3/let-it-go.mp3'}
          ]
        });
    </script>
    <!-- Audio player js end-->

  </body>
</html>

* Señal portadora: Coseno

En primera instancia se realiza la lectura del audio respectivo, en este caso corresponde al audio con el nombre "handel"

### Modulación

Luego realizada la lectura, y de seleccionar la opción correspondiente a la de modulación AM, resultan los siguientes gráficos.

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Tiempo_Moduladora.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Grafico_Tiempo_Portadora_handel.png" width="350" /> 

Los gráficos anteriores corresponden a la **Señal Moduladora** y a la **Señal Portadora** respectivamente, en este caso, la primera es la señal de entrada "handel" para un determinado rango de tiempo y su correspondiente amplitud para cada segundo. La segunda es la señal sinusoidal que en este caso es un coseno, la cual a simple vista pareciera ser que no es mas que un rectángulo pintado completamente, esto se debe a que la frecuencia a la cual oscila este coseno es mucho mas alta que la de la señal moduladora que transmite el mensaje.

Al realizar la modulación correspondiente con estas dos señales, el grafico del tiempo de la **Señal Modulada** resultante es la siguiente:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/_Grafico_Tiempo_Modulada_handel.png" width="400" align="middle"/>

Como se puede observar a simple vista, pareciera que la señal modulada es exactamente igual, o al menos casi idéntica que la señal moduladora, sin embargo existe una variación, para verificar esto realizamos un zoom sobre las la señal moduladora y modulada, obteniendo solo un extracto de ellas entre los 0 y 0.05 segundos para analizarlas con mejor detalle, esto es lo que se obtiene:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Moduladora_0.05.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Modulada_0.05.png" width="350" /> 

Donde es posible evidenciar con mejor detalle que existe una diferencia en la amplitud para cada segundo entre la señal moduladora y la modulada, en concreto, la señal moduladora cambia la amplitud de la señal portadora de acuerdo a su propia amplitud en el tiempo. 

* Gráficos Amplitud[dB] v/s Frecuencia[Hz]

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Moduladora_4000.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Portadora_4000.png" width="350" /> 

Los gráficos anteriores corresponden a los espectros de frecuencia para las señales moduladora y portadora, de las cuales es posible comparar el ancho de banda que utiliza, debido a que primera es la que lleva el mensaje su ancho de tiene un mayor rango que la de la señal portadora. Con respecto al espectro de la señal portadora, es posible apreciar que la transformada de la señal coseno corresponde a un impulso en el dominio de las frecuencias. Al realizar la modulación AM, gráficamente se esperaría un desplazamiento del espectro de la señal moduladora hacia la frecuencias de la señal portadora, pues así es como funciona este tipo de modulación, esto se verifica en el siguiente gráfico correspondiente al espectro de la señal modulada:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Modulada_4000.png" width="350" />

A simple vista es posible apreciar que pareciera como si el espectro de la señal moduladora se desplazara hacia las frecuencias de la señal portadora, efectivamente se produce una **convolución** entre ambas funciones.

### Demodulación

Recien realizada la modulación del audio, es posible proceder con su demodulacion respectiva, la cual busca obtener la **Señal Original** moduladora, a partir de la señal anteriormente modulada, y la señal portadora, con lo que se tienen los siguiente graficos: 

* Gráficos Amplitud[dB] v/s Tiempo[s] 

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Modulada_0.05.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Portadora_0.010.png" width="316" /> 

Donde el primer gráfico corresponde a la señal modulada anteriormente, y el segundo corresponde a la señal portadora en el tiempo anterior con un zoom aplicado, donde se verifica que corresponde a la señal coseno. Dadas estas dos señales, y de acuerdo a la formula de demodulación especificada en secciones anteriores, corresponde a la multiplicación de la señal ya modulada con misma señal portadora utilizada en la modulación, todo esto en el dominio del tiempo, resultando algo similar a la señal de audio original.

* Gráficos Amplitud[dB] v/s Frecuencia[Hz]

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Gradico_Frecuencia_Demodulada_4000.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Moduladora_4000.png" width="350" />

Los siguientes gráficos corresponden a fragmentos de sus respectivos, los cuales están cortados a 4000[hz], con el objetivo de visualizar mejor los detalles de ambos, el gráfico de la izquierda corresponde a la señal demodulada, con la aplicación de la transformada de fourier, razón por la que esta en el dominio de las frecuencias, mientras que el gráfico de la derecha corresponde a la señal original que estamos tratando de rescatar, a simple vista si ignoramos los espectros de frecuencia en el rango de entre los 2000[hz] y 3000[hz], se puede decir con seguridad que el gráfico de la derecha es idéntico al de la izquierda, con lo que concluiríamos que la demodulación esta terminada, sin embargo es necesario deshacerse de los restos del espectro de frecuencias generados producto de la modulación, para esto se aplica un **Filtro Paso Bajo**, el cual atenúa las señales en las frecuencias de aquellas colas.

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Demodulada_Filtro_4000.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Frecuencia_Moduladora_4000.png" width="350" />

Nuevamente el gráfico de la derecha corresponde al espectro de frecuencias de la señal original moduladora que buscamos recuperar, por otro lado, el gráfico de la derecha corresponde al mismo gráfico de la señal demodulada anterior, pero esta vez con el filtro paso bajo aplicado, y esta vez, al menos a simple vista es posible asegurar que ambos gráficos lucen iguales, al menos en términos de sus amplitudes y frecuencias. Una observación con respecto a las amplitudes de ambos gráficos, la magnitud de las amplitudes de la señal demodulada con el filtro son la mitad de las magnitudes de las amplitudes de la señal original, esto se debe a que al multiplicar la señal modulada nuevamente por la portadora, el espectro de la señal modulada se divide entre las dos colas que se eliminan con el filtro y se desplazan al doble de la frecuencia de la señal portadora, por lo que finalmente es necesario multiplicar por dos la señal demodulada con el filtro, y se obtiene la señal original en su totalidad. 

Finalmente aplicando la transformada de fourier inversa, para verificar las señales anteriores en el tiempo, esto es lo que se obtiene:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_TIempo_Demodulada_TF_Inversa.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Tiempo_Moduladora.png" width="350" />

Donde a simple vista pareciese al igual que en el caso de las frecuencias, ambas señales son idénticas, sin embargo para asegurarnos de aquello realizaremos un zoom para el segmento de tiempo comprendido entre los 0 y 0.05 segundos y verificaremos que ambas señales son iguales:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Tiempo_Demodulada_TF_Inversa_0.05.png" width="350" />
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_2/Salida/Grafico_Tiempo_Moduladora_0.05.png" width="350" />

Ahora si con toda seguridad es posible decir que la demodulación esta completa, y se logra obtener el audio original a partir de la señal ya modulada, y la misma señal portadora utilizada en la modulación anterior
