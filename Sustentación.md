## Sustentación: Examen 1- Segunda Unidad. 
### getArray() 

1. Primero lo que se hace es se lee el tamaño arreglo con la función fgets, lee los caracteres ingresados en el teclado y luego evalúa que los caracteres ingresados no sean nulos. A fgets le pase la dirección del arreglo donde se van a ingresar los caracteres que en este caso es números, la cantidad de caracteres (40) y la fuente (el input) es decir el teclado. 

2. Luego tomamos los caracteres y los convertimos a números enteros con la función sscanf.(para esto hay que ingresarle por parámetro la cadena de caracteres a convertir (números), luego el formato en el cual la vamos a convertir, en este caso queremos que sean enteros por lo que se coloca %d, y por último la dirección de memoria donde termina la conversión (&parr->size)  

3. Luego pasamos el tamaño del arreglo al heap con la función de malloc. Esta función nos permite reservar un número size de bytes. parr->pdata = malloc(sizeof(int)*parr->size) En este caso en la dirección donde están los elementos del arreglo (parr->pdata) reservamos el tamaño del arreglo especificando que es de tipo entero en el contenido del valor correspondiente al tamaño del arreglo(*parr->size). 

4.  Recorremos el arreglo de enteros y leemos los elementos del arreglo con la función fgets de la misma manera que el primer paso, para que lea los caracteres ingresados en el teclado y luego evalúa que los caracteres ingresados no sean nulos. 

5. Por último, nuevamente tomamos los caracteres y los convertimos a números enteros con la función sscanf.(para esto hay que ingresarle por parámetro la cadena de caracteres a convertir (números), luego el formato en el cual la vamos a convertir, en este caso queremos que sean enteros por lo que se coloca %d, y por último la dirección de memoria donde termina la conversión que en este caso es (parr->pdata+i)  ya que la idea es que vaya ingresado sucesivamente los elementos del arreglo según vaya aumentando i mientas se recorre el arreglo. 

### arrayCommon()
arrayCommon() 

1. Primero recorremos los dos arreglos que vamos a comparar y que nos pasaron por parámetro (arrIn1 y arrIn2). 

2. Creamos un condicional que compare los elementos de cada arreglo entre si, (arrIn1->pdata[i]== arrIn2->pdata[j]) lo que buscamos en encontrar los elementos que sean comunes en los dos arreglos. Si este condicional se cumple, es decir, si se encuentra un elemento en común, este mismo elemento se va a almacenar en una variable nueva que se declaró e inicializo por fuera del recorrido de los arreglos (for). Esta variable se llama elementoRepetido. ( elementoRepetido= arrIn1->pdata[i]); 

3. Estos elementos repetidos los vamos a ingresar en un nuevo arreglo llamado arregloSalida, pero antes de ingresar estos elementos debemos verificar que estos no se encuentren actualmente en el arreglo. Para esto creamos un contador que nos va a ayudar a obtener el tamaño del arreglo, ya que no sabemos exactamente cuántos números repetidos contienen los dos arreglos. 

4. Dentro del condicional del paso 2, recorremos el arrSalida hasta el contador, hacemos otro condicional que compare los elementos del arrSalida con el elemento repetido. Si estos son iguales es porque ya se encuentra ese elemento en el arreglo, si son diferentes es porque es no está en el arreglo aún. En el caso de que no esté la variable estaRepetido (que funciona como una especie de identificador(bool)) pasa a ser 1, sino sigue siendo cero. 

5. Los elementos que tengan la variable estaRepetido=1 son agregados al arreglo de arrSalida, una vez estos se agregan el contador aumenta, aumentado a su vez el tamaño del arreglo de arrSalida para que así se puedan guardar todos los números correspondientes que cumplan con estas condiciones. 

6. Luego, se establece que el tamaño del arreglo que nos pasan por parámetro (arrOur) es el contador, luego pasamos el tamaño del arreglo al heap con la función de malloc. 

7. Por último se recorre el arreglo (arrOut) y se accede al contenido de cada dirección donde se tienen los datos del arreglo para llenarlo con los elementos del arrSalida. 

