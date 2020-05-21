Welcome to the twQ103_1920-twq103-fast-eats wiki!

Hemos realizado un programa,FastEats,en el que nuestro objetivo era realizar una aplicación similar a las ya existentes (por ejemplo: UberEats), en la cual el usuario quiere utilizar nuestros servicios, pedir comida al restaurante que mas desee y una vez realizado el pedido se le enviará a su domicilio, ese es el objetivo de la aplicación acceder comida de forma rápida y de una gran variedad de restaurantes a cada usuario directamente a su domicilio, el usuario solo tendrá que introducir los datos correspondientes(la forma de pago, su domicilio...)y una vez realizado el pedido este se le enviará a su domicilio de forma rápida y segura, además la intención de la aplicación es que pueda realizar un pedido de la forma mas fácil posible.

Le explicaremos mejor el programa a continuación: 
En primer lugar, como hemos realizado el código para que realizase lo que nosotros queríamos:
En primer lugar hemos utilizado la librería <stdio.h>, después hasta la línea 40 hemos realizado un struct por cada menú que queremos mostrar al usuario para que elija (tipos, restaurantes,menús de comida, opciones y complementos), os mostramos uno de ellos (el struct de los restaurantes por ejemplo) 
```
typedef struct {
   int tipo;
   int id;
   char nombreRestaurante[20];
} eRestaurante;

```
De la línea 42 a la 57 están las 5 funciones correspondientes leerTipo, leerRestaurante, leerMenu, leerOpcion, leerComplemento , estos abren cada uno de los ficheros y los pone en un array (todos los ficheros son de lectura excepto el de pedidos) `FILE *archivoPedido;`
Luego, hemos abierto un main hasta la línea 105, y dentro del main en está parte del código es donde se le pedirá al usuario los datos, se le dará a elegir la forma de pago, el tipo de comida que desea, el restaurante que desee etc. es decir, el usuario realizará su pedido. 
Dentro de este habrá tres 'do while' uno dentro del otro para que el usuario pueda pueda seguir eligiendo cosas de un mismo restaurante o de un mismo menú etc. 
La primera opción que nos dará para realizar nuestro pedido será elegir el tipo de comida que desea pedir (rápida, italiana, chino...), recorre el array que sacó del fichero en leerTipo y los muestra por pantalla para que el usuario elija uno de ellos, en cuanto elijes uno te lo imprime en el fichero 'pedidos' que es donde se va quedando guardado todo lo que introduce el usuario, ahí quedará registrado el pedido que se realice, luego, en el fichero de restaurantes  te dice a que tipo corresponde cada restaurante y según el tipo que hayas seleccionado te muestra esos determinado restaurantes, y así realizaría lo mismo para mostrarte el menú y luego para la opción y el complemento es una función aparte pueden o no tener esas dos cosas, así que a parte te revisa si tiene estos complementos y en el caso de tenerlos los muestra.También hemos utilizado el condicional (if else) para las opciones:
```
  if (menu[j].restaurante == opcionRestaurante) {
                     if (posicionMenu == -1)
                        posicionMenu = j;
                     if (menu[j].precio == 0 )
                        printf("  %d.- %s", menu[j].id, menu[j].menu);
                     else
                        printf("  %d.- %s\tEuros %.2lf\n", menu[j].id,
                               menu[j].menu, menu[j].precio);

```
  
Y por último cuando ha terminado de realizar su pedido tendrá que dar a la opción de volver al menú anterior hasta que lleguemos a el menú principal (elegir el tipo de comida) en ese menú nos dará la opción de salir y guardar nuestro pedido, entonces ya estará realizado el pedido para su posterior entrega en su domicilio.

Como en nuestro caso hemos utilizado ficheros, explicaremos un poco estos, la utilidad de todos excepto el de pedidos, es leer (son ficheros de lectura) la información que llevan dentro sobre los tipos de comida, los restaurantes, los menús...y el de pedidos es para guardar la información que va recogiendo el programa sobre el pedido que va realizando el usuario. El separador es el espaciado, la coma separa cada propiedad, tipos tiene el id del tipo al que pertenece, el id del restaurante y el nombre del restaurante, para así de esa manera saber que restaurante corresponde con cada tipo, menús tiene el id igualmente para saber el nombre del menú, a que restaurante pertenece el menú, el precio, si tiene complemento y cuantos complementos tiene. Complemeto tiene también el id del restaurante para saber a que restaurante pertenece, el id del complemento, (osea, el primer, segundo, tercer complemento en caso de que pueda seleccionar varios), l id del nombre del complemento y el id del grupo de opciones que le corresponde (que serían grande, pequeño...).
Y por último opción, que tiene el id del restaurante, el id del menú, el id de la opción y el precio de la opción, y su nombre. Todo lo del id es para poder saber que 'cosa' nos va a salir cuando elija el usuario esa 'cosa', eso es la estructura.

A continuación, haremos una breve guía de utilización de nuestro programa, un tutorial para explicar al usuario como utilizar este programa, mostrando lo que aparece por consola paso a paso: 
1. El programa (la aplicación) te da la bienvenida y te pedirá introducir su nombre, a continuación su número de teléfono, y después la dirección de su domicilio.
![](https://github.com/aigora/twQ103_1920-twq103-fast-eats/blob/master/1.jpg)
2. 
 