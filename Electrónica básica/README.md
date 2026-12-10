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
Un condensador es un componente electrónico que sirve para almacenar energía eléctrica durante un tiempo y después poder liberarla. Tiene dos terminales y podemos encontrar dos tipos dependiendo de si tienen polaridad o no. Los que tienen polaridad deben conectarse respetando cuál es el positivo y cuál el negativo, ya que si los conectamos al revés podemos dañarlos. En cambio, los que no tienen polaridad se pueden colocar en cualquier sentido.
Por dentro están formados por dos partes metálicas que almacenan las cargas eléctricas y que están separadas por un material aislante, como puede ser el papel o la cerámica. Cuando conectamos el condensador a una fuente de alimentación, las cargas eléctricas se van acumulando en sus placas y se almacena energía en un campo eléctrico.
A diferencia de una batería, el condensador no guarda la energía mediante procesos químicos, sino de forma electrostática. Esto permite que pueda cargarse y descargarse bastante rápido. Su capacidad de almacenamiento se mide en faradios (F), aunque normalmente se utilizan unidades más pequeñas, como los microfaradios (µF) o los milifaradios (mF).

A continuación podemos ver una imagen de un condensador y los símbolos eléctricos que se utilizan para representarlo en los circuitos:

<img width="250" height="400" alt="image" src="https://github.com/user-attachments/assets/859f4bac-118b-4d32-812d-079f4e98b461" />

Adrián Ordóñez Hernández-Dominio Público

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/57a35853-19c8-49f1-98b6-56f9a196a35d" />

Lorenzo Manuel Latorre Martínez-Dominio Público

Y aquí podemos ver el montaje realizado:

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/f76bcbaf-23a5-4a2b-98e6-eb13551c7d74" />

Adrián Ordóñez Hernández-Dominio Público

Podemos encontrar diferentes clases de condensadores, aunque los más habituales son estos:

- Electrolíticos: Tienen normalmente una forma cilíndrica y sí tienen polaridad, por lo que hay que tener cuidado al conectarlos. Su capacidad suele ser bastante alta y se utilizan principalmente para almacenar energía y estabilizar el voltaje en las fuentes de alimentación.

- Cerámicos: Suelen tener forma de pequeña lenteja y no tienen polaridad. Generalmente tienen menos capacidad que los electrolíticos y se utilizan para eliminar interferencias eléctricas y señales de alta frecuencia.

- De película plástica o poliéster: Normalmente tienen forma de pequeña caja rectangular y tampoco tienen polaridad. Son bastante precisos y estables, por lo que se utilizan sobre todo en equipos de sonido y circuitos que necesitan controlar tiempos.

Los condensadores tienen diferentes aplicaciones dentro de la electrónica. Algunas de las más importantes son:

- Estabilizar el voltaje: Ayudan a evitar las subidas y bajadas de tensión, haciendo que la alimentación de un circuito sea más estable.

- Eliminar el ruido eléctrico: Sirven para reducir pequeñas interferencias y cambios bruscos de tensión que podrían afectar a otros componentes.

- Proporcionar energía rápidamente: Pueden ir almacenando energía poco a poco para después liberarla en muy poco tiempo, cuando algún componente necesita recibir bastante energía de golpe.

- Controlar tiempos y retardos: Si conectamos un condensador junto con una resistencia, podemos controlar el tiempo que tarda en cargarse y descargarse. Esto permite crear temporizadores y circuitos como un semáforo con luces que se encienden y apagan automáticamente.

Realizamos una práctica para comprobar cómo se descarga un condensador y cuánto tiempo tarda en apagarse un LED. Para ello, primero cargamos el condensador utilizando una fuente de alimentación de 5 V. Después, utilizamos la energía que había almacenado para mantener encendido un LED blanco, conectado junto con una resistencia de 10 kΩ.

El objetivo era medir cuánto tiempo permanecía encendido el LED hasta apagarse por completo, mientras el condensador iba perdiendo la energía acumulada. Para comprobarlo, realizamos cinco mediciones diferentes y después calculamos la media de todas ellas.

Mediciones del tiempo de apagado del LED:

11,42 s - 11,40 s - 11,45 s - 11,38 s - 11,48 s = 11,43s

Media total: 11,43 segundos.

Como podemos observar, los tiempos obtenidos son bastante parecidos entre sí, por lo que las mediciones han sido bastante constantes. También pudimos comprobar que el LED no se apaga de golpe, sino que va perdiendo luminosidad poco a poco hasta dejar de iluminarse. Esto ocurre porque el condensador se va descargando progresivamente y cada vez proporciona menos energía al circuito.

