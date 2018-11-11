* Nombre de audio: ask-snr=5 

* Primero procedimos a leer el archivo lo cual nos entregó el siguiente gráfico: 
  * Donde podemos observar que las frecuencias de este audio se encuentra dentro del rango de lo auditivo para nuestro cuerpo que recaen entre [-20000 , 20000] de frecuencia.

* Luego, le aplicamos la transformada de fourier donde  

  1. Frecuencia de filtro paso bajo: 3000
     Orden del polinomio de ajuste: 9

  2. Frecuencia de filtro paso bajo: 7000
     Orden del polinomio de ajuste: 17

  3. Frecuencia de filtro paso bajo: 15000
     Orden del polinomio de ajuste: 10

* Definiendo los parametros anteriores obtenemos los siguientes graficos: 

  * Gráfico Amplitud[dB] v/s Tiempo [s] 

    [[https://github.com/CrisEspinoza/Lab_Redes/blob/feature/Advance_1/Salida/Sonido:%20ask-snr%3D5%20original.png]]

