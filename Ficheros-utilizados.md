El programa utiliza varios ficheros en su implementación:

1. "generacion_por_tecnologias_21_22_puntos.csv": Este es el fichero de entrada que contiene los datos de generación de energía. Se abre en modo lectura "rt" en la función `leerfichero()` y se cierra al finalizar la lectura.

2. Fichero de salida: El nombre y formato de este fichero se solicita al usuario en la función `crearfichero()`. Se abre en modo escritura y se utiliza para guardar los datos seleccionados por el usuario.

El formato de los ficheros utilizados es el siguiente:

- "generacion_por_tecnologias_21_22_puntos.csv": Es un archivo CSV que contiene los datos de generación de energía. Las primeras líneas contienen información descriptiva y los datos numéricos están organizados en filas y columnas.

En el fichero "generacion_por_tecnologias_21_22_puntos.csv":

1. Las primeras líneas contienen información descriptiva y no se almacenan en las estructuras de datos del programa.
2. La quinta línea del fichero contiene las fechas en formato "mes/año" separadas por comas. Estas fechas se almacenan en el vector de estructuras E[0].fecha
3. Las siguientes líneas contienen los datos numéricos de generación de energía por tipo de energía, también separados por comas. Estos datos se almacenan en la estructura `E[]`, donde cada elemento E[i] representa un tipo de energía distinto. El vector E[i].x contiene los valores numéricos de generación de energía para cada fecha.

El acceso a los datos contenidos en los ficheros se realiza utilizando la biblioteca estándar de C para manejo de archivos, `stdio.h`. Se utilizan las funciones fopen(), fgets(), fscanf(), fprintf(), fclose() para abrir, leer, escribir y cerrar los ficheros.

Leerfichero() se encarga de abrir el fichero "generacion_por_tecnologias_21_22_puntos.csv", lee los datos que hay dentro y los almacena en las estructuras de datos que le corresponden

En resumen, los ficheros utilizados por el programa son el fichero de entrada "generacion_por_tecnologias_21_22_puntos.csv" y el fichero de salida que especifica el usuario. Los datos contenidos en estos ficheros se leen y escriben utilizando las funciones. Los datos se almacenan en estructuras de datos en memoria para su posterior manipulación y visualización.