Justo debajo podemos ver un vídeo de la práctica, donde se aprecia cómo el LED blanco se va apagando mientras el condensador pierde la carga que tenía almacenada.


## Diodos(Normal, Zener y LED)
### Diodo Normal
Un diodo es un componente electrónico semiconductor que tiene dos terminales y cuya función principal es permitir que la corriente eléctrica pase solamente en un sentido. Se podría decir que funciona como una especie de puerta que deja pasar la electricidad en una dirección, pero que impide que circule en la contraria.

A diferencia de algunos componentes que hemos visto anteriormente, el diodo sí tiene polaridad, por lo que es importante conectarlo correctamente. Tiene dos patillas:

- Ánodo: Es el terminal positivo, por donde entra la corriente eléctrica.

- Cátodo: Es el terminal negativo, por donde sale la corriente.

Podemos reconocer fácilmente el cátodo porque normalmente tiene una pequeña franja pintada en uno de sus extremos, que suele ser de color gris o plateado.

Su funcionamiento interno se basa en un material semiconductor, normalmente silicio, que está dividido en dos zonas diferentes. Una de ellas es de tipo P, que tiene falta de electrones y presencia de huecos, y la otra es de tipo N, que tiene un exceso de electrones. La unión de estas dos partes recibe el nombre de unión PN.

Cuando conectamos el positivo de la pila al ánodo y el negativo al cátodo, el diodo está en polarización directa. En esta situación, la barrera interna se hace más pequeña y permite que la corriente eléctrica pase con facilidad.
En cambio, si conectamos el diodo al revés, es decir, el positivo al cátodo y el negativo al ánodo, se encuentra en polarización inversa. En este caso, la barrera interna aumenta de tamaño y bloquea prácticamente el paso de la corriente eléctrica.

A continuación podemos ver una imagen de un diodo real y su símbolo eléctrico, que es el que se utiliza para representarlo en los esquemas de los circuitos:

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/774dced2-4d1f-4638-bff0-e6a1e36c9c17" />

Tecnoteca-Dominio Público

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/2d1d5e97-9b61-4274-8207-f14bf8d1c6c4" />

Lorenzo Manuel Latorre Martínez-Dominio Público

### Diodo Zener
El diodo Zener es un tipo de diodo especial que permite que la corriente pase en sentido contrario cuando alcanza un voltaje determinado, conocido como tensión Zener. A diferencia de un diodo normal, está preparado para soportar esta situación sin estropearse, siempre que se utilice correctamente y no se supere la corriente máxima permitida.
Está fabricado con materiales semiconductores, normalmente silicio, igual que los diodos normales. Sin embargo, durante su fabricación se le añaden más impurezas para conseguir que pueda funcionar de esta manera especial.
Cuando lo conectamos en el mismo sentido que un diodo normal, funciona prácticamente igual, dejando pasar la corriente en una dirección y bloqueándola en la otra. Pero su característica más importante aparece cuando lo conectamos al revés, es decir, en polarización inversa.
En esta situación, si el voltaje que recibe es inferior a su tensión Zener, no deja pasar prácticamente corriente, igual que un diodo normal. Por ejemplo, si tenemos un Zener de 5,1 V y recibe solamente 3 V, no llegará a activarse.
En cambio, cuando el voltaje supera los 5,1 V, se produce lo que conocemos como efecto Zener. El diodo empieza a conducir en sentido contrario y permite que pase la corriente, manteniendo aproximadamente una tensión de 5,1 V entre sus extremos. Esto sirve para evitar que otros componentes reciban un voltaje demasiado elevado y puedan dañarse. Para que funcione correctamente, debe utilizarse junto con una resistencia que limite la corriente.

Debajo podemos ver una fotografía de un diodo Zener real y su símbolo eléctrico, que se utiliza para representarlo en los circuitos:

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/774dced2-4d1f-4638-bff0-e6a1e36c9c17" />

(Tiene la misma forma que un diodo normal)

Tecnoteca-Dominio Público

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/9107ad7e-c897-4f1c-a04d-ed89e3e7a844" />

Shutterstock-Dominio Público

