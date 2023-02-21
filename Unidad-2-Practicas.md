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
