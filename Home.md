Welcome to the twQ103_1920-twq103-fast-eats wiki!

Hemos realizado un programa,FastEats,en el que nuestro objetivo es realizar una aplicación similar a las ya existentes (por ejemplo: UberEats), en la cual el usuario quiere utilizar nuestros servicios, pedir comida al restaurante que más desee y una vez realizado el pedido se le enviaría a su domicilio, ese es el objetivo de la aplicación acceder comida de forma rápida y de una gran variedad de restaurantes a cada usuario directamente a su domicilio, el usuario solo tendrá que introducir los datos correspondientes(la forma de pago, su domicilio...)y realizar el pedido, una vez realizado, este se le enviará a su domicilio de forma rápida y segura, además la intención de la aplicación es que pueda realizar un pedido de la forma mas fácil posible.

Le explicaremos mejor el programa a continuación: 

En primer lugar, **cómo hemos realizado el código** para que realizase lo que nosotros queríamos:
En primer lugar hemos utilizado la librería <stdio.h>, después hasta la línea 40 hemos realizado un struct por cada menú que queremos mostrar al usuario para que elija (tipos, restaurantes,menús de comida, opciones y complementos), os mostramos uno de ellos (el struct de los restaurantes por ejemplo) 
```
typedef struct {
   int tipo;
   int id;
   char nombreRestaurante[20];
} eRestaurante;

```
De la línea 42 a la 57 están las 5 funciones correspondientes leerTipo, leerRestaurante, leerMenu, leerOpcion, leerComplemento , estos abren cada uno de los ficheros y los pone en un array (todos los ficheros son de lectura excepto el de pedidos) 
```
int leerTipo(eTipo tipos[]);
int leerRestaurante(eRestaurante restaurantes[]);
int leerMenu(eMenu menus[]);
int leerOpcion(eOpcion opciones[]);
int leerComplemento(eComplemento complementos[]);
FILE *archivoPedido;

```
Luego, hemos abierto un 'main' hasta la línea 105, y dentro del main en esta parte del código es donde se le pedirá al usuario los datos, se le dará a elegir la forma de pago, el tipo de comida que desea, el restaurante que desee etc. es decir, el usuario realizará su pedido. 

Dentro de este habrá tres 'do while' uno dentro del otro para que el usuario pueda pueda seguir eligiendo cosas de un mismo restaurante o de un mismo menú etc. 
(Un ejemplo de ello)
```
do {
        printf("1.- Efectivo\n");
        printf("2.- Tarjeta\n");
        printf(" Opcion: ");
        scanf("%d", &formaPago);
    } while (formaPago != 1 && formaPago != 2);

```
La primera opción que nos dará para realizar nuestro pedido será elegir el tipo de comida que desea pedir (rápida, italiana, chino...), recorre el array que sacó del fichero en leerTipo y los muestra por pantalla para que el usuario elija uno de ellos, en cuanto elijes uno te lo imprime en el fichero 'pedidos' que es donde se va quedando guardado todo lo que introduce el usuario, ahí quedará registrado el pedido que se realice, luego, en el fichero de restaurantes  te dice a que tipo corresponde cada restaurante y según el tipo que hayas seleccionado te muestra esos determinado restaurantes, y así realizaría lo mismo para mostrarle el menú y luego para la opción y el complemento es una función aparte,  pueden o no tener esas dos cosas, así que aparte te revisa si tiene estos complementos y en el caso de tenerlos los muestra.También hemos utilizado el condicional (if else) para las opciones:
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

Como en nuestro caso hemos utilizado **ficheros**, explicaremos un poco estos, la utilidad de todos excepto el de pedidos, es leer (son ficheros de lectura) la información que llevan dentro, sobre los tipos de comida, los restaurantes, los menús...y el de pedidos es para guardar la información que va recogiendo el programa sobre el pedido que va realizando el usuario. El separador es el espaciado, la coma separa cada propiedad, tipos tiene el id del tipo al que pertenece, el id del restaurante y el nombre del restaurante, para así de esa manera saber que restaurante corresponde con cada tipo, menús tiene el id igualmente para saber el nombre del menú, a que restaurante pertenece el menú, el precio, si tiene complemento y cuantos complementos tiene. Complemento tiene también el id del restaurante para saber a que restaurante pertenece, el id del complemento, (osea, el primer, segundo, tercer complemento en caso de que pueda seleccionar varios), la id del nombre del complemento y el id del grupo de opciones que le corresponde (que serían grande, pequeño...).
Y por último opción, que tiene el id del restaurante, el id del menú, el id de la opción y el precio de la opción, y su nombre. Todo lo del id es para poder saber que 'cosa' nos va a salir cuando elija el usuario esa 'cosa', eso es la estructura.