### LED
Los diodos LED son un tipo de diodo que tiene la capacidad de producir luz cuando la corriente eléctrica pasa a través de él en el sentido correcto. Al igual que los diodos normales, tienen polaridad, por lo que debemos conectarlos correctamente para que funcionen.
Podemos distinguir sus dos terminales por la longitud de sus patillas. La más larga corresponde al ánodo (positivo), mientras que la más corta es el cátodo (negativo). Si los conectamos al revés, la corriente no podrá pasar y el LED no se encenderá.
Están fabricados con materiales semiconductores especiales, como el arseniuro de galio, el fosfuro de galio o el nitruro de galio e indio. Estos materiales se encuentran dentro de una pequeña cubierta de resina transparente o de diferentes colores que los protege.
Su funcionamiento es parecido al de un diodo normal, pero tienen una diferencia importante. Cuando la electricidad atraviesa un diodo normal, parte de la energía se transforma en calor, mientras que en un LED se libera en forma de luz mediante la emisión de fotones. Además, el color que produce no depende de la cubierta exterior, sino del material semiconductor que tiene en su interior.
Para evitar que se estropee por recibir demasiada corriente, es necesario conectar una resistencia en serie que limite la electricidad que pasa por él.

Debajo podemos observar una imagen de un LED real y su símbolo eléctrico, que es el que utilizamos para representarlo en los circuitos:

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/696896f2-adbc-496e-b65b-5fa52bf42d3b" />

Diotronic-Dominio Público

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/4c9f53ac-d43d-4615-96b6-56ccfc87f0fc" />

Lorenzo Manuel Latorre Martínez-Dominio Público

Ejercicio: Cálculo del voltaje de un LED

Antonio nos propuso un ejercicio en el que teníamos que calcular qué voltaje necesitaba una fuente de alimentación para que funcionara correctamente un LED. Para resolverlo, teníamos que conocer el voltaje que necesita el LED, la intensidad que consume y el valor de la resistencia que tiene conectada para protegerlo.
A cada alumno nos dio unos valores diferentes. En mi caso, los datos que me tocaron fueron los siguientes:

- LED amarillo: Tiene un voltaje de funcionamiento de 2 V y una intensidad de 0,015 A, que equivale a 15 mA.

- Resistencia: Tiene un valor de 220 Ω y una tolerancia del ±5%.

Una vez que tenemos estos datos, debemos calcular qué voltaje tiene que proporcionar la fuente de alimentación para que el LED funcione correctamente.

El cálculo para resolver esta actividad es el siguiente:

*Resistencia=(Voltajefuente-VoltajeLED)/IntensidadLED*

Si reemplazamos los valores, la operación quedaría tal que así:

*220Ω=(Vfuente-2V)/0'015A*

`220Ω=(Vfuente-2V)/0'015A ; 220Ω*0'015A+2V=Vfuente ; 5,3=Vfuente`

Por lo tanto, el resultado que obtenemos es que la fuente de alimentación debe proporcionar 5,3 V para que el LED amarillo funcione correctamente con esa resistencia de 220 Ω.

Hay que tener en cuenta que la resistencia tiene una tolerancia del ±5%, por lo que su valor real puede variar ligeramente respecto a los 220 Ω indicados.

Aplicaciones de los diodos

Los diodos tienen bastantes utilidades dentro de la electrónica. Algunas de las más importantes son:

- Transformar corriente alterna en continua: Se utilizan en las fuentes de alimentación para convertir la corriente alterna en corriente continua.

- Proteger circuitos y componentes: Ayudan a evitar problemas cuando se conectan componentes con la polaridad incorrecta y protegen frente a algunos picos de tensión, como los que pueden producir los motores o los relés.

- Controlar y estabilizar voltajes: Algunos diodos, como los Zener, permiten mantener una tensión determinada para evitar cambios que puedan afectar a otros componentes.

- Iluminación e indicadores: Los LED se utilizan en bombillas, pantallas y pequeños indicadores luminosos que nos muestran si un aparato está encendido o funcionando.

## Transistores
Los transistores son componentes electrónicos semiconductores que tienen tres patillas. Su función principal es actuar como interruptores controlados eléctricamente o amplificar una señal pequeña para conseguir otra mucho mayor.
Están fabricados con cristal de silicio, al igual que los diodos, pero en este caso tienen tres zonas semiconductoras que se alternan entre sí. Dependiendo de cómo estén colocadas, pueden ser de tipo PNP o NPN, siendo estos últimos los más utilizados.

Sus tres patillas son el Colector (C), la Base (B) y el Emisor (E). Cada una tiene una función diferente:

- Colector (C): Es por donde entra la corriente principal.

