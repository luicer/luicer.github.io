---
title: "Diseño de un sistema Ecosonar - Mejoras de Firmware, TVG y Aumento de la Velocidad de Adquisición en un Transductor de 200 kHz y prueba en el mar"
language: español

toc: true
categories: 
  - Ecosonda  

full-width: true
tags:
  - Piezoeléctrico
  - Transductor
  - Ultrasonidos
  - Prueba en Mar
  - Kayak
  - DIY
  - Sonar
  


excerpt: Nueva versión del ecosonar con adquisiciones más rápidas, TVG (Time Variable Gain) y varias mejoras en el procesado. Las pruebas se realizaron en el mar con un transductor de 200 kHz para comprobar el equipo en condiciones reales.

header:
    teaser: /assets/images/2026/Prueba_Mar_3/Teaser.png
---

[English]({% post_url 2026-12-05-Prueba-en-mar-transductor-piezoelectrico-3-Eng %})

## Objetivo de la actualización

En la entrada anterior se publicaron los primeros resultados obtenidos con el ecosonar y el transductor de 200 kHz. Tras revisar esas pruebas, había dos mejoras claras que implementar:

- hacer las adquisiciones más rápidas;
- añadir TVG para compensar la pérdida de señal en profundidad.

Estas mejoras permiten alcanzar tasas de refresco de hasta 4-5 actualizaciones por segundo y cubrir profundidades comprendidas entre 0 y 25 metros sin necesidad de realizar ajustes manuales.

Para probarlas se realizaron varias pasadas en kayak sobre una escollera que desciende hasta un fondo de arena. Es una zona bastante completa para el ensayo: tiene cambios bruscos de profundidad, varios tipos de fondo y actividad de peces.

Se hicieron recorridos en ambos sentidos, desde la escollera hacia la arena y al revés. Así se pudieron comprobar cambios rápidos de profundidad y distintas formas de reflejar el sonido. También aparecieron peces en la columna de agua, lo que permitió probar la detección y el procesado. El siguiente vídeo muestra una captura grabada durante las pruebas.

{% include video id="1253293848" provider="vimeo" %}

## TVG: ganancia variable en el tiempo

Los ecos pierden amplitud a medida que aumenta la distancia. Por eso, los ecos profundos suelen verse mucho más débiles que los cercanos y cuesta representarlos con la misma ganancia.

Para compensar este efecto se ha añadido TVG (Time Variable Gain) directamente a la aplicación. La ganancia depende del tiempo transcurrido desde la emisión del pulso:

$$ G(t) = G(1\,m)\cdot t^n $$

`G(1 m)` es la ganancia de referencia a un metro y `n` es un exponente configurable entre 0 y 2.

En teoría, `n = 2` compensa la pérdida por propagación esférica. En la práctica puede ser demasiado: amplifica los ecos útiles, pero también el ruido de fondo. Por eso el exponente sigue siendo configurable. Así puede ajustarse el equilibrio entre ver ecos profundos y mantener una imagen limpia.

## Velocidad de adquisición

En la versión anterior se enviaban por el puerto serie las 7000 muestras completas de cada adquisición. La imagen solo usaba 100 columnas; el refresco era cercano a un segundo y el resultado, bastante pixelado.

No hace falta enviar todas las muestras para dibujar la imagen. Todas las muestras siguen siendo necesarias para calcular la distancia al fondo, pero no hace falta representar cada punto por separado. Por eso se añadió decimación antes de enviar los datos a la aplicación. Esto redujo el tráfico serie y permitió subir la resolución horizontal de 100 a 400 columnas.

También se optimizaron los cálculos de distancia. Antes utilizaban variables de coma flotante (`float`), que requieren bastante carga en el microcontrolador. Ahora se usa aritmética de punto fijo con CMSIS-DSP y formato Q16.

Con estas dos mejoras, el refresco bajó de casi un segundo a 0,1 segundos en el PC: una mejora de diez veces. En Android sigue limitado a 0,2 segundos, probablemente por la gestión de eventos y actualización de la interfaz.

## Capturas de las pruebas

Estas imágenes muestran fondos y perfiles de profundidad distintos. Permiten ver cómo responde la detección del fondo y si el sistema distingue ecos de peces o estructuras.

### Fondo arena-rocas profundidad 11-3 metros

Esta captura pasa desde arena, a unos 11 metros de profundidad, hasta una zona rocosa de unos 3 metros. La línea del fondo se mantiene fina y definida sobre la arena. En la escollera aparece más gruesa e irregular por las múltiples reflexiones de las rocas.

