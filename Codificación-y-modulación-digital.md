## ¡Bienvenido a la segunda entrega correspondiente a **Codificación y modulación digital** !

 * Esta segunda parte del laboratorio se divide en dos partes, la primera consta de una modulacion y demodulacion Analogicas, y la segunda una Digital

* Para el caso analogico, en primer lugar se aplica una modulación por amplitud AM, y modulación por frecuencia FM al audio de entrada, esto se realiza multiplicando la señal moduladora por una señal pura sinusoidal,  la cual toma el papel de señal portadora o "carrier", esto en la modulación AM, para el caso de la modulacion FM...

 * Para la segunda parte analógica se realiza la demodulación AM de la señal modulada del punto anterior, esto se realiza multiplicando la señal modulada por la misma señal pura sinusoidal que se utilizo para la modulación, a esta señal resultante se le aplica un filtro paso bajo, con el fin de eliminar el resto que queda de audio producto de la demodulación. Finalmente se reproduce el audio demodulado y se compara con el audio original antes de la modulación respectiva

* A continuación dejaremos en claro el procedimiento que adoptamos y una pequeña explicación de cada uno de los pasos utilizados:

  * [Procedimiento experimental Modulación y Demodulación AM](https://github.com/CrisEspinoza/Lab_Redes/wiki/Procedimiento-Experimental-de-Modulaci%C3%B3n-y-Demodulaci%C3%B3n-AM)
  * [Procedimiento experimental Modulación FM](https://github.com/CrisEspinoza/Lab_Redes/wiki/Procedimiento-Experimental-de-Modulaci%C3%B3n-FM)
  * [Procedimiento experimental Modulación y Demodulacion ASK](https://github.com/CrisEspinoza/Lab_Redes/wiki/Procedimiento-Experimental-de-Modulaci%C3%B3n-y-Demodulaci%C3%B3n-ASK)
  * [Procedimiento experimental Modulación y Demodulacion OOK](https://github.com/CrisEspinoza/Lab_Redes/wiki/Procedimiento-Experimental-de-Modulaci%C3%B3n-y-Demodulaci%C3%B3n-OOK)
  * [Procedimiento experimental Modulación y Demodulacion FSK](https://github.com/CrisEspinoza/Lab_Redes/wiki/Procedimiento-Experimental-de-Modulaci%C3%B3n-y-Demodulaci%C3%B3n-FSK)
  * [Procedimiento experimental Modulación y Demodulacion PSK](https://github.com/CrisEspinoza/Lab_Redes/wiki/Procedimiento-Experimental-de-Modulaci%C3%B3n-y-Demodulaci%C3%B3n-PSK)

* **Análisis de resultados** 

  * Expondremos 2 pruebas que se realizaron para comparar los resultados ingresando parámetros distintos para el filtro de paso bajo utilizado para las señales.

    * [Análisis 1 - AM](https://github.com/CrisEspinoza/Lab_Redes/wiki/An%C3%A1lisis-1-de-modulaci%C3%B3n-y-demodulaci%C3%B3n-AM)
    * [Análisis 2 - AM](https://github.com/CrisEspinoza/Lab_Redes/wiki/An%C3%A1lisis-2-de-modulaci%C3%B3n-y-demodulaci%C3%B3n-AM)
    * [Análisis 1 - FM](https://github.com/CrisEspinoza/Lab_Redes/wiki/An%C3%A1lisis-3-de-modulaci%C3%B3n-FM)
    * [Análisis 2 - FM](https://github.com/CrisEspinoza/Lab_Redes/wiki/An%C3%A1lisis-4-de-modulaci%C3%B3n-FM)
    * [Análisis 1 - FSK]()
    * [Análisis 2 - FSK]()
    * [Análisis 1 - PSK]()
    * [Análisis 2 - PSK]()
 
## Conclusiones

Concluyendo el trabajo finalizado tenemos que en base a los objetivos planteados al inicio del proyecto terminamos las tareas propuestas en su totalidad. 
A modo de retroalmentacion, a través de este avance del proyecto logramos dar cuenta de la existencia de variados tipos de modulaciones, las cuales tienen un objetivo en común y principal, el cual es el de adaptar la señal al medio, asi, dependiendo de las circunstancias en que se desee transferir un mensaje, o dependiendo del mensaje mismo, distintas modulaciones serán mas provechosas que otras. Ademas de las modulaciones, generamos el proceso inverso con el fin de recuperar el mensaje, simulando al receptor, y regenerar el mensaje original y todo el proceso completo considerando tanto señales analógicas como digitales, las ultimas mas importantes para el avance del proyecto a futuro. Cosas que hay que tener en cuenta en cuanto a las modulaciones, es que es inevitable que se vean afectadas por el ruido, independiente del tipo de ruido que se trate, ya sea de ruido térmico, imperfecciones del canal de comunicaciones, retardos, etc, en este caso particular simulamos el ruido blanco gaussiano aditivo con el fin de acercar mas el proyecto a como funcionaria en la realidad, y dimos cuenta de que ante  este tipo de ruido, las modulaciones FM, FSK y PSK no se ven afectadas en una medida considerable, en términos de afectar la integridad del mensaje transmitido, y la razón tiene que ver directamente en el parámetro en el cual almacena el mensaje estos tipos de modulaciones, que corresponden a la frecuencia a la cual oscilan y a su angulo de desfase, medidas que no se ven influidas el ruido el cual causa principal distorsión en la amplitud de las señales, totalmente contrario sucede con las modulaciones AM y ASK, que se basan intrínsecamente en portar el mensaje teniendo como parámetro para esto su amplitud, y al sumarle un ruido, la amplitud se ve afectada, lo que afecta al mensaje de manera directa. Una cosa que agregar con este ultimo tipo de modulacion, es que existe un caso particular de esta conocido como OOK, la cual simplemente corresponde a utilizar como amplitud de una de las señales portadoras el valor 0, y a otra variante.

Dentro de las cosas que quedan pendientes para esta entrega, esta ejemplificar con un par de ejemplos, el funcionamiento de las modulaciones ASK y OOK con sus respectivas de modulaciones, pero utilizando un texto particular al igual que se hizo con las modulaciones FSK y PSK

## Instrucciones
* [Manual de usuario](https://github.com/CrisEspinoza/Lab_Redes/wiki/Manual-de-usuario-Modulaci%C3%B3n)
