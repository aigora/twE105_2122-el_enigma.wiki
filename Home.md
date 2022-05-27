Welcome to the twE105_2122-el_enigma wiki!

El trabajo trata de un escape room en el cual, mediante unas cuantas funciones, se imprimen en pantalla los distintos mapas así como el movimiento del personaje controlado por el usuario, además de algunos ficheros que contienen la historia del juego en sí.

Incluimos la libreria stdlib.h para hacer uso de la funcion system, con la cual en nuestro trabajo la usamos para borrar la pantalla continuamente para el juego sea mas claro.
También hicimos uso de la libreria string.h con el objetivo de copiar cadenas de texto para rellenar las distintas opciones de respuesta que tiene el usuario, además de

Este codigo tienen implementado una libreria personalizada en el cual estan localizadas las principales funciones como la de mapeado, que como su nombre indica, imprime continuamente el mapa en pantalla cada vez que el usuario se mueve, haciendo uso de dos ficheros principales, uno que contiene el mapa original y otro que contienen los cambios que se realizan por el movimiento, además esta funcion está diseñada para una fácil implementacion de más mapas con un archivo.c llamado posicion de la letra, que lee un archivo .txt y nos imprime en pantalla todos los caracteres de este así como su posicion.
También se encuentran en la libreria algunas funciones como imprimirSimbolos, que lo que hace es imprimir en el mapa unos simbolos en unas posiciones determinadas, imprimeArchivo, que imprime linea por linea un archivo dado, Opciones, que capta texto y te devuelve unas respuestas predeterminadas, pause, que sustituye a system("pause"), y por último la funcion asignarTexto, que asigna un texto a una cadena de caracteres para poder añadir fácilmente otras opciones
