## Sustentación: Examen 1- Segunda Unidad. 
### getArray() 

1. Primero lo que se hace es se lee el tamaño arreglo con la función fgets, lee los caracteres ingresados en el teclado y luego evalúa que los caracteres ingresados no sean nulos. A fgets le pase la dirección del arreglo donde se van a ingresar los caracteres que en este caso es números, la cantidad de caracteres (40) y la fuente (el input) es decir el teclado. 

2. Luego tomamos los caracteres y los convertimos a números enteros con la función sscanf.(para esto hay que ingresarle por parámetro la cadena de caracteres a convertir (números), luego el formato en el cual la vamos a convertir, en este caso queremos que sean enteros por lo que se coloca %d, y por último la dirección de memoria donde termina la conversión (&parr->size)  

3. Luego pasamos el tamaño del arreglo al heap con la función de malloc. Esta función nos permite reservar un número size de bytes. parr->pdata = malloc(sizeof(int)*parr->size) En este caso en la dirección donde están los elementos del arreglo (parr->pdata) reservamos el tamaño del arreglo especificando que es de tipo entero en el contenido del valor correspondiente al tamaño del arreglo(*parr->size). 

4.  Recorremos el arreglo de enteros y leemos los elementos del arreglo con la función fgets de la misma manera que el primer paso, para que lea los caracteres ingresados en el teclado y luego evalúa que los caracteres ingresados no sean nulos. 

5. Por último, nuevamente tomamos los caracteres y los convertimos a números enteros con la función sscanf.(para esto hay que ingresarle por parámetro la cadena de caracteres a convertir (números), luego el formato en el cual la vamos a convertir, en este caso queremos que sean enteros por lo que se coloca %d, y por último la dirección de memoria donde termina la conversión que en este caso es (parr->pdata+i)  ya que la idea es que vaya ingresado sucesivamente los elementos del arreglo según vaya aumentando i mientas se recorre el arreglo. 

### arrayCommon()