A continuación, haremos una breve **guía de utilización de nuestro programa**, un tutorial para explicar al usuario como utilizar este programa, mostrando lo que aparece por consola paso a paso: 
1. El programa (la aplicación) te da la bienvenida y te pedirá introducir su nombre, a continuación su número de teléfono, y después la dirección de su domicilio.
![](https://github.com/aigora/twQ103_1920-twq103-fast-eats/blob/master/images/1.jpg)
2. Seguidamente le pedirá que indique la forma en la que va a realizar el pago (1.efectivo, 2.tarjeta)
![](https://github.com/aigora/twQ103_1920-twq103-fast-eats/blob/master/images/2.jpg)
3. Ya entraríamos en el menú en el cual inicialmente nos aparece el tipo de comida que queremos pedir (el programa nos dirá "nombre que hayas introducido en el paso anterior" cual es la opción mas apetecible para hoy(1.rápida,2.italiana,3.china y también nos daría la opción de 0.salir y guardar pedido que en este caso nos serviría para salir sin realizar ningún pedido y ahí terminaría el programa)
4. En el caso de seleccionar una de las opciones de uno de nuestros tipos de restaurantes,nos aparecerá otro menú con la variedad de restaurantes que podemos elegir,(en el caso de comida rápida: Burguer king, Mc'donadls..., en el caso de italiana: Tagliatelle...) elegirías al restaurante del cual quisieras pedir comida.
5. Entonces seguidamente nos aparecería lo que podría pedir de ese determinado restaurante elegido,puede haber platos sueltos en los que viene seguidamente su precio porque dentro de ellos no hay ninguna opción más (no tienen complementos...)entonces en ese caso le dirá "su pedido esta realizado, muchas gracias. Desea algo más? y le volverá a mostrar el menú del restaurante elegido por si quisiera pedir alguna cosa más, en el caso de que no lo desee, darás a la opción 0 para que regrese al menú de inicio en el que le dará la opción de salir y guardar su pedido, ESTA SERÁ LA MANERA DE SALIR DE LA APLICACIÓN Y QUE SE GUARDE EL PEDIDO REALIZADO SIEMPRE.
Pero, en el caso de elegir la opción de un menú (que incluiría complemento y bebida), por ello dentro de él aparecerán varios suplementos, primero el tamaño del menú (grande, mediano, pequeño) seguido del precio de cada uno de ellos(grande 4.00€...), a continuación le volverá a salir la opción de elegir otro menú del mismo, si quiere 2 menús continúe seleccionando la opción que quiere y sino de a volver al menú anterior, entonces ya le aparecerán los complementos de ese menú (le dará a elegir la bebida) y seguidamente a elegir (patatas o ensalada),entonces ya estaría completado el menú deseado y te lo dirá seguidamente de decirle si desea algo más y te volverá a mostrar los menús de ese restaurante, en el caso de que quiera seguir pidiendo algo más de ese restaurante seleccione el menú, en el caso de que desee pedir algo más pero no sea de ese restaurante, vuelva al menú anterior (opción 0) hasta que encuentre lo que busca, si ya ha finalizado su pedido completamente, realice lo dicho anteriormente, vuelva atrás dando a la opción 0 de volver al menú anterior hasta llegar al inicial y ahí tendrá la opción de salir y que se guarde su pedido.

![](https://github.com/aigora/twQ103_1920-twq103-fast-eats/blob/master/images/3.jpg)
Aquí ya habríamos terminado de realizar nuestro pedido en el Burguer king, el menu king ahorro, grande, con coca-cola y patatas.

Y como ya no queremos pedir nada más...
![](https://github.com/aigora/twQ103_1920-twq103-fast-eats/blob/master/images/4.jpg)

Todo este ejemplo me he basado en el ejemplo de comida rápida del Burguer king, en el caso de comida italiana, el Tagliatelle, puede elegir un plato de pasto entonces en ese caso los complementos que le darán a elegir serán el tipo de pasta (tallarines, spaguetti etc.), y el tipo de salsa (carbonara etc.). Y así con cada uno de nuestros restaurantes y de las diferentes opciones a elegir, algunas de las opciones tendrán complementos como los mencionados anteriormente y otros no.
Estos son ejemplos paro que puedan ver cómo funcionaría nuestro programa, esperamos que con esta explicación logren entender su programación, su funcionamiento y su utilización/objetivos.

 