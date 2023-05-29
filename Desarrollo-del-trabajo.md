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
02/2021 
02/2021 
02/2021 
 Selecciona el tipo de energia que quieres guardar:
   1. Hidraulica
   2. Turbinacion bombeo
   3. Nuclear
    printf("4. Carbon\n");
    printf("5. Fuel + Gas\n");
    printf("6. Motores diesel\n");
    printf("7. Turbina de gas\n");
    printf("8. Turbina de vapo\n");
    printf("9. Ciclo combinado\n");
    printf("10. Hidroeolica\n");
    printf("11. Eolica\n");
    printf("12. Solar fotovoltaica\n");
    printf("13. Solar termica\n");
    printf("14. Otran renovables\n");
    printf("15. Cogeneracion\n");
    printf("16. Residuos no renovables\n");
    printf("17. Residuos renovables\n");
    scanf("%d", &tipo);

// Comprobar el tipo de energia
    while(tipo < 1 || tipo > 17){
        printf("Seleccion no valida. Seleccione un numero indicado");
        scanf("%d", &tipo);

    }
    printf("El dato es: %.4f GWh\n",  E[tipo].x[fecha - 1]);

```
### Comparación objetivos iniciales y finales.

Analizando el código se puede observar que estos objetivos se cumplen en gran medida. El programa lee los datos de generación de energía de un archivo CSV y los almacena en una estructura de datos llamada "energia".

El programa implementa un menú que permite al usuario seleccionar diferentes operaciones sobre los datos de generación de energía. Cada opción del menú llama a una función que realiza la operación utilizando los datos almacenados en la estructura.

El programa también proporciona una interfaz que es muy amigable para el usuario porque puede interactuar con los datos de generación de energía y realice análisis sobre ellos. Por ejemplo, la función "tabla" muestra los datos en formato de tabla, lo cual permite al que usa este programa tener una visión de sus datos más amable y que puede resultar más efectivo a los ojos.

En cuanto al manejo de un gran volumen de datos en un formato estructurado, el programa utiliza una estructura de datos para almacenar los datos de generación de energía, lo que facilita la organización y manipulación de los mismos.

En resumen, el programa cumple con los objetivos iniciales establecidos al leer los datos de generación de energía, implementar un menú con diversas operaciones y sobre todo facilitar el manejo de un de datos en un formato estructurado.
