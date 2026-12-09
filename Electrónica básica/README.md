<p align="center">
<img width="738" height="294" alt="image" src="https://github.com/user-attachments/assets/d53cb0cd-3d6a-4684-9b61-2795d2621ed9" />

<p align="center">
Walther Curo De La Cruz-Dominio Público
</p>


## Resistencias Fijas
Las resistencias fijas son elementos electrónicos que sirven para controlar la cantidad de corriente eléctrica que pasa por un circuito. Su característica principal es que tienen un valor de resistencia que siempre es el mismo y no se puede modificar. Cuando la corriente pasa por ellas, parte de la energía se convierte en calor y también se produce una bajada de tensión. Si queremos cambiar el valor de una resistencia, tenemos que utilizar las resistencias variables, que veremos más adelante.
En su interior tienen una pequeña parte de cerámica que está cubierta por un material que dificulta el paso de la electricidad, como el carbono o algunos metales. Este material está unido a dos patillas, que son las que utilizamos para conectarla al circuito. Por fuera llevan una capa protectora de pintura o resina.
Debajo podemos ver cómo es una resistencia fija. Tiene dos patillas y varias líneas de colores que sirven para saber su valor.

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/0cf88c9a-2dfe-4af8-8d72-0fa4103cc3aa" />

Domo electra-Dominio Público


También podemos observar el símbolo que se utiliza para representarla en los esquemas eléctricos:

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/776c935e-c5d5-40b2-9c31-f3c8a5032e35" />

Lorenzo Manuel Latorre Martínez-Dominio Público


Estas resistencias no tienen polaridad, por lo que podemos colocarlas en cualquier sentido. Es decir, no importa qué patilla conectemos al positivo o al negativo, ya que funcionarán igualmente.
Su unidad de medida son los ohmios (Ω), que indican la resistencia que ofrece un componente al paso de la corriente. Para saber el valor de cada resistencia tenemos que mirar las bandas de colores que tiene dibujadas. Cada color corresponde a un número o una cantidad diferente.
Para poder identificar los valores existe una tabla con todos los colores y sus respectivos números. También aparece la tolerancia, que explicaré más adelante. Podemos verla en la siguiente imagen:

<p align="center">
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/98798901-700b-4ce4-a619-4f5797bba6f6" />
</p>

<p align="center">
Alejandro Reyes Delgado-Dominio Público
</p>


Normalmente, las resistencias fijas tienen cuatro bandas de colores, aunque algunas pueden tener cinco. Cada una tiene una función distinta:
· 1.ª banda: Indica el primer número del valor de la resistencia.

· 2.ª banda: Indica el segundo número.

· 3.ª banda: En las resistencias de cuatro bandas sirve para indicar el multiplicador, es decir, los ceros que hay que añadir al número. En las de cinco bandas, indica el tercer número del valor.

· 4.ª banda: En las resistencias de cuatro bandas señala la tolerancia, que es el margen de error que puede tener la resistencia. En las de cinco bandas indica el multiplicador.

· 5.ª banda: Solo aparece cuando la resistencia tiene cinco bandas y sirve para indicar la tolerancia.

Después de que Antonio nos explicara todo esto, nos dio una resistencia a cada uno para que calculáramos su valor y después comprobáramos si cumplía con su tolerancia.
La resistencia que me tocó tenía las siguientes bandas de colores: *`ROJO - ROJO - MARRÓN - DORADO`*
Para averiguar su valor tenemos que utilizar la tabla de colores. La primera banda es roja y corresponde al número 2. La segunda también es roja, por lo que representa otro 2. La tercera es marrón, que indica que tenemos que multiplicar por 10. Por último, la cuarta banda es dorada y nos indica que la tolerancia es del ±5%.

Por lo tanto, el valor de la resistencia debería ser de 220 Ω.

Después de calcularlo, utilicé el polímetro para medirla y el resultado fue de 218 Ω. Para saber si ese resultado es correcto, tenemos que calcular cuánto es el 5% de 220. La operación que hay que hacer es la siguiente:

*5% de X = (X × 5) / 100*

Aplicándolo a mi resistencia:

`(220 × 5) / 100 = 11 Ω`

Esto quiere decir que la resistencia puede tener una diferencia de hasta 11 ohmios respecto a su valor inicial, tanto por arriba como por abajo. Por eso, el valor mínimo que podría tener sería de 209 Ω y el máximo de 231 Ω.
Como al medirla obtuve 218 Ω, podemos ver que está dentro de esos valores. Por tanto, la resistencia funciona correctamente y cumple con su tolerancia del 5%.
Cuando representamos un circuito eléctrico en papel o en un programa de ordenador, cada componente tiene un símbolo para poder reconocerlo. 
Hay diferentes tipos de resistencias fijas. Se pueden clasificar dependiendo del material con el que están fabricadas o de su forma y manera de colocarse.

Según el material con el que están fabricadas:

- De película de carbono.

- De película metálica.

- De óxido metálico.

- De hilo bobinado.