- Base (B): Es la parte que controla el funcionamiento del transistor. Cuando recibe una pequeña señal eléctrica, permite el paso de una corriente mucho mayor entre el colector y el emisor.

- Emisor (E): Es por donde sale la corriente.

A continuación podemos ver una imagen real de un transistor y su símbolo eléctrico:

<img width="118" height="193" alt="image" src="https://github.com/user-attachments/assets/1a627221-254f-4679-b525-d99daf634b8a" />

Adrián Ordóñez Hernández-Dominio Público

<img width="628" height="746" alt="image" src="https://github.com/user-attachments/assets/1d266a34-3b4f-418d-841c-77a478b956f7" />

Transistor NPN-Alejandro Reyes Delgado-Dominio Público

<img width="640" height="711" alt="image" src="https://github.com/user-attachments/assets/cfa8b1f9-084a-42aa-b2f6-51556761f7bb" />

Transistor PNP-Alejandro Reyes Delgado-Dominio Público

Los transistores tienen principalmente dos funciones:

- Interruptor electrónico: Permiten controlar una corriente grande utilizando una señal eléctrica mucho más pequeña.

- Amplificador: Recogen una señal débil y consiguen aumentarla considerablemente, manteniendo su forma.

Existen dos grandes familias de transistores, dentro de las cuales encontramos diferentes tipos:

Transistores bipolares: Funcionan mediante una pequeña corriente que llega a la Base. Tienen las tres patillas que hemos explicado anteriormente: Colector, Base y Emisor.

- NPN: Son los más comunes. Al recibir corriente en la Base, permiten el paso de una corriente mayor desde el Colector hasta el Emisor.

- PNP: Funcionan de manera contraria. La Base se conecta a un voltaje más bajo y la corriente circula desde el Emisor hacia el Colector.

Transistores de efecto de campo: Se controlan mediante voltaje y también tienen tres patillas, aunque sus nombres son diferentes: Puerta o Gate (G), Drenador (D) y Surtidor (S).

- Canal N: Se activa aplicando un voltaje positivo a la Puerta.

- Canal P: Se activa bajando el voltaje de la Puerta respecto al Surtidor.

En mi caso, el transistor que me tocó tenía el código BC239; C8945. Al comprobarlo con el polímetro, pude ver que era de tipo NPN y que tenía una ganancia de 845. Su distribución es NPN y sus tres patillas corresponden al Colector (C), Emisor (E) y Base (B).

Los transistores tienen muchas aplicaciones dentro de la electrónica. Algunas de las más importantes son:

- Control de componentes desde microcontroladores: Por ejemplo, una placa Arduino puede utilizar un transistor para controlar bombas de agua o relés que necesitan 12 o 24 V, ya que la placa por sí sola no proporciona suficiente corriente.

- Electrónica digital y procesadores: Los transistores están presentes en ordenadores y teléfonos móviles. Al funcionar como interruptores muy rápidos, permiten crear las puertas lógicas y las memorias de estos dispositivos.

- Amplificación de sonido y radio: Se utilizan en equipos de música para aumentar señales de sonido que son muy pequeñas y conseguir que tengan suficiente potencia para hacer funcionar los altavoces.

## Relés
Los relés son interruptores electromecánicos que funcionan mediante electricidad. Su principal función es poder controlar circuitos que necesitan bastante potencia, como una bombilla de 230 V o un motor, utilizando una señal eléctrica mucho más pequeña, por ejemplo de 5, 6 o 9 V. Una de sus características más importantes es que el circuito que activa el relé y el circuito que controla están separados eléctricamente, por lo que ambos pueden funcionar de manera independiente.

Un relé convencional funciona mediante el electromagnetismo y está formado principalmente por dos partes:

Circuito de control (bobina electromagnética): Está formado por un hilo de cobre enrollado alrededor de un núcleo metálico. Cuando hacemos pasar corriente por él, se convierte en un electroimán y crea un campo magnético.

Circuito de potencia (contactos mecánicos): Está compuesto por unas pequeñas piezas metálicas conductoras que se mueven cuando se activa el electroimán. Normalmente tiene tres terminales principales:

Común (COM): Es el contacto que cambia de posición dependiendo de si el relé está activado o no.

Normalmente cerrado (NC): Está conectado al COM cuando el relé se encuentra apagado o en reposo.

Normalmente abierto (NA): Está separado del COM cuando el relé está en reposo y se conecta a él cuando se activa.

Funcionamiento de un relé

Su funcionamiento se puede dividir en tres partes:

