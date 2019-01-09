Para este primer análisis FSK utilizaremos los siguientes parametros:

* Señal Moduladora (Texto): "hola mundo"

* Señales Portadoras: Coseno

* Frecuencia Portadora 2: 500000 [Hz]

* Frecuencia Portadora 1: (Frecuencia Portadora 2 / 4) [Hz]

* Tasa de Bits: 10000 bits / segundo

### Modulación

Luego de introducir el texto por consola como se solicita, se genera un arreglo estático binario similar a los arreglos utilizados en el procedimiento experimental de la modulación correspondiente, el arreglo generado es el siguiente:

> [0, 1, 1, 0, 1, 0, 0, 0, 0, 1, 1, 0, 1, 1, 1, 1, 0, 1, 1, 0, 1, 1, 0, 0, 0, 1, 1, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 1, 1, 0, 1, 1, 0, 1, 0, 1, 1, 1, 0, 1, 0, 1, 0, 1, 1, 0, 1, 1, 1, 0, 0, 1, 1, 0, 0, 1, 0, 0, 0, 1, 1, 0, 1, 1, 1, 1]

A partir de este arreglo se generan los siguiente gráficos:

<p align="center">
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_1_Analisis_1_FSK.png" width="800" title="Primera Señal Portadora"/>
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Portadora_2_Analisis_1_FSK.png" width="800" title="Segunda Señal Portadora"/> 
  <img src="https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_3/Salida/Modulada_Analisis_1_FSK.png" width="800" title="Señal Modulada"/>