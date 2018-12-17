## ¡Bienvenido al repositorio del _Grupo 3_  ! 

## Contexto

El presente trabajo se desarrolla en el marco del desarrollo del laboratorio experimental de la asignatura Redes de Computadores, labor que es realizada por un grupo de 3 estudiantes, correspondiente al grupo Numero 3. El problema subyacente se desarrolla en el contexto del intercambio de información o datos en un formato determinado a través de una señal de audio, entre dos puntos o nodos utilizando para ello un canal definido, considerando en la implementación factores externos a la señal tales como el ruido.

## Motivación

La motivación para la realización del proyecto de laboratorio es transmitir, de forma optima, datos digitales de un punto a otro en el mundo real, esto quiere decir transmitir datos digitales por un medio físico (aire) que es analógico. Y de esta forma lograr la transferencia de datos de un punto a otro, manteniendo la coherencia de la información, entre los dos puntos, a la mayor tasa de bits posible, utilizando para ello la modulación y parámetros mas adecuada.

## Introducción 

La comunicación digital es la transferencia física de los datos (un flujo de bits digitales) sobre un medio de transmisión para luego ser recibido e interpretados por un receptor. Ejemplos de tales medios son hilos de cobre, fibras ópticas, medios de comunicación inalámbrica, y medios de almacenamiento. Los datos se representan a menudo como una señal electro-magnético.

Los datos transmitidos pueden ser mensajes digitales procedentes de una fuente de datos, por ejemplo un ordenador o un teclado. También puede ser una señal análoga como una llamada telefónica o una señal de vídeo, digitalizado en un flujo de bits.

La comunicación digital permite que los datos a transmitir sean de una manera eficiente a través de la utilización de la información codificada digitalmente enviado a través de señales de datos. Estas señales de datos son fácilmente comprimidos y, como tal, puede ser transmitido con precisión y velocidad.

Pero antes que todo es necesario saber que es una señal, entender e interpretar que es lo que se muestra en los gráficos y como transmitir las señales utilizando las modulaciones, para ello en primera instancia se analizan las señales analógicas, para luego pasar a las señales digitales. Por lo cual el proyecto de la laboratorio parte con el análisis de las señales.

Considerando lo anterior dicho, se da paso al desarrollo del proyecto el cual consiste en implementar un sistema digital de comunicaciones, que permita transmitir texto utilizando un par de walkie talkies como canal o medio. Para esto se deben seguir todos los bloques que implique el sistema de comunicación digital para lograr el envío y recepción de los datos del texto, utilizando modulaciones digitales a través de los walkie talkie, considerando además las dificultades que tiene el medio.


## Objetivos

   * Objetivos Generales
      * Implementar un sistema de comunicación.
      * Transmitir texto a través de un par walkie talkie.

   * Objetivos Específicos
      * Transformar texto en datos binarios(bits).
      * Transformar bits del texto en audio.
      * Analizar audio a través de gráficos del dominio del tiempo, del dominio de la frecuencia y para este utilizando la 
        transformada de Fourier y la anti transformada, y además obtener un espectrograma.
      * Aplicar filtros al audio, como pasa bajo, pasa alto y pasa banda, gráficar y analizar los datos obtenidos.
      * Aplicar modulación al audio, gráficar y analizar los datos obtenidos.
      * Realizar demodulación para obtener el texto original.


## Problema

Este grupo se encuentra encargado de desarrollar el problema con el tópico de **"Transmisión de audio mediante un par de walkie talkies"**

El cual consiste principalmente en transformar un texto a audio y este pasarlo mediante audio por medio de " walkie talkies ". El receptor debe procesar el audio y realizar una transformación inversa, así pudiendo poder regenerar el texto enviado vía audio. 

## Herramientas

En el siguiente link se realiza una pequeña explicación de cada una de las herramientas que se van a utilizar para el desarrollo del problema planteado anteriormente

   * [Herramientas de desarrollo](https://github.com/CrisEspinoza/Lab_Redes/wiki/Herramientas-de-desarrollo)

## Desarrollo

En una primera instancia describiremos una " Wiki ", realizada en el mismo repositorio la cual te informara del paso a paso que se va realizando para llegar a la finalización del proyecto. Además, de contener información de cada una de las entregas que se realizaran, con una pequeña explicación de los procesos realizados y su respectiva interpretación de los datos y/o gráficos obtenidos en sus resultados finales.

Y por ultimo, cada una sección de entrega tendrá sus instrucciones de uso para poder hacer un buen uso del material que se entregara a la finalización de cada una de las etapas.

* _**Además, les dejamos los link de cada uno de los sucesos a desarrollar durante el transcurso del proyecto**_

  * **[Análisis de señales](https://github.com/CrisEspinoza/Lab_Redes/wiki/An%C3%A1lisis-de-se%C3%B1ales)**
  * **[Codificación y modulación digital](https://github.com/CrisEspinoza/Lab_Redes/wiki/Codificaci%C3%B3n-y-modulaci%C3%B3n-digital)**
  * **[ Recepción y demodulación ](https://github.com/CrisEspinoza/Lab_Redes/wiki/Protocolos-de-enlace-y-acceso-al-medio)**
  * **[ Protocolos de enlace y acceso al medio](https://github.com/CrisEspinoza/Lab_Redes/wiki/Protocolos-de-red-y-prototipado-final)**
  * **[Protocolos de red y prototipado final](https://github.com/CrisEspinoza/Lab_Redes/wiki/Recepci%C3%B3n-y-demodulaci%C3%B3n)**

## Información Adicional
* [Ambiente de trabajo](https://github.com/CrisEspinoza/Lab_Redes/wiki/Ambiente-de-trabajo)