Cuando está en reposo: La bobina no recibe corriente y el electroimán no funciona. En esta situación, el contacto COM está unido al NC, mientras que el NA permanece separado.

Cuando se activa: Al llegar corriente a la bobina, esta crea un campo magnético que atrae una pieza metálica de su interior. Se suele escuchar un pequeño clic y los contactos cambian de posición. El COM deja de estar conectado al NC y pasa a unirse al NA, permitiendo que funcione el circuito conectado a este último.

Cuando deja de recibir corriente: El campo magnético desaparece y un muelle hace que las piezas vuelvan a su posición inicial. De esta forma, el COM vuelve a conectarse con el NC y el NA queda separado otra vez.

Debajo podemos ver una fotografía de un relé y su correspondiente símbolo eléctrico, que es el que se utiliza para representarlo en los circuitos:

<img width="300" height="350" alt="image" src="https://github.com/user-attachments/assets/f716a851-3e46-44e9-9c65-20f66136aa1b" />

Adrián Ordóñez Hernández

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/687b3e5d-062c-4d3c-90e1-6ea3b47ae227" />

Lorenzo Manuel Latorre Martínez-Dominio Público

Existen distintos modelos de relés, dependiendo de cómo funcionan y de los materiales que utilizan. Los principales son los siguientes:

Relé estándar: Es el modelo más común, normalmente tiene una carcasa de color azul o negro y funciona mediante una bobina y unos contactos metálicos que se mueven al activarse. Suele ser económico, puede trabajar con corriente continua o alterna y ofrece un buen aislamiento entre los circuitos. Su principal inconveniente es que, al tener piezas móviles, estas pueden desgastarse con el uso. Dentro de este tipo podemos encontrar relés de 5 y de 8 patillas. Los de 5 tienen una bobina y un único interruptor conmutador, mientras que los de 8 cuentan con dos interruptores conmutadores independientes.

Relé de estado sólido: A diferencia del anterior, no tiene bobina ni piezas mecánicas que se muevan, ya que funciona mediante componentes electrónicos semiconductores. No produce ningún ruido al cambiar de estado, tiene una vida útil mayor y puede realizar cambios muy rápidos. Sin embargo, suele ser más caro y puede necesitar disipar bastante calor.

Relé Reed: Es un modelo pequeño y rápido. En su interior tiene dos láminas metálicas flexibles dentro de una pequeña cápsula de vidrio que puede contener gas inerte o estar al vacío. Alrededor lleva una bobina que genera el campo magnético necesario para juntar las láminas. Se utiliza principalmente en sensores e instrumentos electrónicos.

Relé biestable: Este tipo tiene la particularidad de que solo necesita recibir un pequeño impulso eléctrico para cambiar de posición. Una vez que cambia, se mantiene en ese estado sin necesidad de seguir consumiendo energía. Para volver a cambiar de posición necesita recibir otro impulso. Es especialmente útil en aparatos que funcionan con baterías, ya que permite ahorrar energía.

Aplicaciones de los relés

Los relés se utilizan en muchos aparatos y sistemas eléctricos. Algunas de sus aplicaciones más habituales son:

Domótica y automatización del hogar: Permiten encender y apagar las luces, controlar persianas eléctricas, activar la calefacción y manejar otros dispositivos de la casa, incluso desde el móvil.

Automoción: Los coches utilizan bastantes relés para controlar elementos que necesitan mucha corriente, como los ventiladores o las luces. De esta manera, se pueden manejar desde interruptores pequeños del salpicadero sin que tenga que pasar tanta corriente por ellos.

Protección y seguridad industrial: Se utilizan para controlar y desconectar máquinas de gran potencia, además de mantener separados los circuitos de control de aquellos que trabajan con tensiones más elevadas.

Circuito de ejemplo con un relé

El objetivo de este circuito es conseguir que un motor gire en un sentido o en otro dependiendo de la cantidad de luz que recibe una LDR. Como ya hemos visto anteriormente, este componente cambia su resistencia según la iluminación que tenga alrededor.
En este montaje podemos diferenciar dos partes. Por un lado, tenemos el circuito de control, que utiliza la LDR y otros componentes para activar o desactivar la bobina del relé. Por otro lado, está el circuito de potencia, que utiliza los contactos del relé para cambiar la polaridad que llega al motor y conseguir que gire en diferentes sentidos.

<img width="1512" height="435" alt="image" src="https://github.com/user-attachments/assets/c7d2b9c1-fd34-41ed-825b-1635a86bd3ef" />

