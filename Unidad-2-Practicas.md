> # Practica 2.

## Resumen. 
En esta practica implementamos un programa en ensamblador que imprima un mensaje en la terminal de Linux, así como una descripción detallada de cada una de las instrucciones que se están utilizando como el uso de los diferentes registros.

## Objetivo.
Programa "Hola Mundo" en ensamblador.

## Introducción.
El lenguaje ensamblador es un lenguaje de nivel bajo, que está cerca de ser comprendido al mismo tiempo por el programador o desarrollador de software y las computadoras. Estas últimas emplean lenguaje binario para llevar a cabo cada proceso, mientras que los programadores utilizan lenguajes de programación de niveles alto o intermedio. 

## Metodología.
Lo primero que debemos hacer es el código en Visual Code que instalamos la practica anterior, creamos un nuevo archivo con extensión .asm y ponemos el siguiente código:

![image](https://user-images.githubusercontent.com/124944990/220251780-58c21f41-1121-4552-8d88-8bc61ac5ba2a.png)

### Donde:
* mov: Transfiere datos entre registros de procesador o registro y memoria.
* eax: Se emplea como acumulador en instrucciones lógico-aritméticas y las relacionadas con las transferencias entre la memoria y la CPU.
* ebx: Contiene la base de la dirección donde empieza una estructura datos, bien sea un array, una pila...
* ecx: Es habitual utilizarlo como contador en instrucciones que contengan iteraciones, es decir, que se repitan distintas veces,
* edx: se utiliza como apoyo al EAX. Si por ejemplo el valor del producto no cabe en EAX se agranda con este registro. También para operaciones de E/S, posiciones de E/S que van periféricos o vienen de periféricos.
* int: Indica al procesador que se quiere realizar una interrupción del sistema.
* 0x80: Es un numero hexadecimal que indica que se quiere realizar una llamada al sistema.

Ahora para poder compilar el código que acabamos de hacer debemos de primero ejecutar el siguiente código dentro de la terminal.

![image](https://user-images.githubusercontent.com/124944990/220255195-7bbddf64-ece8-4b65-a912-409d3993141d.png)

### Donde:
* "-f” especifica el formato del archivo objeto que se generara. 
* “elf64” dice que el formato será un archivo para sistemas de 64 bits.

Nota: si llegas a tener algún error en el código aquí es donde el compilador te dirá tus errores y en que líneas se encuentran.

Después tenemos que ejecutar este código:

![image](https://user-images.githubusercontent.com/124944990/220255589-52453518-08e7-4ad2-91d2-f15a196576e8.png)

### Donde:
* “ld” utiliza un enlazador que enlaza objetos y bibliotecas para crear un archivo ejecutable. En nuestro caso tenemos que “ld” enlazara el archivo objeto “main.o” y creara un archivo ejecutable llamado main.

Ahora solo quedaría ejecutarlo utilizando lo siguiente:

![image](https://user-images.githubusercontent.com/124944990/220256464-802e7af2-0cdd-4775-88e8-f55e897b1d06.png)

## Resultados.
Si todo lo hemos hecho correctamente nos mostrara nuestro "Hola Mundo" en la terminal.
![image](https://user-images.githubusercontent.com/124944990/220256873-f85554f7-6608-4380-b7a7-e63d4b03a728.png)

## Análisis.
La practica es bastante sencilla en si, creo que en donde mas me llegue a trabar fue con el tema de los registros y para que servían cada uno por suerte existe bastante información en internet con la cual me apoye para poderlos comprender mejor.

## Conclusión.
En conclusión podemos decir que el lenguaje ensamblador es mas que un tipo de lenguaje de bajo nivel en el cual es empleado para crear programas informáticos. Este lenguaje es creado a base de instrucciones para intentar sustituir al lenguaje maquina por uno similar utilizado por el hombre. La importancia de este es que en el se pueden hacer cualquier tipo de programas que en otros lenguajes de alto nivel no, al igual que ocupan menos espacio en la memoria.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 3.

## Resumen.

Veremos operaciones en este caso una suma de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

## Obejetivo.

El objetivo de esta practica es seguir conociendo el lenguaje ensamblador, realizar una suma de dos números y explicar el procedimiento.

## Introducción. 

En esta práctica, presentaremos un código en ensamblador para sumar dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la operación de suma.

## Metodología. 

![image](https://user-images.githubusercontent.com/124944990/225808486-c193a57a-787d-422f-9c6e-6424cb7bd402.png)

Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/124944990/225808586-fd5ab575-06ec-4d39-96b2-7b7f6a4b29db.png)

Se crear el archivo y se ejecuta.

## Resultados. 

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/124944990/225808644-703211c1-0c3b-4535-9678-bf116b5c4d49.png)

## Análisis. 

La práctica finalizo correctamente. Como resultado, obtenemos la suma de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 4.

## Resumen. 

Veremos operaciones en este caso una resta de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

## Objetivo. 

El objetivo de esta práctica es seguir conociendo el lenguaje ensamblador, realizar una resta de dos números y explicar el procedimiento.

## Introducción. 

En esta práctica, presentaremos un código en ensamblador para restar dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la operación de resta.

## Metodología. 

![image](https://user-images.githubusercontent.com/124944990/225809307-e23b8b6e-8cbc-4b90-9e64-69ea1f7dec7f.png)

Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/124944990/225809831-aaa16dde-44e7-4876-86c8-54b3c6184d5d.png)

Se crear el archivo y se ejecuta.

## Resultados.

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/124944990/225809892-767519e8-7f6f-4ae5-bcf9-bfe8aa1ae668.png)

## Análisis. 

La práctica finalizo correctamente. Como resultado, obtenemos la resta de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código.

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 5.

## Resumen. 

Veremos operaciones en este caso una multiplicación de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

## Objetivo. 

El objetivo de esta práctica es seguir conociendo el lenguaje ensamblador, realizar una multiplicación de dos números y explicar el procedimiento.

## Introducción. 

En esta práctica, presentaremos un código en ensamblador para multiplicar dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la multiplicación.

## Metodología.

![image](https://user-images.githubusercontent.com/124944990/225811070-e2cf53d7-3ef0-4014-beea-324bda28d71e.png)

Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/124944990/225811129-a85d33a2-9a44-41fd-9efb-e1d10902c73c.png)

Se crear el archivo y se ejecuta.

## Resultados.

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/124944990/225811167-eb632f8e-6d66-4342-84b5-1826831915a7.png)

## Análisis. 

La práctica finalizo correctamente. Como resultado, obtenemos la multiplicación de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 6.

## Resumen.

Veremos operaciones en este caso una división de valores convirtiendo a ASCII y que se muestre cuento el valor sea mayor a 10.

## Objetivo.

El objetivo de esta práctica es seguir conociendo el lenguaje ensamblador, realizar una división de dos números y explicar el procedimiento.

## Introducción. 

En esta práctica, presentaremos un código en ensamblador para dividir dos números. Este código utiliza las instrucciones específicas de la arquitectura de la computadora para realizar la división.

## Metodología. 

![image](https://user-images.githubusercontent.com/124944990/225811742-4fe26829-4688-4693-be1e-7c188da8c762.png)

Se puede observar el código terminado y explicado línea por línea.

![image](https://user-images.githubusercontent.com/124944990/225811803-de66783a-88f2-4ca4-8b81-907ee983d319.png)

Se crear el archivo y se ejecuta.

## Resultados.

Como resultado podemos observar que al ejecutar el programa se ejecuta correctamente.

![image](https://user-images.githubusercontent.com/124944990/225811857-7b2d6b0b-64cc-44af-95a2-000a320ac710.png)

## Análisis. 

La práctica finalizo correctamente. Como resultado, obtenemos la división de estos números en la consola, por lo que sabemos que hemos hecho un buen trabajo al crear nuestro código.

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 7.

## Resumen.

Esta práctica describe el procedimiento para crear un programa en ensamblador para desplazar un conjunto de datos hacia la izquierda. Se utilizo el comando shl para el desplazamiento hacia la izquierda.

## Objetivo.

El objetivo de esta práctica es explicar el proceso de cómo crear un programa en ensamblador para realizar un desplazamiento de conjuntos de datos hacia la izquierda.

## Introducción. 

El desplazamiento a la izquierda es una operación común en la programación de microcontroladores. Es una técnica que se utiliza para mover bits en una dirección determinada en la memoria.

## Metodología. 

![image](https://user-images.githubusercontent.com/124944990/225812612-91325058-e0ca-4df5-ac52-1d91e97c4cb7.png)

Se observa el código finalizado.

![image](https://user-images.githubusercontent.com/124944990/225812664-ee533c3b-8007-40f8-9160-f883e1cf5747.png)

Se crea el archivo y se ejecuta.

## Resultados.

Al ejecutar correctamente el comando podemos observar que se ejecuta correctamente el código.

![image](https://user-images.githubusercontent.com/124944990/225812707-d3ada588-3a7b-464a-a949-cbd41330dcae.png)

## Análisis. 

El análisis de los resultados mostró que el programa funciona correctamente y cumple con los requisitos establecidos.

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 8.

## Resumen.

En esta práctica hacemos uso del comando shr para realizar un desplazamiento hacia la derecha y así poder visualizar la impresión en consola.

## Objetivo.

El objetivo de esta practica es entender y comprender el funcionamiento de las operaciones de desplazamiento en lenguaje ensamblador para obtener valores con el comando shr.

## Introducción. 

El comando shr en Ensamblador es una instrucción que realiza un desplazamiento lógico hacia la derecha de los bits de un operando. Esto significa que los bits se mueven una cierta cantidad de posiciones hacia la derecha, y los bits menos significativos se pierden mientras que los más significativos se rellenan con ceros. El comando shr puede ser útil para realizar operaciones aritméticas como multiplicaciones o divisiones por potencias de dos. Para comprender un poco mejor lo mencionado, en esta práctica vamos a hacer un programa en Ensamblador que desplace los bits hacia la derecha haciendo uso de un operando a desplazar y nuestro contador.

Metodología. 

![image](https://user-images.githubusercontent.com/124944990/225813104-afcd4da2-d85b-4123-a066-fc08f9e3009d.png)

Observamos el código terminado.

![image](https://user-images.githubusercontent.com/124944990/225813284-3f986b52-d1b3-4381-ba74-28398c03c7ca.png)

Se crea el código y se ejecuta.

## Resultados.

Al ejecutar el comando correctamente se observa que se ejecuta a la perfección.

![image](https://user-images.githubusercontent.com/124944990/225813335-ffc0b9e4-0c55-4cac-82df-02283deeac3d.png)

## Análisis. 

El análisis de esta práctica mostró que el programa funciona correctamente.

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 9.

## Resumen.

En esta práctica se hará uso del comando rol para realizar una rotación a la izquierda y así poder imprimir en consola.

## Objetivo.

El objetivo de esta practica en seguir conociendo el funcionamiento del lenguaje ensamblador.

## Introducción. 

El comando rol es una instrucción que realiza un desplazamiento rotatorio hacia la izquierda de los bits de un operador. Esto significa que los bits se mueven una cierta cantidad de posiciones hacia la izquierda, y el bit más significativo se desplaza al flag C y al bit menos significativo del operando.

## Metodología. 

### Section .data

Definimos las variables a utilizar para la ejecución de este programa. En este caso solo definimos nuestras variables para realizar un salto de línea.

### Section .bss

Definimos la variable resultada. AL definirla en esta sección almacenamos un byte en memoria para el almacenamiento de la variable.

### Section .text

Definimos el punto de entrada al programa e iniciamos la ejecución. Con la instrucción mov bl, 128 movemos el numero 128 al registro BL. Acto seguido, con la instrucción rol bl, 1 realizamos una rotación circular a la izquierda en dicho registro. Después, sumamos 48 al registro bl después de realizar la rotación para poder convertirlo al valor correcto de acuerdo con la tabla ASCII.

![image](https://user-images.githubusercontent.com/124944990/225813631-a6072224-f7ce-4ecf-abad-dfa938ae7b1b.png)

## Resultados.

Podemos observar como al ejecutar correctamente los comandos nos imprime el resultado satisfactoriamente.

![image](https://user-images.githubusercontent.com/124944990/225813959-e3c10db4-ec08-4da1-89de-c113cfa318be.png)

## Análisis. 

Se puede observar que la ejecución fue correcta y los resultados muy satisfactorios y así podemos decir que la práctica fue exitosa.

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador

> # Practica 10.

## Resumen.

En esta práctica se hará uso del comando ror para realizar una rotación a la derecha y así poder imprimir en consola.

## Objetivo.

El objetivo de esta práctica en seguir conociendo el funcionamiento del lenguaje ensamblador.

## Introducción. 

El comando ror es una instrucción que realiza un desplazamiento rotatorio hacia la derecha de los bits de un operador. Esto significa que los bits se mueven una cierta cantidad de posiciones hacia la derecha, y el bit más significativo se desplaza al flag C y al bit menos significativo del operando.

## Metodología. 

### Section .data

Definimos las variables a utilizar para la ejecución de este programa. En este caso solo definimos nuestras variables para realizar un salto de línea.

### Section .bss

Definimos la variable resultada. AL definirla en esta sección almacenamos un byte en memoria para el almacenamiento de la variable.

### Section .text

Definimos el punto de entrada al programa e iniciamos la ejecución. Con la instrucción mov bl, 128 movemos el numero 128 al registro BL. Acto seguido, con la instrucción rol bl, 1 realizamos una rotación circular a la izquierda en dicho registro. Después, sumamos 48 al registro bl después de realizar la rotación para poder convertirlo al valor correcto de acuerdo con la tabla ASCII.

![image](https://user-images.githubusercontent.com/124944990/225814367-682bc0ef-cdb1-4160-9052-55c53ffb1515.png)

## Resultados.

Podemos observar cómo al ejecutar correctamente los comandos nos imprime el resultado satisfactoriamente.

![image](https://user-images.githubusercontent.com/124944990/225814627-666c3347-1c30-4573-8463-90b7b7f342d4.png)

## Análisis.

Se puede observar que la ejecución fue correcta y los resultados muy satisfactorios y así podemos decir que la práctica fue exitosa.

## Conclusiones.

En conclusión podemos decir que cada vez vamos avanzando mas en una mejor comprensión del lenguaje ensamblador así como cada vez poder realizar ejercicios mas complejos a los anteriores.

## Referencias.

Marker, G. (2022, 12 noviembre). El lenguaje ensamblador. Tecnología + Informática. https://www.tecnologia-informatica.com/el-lenguaje-ensamblador/

Lenguaje Ensamblador: ¿Qué es y cómo funciona? (s. f.). https://open-bootcamp.com/aprender-programar/lenguaje-ensamblador