- De película gruesa o delgada.

- De composición de carbono.

Según su forma y montaje:

- Axiales: Son las que hemos utilizado en clase. Tienen una patilla a cada lado.

- SMD: Son resistencias muy pequeñas que se colocan directamente sobre las placas electrónicas y se sueldan a ellas. Suelen tener unos números encima para conocer su valor.

- Redes de resistencias: Están formadas por varias resistencias dentro de una misma pieza. Así se consigue ahorrar espacio en los circuitos.

Las resistencias fijas se utilizan para muchas cosas dentro de la electrónica. De todas ellas, las dos aplicaciones que más hemos trabajado son la protección de componentes y los divisores de tensión.
La protección de componentes consiste en colocar una resistencia para reducir o controlar la corriente que pasa por un elemento. Así evitamos que le llegue demasiada corriente y pueda estropearse o dejar de funcionar.
Por otro lado, los divisores de tensión se consiguen conectando varias resistencias en serie. Su función es conseguir una tensión más pequeña a partir de otra mayor. Esto es útil cuando tenemos un componente que necesita menos voltaje del que proporciona la fuente de alimentación.
## Resistencias Variables (potenciómetros, NTC, PTC y LDR).
Las resistencias variables, como su propio nombre indica, son componentes electrónicos cuyo valor de resistencia se puede modificar. Dependiendo del tipo que sean, pueden cambiar su resistencia de distintas maneras, ya sea manualmente o por algún factor externo. Existen varios tipos y cada uno funciona de una forma diferente. A continuación, veremos cuáles son:
### Potenciómetro
Un potenciómetro es un tipo de resistencia variable que tiene tres terminales y permite cambiar su resistencia manualmente. Para hacerlo, podemos girar una pequeña rueda o eje, o mover una palanca, dependiendo del modelo.
Por dentro tiene una pista de material resistivo, parecida a la que hemos visto en las resistencias fijas. Los dos extremos de esta pista están conectados a los terminales 1 y 3, por lo que entre ellos siempre hay un valor de resistencia constante. El tercer terminal, que es el número 2, está conectado a una pieza metálica móvil llamada cursor.
Cuando giramos el eje o movemos la palanca, el cursor se desplaza por la pista resistiva y divide la resistencia en dos partes. De esta manera, una parte va disminuyendo su resistencia mientras que la otra va aumentando. Cuanto más cerca esté el cursor de uno de los extremos, menor será la resistencia de ese tramo y mayor la del otro.
Aunque los dos tramos tengan valores diferentes, si sumamos sus resistencias siempre obtendremos el valor total del potenciómetro, ya que este no cambia, solo se modifica la proporción de cada parte.
Los potenciómetros se utilizan principalmente para controlar el volumen y el tono de los equipos de música. También sirven para modificar valores en placas electrónicas como Arduino o ESP32 y para ajustar o calibrar algunos aparatos electrónicos que utilizamos habitualmente.

Debajo podemos ver una imagen de un potenciómetro, este es uno de los que tenemos en el instituto, junto con su símbolo eléctrico, que es el que se utiliza para representarlo en los esquemas de los circuitos:

<img width="250" height="300" alt="image" src="https://github.com/user-attachments/assets/6daec0e6-49cb-4440-a1ef-88049e31e295" />

Microlog-Dominio Público


### NTC

### PTC

### LDR
Hemos hecho una medición de un LDR tanto en la ventana, donde hay luz ambiental y en  una esquina de la clase donde no hay tanta luz y es mas oscuro. Las mediciones han sido: 890Ω en la ventana; y 6730Ω en la esquina de la clase que es más oscura.
## Condensadores



## Diodos

## LED
EL profesor nos puso un reto/actividad, que consistía en calcular el voltaje de la fuente de alimentación necesario para poder hacer funcionar un Diodo LED. A cada uno le dio un LED distinto, a mí me tocó el LED amarillo, cuyo voltaje es de 2V y su intensidad se 0,015 mA(miliamperios), lo equivalente a 15 A(amperios). Este LED está conectado a una resistencia de 220 ohmios con una tolerancia de ±5%.

El cálculo para resolver esta actividad es el siguiente:

*Resistencia=(Voltajefuente-VoltajeLED)/IntensidadLED*

Si reemplazamos los valores, la operación quedaría tal que así:

*220Ω=(Vfuente-2V)/0'015A*

`220Ω=(Vfuente-2V)/0'015A ; 220Ω*0'015A+2V=Vfuente ; 5,3=Vfuente`
## Transistores
Un transistor es un

<img width="118" height="193" alt="image" src="https://github.com/user-attachments/assets/1a627221-254f-4679-b525-d99daf634b8a" />

Código BC239;C8945. Con una ganancia de 845. Su distribución es NPN(No penetra) con colectorC emisorE baseB
## Relés
<img width="1512" height="435" alt="image" src="https://github.com/user-attachments/assets/c7d2b9c1-fd34-41ed-825b-1635a86bd3ef" />