{:style="text-align:center;"}
![Prof11-3](/assets/images/2026/Prueba_Mar_3/Prof11-3.69.png)

### Fondo rocas-arena  profundidad 5-11 metros

Aquí se ve un descenso desde unos 5 metros hasta 11 metros sobre arena. También aparecen varios ecos en la columna de agua que podrían corresponder a peces.

{:style="text-align:center;"}
![Prof7-11](/assets/images/2026/Prueba_Mar_3/Pro7-11.png)

### Fondo rocas-arena profundidad 10-5 metros

La imagen muestra una subida desde 10 metros hasta unos 5 metros. Se distingue una zona con varios ecos suspendidos en el agua, posiblemente peces pequeños o bancos dispersos.

{:style="text-align:center;"}
![Prof10-5](/assets/images/2026/Prueba_Mar_3/Prof10-5.png)

### Fondo rocoso profundidad 8 metros

Este recorrido se hizo sobre un fondo bastante uniforme a unos 8 metros. Las pequeñas oscilaciones de la línea del fondo vienen del movimiento del kayak con el oleaje. También aparecen ecos aislados cerca del fondo que podrían estar asociados a peces.

{:style="text-align:center;"}
![Prof8](/assets/images/2026/Prueba_Mar_3/Prof_7.99.png)

### Fondo arena-rocas profundidad 8-1 metros

Esta captura muestra el acercamiento a una zona rocosa que llega casi hasta la superficie, pasando de 8 metros a aproximadamente 1 metro.

También aparecen ecos por debajo de la línea principal del fondo. Probablemente proceden de rocas situadas fuera del eje principal del haz y detectadas por los lóbulos secundarios del transductor.

{:style="text-align:center;"}
![Prof8-3](/assets/images/2026/Prueba_Mar_3/Prof8-3.png)

### Detección de peces

Aquí aparecen varios peces de gran tamaño, claramente diferenciados del fondo y del ruido.

{:style="text-align:center;"}
![Peces](/assets/images/2026/Prueba_Mar_3/Peces.png)

### Profundidad máxima

La mayor profundidad medida correctamente fue de aproximadamente 25 metros.

{:style="text-align:center;"}
![Prof_24m](/assets/images/2026/Prueba_Mar_3/Prof_24m.png)

Por encima de esa profundidad, los ecos son demasiado débiles para que el algoritmo calcule el fondo con fiabilidad. Más allá de 24-25 metros ya resulta difícil separar la señal útil del ruido.

Para aumentar el rango habrá que subir la ganancia de la etapa de acondicionamiento analógico y mejorar así la relación señal-ruido.

{:style="text-align:center;"}
![Prof_--](/assets/images/2026/Prueba_Mar_3/Prof_--.png)

## Configuración del sonar

La configuración está repartida en dos pantallas.

En la primera están la conexión Bluetooth, las distancias mínima y máxima, la ganancia de recepción y el exponente del TVG.

{:style="text-align:center;"}
![Screen1](/assets/images/2026/Prueba_Mar_3/Screen1.png)

En la segunda se ajustan el número de pulsos, la frecuencia de muestreo y la frecuencia de trabajo del sonar.

{:style="text-align:center;"}
![Screen3](/assets/images/2026/Prueba_Mar_3/Screen3.png)

La opción "Automatic" calcula la frecuencia de muestreo y el número de pulsos adecuados según las distancias seleccionadas. Así evita combinar rangos que no encajan bien entre sí.

{:style="text-align:center;"}
![Screen2](/assets/images/2026/Prueba_Mar_3/Screen2.png)

## Conclusiones y próximos pasos

Las pruebas confirman que el ecosonar funciona en un rango amplio de profundidad: desde aproximadamente 1 metro hasta unos 25 metros. El TVG ayuda a mantener visibles los ecos cercanos y profundos sin tener que ajustar manualmente la representación cada vez.

Las capturas muestran fondos arenosos y rocosos, cambios bruscos de profundidad y ecos compatibles con peces. También permiten distinguir ecos aislados y reflexiones más complejas cerca del fondo. La mayor velocidad de adquisición reduce el pixelado y produce una representación más continua del perfil.

Las mejoras que quedan son principalmente estas:

- subir la ganancia analógica para mejorar la relación señal-ruido y medir más profundo;
- probar una amplificación logarítmica para comprimir las diferencias de amplitud y resaltar mejor ecos distintos del fondo.

La amplificación logarítmica podría mejorar la visualización de peces u otros objetos suspendidos sin que los ecos cercanos de mayor amplitud oculten toda la información.
