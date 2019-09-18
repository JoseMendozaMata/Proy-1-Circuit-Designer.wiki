# Método para obtener el dato de salida del circuito
![](https://github.com/JoseMendozaMata/Proy-1-Circuit-Designer/blob/master/Proy-1/src/Documents/PorGen.PNG)

Algoritmo recursivo para obtener los datos de salida de cada compuerta, hasta obtener el dato final del circuito, este consiste en:
1. Obtener la lista inicial de compuertas de entrada del circuito (primera colección), este paso se hace una vez.
2. Calculo los valores de salida de cada compuerta de la primera generación.
3. Creo una nueva lista de referencias, las cuales serán las referencias de las compuertas siguientes de las iniciales, a esto le llamo “colecciones” de referencias y estos están marcados de color anaranjado en la imagen.
4. Asigno los inputs de las compuertas de la generación siguiente y seguido de esto, llamo de nuevo al método pero con la nueva generación.

El método se encarga de repetir los pasos 2 3 y 4 pero con colecciones de referencias diferentes, por lo cual va calculando el valor de salida del circuito, este algoritmo se repite hasta encontrar una compuerta cuya referencia siguiente es nula, porque cuando pase esto sé que se llego a una salida del circuito, calculo el valor de salida de dicha compuerta, la cual será la salida del circuito.

