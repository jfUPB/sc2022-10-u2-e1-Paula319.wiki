## **Sustentación**

* **Primera función:** Para **_void getArray_**, lo primero que se hace es pedir el tamaño de **_parr_** por medio de la terminal y este se asigna en la parte de **_parr->size_**. Luego, se acomoda el tamaño correspondiente de memoria de **_parr_**, previamente pedido, en el heap. Esto entrara entonces en un ciclo que va a recorrer el espacio de memoria de **_parr_** y pedirá en la terminal, tras cada cambio del ciclo, el valor del elemento que se va a ingresar y este será guardado en el espacio de la memoria que le corresponda.

* **Segunda función:** Para _**void arrayCommon**_, lo primero que se hace es reservar un espacio de memoria inicial tipo **_int_**, luego se declara el tamaño de **_arrOut_** que será puesto en **_arrOut->size_**. Se realiza un ciclo que va a recorrer todos los elementos de **_arrIn1_** y de cada elemento de este, se va a realizar otro ciclo con todos los elementos de **_arrIn2_** para que se realice una comparación entre ambos.

    En esta comparación, se pregunta si **_arrIn1[i]_** es igual a **_arrIn2[j]_**, así se podrá saber si son comunes o no. 

     → Si son **comunes**, se realiza un ciclo en el que se comprueba si el elemento común no se repite en **_arrOut_**. Si no está repetido, el tamaño 
       de **_arrOut_** se aumenta y se agrega el elemento común a este. 

     → Si **no son comunes** no sucede nada y el ciclo continua.

Cuando ya se realizan todos los ciclos, en **_arrOut->size_** se pone el tamaño correcto y asimismo se reserva el espacio de memoria correcto para **_arrOut_**. Como ya se había reservado un espacio, se cambia el nuevo espacio de la memoria con **_realloc_**.