Adrián Ordóñez Hernández

<img width="674" height="390" alt="image" src="https://github.com/user-attachments/assets/fee336f7-a212-48df-b503-ffc982f7574f" />

Antonio Pancorbo Muñoz-Dominio Público

Primero voy a explicar para qué sirve cada componente y después veremos cómo funciona todo el circuito en conjunto.

Función de cada componente:

- Pila de 6 V: Proporciona la energía necesaria para alimentar el circuito de control y permitir que pueda activarse la bobina del relé.

- LDR: Es la encargada de detectar la luz que hay en el ambiente. Su resistencia cambia dependiendo de la iluminación: cuanta más luz recibe, menor es su resistencia, y cuanto más oscuro está, mayor resistencia tiene.

- Potenciómetro o resistencia equivalente: Trabaja junto con la LDR formando un divisor de tensión. Sirve para ajustar el nivel de luz necesario para que se active el circuito. En nuestro caso utilizamos una resistencia equivalente en lugar de un potenciómetro.

- Resistencia de 2,2 kΩ: Limita la corriente que llega a la base del transistor para evitar que reciba demasiada y pueda dañarse.

- Transistor NPN: Funciona como un interruptor electrónico. Cuando recibe suficiente corriente en su base, permite que pase corriente entre el colector y el emisor, haciendo que se active la bobina del relé.

- Diodo: Protege al transistor de los picos de tensión que puede producir la bobina del relé cuando deja de recibir corriente. De esta manera, evita que el transistor se estropee.

- Bobina del relé: Es la parte que funciona como un electroimán. Cuando recibe corriente, crea un campo magnético que hace cambiar de posición los contactos del relé.

- Contactos del relé: Son los encargados de abrir y cerrar las conexiones dependiendo de si la bobina está activada o no. En este circuito permiten cambiar la polaridad que recibe el motor y, por tanto, su sentido de giro.

- Fuente de alimentación conectada a los comunes del relé: Proporciona la energía eléctrica que necesita el motor para funcionar. Esta alimentación pertenece al circuito de potencia.

- Motor: Es el componente que transforma la energía eléctrica en movimiento. Dependiendo de cómo estén conectados sus polos positivo y negativo, puede girar en un sentido o en el contrario.

Funcionamiento completo del circuito:

1. Primero, la pila de 6 V alimenta el circuito de control. Esta proporciona la tensión necesaria para que funcionen los componentes y pueda activarse la bobina del relé cuando se cumplan las condiciones necesarias.

2. La LDR y el potenciómetro o resistencia equivalente forman un divisor de tensión. Dependiendo de la cantidad de luz que recibe la LDR y del valor de la otra resistencia, cambia la tensión que aparece en el punto que comparten. De esta manera, podemos controlar cuándo se activa el transistor.

3. La señal de tensión llega a la base del transistor a través de la resistencia de 2,2 kΩ. Esta resistencia limita la corriente que recibe el transistor. Cuando la tensión es suficiente, el transistor comienza a conducir.

4. Al activarse el transistor NPN, permite el paso de corriente entre el colector y el emisor. Gracias a esto, la corriente puede circular por la bobina del relé y hacer que se active.

5. Cuando la bobina recibe corriente, crea un campo magnético que atrae la pieza metálica de su interior y cambia la posición de los contactos. El relé pasa de estar en reposo a estar activado, por lo que las conexiones cambian de NC a NA.

Para conseguir que el motor pueda girar en los dos sentidos, los dos conmutadores del relé están conectados de una forma especial. En el primero, el positivo del motor está conectado al NC y el negativo al NA. En el segundo, las conexiones están al contrario: el positivo está en el NA y el negativo en el NC. Así, cuando los contactos cambian de posición, también se invierte la polaridad que recibe el motor.

6. Al cambiar la polaridad, el motor modifica su sentido de giro. De esta forma, dependiendo de la cantidad de luz que reciba la LDR, podemos conseguir que el motor gire en una dirección o en la contraria.

7. Por último, cuando cambia la iluminación y el transistor deja de conducir, la bobina del relé se desactiva. Los contactos vuelven a su posición inicial y el motor cambia otra vez de sentido de giro. Durante este proceso, el diodo absorbe el pico de tensión que produce la bobina al apagarse, protegiendo al transistor para evitar que se dañe.

Con este montaje podemos comprobar cómo un cambio de luz detectado por una LDR puede controlar un motor utilizando un transistor y un relé, sin necesidad de accionar ningún interruptor manualmente.

