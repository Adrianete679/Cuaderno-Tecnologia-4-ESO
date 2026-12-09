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
Las resistencias NTC son un tipo de resistencia variable cuyo valor cambia dependiendo de la temperatura. Su principal característica es que, cuanto más aumenta la temperatura, menor es su resistencia. Por el contrario, cuando se enfrían, su resistencia aumenta. Tienen dos patillas y no cuentan con polaridad, por lo que se pueden conectar en cualquier sentido.
Están fabricadas con materiales semiconductores de tipo cerámico, que contienen diferentes óxidos metálicos, como níquel, manganeso, cobalto, hierro o cobre.
Su funcionamiento se basa en cómo afecta la temperatura a estos materiales. Cuando están frías, tienen pocos electrones libres que puedan transportar electricidad, por lo que su resistencia es bastante alta. Sin embargo, cuando aumenta la temperatura, la energía del calor permite que más electrones puedan moverse, haciendo que la corriente pase con mayor facilidad. Por este motivo, su resistencia disminuye bastante a medida que se calientan.
Estas resistencias tienen varios usos, aunque principalmente se utilizan para medir la temperatura, controlar la corriente eléctrica al encender algunos aparatos y compensar los cambios de temperatura dentro de determinados circuitos.
En este caso, no llegamos a realizar ninguna práctica con las resistencias NTC, ya que durante las clases nos centramos más en otros componentes que sí pudimos probar y medir.

A continuación podemos observar una imagen de una resistencia NTC y su símbolo eléctrico, que sirve para identificarla cuando aparece representada en un circuito:

<img width="100" height="400" alt="image" src="https://github.com/user-attachments/assets/46854fd6-116a-4ee2-ba01-b4466d8a40b4" />

Adrián Ordóñez Hernández-Dominio Público

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/d9dcfd41-6a5b-4690-b00a-063d722e4832" />

Tolopito-Dominio Público

Podemos encontrar diferentes modelos de resistencias NTC, que se clasifican principalmente según su forma y el uso que tienen:

- Según su forma y encapsulado: Pueden tener forma de disco, de pequeña perla recubierta de vidrio, ser de montaje superficial o estar protegidas dentro de una cubierta metálica o de plástico. También existen modelos que llevan un terminal con forma de ojal.

-Según su función: Se pueden utilizar para medir la temperatura o para limitar la corriente eléctrica, especialmente al encender ciertos dispositivos.

Las resistencias NTC tienen aplicaciones en muchos aparatos que utilizamos habitualmente y también en diferentes sectores. Algunos ejemplos son:

- Impresoras 3D: Se utilizan para controlar la temperatura del extrusor y de la base donde se imprime, evitando que se calienten demasiado o que no alcancen la temperatura necesaria.

- Dispositivos electrónicos y baterías: Ayudan a controlar la temperatura durante la carga de las baterías y a proteger las fuentes de alimentación.

- Electrodomésticos y climatización: Se encuentran en aparatos como calderas, termos, frigoríficos, aires acondicionados, cafeteras y lavadoras.

- Automóviles: Se utilizan para controlar la temperatura del motor y ayudar al funcionamiento del climatizador automático.

- Medicina e industria: También aparecen en termómetros digitales y en algunos circuitos industriales, donde sirven para controlar la temperatura y compensar sus cambios.

### PTC
Las resistencias PTC son otro tipo de resistencia variable que cambia su valor dependiendo de la temperatura. A diferencia de las NTC, estas aumentan su resistencia cuando la temperatura sube. Su función más importante es proteger los circuitos eléctricos, ya que cuando detectan demasiado calor o una corriente excesiva, aumentan mucho su resistencia y reducen el paso de electricidad. Por eso, algunos modelos funcionan de forma parecida a un fusible que puede volver a funcionar después de enfriarse.
Su funcionamiento es justo el contrario al de las resistencias NTC. Cuando están frías, dejan pasar la corriente con bastante facilidad porque tienen poca resistencia. Sin embargo, cuando se calientan, su resistencia aumenta y dificulta cada vez más el paso de la corriente.

Dependiendo del material con el que estén fabricadas, podemos encontrar distintos tipos:

- Poliméricas: Están fabricadas con un tipo de plástico que contiene pequeñas partículas de carbono. Cuando están frías, estas partículas están en contacto y permiten que pase la electricidad. Al calentarse, el plástico se expande y las partículas se separan, haciendo que aumente mucho la resistencia. Cuando vuelve a enfriarse, puede recuperar su funcionamiento normal.

- Cerámicas (titanato de bario): Están hechas de un material cerámico que cambia sus propiedades eléctricas al alcanzar una temperatura determinada, llamada temperatura de Curie. Cuando llegan a esa temperatura, su resistencia aumenta de forma muy brusca y limita el paso de la corriente.

- Lineales: Están fabricadas con materiales semiconductores, como el silicio. En este caso, la resistencia aumenta de una forma más progresiva según va subiendo la temperatura, en lugar de producirse un cambio tan repentino.

Aquí podemos ver una fotografía de una resistencia PTC y su símbolo eléctrico, que es el que se utiliza para representarla en los esquemas:

<img width="100" height="400" alt="image" src="https://github.com/user-attachments/assets/46854fd6-116a-4ee2-ba01-b4466d8a40b4" />

(Tiene la misma forma  que la NTC)

Adrián Ordóñez Hernández-Dominio Público

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/4acbf4df-a6f7-4d58-922d-2bdc5729fd51" />

Tolopito-Dominio Público

Como ya hemos explicado los diferentes tipos según su fabricación y funcionamiento, vamos a ver algunas de las aplicaciones más habituales de estas resistencias:

- Fusibles rearmables: Se utilizan para proteger puertos USB, placas electrónicas como Arduino o ESP32 y baterías. Si se produce un cortocircuito o pasa demasiada corriente, la resistencia aumenta y reduce el paso de electricidad para evitar daños. Cuando se enfría, puede volver a funcionar normalmente.

- Protección de motores: Ayudan a evitar problemas cuando los motores se calientan demasiado o trabajan en condiciones que pueden dañarlos.

- Calefactores autorregulables: Se utilizan en algunos sistemas de calefacción que regulan por sí mismos su temperatura, evitando que se calienten más de lo necesario.

- Medición de temperatura: Algunos modelos también sirven como sensores para detectar cambios de temperatura en diferentes aparatos y circuitos.

### LDR
Una LDR, también llamada fotorresistencia, es un componente electrónico que cambia su resistencia dependiendo de la cantidad de luz que recibe. Su funcionamiento es bastante sencillo: cuando recibe mucha luz, su resistencia baja, mientras que cuando hay poca luz o está en un sitio oscuro, su resistencia aumenta.
Por dentro está formada por un material semiconductor, normalmente sulfuro de cadmio o seleniuro de cadmio, colocado sobre una base de cerámica aislante. Este material está protegido por una cubierta transparente que permite que la luz llegue hasta él.
Su funcionamiento se basa en que la luz libera electrones del material semiconductor, haciendo que la corriente eléctrica pueda pasar con más facilidad. Por eso, cuando recibe mucha luz, su resistencia disminuye. En cambio, cuando está en un lugar oscuro, hay menos electrones libres y la resistencia aumenta.
Tiene dos patillas y no posee polaridad, por lo que podemos conectarla en cualquiera de los dos sentidos, sin importar cuál pongamos en el positivo o en el negativo.
Las LDR se utilizan principalmente para detectar los cambios de luz. Por ejemplo, sirven para distinguir si es de día o de noche, encender luces automáticamente cuando empieza a oscurecer o detectar si algún objeto está tapando la luz que recibe el sensor.
Debajo podemos ver una imagen de una LDR y su símbolo eléctrico, que es el que se utiliza para representarla en los circuitos:

<img width="200" height="400" alt="image" src="https://github.com/user-attachments/assets/b2ec5d95-bf76-47a5-8df7-f458d1458bb0" />

Microlog-Dominio Público

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/1befdbfd-6a50-4dcc-a404-b826ba38d2f0" />

Lorenzo Manuel Latorre Martínez-Dominio Público

En clase realizamos una práctica para comprobar cómo cambiaba el valor de resistencia de una LDR dependiendo de la luz que recibía. Para ello, utilizamos un polímetro y medimos su resistencia en dos lugares diferentes: primero con la iluminación normal del aula y después en la esquina de la clase, que es una zona más oscura.
En mi caso, con la luz ambiental de la clase, el resultado fue de 890 Ω. Después, al llevarla a la esquina más oscura del aula, el valor aumentó hasta los 6730 Ω.
Esto demuestra lo que hemos explicado anteriormente, ya que cuando la LDR recibe más luz su resistencia disminuye, mientras que cuando está en un lugar con menos iluminación, su resistencia aumenta. Como podemos observar, la diferencia entre las dos mediciones es bastante grande, por lo que pudimos comprobar su funcionamiento de una forma práctica.
Las LDR tienen bastantes aplicaciones en diferentes aparatos y sistemas. Algunas de las más comunes son:

- Alumbrado público y doméstico: Sirven para encender las luces automáticamente cuando empieza a anochecer.

- Regulación del brillo: Pueden utilizarse para ajustar la luminosidad de algunos dispositivos según la luz que haya alrededor.

- Sistemas de seguridad y conteo: Permiten detectar el paso de personas u objetos cuando interrumpen un haz de luz.

- Robots seguidores de luz: Se utilizan para que los robots puedan detectar la dirección de la luz y moverse hacia ella.

- Otros usos: También se encuentran en medidores de luz sencillos y en sistemas automáticos para controlar persianas y toldos.

Existen diferentes tipos de LDR, que podemos clasificar dependiendo de sus características:

- Según el material: Pueden estar fabricadas con sulfuro de cadmio, seleniuro de cadmio y otros materiales como el sulfuro o seleniuro de plomo. También existen modelos que no utilizan cadmio y son menos perjudiciales para el medioambiente.

- Según su encapsulado: Algunas están cubiertas con resina transparente, como la resina epoxi, mientras que otras tienen una protección hermética para evitar que se dañen.

- Según su tamaño y resistencia: Podemos encontrar distintos tamaños y modelos, cada uno con unos valores de resistencia diferentes dependiendo del uso que se les vaya a dar.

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

