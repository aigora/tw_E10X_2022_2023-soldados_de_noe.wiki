## Estructuración del programa
Nuestro programa en lenguaje C que trabaja con datos de generación de energía. A continuación, se explicará cómo se ha desarrollado el programa utilizando la estructura de código proporcionada y se describirán las funcionalidades implementadas y su propósito en el programa.

El programa se divide en varias funciones que se encargan de realizar tareas específicas.

1. menu(energia E[]): Esta función es la función principal que muestra el menú al usuario y llama a otras funciones según la opción seleccionada por el usuario. Recibe como parámetro un array de estructuras "energia". Su propósito es mostrar el menú y permitir al usuario elegir una opción para realizar diferentes operaciones en el programa, como buscar un dato concreto, crear una tabla, buscar estadísticas, crear un fichero o ordenar los valores.
    
Al ejecutar el programa, se mostrará un menú en la consola donde puedes seleccionar una de las opciones ingresando el número correspondiente. Dependiendo de la opción seleccionada, se llamará a la función asociada para realizar la operación correspondiente.

- Buscar dato concreto: Permite buscar un dato específico proporcionando una fecha y un tipo de energía. Luego muestra el valor correspondiente.

- Crear tabla: Muestra los datos de una fecha específica o todos los datos de un tipo de energía en forma de tabla.
 
- Buscar estadística: Realiza cálculos estadísticos en un intervalo de datos específico, como media, varianza y desviación estándar.

- Crear fichero: Permite crear un nuevo fichero con datos de un mes o un tipo de energía seleccionado por el usuario.

- Ordenar valores: Ordena los valores numéricos de mayor a menor.

- Salir: Finaliza la ejecución del programa.

 El menú principal quedaría así;
1. Menú principal:
```
Bienvenido/a al menu. Elige la opcion que desees:
1- Buscar dato concreto
2- Crear tabla
3- Buscar estadistica
4- Crear fichero
5- Ordenar valores
6- Salir
```
Si pulsamos 1 (Buscar dato concreto) tendríamos esto:
```
Selecciona una fecha:
01/2021 
02/2021 
03/2021 
04/2021 
05/2021
06/2021 
07/2021 
08/2021 
09/2021 
10/2021 
11/2021 
12/2021 
01/2022 
02/2022 
03/2022 
04/2022 
05/2022
06/2022 
07/2022 
08/2022 
09/2022 
10/2022 
11/2022 
12/2022 

Selecciona el tipo de energia:
1. Hidraulica
2. Turbinacion bombeo
3. Nuclear
4. Carbon
5. Fuel + Gas
6. Motores diesel
7. Turbina de gas
8. Turbina de vapo
9. Ciclo combinado
10. Hidroeolica
11. Eolica
12. Solar fotovoltaica
13. Solar termica
14. Otras renovables
15. Cogeneracion
16. Residuos no renovables
17. Residuos renovables
   
El dato es:
```
Si pulsamos 2 (Crear tabla) esto:
```
Seleccione que desea ver:
1- Todos los datos de una fecha
2- Todas las fechas de un dato
```
Y se mostraría la tabla pedida.

Si pulsamos 3 (Buscar estadistica):
```
Ingrese el índice inicial del intervalo:
Ingrese el índice final del intervalo:

Estadísticas para el intervalo [ , ]:
¿Qué estadística deseas calcular?
        1. Media
        2. Varianza
        3. Desviación estándar
        4. Calcular estadísticas para otro intervalo
        5. Salir
        Opción:
```
Si pulsamos 4 (Crear fichero):
```
Que quieres guardar?
1. Tipo de energia
2. Fecha

Introduzca el nombre del nuevo fichero:

Selecciona una fecha:
```
Se mostrarían todas las fechas.
```
Selecciona el tipo de energia que quieres guardar:
```
Se mostrarían todas las energías.
```
Los datos se han copiado correctamente al nuevo fichero.
```
Si pulsamos 5 (Ordenar valores):
```
Seleccione una opcion:
1- Ordenar una fecha
2- Ordenar un tipo de dato
```
Luego se mostrarían todas las fechas o todos los tipos de energía.
```
Seleccione si desea ordenar:
1- De mayor a menor
2- De menor a mayor
```
Y se mostrarían en pantalla los datos ordenados
### Comparación objetivos iniciales y finales.

Analizando el código se puede observar que estos objetivos se cumplen en gran medida. El programa lee los datos de generación de energía de un archivo CSV y los almacena en una estructura de datos llamada "energia".

El programa implementa un menú que permite al usuario seleccionar diferentes operaciones sobre los datos de generación de energía. Cada opción del menú llama a una función que realiza la operación utilizando los datos almacenados en la estructura.

El programa también proporciona una interfaz que es muy amigable para el usuario porque puede interactuar con los datos de generación de energía y realice análisis sobre ellos. Por ejemplo, la función "tabla" muestra los datos en formato de tabla, lo cual permite al que usa este programa tener una visión de sus datos más amable y que puede resultar más efectivo a los ojos.

En cuanto al manejo de un gran volumen de datos en un formato estructurado, el programa utiliza una estructura de datos para almacenar los datos de generación de energía, lo que facilita la organización y manipulación de los mismos.

En resumen, el programa cumple con los objetivos iniciales establecidos al leer los datos de generación de energía, implementar un menú con diversas operaciones y sobre todo facilitar el manejo de un de datos en un formato estructurado.
